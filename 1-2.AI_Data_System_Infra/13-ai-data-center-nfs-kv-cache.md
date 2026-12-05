# AI 데이터 시스템 및 인프라 — NAS/NFS와 KV Cache Storage (2026.12.05)

> 강의자료: `9. AI Datacenter NFS`, `10. KV Cache Storage` (김영재 교수)
> 범위: NAS/NFS 설계(RPC, Stateless, pNFS) → 스케일 아웃·체크포인팅·HPC 스토리지 → KV Cache가 새로운 스토리지 병목이 되는 이유와 NVIDIA CMX(G3.5)
> ※ 10강 자료는 수업에서 Part 1~2(Background, Bottleneck Shift)와 G3.5 소개까지 다룸. Part 3~5는 예습 겸 정리함

---

## 0. 큰 그림 — 블록 인터페이스에서 한 층 위로

지난 시간까지는 **블록 세계(SAN)** 를 다룸.

| | 블록 세계 (SAN) | 파일 세계 (NAS/NFS) |
|---|---|---|
| 서버가 클라이언트에게 주는 것 | LUN(블록 덩어리) | 디렉터리(파일 시스템) |
| 파일 시스템 소유자 | **호스트(클라이언트)** 가 포맷하고 소유 | **서버**가 소유 |
| 네트워크를 건너는 것 | 블록 주소(LBA) 읽기/쓰기 | 파일 연산 (lookup, read, getattr …) |
| 공유 | 두 호스트가 한 LUN을 쓰면 깨짐 (클러스터 FS 필요) | 공유가 **기본** — 서버가 중재함 |
| 스토리지가 아는 것 | 파일이 뭔지 모름, LBA만 앎 | 파일·디렉터리·권한을 다 앎 |

- 파일 세계로 오면 공유가 "위험한 일"에서 "평범한 일"이 됨
- 대가: **서버가 클라이언트 대신 상태(state)를 들고 있게 되고, 서버는 죽는다** → 이 문제를 NFS가 어떻게 풀었는지가 이번 강의의 핵심임

---

## Part I. NAS — 파일 레벨 스토리지

### 1.1 NAS (Network Attached Storage)

- **파일 레벨 스토리지**를 일반 네트워크(Ethernet, TCP/IP)로 접근하는 방식
- 클라이언트는 원격 디렉터리를 **마운트**하고, **파일 시스템은 서버가 소유**함
- 대표 프로토콜: **NFS**(Unix/Linux), **SMB/CIFS**(Windows)
- NAS를 정의하는 건 "어떤 선을 쓰냐"가 아니라 **"누가 파일 시스템을 소유하냐"** 임 → NAS는 서버가 소유

**특징**
- 전용 패브릭·HBA·zoning 필요 없음 — 표준 Ethernet 사용
- 여러 클라이언트가 같은 export를 동시에 마운트, 서버가 중재
- 사용자 입장에서는 그냥 폴더(`/mnt/share`, 네트워크 드라이브)로 보임

### 1.2 NAS의 장단점

| 장점 | 단점 |
|---|---|
| **파일 공유** — 여러 서버/사용자가 같은 파일에 동시 접근, 충돌은 서버가 해결 | **성능 낮음** — 매 연산마다 파일 프로토콜 + 네트워크 스택 오버헤드 |
| **관리 용이** — 백업·쿼터·보안을 한 곳(하나의 namespace)에서 | **DB에 부적합** — DB는 raw block과 자체 메타데이터·락을 원함. 파일 시맨틱이 방해됨 |
| **저렴** — 기존 네트워크 재사용 | **네트워크 의존** — LAN을 다른 트래픽과 공유 → 혼잡(contention)이 곧 스토리지 지연. 기본적으로 격리 없음 |
| **설정 간단** — 네트워크에 꽂고 export → mount | **서버가 병목** — 서버 한 대가 모든 요청 처리 (→ pNFS가 해결, Part V) |

- 이 단점들은 버그가 아니라 **파일 계층에서 가로채고(intercept), 공유 LAN 위에서 동작**하기 때문에 생기는 필연적 결과임
- 핵심 문장: **NAS는 성능을 내주고 공유를 얻는다.** 공유가 필요 없는 워크로드라면 괜히 비용만 치르는 것임
- 실무 감각: 회사 내부 파일 공유 정도는 속도가 크게 문제되지 않아 편의성 때문에 NAS를 씀. 성능이 중요한 곳은 로컬 디스크처럼 직접 붙여(DAS/SAN) 씀

### 1.3 DAS vs NAS vs SAN

| | DAS | NAS | SAN |
|---|---|---|---|
| 연결 | 직접 연결 (SATA, SAS, NVMe/PCIe) | Ethernet(TCP/IP), 공유 LAN | 전용 패브릭 (FC, iSCSI, NVMe-oF) |
| 접근 단위 | Block | **File** | Block |
| 프로토콜 | SCSI, NVMe | NFS, SMB/CIFS | FC, iSCSI, FCoE, NVMe-oF |
| **FS 소유자** | 호스트 | **NAS 서버** | 호스트 |
| 공유 | 서버 1대만 | 여러 클라이언트가 **같은 파일** | 여러 서버, 단 **LUN은 각자 따로** |
| 지연 | 매우 낮음 (< 0.1 ms) | 중간 (1–10 ms) | 낮음 (< 1 ms, NVMe-oF ~10 µs 추가) |
| 확장성 | 슬롯 수에 제한 | 좋음 | 매우 좋음 |
| 비용 | $ | $$ | $$$ |
| 용도 | 워크스테이션, 노드 로컬 scratch | 파일 공유, 협업, 홈 디렉터리 | DB, 가상화, flash pool |

- 같은 디스크 위에 **세 가지 다른 계약(contract)** 이 올라간 것임. 고르는 건 하드웨어가 아니라 계약임
- **디스크 포맷 관점**: SAN/DAS는 호스트가 직접 포맷하므로 물리 공간을 공유하면 안 됨 → 호스트마다 파티션(LUN)이 달라야 함. NFS는 서버에 파일 시스템 하나를 만들어 놓고 마운트시키는 것이라 공간을 여럿이 같이 쓸 수 있음

**선택 기준**
- **DAS**: 서버 한 대가 데이터를 독점, 최저 지연, 공유 불필요, 단순·저예산 → 개인 워크스테이션, 영상 편집 scratch, 개발 서버
- **NAS**: 파일 공유가 1순위, 다수 동시 접근, 지연보다 관리 편의 → 팀 파일 공유, 중앙 백업, 미디어 서버, 공유 홈 디렉터리
- **SAN**: 호스트가 raw block + 자체 FS 필요, 엔터프라이즈 DB·가상화, 저지연·고가용성 → 운영 DB, VM datastore, 빅데이터, 미션 크리티컬
- 실제 데이터센터는 **셋 다 동시에** 운영함

### 1.4 AI 클러스터에서의 역할 (보충 슬라이드)

| | DAS | SAN | NAS |
|---|---|---|---|
| 분할 위치 | 분할 없음 (서버 내부 버스) | **FS 아래** (블록 계층) | **FS 위** (VFS) |
| 네트워크를 건너는 것 | 없음 | 블록 명령 (SCSI/NVMe) | 파일 연산 RPC (NFS/SMB) |
| 클라이언트 위해 서버가 드는 상태 | — | 거의 없음 (자기완결적 블록 요청) | 설계 선택: v2/v3 stateless → v4 lease·delegation |
| AI 클러스터 역할 | **Tier 0** — scratch, KV cache, 체크포인트 landing zone | **Tier 1** — 분산 NVMe pool, burst·hot data | **Tier 2** — 홈 디렉터리, 작은 공유 데이터. 확장 시 병렬 FS |

**같은 read(), 두 가지 경로**
- **SAN**: ① app `read()` → ② 클라이언트 FS가 file offset → LBA #12345로 변환 (메타데이터를 클라이언트가 소유) → ③ SCSI CDB / NVMe 캡슐이 패브릭을 건넘 → ④ 어레이는 LBA만 보고 블록 반환 (파일도 권한도 모름)
- **NAS**: ① 같은 `read()` → ② VFS가 NFS로 디스패치, 디스크 접근이 아니라 **메시지**로 변환 → ③ `READ(filehandle, offset, count)` RPC가 LAN을 건넘 (자기기술적·멱등) → ④ 서버 FS가 inode를 찾아 바이트를 보냄
- 결론: **네트워크를 건너는 것이 무엇이냐가 장애 시나리오를 결정함**. 자기기술적인 NFS 요청은 서버가 죽어도 그냥 재시도하면 됨 → stateless 설계의 근거

---

## Part II. NFS — 설계

### 2.1 일반적인 클라이언트/서버 시스템

```
Client 0 ─┐
Client 1 ─┤── Network ── Server ── Disks
Client 2 ─┤
Client 3 ─┘
```

- **왜 이렇게 만드나**: 데이터 한 벌을 여러 클라이언트가 공유, 중앙 관리(백업·쿼터·정책), 보안(접근 제어를 한 곳에서 강제)
- **대신 생기는 것**: **단일 장애점(SPOF)** + **단일 경합점(single point of contention)** — 모든 클라이언트 I/O가 한 서버로 몰림

### 2.2 분산 파일 시스템의 목표 — 투명한 접근 (Transparency)

- 애플리케이션은 로컬 디스크와 똑같이 `open() / read() / write() / close()` 를 호출하고, 파일이 다른 머신에 있다는 걸 **모름**

```
[Client application]  open(), read(), write(), close(), mkdir()
[Client-side FS]      VFS 호출 → 네트워크 메시지로 변환
[Networking layer]  ──messages──▶  [Networking layer]
                                    [Server-side FS]
                                    [Disks]
```

**read() 한 번이 실제로 하는 일**
1. 앱이 `read()` 호출 → 클라이언트 측 FS가 **VFS 계층**에서 가로챔
2. 클라이언트가 서버 측 FS에 블록을 요청하는 메시지 전송
3. 서버가 디스크 또는 **자기 메모리 캐시**에서 블록을 읽어 회신
4. 클라이언트 측 FS가 데이터를 `read()`에 넘겨받은 **사용자 버퍼**에 복사하고 리턴

- NFS 자체는 결국 **함수 호출을 원격에서 대신 해 주는 것**임

### 2.3 NFS 개요

- **Sun Microsystems**가 1984–1986년 개발 (Sandberg et al., Summer USENIX 1985)
- **오픈 표준**으로 공개 → 서로 다른 시스템끼리 상호운용 가능 → 이게 살아남은 이유
- **NFS 프로토콜**: 클라이언트-서버가 주고받는 파일 연산 정의 — `lookup, read, write, getattr, create, remove …`
- **RPC 위에서 동작**
- **NFS 클라이언트**: 서버가 export한 원격 디렉터리를 마운트하는 머신. 로컬 앱에겐 일반 폴더로 보임
- **NFS 서버**: 데이터를 저장하고 디렉터리를 export하는 머신. 접근 권한 강제, 파일 시스템 소유
- ⚠️ 연산 목록에 **open과 close가 없음** — classic NFS에서 open은 네트워크를 건너지 않음 (Part IV의 핵심 결정)

### 2.4 NFS 아키텍처 — 원격 디스크 접근이 아니라 VFS

- NFS는 **VFS 요청을 서버로의 RPC로 변환**함. **원격 디스크 접근으로 변환하는 게 아님**
- 서버가 **자기 파일 시스템과 자기 캐시**로 파일 연산을 실행함
  - → 클라이언트는 디스크 상 레이아웃을 알 필요 없음
  - → 클라이언트와 서버가 **서로 다른 파일 시스템/OS**를 써도 됨
  - → SAN과 정반대 (SAN은 클라이언트가 블록을 보고, 서버는 아무것도 모름)
- **VFS(Virtual File System)가 이음매(seam)**: Sun이 NFS를 위해 VFS(vnode) 계층을 고안함 (Kleiman, 1986). 하나의 디스패치 지점에서 "로컬 FS"를 "NFS"로 투명하게 바꿔 끼울 수 있음

```
App → syscall → VFS ─┬─ ext4/XFS (로컬)
                     └─ NFS client → RPC/XDR → 네트워크 → NFS server → VFS → 서버 로컬 FS → 디스크
```

---

## Part III. RPC (Remote Procedure Call)

### 3.1 개념

- **다른 머신의 함수를 로컬 함수 호출처럼** 부르게 해 주는 래퍼
- 머신 A는 그냥 `foo("hello")`를 호출 → 실제로는 메시지가 B로 가고, B가 `foo`를 실행한 뒤 결과(send result)를 A로 돌려줌
- 머신 B는 **listener loop**: 메시지 수신 → `foo` 호출 → 결과 송신
- 양쪽 애플리케이션 코드에는 **네트워크 코드가 한 줄도 없음** — stub이 다 처리함
  - 호출자(client) stub: 인자를 포장해서 전송
  - 피호출자(server) stub: 받아서 풀고 실제 함수 호출
- NFS에서의 예: 파일을 읽을 때 서버에 `READ` 제어 메시지를 보내면 서버가 해당 파일을 읽고, 읽은 내용을 클라이언트 앱의 버퍼에 넣어 줌
- ⚠️ 이 추상화는 **유용한 거짓말**임: 로컬 호출은 timeout이 없지만 원격 호출은 timeout이 생김

### 3.2 RPC 동작 — Marshalling, Procedure ID, Stub

| 클라이언트 측 | 서버 측 |
|---|---|
| ① procedure ID + 인자를 RPC 요청 패킷으로 포장 (**marshalling / XDR**) | ① 요청 패킷 대기·수신 |
| ② 서버로 전송 | ② procedure ID와 인자를 실제 자료구조로 역직렬화 (unmarshalling) |
| ③ 응답 대기 | ③ 실제 프로시저 호출 |
| ④ 결과를 풀어서 로컬 함수처럼 호출자에게 리턴 | ④ 결과를 직렬화해 응답 패킷으로 전송 |

- **Procedure ID**: 모든 원격 호출에는 미리 정해진 정수 ID가 있음 → "어떤 함수?"를 이름 검색·리플렉션·협상 없이 정수 하나로 결정 (hot path가 빠름)
- **XDR (eXternal Data Representation)**: Sun RPC의 wire format. 바이트 순서(endianness)와 정렬을 고정 → 아키텍처가 다른 머신끼리도 통신 가능 → NFS가 Sun 제품이 아니라 **오픈 표준**이 될 수 있었던 이유

### 3.3 어려운 부분 — 함수 호출에는 없는 실패

| 상황 | 결과 |
|---|---|
| **요청 유실** | 서버는 못 봄 → 클라이언트 timeout 후 재시도 → **무해함** |
| **응답 유실** | 서버는 **이미 실행함** → 클라이언트 timeout 후 재시도 → **연산이 두 번 실행됨** |
| **서버가 연산 중 크래시** | 클라이언트는 느린 서버와 죽은 서버를 **구분 못 함** → 복구될 때까지 계속 재시도 |
| **네트워크 분할(partition)** | 양쪽 다 살아 있는데 서로 그걸 증명할 수 없음 |

- 참고: classic NFS는 RPC를 **UDP** 위에서 돌리고 timeout 시 재시도함. 현대 배포는 TCP를 쓰지만 TCP는 전송만 고칠 뿐 **시맨틱(중복 실행 문제)은 못 고침**
- 패킷 손실 감지·재요청 같은 처리는 하위 레이어 프로토콜에 구현돼 있음

**→ 프로토콜 전체를 결정한 결론: 모든 연산은 멱등(idempotent)해야 함**
- 멱등 = **두 번 실행한 결과 = 한 번 실행한 결과**
- 멱등 O: `read`, `write-at-offset`, `getattr`, `lookup`
- 멱등 X: `mkdir`, `remove`, `rename`, `append`
  - 예: `mkdir` 응답이 유실돼 재시도하면 두 번째는 "이미 존재" 에러
  - 예: `append`를 두 번 하면 데이터가 두 번 붙음
- 그래서 NFS의 write는 "현재 파일 위치"에 기대지 않고 **명시적 offset**을 들고 감 (같은 offset에 같은 데이터를 두 번 써도 결과 동일)
- 비멱등 연산 재시도는 서버의 **duplicate-request cache**로 대부분 가림 → 단, 캐시라서 **휴리스틱이지 보장이 아님**

---

## Part IV. Stateless와 크래시 복구

### 4.1 서버는 왜 죽는가

| 원인 | 설명 |
|---|---|
| 정전 | 갑자기 서버 불가 → FS 불일치, 예기치 않은 재부팅 |
| 소프트웨어 버그 | OS·드라이버·앱의 작은 결함 (race condition, 메모리 오염 등 드문 조건에서) |
| 메모리 누수 | 메모리를 계속 먹고 안 돌려줌 → 결국 고갈, 멈춤, 프로세스 kill |
| 네트워크 장애/분할 | 서버·클라이언트 모두 정상인데 서로 못 닿음 → **클라이언트 입장에선 크래시와 똑같음** |

- 크래시는 하드웨어만의 문제가 아님. 소프트웨어 버그, 자원 고갈, 네트워크 장애도 똑같이 흔함
- 설계 가정: **서버는 반드시, 반복적으로, 예측 못 할 이유로 죽는다 → 예방이 아니라 복구를 위해 설계하라**

### 4.2 NFS의 설계 목표 (서로 충돌함)

1. **빠르고 단순한 크래시 복구** — 클라이언트·서버 언제든 죽을 수 있음. 복잡한 상태 재구성 없이 빨리 복구 → 초기 버전은 **stateless**로 달성
2. **투명한 접근** — 원격 파일이 로컬과 구분 불가, 앱 수정 불필요, UNIX FS 시맨틱 최대한 유지
3. **적당한 성능** — 클라이언트 캐싱 + 효율적인 RPC

- 충돌 구조: 투명성은 UNIX 시맨틱을 원하고, 성능은 캐싱을 원하고, 단순 복구는 서버가 아무것도 기억하지 않길 원함
- NFS는 **1번(투명성)을 조용히 희생**해서 해결함 — "as closely as possible"(최대한 가깝게)이라는 표현이 빠져나갈 구멍. 가깝다 ≠ 똑같다, 그 틈에서 버그가 생김

### 4.3 핵심 결정 — Stateless 서버

**Stateless의 정확한 의미**
- 서버는 요청 사이에 **아무것도 기억하지 않음**: open-file table 없음, 파일 위치(offset) 없음, 클라이언트별 세션 없음 (NFSv2/v3)
- **모든 요청이 실행에 필요한 걸 전부 들고 옴**: file handle + offset + length
- **File handle** = 볼륨 ID + inode 번호 + generation 번호 → 파일 자체를 식별함 (클라이언트가 파일의 어디쯤 읽고 있는지는 포함 안 함)
  - generation 번호: inode가 삭제 후 재사용됐을 때 옛 handle과 구분하기 위함
- 프로토콜에 **OPEN/CLOSE가 없음** → `open()`은 순전히 클라이언트 쪽에서 file handle을 얻는 행위 (`lookup`)

**Stateful vs Stateless 비교**

```
[Stateful 서버]
OPEN("/foo")     → fd 3
READ(fd 3, 4KB)  ← 서버가 fd 3이 뭔지 기억해야 함
READ(fd 3, 4KB)  ← …그리고 어디까지 읽었는지도
CLOSE(fd 3)
→ 중간에 서버가 죽으면 fd 3은 의미가 사라짐. 클라이언트의 fd는 거짓말이 됨

[NFS 서버 (stateless)]
READ(fh=0x2a1f, offset=0,    count=4096)
READ(fh=0x2a1f, offset=4096, count=4096)
(OPEN, CLOSE, fd 없음)
→ 서버가 죽어도 클라이언트는 같은 자기기술적 요청을 재시도 → 성공. 아무도 모름
```

**왜 복구가 쉬워지나**
- 서버가 재부팅되면 그냥 다시 응답 시작 — 재구성할 게 없음
- 클라이언트는 알아챌 필요도 없음 — 응답 올 때까지 재시도만 함
- 복구할 상태가 없으니 **"복구 프로토콜" 자체가 없음**

**Stateful vs Stateless 정리**
- **Stateful**: 서버와 클라이언트가 동일한 상태를 공유함. 복구 시 그 상태를 일관되게(consistent) 맞추는 데 시간이 많이 듦
- **Stateless**: 상태를 갖지 않는 원칙으로 단순하게 설계 → 크래시 복구도 단순함
- 슬라이드 결론: **stateless는 NFS의 기능이 아니라, 한 줄짜리 복구 스토리를 위해 치른 대가임**

### 4.4 Stateless의 대가

| 대가 | 내용 |
|---|---|
| **모든 연산이 멱등해야 함** | 재시도가 중복일 수 있으므로. 비멱등 연산(mkdir, remove, rename)은 duplicate-request cache 필요 → stateless 설계에 덧댄 휴리스틱 |
| **캐싱이 일관성 문제가 됨** | 클라이언트는 성능 위해 데이터·속성을 캐시하는데 서버는 그 사실을 모름 → 서버 내용이 바뀌어도 클라이언트 캐시가 **stale(오래된 값)** 인지 서버가 책임 못 짐 → 클라이언트가 속성(getattr)을 polling해서 추측해야 함 |
| **락이 아예 안 맞음** | 락은 정의상 상태임 → classic NFS는 외부의 별도 프로토콜 **NLM(Network Lock Manager)** 으로 덧붙임 (NLM 자체의 복구 문제도 있음) |
| **쓰기 성능 저하** | stateless 서버는 커밋 안 한 쓰기를 안전하게 ACK 못 함 (ACK 후 죽으면 데이터 유실인데 기억하는 게 없으니까) → NFSv2는 **모든 쓰기를 동기적(synchronous)으로** 디스크에 반영 후 응답 → 블록마다 성능 손해 |

**Close-to-open consistency**
- 클라이언트는 `close()` 때 쓰기를 서버로 flush, `open()` 때 캐시를 재검증
- 그 두 시점 **사이에는** 두 클라이언트가 서로 다른 내용을 볼 수 있음 → 약한 보장
- 즉 NFS는 로컬 FS(쓰자마자 다른 프로세스가 바로 봄)와 시맨틱이 다름

- NFSv3는 성능을 되찾으려고 **비동기 WRITE + 명시적 COMMIT**을 추가함 (stateful 서버 없이)
  - WRITE는 서버 메모리에만 써도 바로 응답 → 나중에 COMMIT으로 영속화 확정
  - 서버가 COMMIT 전에 재부팅하면 응답의 verifier 값이 바뀌어 클라이언트가 알아채고 재전송함
- 정리: **stateless는 복구를 한 줄로 만들고, 프로토콜의 나머지 모든 줄에서 대가를 치름**

### 4.5 NFS 버전 진화 — v2 → v3 → v4 → v4.1

| 버전 | 상태 | 추가된 것 | 이유 |
|---|---|---|---|
| **NFSv2** (1989, RFC 1094) | Stateless | 원조: UDP, **동기 쓰기**, 8 KB 전송 제한 | 복구가 단순해야 함 |
| **NFSv3** (1995, RFC 1813) | Stateless | **비동기 WRITE + COMMIT**, 64-bit 파일 크기, 실무에선 TCP, READDIRPLUS | 동기 쓰기가 쓸 수 없을 만큼 느림 |
| **NFSv4** (2003, RFC 3530 → 현행 RFC 7530) | **Stateful** | **OPEN/CLOSE가 실제 연산이 됨**, compound 연산, delegation, lease, 단일 포트(2049), ACL, Kerberos | WAN 지연, 진짜 락·캐싱 필요 |
| **NFSv4.1** (2010, RFC 5661) | Stateful | **Session**(exactly-once 시맨틱), **pNFS**(병렬 데이터 접근) | 서버 한 대가 병목 (Part V) |

- "State" 열을 위에서 아래로 읽으면: **상태가 다시 기어들어오는 역사**임
- 상태가 없는 것의 성능 비용이, 상태가 있는 것의 복구 비용보다 크다는 게 드러났기 때문
- 교훈: stateless가 틀렸던 게 아니라, **적절한 상태의 양은 무엇을 최적화하느냐의 함수**임
- NFSv4는 lease·grace period·재부팅 후 reclaim 같은 **실제 복구 비용**을 치르고 캐싱·락·지연을 되찾음
  - **Lease**: 서버가 클라이언트에게 일정 시간 동안만 유효한 권한을 줌. 클라이언트가 죽어 갱신 안 하면 만료 → 서버가 자원 회수
  - **Delegation**: 서버가 특정 클라이언트에게 파일을 맡겨 로컬에서 캐시·수정하게 함. 다른 클라이언트가 접근하면 서버가 회수(recall)
  - **Grace period**: 서버 재부팅 후 클라이언트들이 기존 락·상태를 되찾는(reclaim) 유예 시간

---

## Part V. pNFS와 현대 NFS

### 5.1 pNFS (Parallel NFS)

- **NFSv4.1 (RFC 5661)** 에 표준화된 확장
- 클라이언트가 **여러 스토리지 서버에 직접, 병렬로** 접근 → 단일 서버 병목 제거
- 동작: 클라이언트가 **메타데이터 서버(MDS)에서 layout(데이터가 어디 있는지)** 을 받은 뒤 → **데이터 서버들과 직접** 읽고 씀
- **세 개의 프로토콜**로 구성
  1. **pNFS protocol**: 클라이언트 ↔ 메타데이터 서버
  2. **Storage-access protocol**: 클라이언트 ↔ 데이터 서버
  3. **Control protocol**: 메타데이터 서버 ↔ 데이터 서버
- **I/O 병목 제거**: 데이터 경로에 단일 노드가 없음 → 대용량 파일 성능이 데이터 서버 수에 비례해 확장
- **관리 편의 유지**: 데이터·클라이언트가 데이터 서버들에 부하 분산, **단일 namespace** 유지 (클라이언트는 여전히 하나만 마운트)

### 5.2 메타데이터는 어디에 사는가 — 세 가지 답

| | NFS (classic) | pNFS / Lustre | Ceph |
|---|---|---|---|
| 데이터 위치를 누가 아나 | 단일 서버 — 서버가 곧 데이터 경로 | 메타데이터 서버, **한 번만** 물어봄 (open/layout 시) | **아무도 모름** — 클라이언트가 **CRUSH** 알고리즘으로 계산 |
| 데이터 경로 | Client → server → disk | Client → 데이터 서버/OST 직접 | Client → primary OSD 직접 |
| 데이터 경로에 메타데이터? | 예 — **매 연산** | 아니오 — **open 시에만** | 아니오 — **절대 안 함** |
| 서버 상태 | 없음(v2/v3), lease·delegation(v4) | MDS가 namespace·layout 보유 | Monitor는 맵만 보유, 배치는 안 가짐 |
| 확장 방법 | 더 큰 서버 구매 (scale-up) | OST/데이터 서버 추가 | OSD 추가 |
| 실패 시나리오 | 서버가 죽으면 끝 | 작은 파일 open이 몰리면 MDS가 터짐 | 맵이 바뀌면 rebalancing 발생 |

- 모든 분산 FS는 **"내 데이터가 어디 있는지 얼마나 자주 물어봐야 하나?"** 에 대한 다른 답임 → 매번 / 한 번 / 절대 안 함
- pNFS가 끝나는 곳에서 **Lustre**가 시작함: MDS에 한 번 묻고, 데이터 서버에 병렬로 직접 읽고 쓰기

### 5.3 메타데이터 서버의 스케일 아웃 문제 (수업 내용)

- 클라이언트는 데이터를 읽기 전에 파일이 어디 있는지 아는 **메타데이터 서버에 물어봐야 함** → MDS가 병목이 될 수 있음
- 그렇다고 **똑같은 MDS를 32개 복제**하는 건 원천적으로 해결책이 안 됨 → 각 MDS가 가진 메타데이터를 서로 **동기화**해야 하기 때문 (동기화 비용이 병목이 됨)
- 진짜 스케일 아웃을 하려면 namespace를 나눠 맡기거나(분할), Ceph처럼 계산으로 위치를 찾는 등 **애플리케이션/프레임워크 구조 자체를 바꿔야** 함

---

## Part VI. 스토리지 확장과 HPC 관점 (수업 내용)

### 6.1 Scale-up vs Scale-out

| | Scale-up | Scale-out |
|---|---|---|
| 방법 | 한 서버를 키움: CPU 수↑, GPU 수↑, 메모리↑, 디스크를 SSD로 바꾸고 어레이(RAID)로 구성 | 서버(빌딩 블록)를 **여러 대** 둠 |
| 스토리지에서 | 큰 NAS 한 대 | 스토리지 노드를 빌딩 블록으로 여러 개 → 병렬/분산 파일 시스템 (pNFS, Lustre 등) |
| 한계 | 한 대의 물리적 한계, SPOF | 노드 간 조율(메타데이터·네트워크) 필요 |

- 서버가 스케일 아웃된다 = **서버를 계속 추가할 수 있다**는 뜻

### 6.2 체크포인팅과 파일 쓰기 패턴

- 학습 중 체크포인트를 찍을 때: GPU 메모리 상태를 **스냅샷**으로 떠서 **CPU 메모리로 옮긴 뒤** CPU가 스토리지에 체크포인트를 씀
- 여러 프로세스(GPU)가 체크포인트를 쓰는 방식 두 가지

| 방식 | 설명 | 특징 |
|---|---|---|
| **N-to-N (N:N)** | 프로세스 N개가 각자 **독립 파일** N개를 씀 (각자 `torch.save()`) | 구현 단순, 쓰기 경합 없음. 대신 파일 수가 많아져 **메타데이터 부하** ↑ |
| **N-to-1 (N:1)** | 파일 **하나**(checkpoint 0번)를 만들고, 각 프로세스가 **파일 offset 구간을 나눠서** 씀 | 파일 수는 적음. 대신 한 파일에 대한 동시 쓰기 → 락·정렬(alignment) 문제, 병렬 FS 설정이 중요 |

### 6.3 병렬 파일 시스템의 Striping

- 병렬 FS는 내부적으로 **striping 정책**을 가짐: 한 파일을 일정 크기 조각(stripe)으로 나눠 여러 스토리지 서버(OST)에 분산 저장
- 사용자가 설정할 수 있는 파라미터를 제공함 (예: Lustre의 **stripe size**, **stripe count** — 몇 개 서버에 얼마 크기로 나눌지)
- 워크로드(N-N vs N-1, 파일 크기)에 맞게 이 파라미터를 고려해야 성능이 나옴

### 6.4 네트워크 경로와 스위치

- 노드 수가 스위치 포트 수(예: 200개)를 넘으면 **스위치를 더 넣어** 계층 구조로 연결해야 함
- 그러면 노드 쌍마다 **네트워크 경로(path)** 가 달라지고, 경로에 따라 **지연이 다를 수 있음**
- "스위치가 망가진다"는 건 물리적 파손이 아니라 **타이밍 문제**(혼잡, 지연 편차로 인한 동기화 문제)가 생긴다는 뜻

### 6.5 클라우드 vs HPC 스토리지 철학

| | 클라우드 | HPC (High Performance Computing) |
|---|---|---|
| 설계 철학 | **값싼(inexpensive) 하드웨어는 불안정하다**는 전제에서 시작 | **성능이 최우선** |
| 신뢰성 확보 | 서버가 죽어도 되도록 데이터를 다른 곳에 복사 → **3-replica** (first/second/third copy) | 복제 대신 병렬 FS(pNFS, Lustre)로 성능 확보, 하드웨어 RAID 등으로 보호 |
| 요구 조건 | 가용성·내구성 | 처리량·지연 |

### 6.6 NFS가 느린 이유 — 소프트웨어 경로 (수업 내용)

- 로컬 FS에서 바로 읽고 쓰는 것과 비교하면 NFS는
  1. **네트워크 지연**
  2. **소프트웨어 스택 지연**: 커널 → (경우에 따라) 유저 레벨 → 다시 커널로 오가는 경로 → **컨텍스트 스위칭**이 일어나 OS 입장에서 느림
- 거기다 NFSv2는 stateless라 **매 쓰기를 동기적으로** 처리 → 쓰기 성능이 특히 느림
- 즉 NFS는 로컬 FS와 시맨틱도 다르고 성능도 다름

---

## Part VII. KV Cache Storage — 배경 (10강 Part 1)

### 7.1 왜 다시 스토리지 얘기인가 — AI 데이터센터의 스토리지 문제

- GPU 클라우드 서비스를 써도 **스토리지가 너무 느려서** 문제가 됨
- 범용 NFS나 Lustre 같은 파일 시스템으로는 해결이 안 됨 → **Key-Value 방식**이 중요해짐 (뒤의 CMX가 결론)

### 7.2 Transformer와 Self-Attention

- Self-attention: 각 토큰이 시퀀스의 **다른 모든 토큰을 보고** 무엇이 관련 있는지 결정함

**Step 1. 각 토큰이 세 벡터를 만듦** (학습된 가중치 행렬 W_Q, W_K, W_V를 곱해서)
- **Q (Query)**: "내가 찾는 것"
- **K (Key)**: "나는 무엇인가"
- **V (Value)**: "내가 담고 있는 내용"

**Step 2. Attention 계산**

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d}}\right) V$$

- $QK^T$: 모든 토큰 쌍의 유사도 점수 — "토큰 j가 토큰 i에게 얼마나 관련 있나"
- $\sqrt{d}$로 나눔: 차원(d)이 크면 내적값이 너무 커져 softmax가 한쪽으로 쏠리므로 스케일 조정
- softmax: 점수를 확률 분포로 변환 (합 = 1)
- $\times V$: Value 벡터의 가중합 → 시퀀스를 섞어서 본 결과
- **Multi-head**: 층마다 서로 다른 (W_Q, W_K, W_V) 세트 H개를 병렬로 돌림
- **L개 층**으로 쌓음: 현대 LLM은 attention을 32–80번 적용, **층마다 자기 KV를 가짐**
- 구조: Attention layer → Feed-Forward Network → Attention layer → FFN … 반복

**핵심**: Q는 매 스텝 새로 계산하지만, **K와 V는 과거 토큰에만 의존** → 다시 계산할 필요 없이 저장해 두고 재사용 → 이것이 **KV cache**

### 7.3 추론 1단계 — Prefill

- 사용자 프롬프트를 처음 처리하는 단계
- 모든 입력 토큰을 **한 번에** 읽어 Q/K/V를 **병렬로** 계산 → attention → **첫 출력 토큰** 생성
- 모든 입력 토큰의 K, V가 KV cache에 기록됨

| 특징 | 설명 |
|---|---|
| **Compute-heavy** | 모든 토큰 × 모든 층을 한 번에 — GPU 병렬성을 최대한 활용. 추론에서 FLOP이 가장 많은 부분 |
| **요청당 1회** | 새 프롬프트가 오면 딱 한 번. 결과: 첫 토큰 + 프롬프트 전체의 KV cache |
| **KV cache를 채움** | prefill 직후 크기 = $2 \times L \times H_{kv} \times d \times T_{prompt} \times \text{dtype}$ → 프롬프트 길이에 **선형** 비례 |
| **지연 = TTFT** | Time To First Token. 프롬프트가 길수록 첫 출력까지 오래 기다림 |

- 예: 층이 48개면 토큰당 K, V가 48층분 → **48배만큼의 메모리**가 필요함

### 7.4 추론 2단계 — Decode

- 출력 토큰을 **하나씩** 생성 (auto-regressive)
- 각 스텝에서 **새 토큰 하나만** Q/K/V 계산 → K, V를 캐시에 append → 캐시된 모든 K, V를 써서 다음 토큰 예측
- 새 토큰 하나로 곱셈하므로 결과도 **벡터 하나씩**만 나옴 (행렬-행렬이 아니라 행렬-벡터 연산)

```
Step 1: [K1V1 … K7V7](캐시, 재사용) + K8V8(new) → "Paris"
Step 2: [K1V1 … K8V8](캐시)         + K9V9(new) → "is"
Step 3: [K1V1 … K9V9](캐시)         + K10V10(new) → "the"
→ 스텝마다 KV cache가 (K, V) 한 쌍씩 증가
```

- $T_{prompt} + N$ 스텝 후: KV 크기 $\propto (T_{prompt} + N) \times L$
- 1M 토큰 컨텍스트면 요청 하나에 **수십~수백 GB**

| Decode 특성 | 의미 |
|---|---|
| **Memory-bound** | 계산은 적고 캐시 읽기가 지배 → **메모리 인텐시브** |
| **Sequential** | 한 번에 토큰 하나 |
| **Cache-heavy** | 매 스텝 캐시를 읽음, 재계산 안 함 |
| **Read-mostly** | 캐시는 늘어나기만 함 |

**Prefill vs Decode 한눈에**

| | Prefill | Decode |
|---|---|---|
| 처리 토큰 | 프롬프트 전체, 병렬 | 1개씩, 순차 |
| 병목 | **Compute-bound** | **Memory-bound** |
| 연산 형태 | 행렬 × 행렬 | 행렬 × 벡터 |
| 지표 | TTFT | 토큰당 지연(TPOT) |
| KV cache | 한 번에 채움 | 한 쌍씩 추가 + 매번 전체 읽기 |

---

## Part VIII. 병목의 이동 (10강 Part 2)

### 8.1 Agentic AI가 추론을 바꿈

- **응답 → 결과**: 반복 추론, 다단계 계획
- **세션이 길어지고 토큰이 많아짐**
  - 프론티어 모델이 1M+ 토큰 컨텍스트 제공 (Claude 최대 1M, Llama 4 Scout 최대 10M)
  - 에이전트 세션 하나가 100K–500K 토큰 소비, 멀티턴은 세션 간 메모리 필요
- **KV cache = 영속적인 작업 메모리(persistent working memory)**
  - 각 토큰은 이전 모든 토큰을 attend해야 함 → 캐시 없으면 매 스텝 재계산
  - KV cache는 transformer 상태를 **저장·공유 가능한 데이터 객체**로 만듦

### 8.2 RAG가 KV cache를 키우는 예 (수업 예시)

- 질문만 주는 것보다 **관련 정보를 질문 앞(prefix)에 붙여** 주면 LLM이 답을 잘함 → RAG
- 질문과 가장 유사한 **chunk**를 벡터 DB에서 빠르게 검색해 앞에 붙임 → LLM 입장에선 입력이 길어짐 → **KV cache가 커질 수밖에 없음**
- 예: **32 토큰** 질문 → 벡터 DB에서 top-k chunk를 붙였더니 **496 토큰**
  - KV cache는 토큰 수에 **선형**: 496 / 32 = **15.5배**
  - Attention 점수 행렬($QK^T$)은 토큰 수의 **제곱(N²)**: $(496/32)^2 = 15.5^2 \approx$ **240배**
  - 행렬×행렬 곱셈량이 그만큼 늘어 GPU가 연산을 훨씬 많이 해야 함

### 8.3 KV cache는 얼마나 큰가

**토큰당 KV 크기**

$$\text{KV/token} = 2 \times L \times H_{kv} \times d \times \text{dtype\_bytes}$$

- 2: K와 V 두 개
- L: 층 수, $H_{kv}$: KV head 수 (GQA 적용 시 query head보다 적음), d: head 차원, dtype: BF16 = 2 bytes

**계산 예 — Llama-3-8B** (L=32, H_kv=8, d=128, BF16)
- 토큰당: 2 × 32 × 8 × 128 × 2 = 131,072 B = **128 KiB**
- 128K 토큰: 128 KiB × 131,072 = **16 GiB**
- 1M 토큰: 128 KiB × 1,048,576 = **128 GiB**

| 모델 | Layers | KV heads | head dim | 토큰당 | KV @128K | KV @1M | 모델 가중치 |
|---|---|---|---|---|---|---|---|
| Llama-3-8B | 32 | 8 | 128 | 128 KiB | 16 GiB | 128 GiB | ≈ 16 GB |
| Llama-3-70B | 80 | 8 | 128 | 320 KiB | 40 GiB | 320 GiB | ≈ 140 GB |
| Llama-3.1-405B | 126 | 8 | 128 | 504 KiB | 63 GiB | 504 GiB | ≈ 810 GB |

- 504 GiB와 GPU HBM 비교: A100 80GB, H100 80GB, H200 141GB, B200 192GB → **어느 것도 사용자 한 명분이 안 들어감**
- 핵심: 긴 컨텍스트에서는 **모델 가중치 + KV cache가 GPU HBM 용량을 훨씬 초과**함
- PagedAttention(vLLM)만으로는 해결 불가 → **새로운 스토리지 계층이 필요**
  - PagedAttention: KV cache를 OS 페이징처럼 고정 크기 블록으로 관리해 **단편화**를 줄이는 기법. HBM을 효율적으로 쓰게 해 주지만 **HBM 총용량 자체를 늘려 주지는 못함**

### 8.4 KV cache가 병목이 됨

- **연산 → KV cache 재사용**으로 패러다임 이동
  - 추론 컨텍스트는 크고, **불변(immutable)** 이고, **재계산 가능(re-computable)**
  - 컨텍스트 재사용이 지연(TTFT)과 처리량에 결정적
- **시스템 메모리는 근본적으로 제한적**
  - LLaMA-65B를 A100 4장으로 돌리면 KV를 **약 13.9 GiB/s**로 생성 → 남은 HBM을 **수십 초 만에** 소진
- **기존 스토리지를 그냥 늘리면** 비용·전력만 증가
  - POSIX 시맨틱, 메타데이터 오버헤드, CPU 중심 스택이 KV에는 **가치 없는 지연**만 추가

**실제 효과 사례**
- AttentionStore: TTFT 88%↓, prefill 처리량 8.2×, 전체 비용 56%↓
- LMCache + vLLM: 최대 15× 처리량 (Google GKE, CoreWeave, Cohere에서 사용)
- VAST × NVIDIA: TTFT 65초 → 3초 (20×), GPU 시간 약 90% 절감

→ KV cache 관리가 시스템 병목이 됨. HBM을 더 사는 게 아니라 **스토리지 스택을 다시 생각**해야 함

### 8.5 추론 엔진의 요청 처리와 메모리 관리 (수업 내용)

- **추론 엔진**(inference engine: vLLM, SGLang 등)의 목표 = **GPU를 최대한 바쁘게** 돌리는 것
- **Continuous batching**: 배치 크기가 8이면 요청 8개를 동시에 처리하고, 하나가 끝나면 큐에 있는 다음 요청을 **바로 당겨 넣음**
- 요청마다 입력·출력 길이가 다르므로, 어느 시점에 보면 **누구는 prefill, 누구는 decode** 중으로 섞여 있음
- 문제: 어떤 요청이 decode를 끝없이 계속하면 **KV cache 메모리를 계속 먹음** → HBM 부족
- 대처 방법
  1. **Preemption**: 8개 중 한 요청을 임의로 **중단(kill)** 시키고 나중에 다시 처리 (재계산 필요)
  2. **배치 크기 축소**: 동시 요청 수를 줄임 (처리량 손해)
  3. **KV cache offloading**: KV cache를 HBM 밖(CPU DRAM, SSD, 원격 스토리지)으로 내렸다가 필요할 때 다시 올림 → 이걸 위한 계층이 아래 G1~G4, G3.5

---

## Part IX. 기존 스토리지의 한계 (10강 Part 3, 예습)

### 9.1 POSIX는 KV cache에 맞지 않는 계약

| 범용 스토리지 | KV cache 특성 |
|---|---|
| 무거운 메타데이터 | **최소 메타데이터** — prefix hash가 곧 key |
| 유연한 I/O, 변경 가능한 데이터 | **불변** — write-once, read-many |
| 강한 일관성 | **재계산 가능** — 잃어버리면 다시 계산하면 됨 |
| 다양한 크기 | **큰 블록 I/O** (> 1 MB) |

### 9.2 블록 레벨 I/O 트레이스 분석 (Ren et al., CHEOPS '25)

- DeepSpeed, FlexGen이 모델과 KV cache를 NVMe SSD로 offload할 때의 블록 계층 I/O를 측정 (NVMeVirt 에뮬레이션, 기준 5.3 GiB/s)

| 발견 | 내용 |
|---|---|
| ① **128 KiB 요청이 지배적** | 벤더 백서의 ">1 MB" 가정보다 훨씬 작음. 프레임워크에 블록 크기 조절 옵션도 없음 |
| ② **Read ≫ Write** | KV offload 평균 읽기 2.0 GiB/s vs 쓰기 11 MiB/s (약 180배) → read-mostly 워크로드 |
| ③ **모델은 시작 때만 씀** | 가중치는 한 번 쓰고 반복해서 읽음 → "불변" 특성의 근거 |
| ④ **SSD가 포화되지 않음** | DeepSpeed 4.9 GiB/s, FlexGen 2.6 GiB/s < SSD 한계 5.3 GiB/s → **병목은 장치가 아니라 소프트웨어 스택** |

- 동기식 POSIX 전송은 NVMe를 제대로 못 씀. 비동기 **libaio**가 최대 5.5× 대역폭 향상
- 그래도 libaio조차 fio(장치 한계 측정 도구)보다 낮음 → **end-to-end 소프트웨어 스택이 병목**
- 결론: 동기 POSIX + 고정 128 KiB가 병목 → **비동기, DPU로 offload된 KV 전용 경로**(DOCA Memos)의 동기

---

## Part X. KV-Native 아키텍처 (10강 Part 4)

### 10.1 Context Memory 계층 — G1~G4 + G3.5

| 계층 | 위치 | 용도 |
|---|---|---|
| **G1** | 로컬 GPU **HBM** | 활성(active) KV |
| **G2** | 로컬 **시스템 메모리**(CPU DRAM) | staging / spillover KV |
| **G3** | 로컬 스토리지 (**NVMe SSD**) | warm KV 재사용 |
| **G3.5** ⭐ | Ethernet으로 연결된 flash, **BlueField-4가 앞단** | **KV cache 전용 신규 계층** — 로컬 NVMe급 속도 + pod 단위 공유 |
| **G4** | 데이터센터 네트워크 스토리지 (NFS, 원격 스토리지 등) | cold / 공유 KV |

- 아래로 갈수록 용량↑, 속도↓, 공유 범위↑
- G3(로컬 NVMe)는 빠르지만 노드 하나만 씀, G4(네트워크 스토리지)는 공유되지만 느리고 POSIX 오버헤드가 있음 → 그 **사이 틈**을 메우는 게 G3.5
- NVIDIA가 원래 G1~G4를 제시하고 중간에 **G3.5**를 끼워 넣음 → KV cache 전용 스토어를 만들 수 있게 됨

### 10.2 학계 시스템과의 비교

| 시스템 | Tier 1 | Tier 2 | Tier 3 | Tier 4 | 범위 |
|---|---|---|---|---|---|
| LMCache | GPU HBM | CPU DRAM (pinned) | 로컬 NVMe (GDS) | Redis / Mooncake / InfiniStore | 단일 노드 → 클러스터 |
| Mooncake | GPU HBM | CPU DRAM | SSD + NIC pool (RDMA) | KVCache.Store, 클러스터 간 | 클러스터 / GPU pool |
| AttentionStore | HBM | Host DRAM | 로컬 SSD | — | 단일 노드 |
| **NVIDIA CMX** | G1: HBM | G2: 시스템 메모리 | G3 로컬 NVMe + **G3.5 CMX** | G4: 네트워크 스토리지 | **Pod 단위** (BF-4 + RDMA) |

**CMX의 새로운 점**
- (a) CPU가 아니라 **DPU가 앞단**(DPU-fronted)
- (b) 노드 로컬이 아니라 **RDMA로 pod 전체가 공유**
- (c) POSIX 오버헤드 없는 **KV 전용 데이터 경로**

### 10.3 ICMS → CMX 등장 과정

- **2024–2025**: 1M+ 컨텍스트 + agentic 워크플로우로 KV cache가 주된 메모리 부하가 됨. 학계(LMCache, Mooncake, AttentionStore)는 소프트웨어만으로 계층형 KV cache 제안
- **2026.01 CES**: NVIDIA가 **ICMS**(Inference Context Management Storage) 발표 — BlueField-4 DPU가 앞단인 AI 컨텍스트 최적화 스토리지. "20× 빠른 TTFT" 주장
- **2026.03 GTC**: ICMS → **CMX**(Context Memory)로 개명 — 이름에서 "storage"를 뺌. 14+ 스토리지 벤더, 8+ 클라우드 사업자 참여

**CMX를 가능하게 한 세 가지 힘**
1. **수요**: 컨텍스트가 18개월 만에 32K → 1M. KV cache가 "GPU 내부 세부사항"에서 "주요 워크로드 데이터 클래스"가 됨
2. **하드웨어**: BlueField-3(16코어)는 KV 처리를 다 올리기엔 여유가 부족, BlueField-4(64코어 Grace 기반 + ConnectX-9 800 Gb/s)가 여유를 줌
3. **생태계**: NIXL, DOCA Memos, Dynamo를 공개해 vLLM/SGLang/LMCache와 쉽게 통합. 명목상 하드웨어 중립, 실제론 NVIDIA 최적화

### 10.4 CMX — Context Memory Storage Platform

- AI 네이티브 컨텍스트 스토리지 계층: GPU들이 공유해 **pod 단위 컨텍스트 재사용**
- GPU 메모리, 로컬 NVMe, 네트워크 스토리지를 **보완**하는 계층
- NVIDIA 주장: 최대 5× 토큰 처리량, 4–5× 전력 효율 (비교 기준: 전통적인 CPU 기반 스토리지, 정확한 구성은 비공개)
- 통합 스택: **BlueField-4 + Spectrum-X Ethernet + DOCA + Dynamo**
- 참여: CoreWeave, Crusoe, Lambda, Mistral, Nebius, OCI, Dell, HPE, IBM, NetApp, VAST, WEKA, MinIO → 2026 하반기 GA 예정

---

## Part XI. DOCA Memos & CMX Co-Design (10강 Part 5, 예습)

### 11.1 DOCA 3.0 for Storage

- **DOCA**는 BlueField DPU용 프로그래밍 추상화 (GPU에 CUDA가 있듯이 DPU에 DOCA)
- 분산·가상화된 대규모 스토리지, BlueField-4 하드웨어 가속 데이터 경로, 보안·격리된 고성능 접근

### 11.2 BlueField-3 → BlueField-4

| 항목 | BlueField-3 | BlueField-4 | 변화 |
|---|---|---|---|
| CPU | 16코어 ARM Cortex-A78 | 64코어 NVIDIA Grace 기반 | 약 6× 연산 |
| NIC | ConnectX-7 (400 Gb/s) | ConnectX-9 (800 Gb/s) | 2× 대역폭 |
| 메모리 대역폭 | 1× | 3× | 3× |
| GPU 스토리지 접근 | 1× | 2× | 2× |
| 스토리지 역할 | 네트워킹/보안 가속 | **완전한 스토리지 컨트롤러 + KV plane** | 새 카테고리 |

- 6× 연산 여유 덕분에 DOCA Memos가 **해시 조회, key 라우팅, 무결성 검사, 배칭**을 DPU 안에서 처리 → **호스트 CPU를 완전히 우회**

### 11.3 DOCA Memos

- KV cache **데이터 이동·공유용 SDK**
- 컴퓨트 노드와 context-memory 노드 양쪽의 BlueField에서 동작
- KV cache 추론 용도 전용, **Key-Value API**로 컨텍스트를 AI 연산에 직접 노출

**구성**
- **컴퓨트 노드**: Host — Dynamo / NIXL(추론 스택), DOCA KV API / DPU — DOCA SDK, DOCA Memos
- **스토리지 노드(CMX)**: BlueField 스토리지 컨트롤러, DOCA Memos(원격 KV 저장소), KV cache 저장·서빙
- **데이터 경로**: Host → KV 요청 → DPU가 KV 조회/전송 → DPU ↔ DPU (RDMA / NVMe-oF)
- 스토리지 매체(CMX NVMe)와 스토리지 로직(BF-4 DPU)이 RDMA 패브릭 양쪽에 분리된 **disaggregated KV plane**

### 11.4 KV 블록의 5가지 성질 → POSIX를 걷어낼 수 있는 이유

| 성질 | 의미 | 덕분에 없앨 수 있는 것 |
|---|---|---|
| **Prefix-shareable** | 같은 시스템 프롬프트 → 같은 prefix KV | 자연스러운 블록 dedup |
| **Immutable** | 한 번 쓰면 안 바뀜 | WAL/저널링, 락 경합 |
| **Recomputable** | 잃어도 재계산 가능 | 복제·패리티 |
| **Large-block** | 1 MB+ 단위로 묶어서 처리 | 작은 I/O 오버헤드 |
| **Hash-addressable** | prefix hash가 곧 key | 디렉터리, 경로 변환 |

- 이 다섯 가지가 합쳐져 POSIX 대부분을 걷어내고, **얇고 빠른 key → bytes 경로**만 남김 (읽기 중심 재사용에 최적화)
- NFS 파트와 연결: NFS가 고민한 상태·일관성·락·복구 문제를 KV cache는 **불변 + 재계산 가능**이라는 성질로 상당 부분 피해 감

### 11.5 BlueField-4의 세 가지 역할

| 위치 | 역할 |
|---|---|
| **컴퓨트 노드 (호스트 측 DPU)** | KV API 엔드포인트. 추론 엔진 요청을 NIXL로 라우팅, 최적 전송 방식(UCX / RDMA / GDS) 선택 |
| **네트워크 패브릭 (Spectrum-X)** | RoCE 기반 RDMA 패브릭. 적응형 라우팅, 혼잡 제어, 고부하에서도 무손실 |
| **CMX 스토리지 노드 (스토리지 DPU)** | KV 타깃. **Hash → SSD LBA 매핑**, 무결성·암호화·GC, RDMA로 읽기 서빙 |

### 11.6 네트워크 연결 KV cache ≈ 로컬 NVMe 속도

- **RDMA(RoCE)**: TCP 대비 약 10× 낮은 지연
- **Spectrum-X**: AI용 라우팅, 낮은 jitter
- **BlueField-4**: 800 Gb/s ≈ 노드당 100 GB/s
- 측정: VAST + 200 GbE 거의 포화 시 TTFT 65초 → 3초, GPU 시간 약 90% 절감

### 11.7 CMX 스토리지 랙

- **JBOF**(Just-a-Bunch-of-Flash) 인클로저, 수냉식, E3.S NVMe SSD
- CMX 노드당 BlueField-4 약 4개, BlueField-4당 약 150 TB 컨텍스트 메모리
- Spectrum-X CPO 스위치로 RDMA
- **남은 과제**: TTL/eviction 정책, 멀티테넌트 격리, 일시적 데이터의 GC, 장애 시맨틱(복제 vs 재계산)

### 11.8 호스트 앱의 DOCA Memos 연동

| 항목 | 설계 |
|---|---|
| Key | ≤ 128 bit, prefix hash 기반 (content-addressable) |
| Metadata | KV별 메타데이터 없음, KV 블록 수 사실상 무제한 |
| Access | `exists()` 생략하고 바로 `Retrieve()` → **1 RTT** (확인 후 가져오기 2 RTT 대신) |
| Failure | Retrieve miss → 다음 계층 탐색 또는 재계산 |
| Memory | huge page 사용 → 페이지 변환 오버헤드 최소화 |
| Workload | 컨텍스트 "구멍(hole)" 계산 지원, 공유 스토리지를 쓰도록 라우팅 변경 |

### 11.9 Pod 단위 아키텍처와 NIXL

- **KV Manager** (Dynamo / LMCache): NIXL 기반 KV 접근, 128-bit key, 호스트 메타데이터 최소화
- **KV Tiering**: GPU HBM → Host → Local SSD → **CMX** → Network. DOCA Memos = 공유 KV 계층
- **향후 과제**: 부분 KV 조회, eviction/offload 정책, KV-aware 스케줄링
- **NIXL** (NVIDIA Inference Xfer Library)
  - 벤더 중립 AI 추론용 데이터 이동 라이브러리
  - GPU 메모리 · CPU 메모리 · NVMe(GDS) · S3 / Azure Blob을 **단일 API**로, 백엔드는 플러그인 방식
  - Dynamo, TensorRT-LLM, vLLM, SGLang, LMCache, Ray에 이미 통합, 오픈소스

---

## 요약

**NFS**
- NAS는 SAN보다 **한 층 위(VFS)** 에서 가로챔 → 서버가 FS를 소유 → 공유가 기본. 대가는 연산당 오버헤드와 데이터 경로상의 서버
- NFS는 VFS 호출을 **원격 디스크 접근이 아니라 RPC(파일 연산)** 로 변환 → 서버가 자기 FS로 실행
- RPC는 응답 유실 시 **중복 실행**될 수 있음 → 모든 연산을 **멱등**하게 설계 (명시적 offset)
- **Stateless**가 classic NFS를 정의함: 서버는 아무것도 기억 안 함, 요청은 자기기술적(fh + offset + count), 죽은 서버는 돌아와서 응답만 하면 됨
- 대가: 멱등성, close-to-open 일관성(stale cache), 덧댄 락(NLM), 느린 동기 쓰기
- NFS의 역사 = **상태가 돌아오는 역사**: v3 비동기 WRITE+COMMIT → v4 lease·delegation·OPEN/CLOSE → v4.1 session·pNFS
- pNFS: MDS에 한 번 묻고 데이터 서버에 병렬 직접 접근 → Lustre로 이어짐

**KV Cache Storage**
- KV cache = LLM 추론의 작업 메모리. Prefill이 만들고(compute-bound), decode가 재사용(memory-bound)해서 O(N²) 재계산을 피함
- 크기 = 2 × L × H_kv × d × dtype × 토큰 수 → 1M 컨텍스트면 GPU HBM을 훨씬 넘음
- 기존 POSIX 스토리지는 KV cache에 최적화 안 됨 → 병목은 장치가 아니라 **소프트웨어 스택**
- NVIDIA CMX = **G3.5** 계층: BlueField-4 DPU + DOCA Memos + Spectrum-X RDMA + NIXL → pod 공유, 로컬 NVMe급 KV 스토리지
- 학계(LMCache, Mooncake, AttentionStore)가 소프트웨어로 도달한 계층 구조를 **HW-SW co-design**으로 옮긴 것

---

## 용어 정리

| 용어 | 뜻 |
|---|---|
| NAS | Network Attached Storage, 파일 레벨 네트워크 스토리지 |
| Export / Mount | 서버가 디렉터리를 공개 / 클라이언트가 그것을 자기 디렉터리 트리에 붙임 |
| VFS (vnode) | 여러 FS를 같은 인터페이스로 다루는 커널 추상화 계층 |
| RPC | Remote Procedure Call, 원격 함수 호출 |
| Marshalling | 인자를 전송 가능한 바이트열로 직렬화 |
| XDR | Sun RPC의 머신 독립 데이터 표현 형식 |
| Stub | RPC에서 포장/해제를 대신하는 래퍼 코드 |
| Idempotent | 여러 번 실행해도 결과가 한 번 실행과 같음 |
| File handle | 볼륨 ID + inode + generation, 파일을 식별하는 값 |
| Stateless / Stateful | 서버가 요청 간 상태를 안 가짐 / 가짐 |
| Close-to-open consistency | close 때 flush, open 때 재검증하는 약한 일관성 |
| NLM | Network Lock Manager, NFS 외부 락 프로토콜 |
| Lease / Delegation | 시간 제한 권한 / 클라이언트에 파일 관리 위임 (NFSv4) |
| pNFS | Parallel NFS (NFSv4.1), MDS + 데이터 서버 병렬 접근 |
| MDS / OST / OSD | 메타데이터 서버 / Lustre 데이터 저장 타깃 / Ceph 객체 저장 데몬 |
| CRUSH | Ceph의 데이터 위치 계산 알고리즘 |
| Striping | 파일을 조각내 여러 서버에 분산 저장 |
| N-N / N-1 쓰기 | 프로세스별 개별 파일 / 하나의 공유 파일에 offset 분할 |
| TTFT | Time To First Token |
| Prefill / Decode | 프롬프트 일괄 처리 / 토큰 하나씩 생성 |
| GQA | Grouped-Query Attention, 여러 query head가 KV head 공유 → KV 크기 감소 |
| PagedAttention | KV cache를 고정 크기 블록(페이지)으로 관리 (vLLM) |
| Continuous batching | 끝난 요청 자리에 새 요청을 바로 채워 넣는 배칭 |
| KV offloading | KV cache를 HBM 밖 계층으로 내리는 것 |
| DPU | Data Processing Unit (BlueField), 네트워크·스토리지 처리 전용 프로세서 |
| DOCA / DOCA Memos | BlueField 프로그래밍 SDK / 그 위의 KV cache 전용 SDK |
| CMX | NVIDIA Context Memory (구 ICMS), G3.5 KV 스토리지 플랫폼 |
| NIXL | NVIDIA Inference Xfer Library, 통합 데이터 전송 API |
| RDMA / RoCE | CPU 개입 없는 원격 메모리 직접 접근 / Ethernet 위의 RDMA |
| JBOF | Just-a-Bunch-of-Flash, flash 전용 인클로저 |

---

## 셀프 체크리스트

- [ ] DAS / NAS / SAN을 "누가 FS를 소유하나", "무엇이 네트워크를 건너나" 기준으로 구분할 수 있는가?
- [ ] NAS가 DB에 부적합한 이유를 설명할 수 있는가?
- [ ] NFS가 VFS 요청을 "원격 디스크 접근"이 아니라 "RPC"로 바꾼다는 게 왜 중요한가?
- [ ] RPC의 client/server 4단계와 marshalling, procedure ID, XDR의 역할을 말할 수 있는가?
- [ ] RPC 실패 4가지(요청 유실, 응답 유실, 서버 크래시, 네트워크 분할)와 각각의 결과는?
- [ ] 멱등 연산과 비멱등 연산 예시를 들고, NFS write가 offset을 들고 다니는 이유를 설명할 수 있는가?
- [ ] Stateless 서버가 크래시 복구를 쉽게 만드는 이유를 stateful(fd) 예시와 비교해 설명할 수 있는가?
- [ ] File handle의 구성 요소는? NFSv2/v3 프로토콜에 OPEN/CLOSE가 없는 이유는?
- [ ] Stateless의 대가 4가지(멱등성, 캐시 일관성, 락, 쓰기 성능)를 말할 수 있는가?
- [ ] Close-to-open consistency란?
- [ ] NFSv2 → v3 → v4 → v4.1에서 각각 무엇이 추가됐고 왜인가? (특히 v3의 async WRITE + COMMIT)
- [ ] pNFS의 세 프로토콜과, NFS / pNFS·Lustre / Ceph의 메타데이터 처리 방식 차이는?
- [ ] MDS를 똑같이 여러 개 복제하는 게 스케일 아웃 해법이 안 되는 이유는?
- [ ] 체크포인트 N-N과 N-1 쓰기 방식의 차이와 장단점은?
- [ ] 클라우드(3-replica)와 HPC 스토리지 설계 철학의 차이는?
- [ ] Q, K, V의 의미와 attention 수식, KV cache가 존재하는 이유는?
- [ ] Prefill과 Decode의 특성(compute-bound vs memory-bound, TTFT)을 비교할 수 있는가?
- [ ] 토큰당 KV 크기 공식으로 Llama-3-8B의 128K 컨텍스트 KV cache 크기(16 GiB)를 직접 계산할 수 있는가?
- [ ] RAG로 32 → 496 토큰이 됐을 때 KV cache와 attention 연산이 각각 몇 배 늘어나는가? (15.5배 / 약 240배)
- [ ] 추론 엔진이 KV cache 메모리 부족에 대처하는 3가지 방법은?
- [ ] KV cache가 POSIX 스토리지와 안 맞는 이유(5가지 성질)와, 트레이스 분석에서 병목이 장치가 아니라 소프트웨어 스택이라는 근거는?
- [ ] G1 ~ G4, G3.5 각 계층의 위치와 용도, G3.5가 메우는 틈은?
- [ ] CMX가 학계 시스템과 다른 3가지(DPU-fronted, pod 공유, KV 전용 경로)는?
- [ ] BlueField-4의 세 가지 역할과 DOCA Memos, NIXL의 역할은?