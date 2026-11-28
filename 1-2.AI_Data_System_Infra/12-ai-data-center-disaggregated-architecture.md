# AI 데이터 시스템 및 인프라 — AI Datacenter & Disaggregated Architecture (1~21p)

> 강의일: 2026.11.28 (토)
> 강의자료: `7. AI Datacenter Disaggregated Compute Storage` 1~21페이지
> 범위: AI 데이터센터의 특징 → Training vs Inference 자원 요구 → DAS의 한계 → Disaggregation → 병렬 파일 시스템(Lustre) → **Part I. Storage Disaggregation** (NVMe-oF, GDS, Tiering) → **Part II. Checkpointing at Scale** (실패, 체크포인트 크기, Young/Daly, 비동기·다단계 체크포인트, Read Path)

---

## 0. 큰 그림 — 왜 "블랙박스를 열어야" 하는가

- 클라우드/AI 데이터센터를 쓰는 입장에서 "학습이 왜 어떨 땐 느리고 어떨 땐 빠른가"를 이해하려면 그 안(스토리지, 네트워크, 메모리 경로)에서 무슨 일이 일어나는지 알아야 함
- 예전에는 **데이터 품질·정제**가 주된 관심사였지만, 지금은 사용자(모델 학습/서빙 수요)가 폭증하면서 **데이터를 빠르게 가져오고 처리하는 인프라** 자체에 대한 수요가 커짐
- 최근 메모리(DRAM/HBM) 가격이 급등하면서 "메모리를 어떻게 아껴 쓰고, 남는 메모리를 어떻게 공유하느냐"가 실제 운영 이슈가 됨 → 이번 강의의 **disaggregation / pooling** 주제와 직결됨

---

## 1. AI 데이터센터는 무엇이 다른가 (p.2)

| 구분 | 전통 클라우드 DC (CPU-centric) | AI DC / "AI Factory" (Accelerator-centric) |
|---|---|---|
| 랙 전력 | 5–10 kW | 40–130 kW (GB200 NVL72 등) |
| 노드 구성 | 2소켓 CPU 서버 + 로컬 디스크(DAS) | GPU tray × 8 (HBM 3–8 TB/s) |
| 네트워크 | 단일 Ethernet plane (25–100 GbE) | **3개의 fabric** (아래 참고) |
| 스토리지 | NAS/SAN (ms 단위) | NVMe-oF (µs 단위), disaggregated |
| 냉각 | 공랭 | 수랭 |
| 실행 방식 | 독립 VM, 비동기 | 하나의 거대한 gang-scheduled job, **동기식** |
| 느린 노드 1대의 영향 | VM 하나만 느려짐 | **16K GPU job 전체가 멈춤** |
| 최적화 지표 | vCPU당 비용, 다수 테넌트 | **토큰당 비용(cost per token)**, 하나의 거대 job |

### AI DC의 3개 fabric
1. **Scale-up**: NVLink / NVSwitch — 랙 내부, TB/s 급. GPU끼리 묶어 하나의 큰 GPU처럼 쓰게 함
2. **Scale-out**: InfiniBand / RoCE — GPU rail당 400 Gb/s. 노드 간 통신(all-reduce 등)
3. **Storage fabric**: NVMe-oF — µs 단위, disaggregated 스토리지 접근용

### 핵심 포인트
- **Accelerator-centric**: CPU·DRAM·스토리지는 오직 GPU에게 데이터를 먹이기 위해 존재함. 지표는 IOPS가 아니라 **"GPU당 지속 가능한 GB/s (sustained GB/s per GPU)"**
- **Fabric이 3개**: 스토리지 트래픽이 scale-up(NVLink) 도메인을 침범하면 안 됨 → 별도의 storage fabric이 필수
- **동기식 실행**: straggler(느린 노드) 하나, 느린 I/O 하나가 전체 job을 멈추게 함 → 설계 목표는 평균 지연이 아니라 **tail latency**
- **전력도 I/O 문제가 됨**: Llama 3 학습 시 16K GPU가 동시에 체크포인트에 들어가고/나올 때 수십 MW 단위로 전력이 출렁였음

---

## 2. 자원 요구: Training vs Inference (p.3)

| 항목 | Training | Inference / Serving |
|---|---|---|
| 지배적 자원 | GPU FLOPs + GPU 간 대역폭(all-reduce) | GPU 메모리 용량·대역폭 (**KV cache**) |
| I/O 패턴 | 대용량 **순차 읽기**(데이터 로딩) + 주기적 **대량 쓰기**(체크포인트) | 작은 **랜덤 읽기**(weights, embedding, KV) + 엄격한 tail latency |
| 데이터 양 | PB 단위 데이터셋, 체크포인트 ≈ 16 B/param (405B → 약 6.5 TB) | Weights 0.1–1 TB, 요청당 KV cache 수십 MB ~ 수 GB |
| 시간 특성 | 수 주~수 개월, batch, throughput 최적화 | 24/7 온라인, **SLO** 최적화 (TTFT, TPOT) |
| 실패 비용 | 체크포인트에서 재시작 → **쓰기 대역폭이 실질 가용성을 결정** | 요청 재시도 → latency spike가 곧 SLO 위반 |

- **TTFT** (Time To First Token): 요청 후 첫 토큰이 나오기까지 시간 (prefill 단계 성능)
- **TPOT** (Time Per Output Token): 이후 토큰 1개당 생성 시간 (decode 단계 성능)
- 요즘 AI DC를 "**토큰 팩토리(token factory)**"라고 부르는데, 토큰을 생산하는 공장 관점에서는 **SLO 준수**가 가장 중요한 운영 지표가 됨
- KV cache 크기 ∝ batch × context length. 70B급 GQA 모델 기준 요청당 1K 토큰마다 약 0.1–0.3 GB

> **Key point**: 최적의 GPU : DRAM : Storage : Network 비율이 학습과 추론에서 서로 다름 → **고정 비율 서버 하나로는 둘 다 만족시킬 수 없음** → disaggregation의 동기

---

## 3. Monolithic(DAS) 서버의 한계: Resource Stranding (p.4)

**DAS (Direct-Attached Storage)**: 노드 로컬에 직접 꽂힌 드라이브 (서버 안의 NVMe SSD 등)

```
 Server 1          Server 2          Server 3
 GPU×8             GPU×8             GPU×8
 CPU/DRAM          CPU/DRAM          CPU/DRAM
 NVMe SSD          NVMe SSD          NVMe SSD
 NIC               NIC               NIC
 DRAM 고갈          SSD 90% 유휴       GPU 유휴
```

| 문제 | 설명 |
|---|---|
| **Resource stranding** | 한 자원(예: GPU)이 다 쓰이면, 그 서버에 남은 DRAM·SSD는 다른 누구도 못 씀. Azure 측정 결과 **DRAM의 최대 ~25%가 이렇게 낭비**됨 (DRAM은 서버 비용의 약 50%) |
| **고정 프로비저닝 비율** | GPU:DRAM:SSD 비율이 구매 시점에 고정 → 워크로드가 바뀌면 어떤 자원은 과잉, 어떤 자원은 부족이 **동시에** 발생 |
| **Lock-step refresh** | GPU 세대는 ~2년, SSD는 ~5년, DRAM은 더 오래감 → 서버째 교체하면 멀쩡한 부품까지 버림 |
| **Data silo** | 로컬 디스크는 공유 불가 → 데이터셋을 클러스터 전체에 N번 복사해야 함 |
| **Coupled failure domain** | 서버 하나가 죽으면 GPU·메모리·데이터가 같이 죽음 → 어차피 원격 체크포인트에서 재시작해야 함 |

---

## 4. DAS vs Disaggregated Storage — 창고 비유 (p.5)

| DAS | Disaggregated Storage Pool |
|---|---|
| 서버마다 개별 스토리지 — 용량을 **소유**, 공유 X | fabric(NVMe-oF) 뒤의 **중앙 스토리지 풀** |
| 전용 사용 → 남는 공간이 다른 노드에 안 보임 | 필요에 따라 동적 할당 — 용량이 job을 따라감 |
| 비효율적 용량 활용 | 효율적 — 모든 빈 바이트에 접근 가능 |
| 확장 = 서버를 통째로 사야 함 | GPU 노드와 독립적으로 스토리지 노드만 추가 |

- 예: 개인 창고 A(80% 사용), B(20%), C(50%) → 평균 50%인데 Server 1은 B의 빈 80%를 못 씀 → **stranded capacity**
- 공유 창고(10 TB 풀)로 바꾸면 같은 총 용량을 필요한 곳에 할당 → 활용률이 100%에 가까워짐, 늘리고 싶으면 노드만 추가

---

## 5. Disaggregated Architecture의 핵심 아이디어 (p.6)

```
 [GPU/Accelerator Pool]     [Memory Pool]        [Storage Pool]
  Compute 노드(stateless)    CXL 메모리 노드        NVMe-oF target / 병렬 FS
          │                        │                       │
  ═══════ High-Performance Fabric: InfiniBand / RoCE / PCIe·CXL ═══════
     ▲ 필요할 때 필요한 만큼 풀에서 꺼내 "논리 서버"로 조립(compose)
```

- **정의**: 물리 서버를 해체하고 → 자원을 종류별 풀로 묶은 뒤 → fabric 위에서 논리 머신을 조립하는 것
- **장점**
  - **독립 확장**: 용량 부족하면 스토리지 노드, 연산 부족하면 GPU 노드만 추가
  - **높은 활용률**: stranded 자원을 회수해 job·테넌트 간 공유
  - **장애 격리**: compute 노드가 stateless → 데이터는 스토리지 풀에 살아있고, job은 다른 노드에서 재시작
- **대가**: 로컬 PCIe 접근이 **네트워크 왕복**으로 바뀜 → 이 "latency/bandwidth tax"를 숨기는 것이 핵심 설계 문제

> **전제**: 자원을 서버 경계가 아니라 **네트워크 경계**에서 풀링함. 단, **원격 접근 지연이 그 자원 본래의 접근 지연보다 충분히 작을 때만** 유효함

---

## 6. 무엇을 Disaggregate할 수 있나 — Latency Budget (p.7)

| 자원 | 접근 지연 | 인터커넥트 | 성숙도 |
|---|---|---|---|
| 레지스터, 캐시 | < 10 ns | on-chip | 분리 불가 |
| 로컬 DRAM | ~80–100 ns | DDR5 | 기준선 |
| 원격 메모리 (CXL) | ~200–400 ns (로컬의 2–4배) | CXL 2.0/3.x over PCIe PHY | 초기 상용 — memory pooling |
| 원격 메모리 (RDMA) | ~1–2 µs | InfiniBand / RoCE | 연구·제한적 운영 (far memory) |
| 로컬 NVMe SSD | ~10–100 µs | PCIe Gen4/5 | 성숙 |
| 원격 NVMe (NVMe-oF) | 로컬 + ~10 µs | RDMA / TCP / FC | 성숙 — 사실상 표준 |
| 원격 파일/오브젝트 | ~1–10 ms | Ethernet (NFS, S3) | 성숙 — 용량 tier |

- **(원격 접근 지연) ≪ (자원 본래 접근 지연)** 일 때 disaggregation이 통함
  - SSD: 10–100 µs에 +10 µs → 상대적으로 작음 → **스토리지가 가장 먼저 분리됨**
  - DRAM: 100 ns에 +수백 ns → 2–4배 → **메모리는 가장 나중에** (CXL로 이제 막 시작)
- **GPU 자체는 분리하지 않음**: GPU는 HBM과 3–8 TB/s로 묶여 있고, 이 대역폭을 감당할 fabric이 없음 → 대신 **GPU 노드를 stateless로 만들고 모든 상태를 바깥으로 밀어내는** 방향

---

## 7. 전통 HPC 사례 — Frontier (p.8–9)

### 시스템 개요
- Oak Ridge National Lab (2021 설치), HPE Cray EX
- 74 캐비닛, 총 **9,408 노드** (캐비닛당 최대 128 노드 — 74 × 128 = 9,472이므로 모든 캐비닛이 꽉 찬 것은 아님)
- 노드당 AMD EPYC 64코어 CPU 1개 + AMD Instinct **MI250X GPU 4개**
- 인터커넥트: HPE Slingshot
- 성능: Rmax 1,353 PFlop/s, Rpeak 2,055.72 PFlop/s / 전력 약 24.6 MW
- 스토리지: **Orion — 700 PB 다계층 Lustre** (11.5 PB Flash tier) + 노드당 로컬 SSD 4 TB + NFS(홈/프로젝트)

### 노드 설계
- CPU: EPYC 64코어 (코어당 2 HW thread), 2.0/3.7 GHz
- DRAM: 512 GB DDR4, 205 GB/s
- 로컬 SSD: NVMe 2 TB × 2, 읽기 8 GB/s / 쓰기 4 GB/s, 1.5M+ IOPS
- GPU: MI250X × 4, GPU당 HBM2E 128 GB, 3.2 TB/s, FP64 53 TFLOPS, GCD 2개
- CPU–GPU: AMD Infinity Fabric (H2D/D2H 링크당 36+36 GB/s)
- GPU–GPU: Infinity Fabric (링크당 50+50 GB/s)
- NIC: Slingshot 200 Gb NIC × 4 → 노드당 100 GB/s (포트당 25 GB/s)

> 참고: 네트워크는 바이트가 아닌 **비트 스트림** 단위로 표기 → 200 Gbps = 25 GB/s. 단위(b vs B) 헷갈리지 말 것

---

## 8. Lustre 병렬 파일 시스템 (p.10)

### 구성 요소
| 구성 | 역할 |
|---|---|
| **MGT** (Management Target) / MGS | 파일 시스템 전체 설정 정보 관리 |
| **MDT** (Metadata Target) / MDS | 메타데이터(파일 이름, 디렉터리, 권한, 파일 레이아웃) 저장. **DNE**(Distributed Namespace)로 MDT를 여러 개 둬서 메타데이터 확장 |
| **OST** (Object Storage Target) / OSS | 실제 파일 데이터를 object로 저장. 파일은 여러 OST에 **striping** |
| **Lustre Client** | 계산 노드 (1 ~ 100,000+ 대) |
| 네트워크 | Management Network + High Performance Data Network (Omni-Path, InfiniBand, Ethernet) |

- 서버들은 **failover pair**로 묶여 있어 한 대가 죽어도 짝이 이어받음
- 동작: 클라이언트가 먼저 **MDS에 메타데이터 조회**(파일이 어느 OST들에 어떻게 나뉘어 있는지) → 이후 **OSS들과 직접, 병렬로 데이터 I/O** (그림의 점선 = 메타데이터 경로, 실선 = 데이터 경로)

### 병렬 스토리지가 되는 원리
- NFS든 Lustre든 뒤쪽에는 디스크가 하나가 아니라 **여러 개**, 서버도 **여러 대** → 하나의 파일을 여러 디스크·서버에 쪼개 놓고 동시에 읽고 쓰므로 병렬 스토리지가 됨
- 전통 NFS는 서버 1대가 병목이 되는 구조라, 이를 여러 서버로 쪼개는 **disaggregated(분산형) NFS** 방식도 등장함 (예: pNFS)

### 스토리지 서버 내부 — RAID 볼륨
- 스토리지 서버에는 디스크가 여러 개 들어가고, RAID로 묶어 **하나의 볼륨**으로 보이게 함
- 전형적 구성: **RAID 6 (8+2)** — 데이터 디스크 8개 + 패리티 2개 = 디스크 10개
  - stripe unit(chunk) = 128 KB → full stripe = 128 KB × 8 = **1 MB**
  - 즉, 클라이언트가 1 MB 단위로 쓰면 패리티 계산까지 한 번에 끝나는 **full-stripe write**가 되어 가장 빠르게 저장됨 (read-modify-write 회피)
  - 그래서 Lustre/병렬 FS는 1 MB RPC/stripe 크기에 맞춰 튜닝되는 경우가 많음

### 학습 시 데이터 흐름
1. 사용자가 job 제출 → **스케줄러**가 자원 할당 정책에 따라 요구한 GPU 개수가 available해지면 job을 launch
2. 학습 중 데이터셋의 일부를 **mini-batch** 단위로 읽어 GPU에 넣음
3. iteration마다(또는 주기적으로) 서버가 죽을 수 있으므로 `torch.save()`로 모델 상태를 **snapshot(체크포인트)** → 이때는 **bulk write**가 발생

### 병목이 생기는 지점
- 각 GPU/프로세스는 독립적으로 진행되므로 확률적으로는 모두가 동시에 I/O 할 가능성이 낮지만, **동기식 학습에서는 체크포인트 시점이 같아** 실제로는 동시에 몰림
- 병목 위치는 데이터 **placement**에 따라 달라짐 → 네트워크, 특정 OSS 서버, 특정 디스크 어디에서든 생길 수 있음

### 큐잉 관점에서 본 서버/디스크 병목
- **도착률(arrival rate, λ)** vs **서비스율(service rate, μ)**
- λ > μ 이면 (이용률 ρ = λ/μ > 1) 큐가 무한히 쌓임
- 트래픽이 **bursty**하면 순간적으로 λ가 μ를 넘어서 큐가 쌓임 → 큐 = 메모리(버퍼)
- 버퍼를 넘으면 **overflow → 요청 drop/timeout** → 송신자(sender)에게 알림
- 송신 측에 **흐름 제어(flow control/back-pressure)** 메커니즘이 없으면 계속 보내다가 송신 소프트웨어가 죽거나, 수신 측이 감당 못 해 죽음 → **서비스 다운**

### 병렬 FS의 특징과 한계
- 병렬 FS는 **큰 파일을 한 번에 순차적으로 읽고 쓰는 것**을 목표로 설계됨 (HPC 워크로드 기준)
- AI 시대가 되면서 모델 학습하는 사람이 폭증 → **워크로드 자체가 변함** (작은 파일 다수, 랜덤 읽기, 주기적 burst write) → 읽기/쓰기 부하가 크게 증가
- 기존 병렬 FS는 한 번 구축하면 **유연하게 scale-out 하기 어려움** — 이는 하드웨어 문제라기보다 **소프트웨어(메타데이터 구조, 데이터 재배치 등) 문제**임
- 따라서 처음 구축할 때의 **provisioning(용량·대역폭 산정)**이 매우 중요함

---

# Part I. Storage Disaggregation — NVMe-oF, GPUDirect Storage, Storage Tiering

## 9. 스토리지 연결 방식의 진화: DAS → SAN/NAS → NVMe-oF (p.12)

| 모델 | 프로토콜/전송 | 의미 단위 | 지연 | AI 클러스터에서의 역할 |
|---|---|---|---|---|
| **DAS** | PCIe (NVMe) | Block | 10–100 µs | 노드 로컬 scratch·캐시 tier |
| **SAN** | iSCSI / FC (SCSI) | Block | 수백 µs – ms | 레거시 엔터프라이즈, AI엔 부적합 |
| **NAS** | NFS / SMB | File | ~1–10 ms | 홈 디렉터리, 작은 공유 데이터셋 |
| **NVMe-oF** | RDMA(RoCE v2, IB) / TCP / FC | Block (NVMe 큐를 fabric으로 운반) | 로컬 + ~10 µs | Disaggregated SSD 풀 — **로컬처럼 동작하는 원격 디스크** |
| **Object** | S3 / HTTP | Object | 수십 ms | 데이터 레이크, cold 체크포인트, 아카이브 |

### NVMe-oF (NVMe over Fabrics)
- **NVMe**: 블록 장치(SSD)와 명령을 주고받기 위한 프로토콜. Submission Queue / Completion Queue **queue-pair** 모델
- **NVMe-oF**: 이 NVMe 프로토콜을 **네트워크 전송 계층 위에 그대로 올려서** 원격 SSD에 블록을 주고받게 하는 기술
- 구성: **Initiator**(송신 측, 호스트/GPU 서버) ↔ Transport(RDMA/TCP/FC) ↔ **Target**(수신 측, 스토리지 노드 + SSD 여러 개로 된 스토리지 풀)
- 장점
  - SCSI 변환 계층이 없음 → 프로토콜 오버헤드 낮음
  - 호스트에는 평범한 NVMe namespace로 보임 → **애플리케이션 수정 불필요**
- Transport 선택
  - **RDMA (RoCE v2 / InfiniBand)**: 최저 지연, CPU 사용 거의 0
  - **TCP**: 기존 Ethernet 재사용 가능, 대신 CPU 비용 높음
  - **FC**: 기존 SAN 자산 재사용
- 결론: SSD를 GPU 서버 밖으로 빼도 ~10 µs만 추가 → 10–100 µs NVMe 접근에 비하면 무시 가능 → **스토리지 disaggregation이 실용적인 이유**
- 로컬 NVMe만 놓고 레이턴시를 비교하면 NVMe-oF가 확실히 길지만, 그 차이가 상대적으로 작다는 게 핵심

### 데이터 레이크
- **Data lake**: 원본 데이터를 형식에 상관없이 대량으로 **아카이브**해 두는 저장소 → 주로 Object storage(S3) 위에 구축

---

## 10. 데이터 경로: DMA, RDMA, GPUDirect Storage, DPU (p.13)

### 배경 개념
- **DMA (Direct Memory Access)**: CPU가 데이터를 한 바이트씩 옮기지 않고, 장치(SSD 컨트롤러, NIC 등)가 **직접 메모리로 데이터를 전송**하는 방식. CPU는 전송을 지시만 하고 그동안 다른 일을 할 수 있음(**CPU를 free 시킴**)
  - 예: SSD의 NAND 칩에 있는 page 데이터를 호스트 메모리로 올리는 것도 SSD 컨트롤러의 DMA로 수행됨
- **RDMA (Remote DMA)**: 네트워크 너머 **다른 노드의 메모리**에 대해 DMA를 수행. NIC가 RDMA를 지원하면 OS 커널 네트워크 스택·CPU 개입 없이 원격 메모리를 read/write (RDMA read / RDMA write verbs API)
  - OS에는 해당 NIC의 드라이버가 있고, 장치(RNIC)가 RDMA를 하드웨어로 지원하는 구조
  - 왜 OS 수업이 중요한가: DMA, 인터럽트, 커널/유저 공간, 메모리 복사 같은 OS 개념을 알아야 RDMA가 무엇을 "우회"하는지 이해할 수 있음
- **RoCE (RDMA over Converged Ethernet)**: Ethernet 카드 위에서 RDMA를 지원하는 기술 (RoCE v2는 UDP/IP 위)
- **InfiniBand**: 처음부터 RDMA를 위해 설계된 고성능 네트워크 (Mellanox → NVIDIA)
- 네트워크 대역폭 단위는 비트 → 예: 200 Gbps, 400 Gbps

### (a) 기존 경로 — CPU bounce buffer 경유 (conventional path)
```
GPU(HBM) ──cudaMemcpy──▶ CPU DRAM (bounce buffer) ──▶ NIC ──fabric──▶ NVMe-oF target ─▶ SSD
```
- 예: `torch.save()` 호출 시 내부적으로 CUDA 라이브러리가 GPU HBM의 데이터를 CPU 메모리로 복사(**cudaMemcpy**) → 그다음 NIC를 통해 패킷으로 원격 스토리지에 전송
- 읽을 때도 반대로 같은 경로
- 문제: **CPU가 데이터 경로에 끼어 있음**, 메모리 복사 2번, CPU가 병목

### (b) GPUDirect Storage (GDS) — CPU bypass, zero-copy DMA
```
GPU(HBM) ◀──DMA──▶ NIC/DPU ──fabric──▶ NVMe-oF target ─▶ SSD
           CPU는 control path만 담당
```
- NIC와 GPU 메모리 사이를 **DMA로 직접** 이동 → bounce buffer 제거
- 효과: 대역폭↑ (40+ GB/s direct-to-GPU), 지연↓, CPU 사용률 크게↓
- 참고: PCIe Gen5 NVMe 드라이브 1개 ≈ 14 GB/s

### DPU offload
- **DPU (Data Processing Unit)**: NIC + 자체 CPU 코어 + 메모리 + 가속기를 합친 "프로그래머블 NIC". NVIDIA 제품명 **BlueField**
  - 예: BlueField-3는 Arm 코어 16개 + DDR 메모리 32 GB를 탑재 → 그 위에서 **자체 OS(Linux)가 돌아감**
  - 특정 연산용 하드웨어 가속 엔진이 들어 있어 프로그래머블하게 활용 가능, SDK는 **DOCA**
- NVMe-oF initiator/target 처리를 DPU에서 수행 → 호스트 CPU 코어를 **데이터 전처리**에 돌려줌
- GDS + DPU 기반 NVMe-oF를 쓰면 원격 NVMe가 로컬 NVMe와 거의 동등한 성능에 도달

### 다음 단계 — GPU-initiated I/O
- GPU가 I/O 명령을 **직접 발행** → 추론·벡터 검색용 미세 단위(512 B) 랜덤 접근을 목표로 함

---

## 11. Storage Tiering: 병렬 FS와 Object Store (p.14)

| Tier | 구성 | 용도 | 성능/비용 |
|---|---|---|---|
| **Tier 0** | 노드 로컬 NVMe (DAS) | scratch, 최신 체크포인트, prefix/KV cache | 10–100 µs, 노드당 수십 GB/s |
| **Tier 1** | Disaggregated NVMe 풀 (NVMe-oF) | hot 데이터셋, 공유 캐시, 빠른 체크포인트 착지(landing zone) | 로컬 + ~10 µs, 대역폭 공유 |
| **Tier 2** | 병렬 파일 시스템 (Lustre, WekaFS, GPFS, DDN EXAScaler) | 공유 학습 데이터셋, POSIX, 대규모 병렬 읽기 | 수백 µs – ms, 최대 ~4 TB/s aggregate |
| **Tier 3** | Object storage (S3 호환) | 데이터 레이크, 아카이브, 장기/cold 체크포인트 | 수십 ms, **$/TB 최저** |

- **설계 원칙**: 단일 tier로 모든 요구를 만족 못 함 → **대역폭은 병렬 FS, 용량은 object store, 지연은 로컬 NVMe**에서 얻음
- **DASE (Disaggregated Shared-Everything, VAST Data)**: disaggregation을 스토리지 시스템 내부까지 밀어붙인 구조 — 컨트롤러(로직)와 미디어(SSD)를 독립적으로 확장
- AI 스토리지 평가 기준: IOPS가 아니라 **"GPU당 지속 GB/s"**와 **"체크포인트 완료 시간"**

---

# Part II. Checkpointing at Scale — 실패, 체크포인트 크기, 최적 주기, 빠른 복구

## 12. 왜 체크포인트가 필요한가 — 대규모에선 실패가 일상 (p.16)

### Llama 3 405B 사전학습 (Meta, 54일 스냅샷)
| 항목 | 값 |
|---|---|
| 클러스터 | H100 (80 GB HBM3) × 16,384 |
| 총 중단 횟수 | 466회 (예상치 못한 중단 419 + 계획된 중단 47) |
| **MTBF** | **≈ 3시간** (하루 7.76회 실패) |
| 원인: GPU (NVLink 포함) | 예상치 못한 중단의 30.1% |
| 원인: HBM3 메모리 | 17.2% |
| GPU 관련 원인 합계 (GPU, HBM, SRAM, GSP, SDC 등) | ≈ 58.7% |
| 원인: SW, 케이블, NIC 등 | 41.3% |
| 실효 학습 시간 | > 90% (즉, 수십억 달러 클러스터의 약 10%를 잃음) |

- **MTBF (Mean Time Between Failures)**: 실패와 실패 사이 시간의 평균
- **실패의 scaling law**: 중단 빈도는 부품 수에 대략 **선형 비례**
  - 현재 GPU 실패율 기준 **10만 GPU 클러스터는 약 30분마다** 실패할 것으로 예측
  - Meta RSC-1/RSC-2 (~24K A100)도 같은 경향
- 학습은 동기식·gang-scheduled → **GPU 하나만 고장 나도 job 전체가 멈춤** → 유일한 방어책은 **최근 체크포인트**

### Hardware failure vs Software failure
| 구분 | 원인 | 대처 |
|---|---|---|
| **Hardware failure** | 장치 자체가 물리적으로 고장 (GPU, HBM, NIC, 케이블 등) | 장치 교체 필요 → 해당 노드 빼고 spare 노드로 체크포인트에서 재시작 |
| **Software failure** | 버그, overflow, 타임아웃 등 소프트웨어 문제 | 프로세스 재시작/패치 → 체크포인트에서 재시작 |

- 어느 쪽이든 실패가 나면 마지막 체크포인트로 **rollback** → 그 이후 진행했던 학습은 다시 해야 하므로 **효율이 떨어짐**
- 그럼에도 처음부터 다시 하는 것보다는 학습 시간 관점에서 훨씬 이득 → 체크포인트는 필수

---

## 13. 체크포인트 해부 — 몇 바이트를 써야 하나 (p.17)

Adam + mixed precision 기준 (Megatron-LM / DeepSpeed ZeRO 표준 레시피)

| 학습 상태 구성 요소 | 정밀도 | Bytes/param |
|---|---|---|
| 모델 weights (연산용 사본) | BF16/FP16 | 2 |
| Master weights (FP32 사본) | FP32 | 4 |
| Adam 1차 모멘트 m (momentum) | FP32 | 4 |
| Adam 2차 모멘트 v (variance) | FP32 | 4 |
| Gradients (저장하는 경우) | FP32 | (+4) |
| **총 체크포인트 상태** | — | **≈ 14–16 (경험칙: 16)** |

### 예시 — Llama 3 405B
- 405 × 10⁹ × 16 B ≈ **6.5 TB / 체크포인트** (BF16 weights만이면 ≈ 0.81 TB)
- 16,384 GPU로 sharding → rank당 ≈ **400 MB** → 개별로는 쉬운 병렬 쓰기지만 **총합이 문제**
- 30초 안에 끝내려면: 6.5 TB / 30 s ≈ **220 GB/s** burst 쓰기 대역폭 필요
- 10초 안에 끝내려면: ≈ **650 GB/s**
- 이 burst가 체크포인트 주기마다 반복되며, **데이터 로딩 경로를 방해하면 안 됨**

### 예시 — 8B 모델 (강의 예시)
- BF16 weights만: 8 × 10⁹ × 2 B = **16 GB**
- 전체 학습 상태: 8 × 10⁹ × 16 B ≈ **128 GB** → GPU 1개(H100 80 GB) HBM에 다 안 들어감 → 여러 GPU에 나눠야 함
- 체크포인트 = HBM에 올라가 있는 이 상태 전체를 snapshot 하는 것. 예를 들어 iteration N 직전에 죽었을 때 직전 snapshot이 있어야 그 지점부터 **resume** 가능

> 참고: 1T 파라미터 모델은 체크포인트 ≈ 16 TB. 체크포인트 크기는 모델 크기에 **선형 증가**하지만 노드당 로컬 SSD 용량은 그렇게 늘지 않음

---

## 14. 얼마나 자주 체크포인트할까 — Young/Daly 최적점 (p.18)

### 공식
$$T^* \approx \sqrt{2 \cdot \delta \cdot M}$$
$$\text{낭비 시간 비율} \approx \sqrt{\frac{2\delta}{M}}$$

- **δ** (delta): 체크포인트 1회 쓰는 데 걸리는 시간
- **M**: MTBF
- **T\***: 최적 체크포인트 간격 (δ, M은 같은 시간 단위)

### 직관
- 너무 **자주** 찍으면 → δ를 계속 지불 (체크포인트 찍는 동안 학습이 멈추므로 학습 시간이 늘어남)
- 너무 **드물게** 찍으면 → 실패 1번마다 평균 **반 간격(T/2)** 분량의 작업을 날림
- 최적점은 이 둘의 균형

### 유도 (간단히)
- 간격 T당 체크포인트 오버헤드 비율: δ / T
- 실패는 평균 M마다 1번, 실패 시 평균 T/2를 잃음 → 손실 비율: (T/2) / M = T / (2M)
- 총 낭비 W(T) = δ/T + T/(2M)
- dW/dT = −δ/T² + 1/(2M) = 0 → T² = 2δM → **T\* = √(2δM)**
- 이를 대입: W(T\*) = δ/√(2δM) + √(2δM)/(2M) = √(δ/2M) + √(δ/2M) = **√(2δ/M)**

### 시나리오 (M = 3시간 = 10,800 s, Llama 3 기준)
| 시나리오 | δ | T\* = √(2δM) | 낭비 ≈ √(2δ/M) |
|---|---|---|---|
| 병렬 FS에 단순 동기 쓰기 | 600 s (10분) | ≈ 3,600 s (60분) | ≈ 33% |
| 튜닝된 동기 쓰기 | 60 s | ≈ 1,140 s (19분) | ≈ 10.5% |
| 비동기/다단계 (GPU→DRAM 단계) | 5 s | ≈ 330 s (5.5분) | ≈ 3.0% |
| In-memory / JIT | < 1 s | ≈ 150 s (2.5분) | ≈ 1.4% |

검산 예: δ = 60, M = 10,800 → √(2·60·10,800) = √1,296,000 ≈ 1,138 s, √(120/10,800) = √0.0111 ≈ 0.105

### 해석
- MTBF 3시간에서 Meta가 보고한 **~10% 실효 학습 시간 손실**은 정확히 δ ≈ 60 s일 때 모델이 예측하는 값 → 이 모델은 실제를 잘 설명함
- 레버는 딱 두 개
  1. **δ 줄이기** — 더 빠른/비동기 쓰기 → **스토리지 시스템 문제** → disaggregated 고대역폭 스토리지가 가치를 발휘하는 지점
  2. **M 늘리기** — 더 좋은 하드웨어, straggler 제거, health check
- 주의: 10만 GPU (M ≈ 30분 = 1,800 s)에서는 δ = 60 s여도 √(120/1,800) ≈ **26% 낭비** → **동기식 체크포인트는 확장되지 않음**
- 실무적으로 "몇 분마다 찍어라" 같은 정답 가이드라인은 없음 → 위 공식처럼 δ와 M을 측정해서 정해야 함

---

## 15. 체크포인트를 싸게 만드는 방법 (p.19)

### ① 비동기·파이프라인 staging (GPU HBM → 호스트 DRAM → 스토리지)
- 상태를 **pinned host DRAM**으로 먼저 복사(PCIe로 수십 GB/s, 빠름) → 스토리지로의 flush는 **백그라운드 스레드**에서
- 학습은 flush가 아니라 **copy가 끝난 직후** 재개 → δ가 "분" → "초"로 감소 (CheckFreq, FAST '21)
- 위험: 백그라운드 flush가 데이터 로딩용 PCIe/NIC 대역폭을 빼앗음

### ② Multi-level / tiered 체크포인트
- **L1**: 노드 로컬 NVMe (몇 분마다) → **L2**: 공유 병렬 FS (~30분마다) → **L3**: object store (시간 단위, 아카이브)
- 대부분의 실패는 **단일 노드 실패** → L1이나 peer의 사본으로 복구. 상관된(동시) 실패일 때만 L2/L3 필요

### ③ In-memory 체크포인트 + peer 이중화
- **GEMINI** (SOSP '23): 체크포인트를 **다른 노드의 DRAM**에 RDMA로 저장하고, 그 트래픽을 학습 통신 사이사이에 끼워 넣음 → 복구가 ~1,000 s → **수 초**

### ④ Just-in-time (reactive) 체크포인트
- 주기적으로 찍지 않음. **실패 감지 시점**에 상태를 캡처해 현재 mini-batch만 다시 실행 (EuroSys '24) → 잃는 작업이 iteration 1개로 제한

### ⑤ Sharded / distributed 체크포인트 포맷
- 각 rank가 자기 shard만 병렬로 기록 (405B → rank당 ~400 MB)
- 단, 총합 쓰기가 빠르려면 스토리지 풀이 burst를 흡수할 수 있어야 함 (30 s 목표면 ≈ 220 GB/s)

### 노드 로컬 NVMe 활용 시 주의 — NAND 수명
- 체크포인트를 로컬 SSD에 자주 쓰면 NAND의 **program/erase(P/E) 연산**이 많아짐
- P/E가 반복될수록 셀의 산화막이 손상되어 floating gate/charge trap에 가둬둔 **전자가 새어 나가는(leakage)** 현상이 심해짐 → 비트 에러 증가, SSD 수명 단축 (→ 6주차 FTL·Wear Leveling과 연결)
- 따라서 SSD 특성까지 고려한 **아키텍처 설계** 역량이 중요해짐

---

## 16. 체크포인트는 Disaggregated Storage를 정당화하는 논거 (p.20)

- 체크포인트 트래픽은 **bursty**: 몇 분간 거의 0 → 수 초간 수백 GB/s 스파이크
- 서버마다 자기 burst를 감당할 로컬 SSD 대역폭을 갖추면 → 그 대역폭이 **95% 이상 시간 동안 유휴** → 쓰기 경로에서의 **stranding**
- 공유 disaggregated 풀은 burst를 **통계적으로 흡수**: 모든 job이 동시에 체크포인트하진 않으므로 노드별 peak가 아닌 **총합(aggregate)** 기준으로 프로비저닝 가능 (통계적 다중화)
- **Stateless compute**: 체크포인트가 고장 난 노드 밖에 있으므로 spare 노드가 이를 읽어 재개 → 16K GPU에서 >90% 실효 학습 시간을 달성한 이유
- 단, 풀이 실제로 성능을 내야 함: 경로(NFS/RPC, 큐잉)를 튜닝하지 않으면 체크포인트 burst가 프로비저닝된 쓰기 대역폭의 **~16%**밖에 못 씀 (504 GPU 운영 분석)
- **실무 구성**: 로컬 NVMe를 **L1 landing zone**(PCIe 속도로 burst 흡수) + NVMe-oF/병렬 FS를 내구성 있는 **L2**(비동기로 drain)
- 원격 고속 스토리지에 체크포인트를 저장하고 다시 읽어오는 시간을 줄일수록(넣고 빼는 시간↓) δ와 복구 시간이 모두 줄어듦

---

## 17. Read Path — GPU를 멈추지 않고 데이터 먹이기 (p.21)

### 요구사항
- 현재 step이 끝나기 전에 **다음 mini-batch가 GPU 메모리에** 있어야 함
- 필요한 읽기 대역폭 ≈ (GPU당 samples/s) × (bytes/sample) × (GPU 수)
- 이미지/비디오 파이프라인은 GPU당 수 GB/s에 쉽게 도달

### 실패 모드와 해결책
| 실패 모드 | 원인 | 해결 |
|---|---|---|
| **① Small-file 문제** | 수백만 개 작은 파일(이미지, 토큰 shard) → 대역폭이 아니라 **메타데이터 연산**이 병목. 수십억 엔트리의 POSIX namespace 자체가 분산 시스템 문제 | 100 MB–1 GB의 **큰 순차 shard**로 묶기 (WebDataset `.tar`, TFRecord, Parquet) 후 순차로 읽기 |
| **② 랜덤 셔플이 캐시를 무력화** | PB 규모 코퍼스 전체 global random shuffle → 순수 랜덤 읽기 | shard 내부에서 **근사/윈도우 셔플** → 지역성 유지, 통계적 손해는 미미 |
| **③ CPU 전처리가 너무 느림** | CPU에서 decode/augment → H100 속도를 못 따라감 | GPU(**DALI**)나 DPU로 offload, prefetch와 연산을 overlap |

### Disaggregation이 도움이 되는 지점
- 모든 노드가 같은 데이터셋을 읽음 → 노드마다 N개 사본 대신 **풀에 공유 사본 1개** (Llama 3: 15.6T 토큰, 수백 PB 규모는 노드별 복제 불가)
- 노드 로컬 NVMe는 데이터셋의 **사본(copy)이 아니라 풀의 캐시(cache)**가 됨 → GDS가 캐시된 블록을 GPU 메모리로 직접 전달

---

## 18. 인터커넥트 정리 — NVLink vs InfiniBand vs PCIe

| 인터커넥트 | 범위 | 특징 |
|---|---|---|
| **NVLink / NVSwitch** | 노드/랙 내부 GPU ↔ GPU (scale-up) | NVIDIA 전용. GPU끼리 직접 묶어 TB/s급 대역폭 → 여러 GPU를 하나의 큰 GPU처럼 사용 (GB200 NVL72: 72개 GPU를 한 NVLink 도메인으로). InfiniBand·PCIe보다 훨씬 빠름 |
| **InfiniBand / RoCE** | 노드 ↔ 노드 (scale-out), 스토리지 | RDMA 기반, GPU rail당 400 Gb/s급 |
| **PCIe** | 노드 내부 CPU ↔ GPU/NIC/SSD | Gen5 x16 ≈ 64 GB/s (단방향) |
| **CXL** | CPU ↔ 메모리 확장/풀링 | PCIe 물리층 위의 캐시 일관성 프로토콜, 원격 메모리 ~200–400 ns |

- 국내에서도 국가 AI 컴퓨팅 인프라로 최신 GPU 시스템이 도입될 예정이라, NVLink vs InfiniBand 같은 인터커넥트 특성과 오브젝트 스토리지 활용법을 미리 이해해 두는 것이 중요함

---

## 핵심 정리 (시험 대비)

1. AI DC는 **accelerator-centric**, 3개 fabric(scale-up / scale-out / storage), **동기식** → tail latency와 "GPU당 sustained GB/s"가 핵심 지표
2. Training은 순차 읽기 + burst 쓰기, Inference는 랜덤 작은 읽기 + SLO(TTFT, TPOT) → 최적 자원 비율이 달라 고정 서버로는 둘 다 못 맞춤
3. DAS의 한계: **resource stranding**(Azure DRAM 최대 25%), 고정 비율, lock-step refresh, data silo, coupled failure domain
4. Disaggregation = 자원을 종류별 풀로 분리 후 fabric 위에서 논리 서버 조립. 조건: **원격 지연 ≪ 본래 접근 지연** → 스토리지 먼저, 메모리 나중, GPU는 분리 안 함(대신 stateless화)
5. NVMe-oF: NVMe queue-pair를 네트워크로 확장, +~10 µs, 앱 수정 불필요. Transport: RDMA(최저 지연) / TCP / FC
6. GDS: GPU ↔ NIC 직접 DMA로 CPU bounce buffer 제거. DPU(BlueField)로 프로토콜 offload
7. Tiering: Tier0 로컬 NVMe / Tier1 NVMe-oF 풀 / Tier2 병렬 FS / Tier3 Object
8. Llama 3: 16K H100, MTBF ≈ 3h, 466회 중단, GPU 관련 원인 ≈ 58.7%, 실효 >90%
9. 체크포인트 ≈ **16 B/param** → 405B ≈ 6.5 TB, 30 s에 쓰려면 ≈ 220 GB/s
10. **Young/Daly**: T\* = √(2δM), 낭비 ≈ √(2δ/M). δ 줄이기(스토리지) 또는 M 늘리기(HW)
11. 체크포인트 비용 절감: 비동기 staging, multi-level(L1/L2/L3), in-memory(GEMINI), JIT, sharded
12. Read path 문제: small-file(메타데이터 병목) → shard로 묶기, global shuffle → 윈도우 셔플, CPU 전처리 → DALI/DPU

---

## 자가 점검 체크리스트

- [ ] AI DC의 3개 fabric을 이름과 역할로 설명할 수 있는가?
- [ ] 전통 DC와 AI DC에서 "느린 노드 1대"의 영향이 왜 다른지 설명할 수 있는가?
- [ ] Training vs Inference의 I/O 패턴과 실패 비용 차이를 말할 수 있는가?
- [ ] TTFT와 TPOT의 의미를 구분할 수 있는가?
- [ ] Resource stranding의 정의와 Azure 수치(DRAM ~25%)를 기억하는가?
- [ ] 왜 스토리지가 먼저, 메모리가 나중에 disaggregate 되었는지 latency budget으로 설명할 수 있는가?
- [ ] 왜 GPU는 disaggregate 하지 않는가?
- [ ] Lustre의 MGT/MDT/OST 역할과 메타데이터 경로 vs 데이터 경로를 구분할 수 있는가?
- [ ] RAID 6 (8+2), 128 KB stripe unit일 때 full stripe 크기를 계산할 수 있는가? (→ 1 MB)
- [ ] 도착률 > 서비스율일 때 어떤 일이 일어나는지 큐잉 관점에서 설명할 수 있는가?
- [ ] NVMe-oF의 initiator/target, transport 3종의 장단점을 말할 수 있는가?
- [ ] DMA, RDMA, RoCE, GDS, DPU를 각각 한 문장으로 정의할 수 있는가?
- [ ] 기존 경로(cudaMemcpy → bounce buffer)와 GDS 경로의 차이를 그림으로 그릴 수 있는가?
- [ ] 체크포인트 bytes/param 구성(2+4+4+4)을 설명하고 405B 모델 체크포인트 크기를 계산할 수 있는가?
- [ ] Young/Daly 공식을 유도하고, 주어진 δ, M으로 T\*와 낭비율을 계산할 수 있는가?
- [ ] 10만 GPU에서 동기 체크포인트가 확장되지 않는 이유를 수치로 설명할 수 있는가?
- [ ] 체크포인트 비용 절감 기법 5가지를 말할 수 있는가?
- [ ] 체크포인트가 왜 disaggregated storage의 논거가 되는지(burst, 통계적 흡수, stateless) 설명할 수 있는가?
- [ ] Read path의 3가지 실패 모드와 해결책을 말할 수 있는가?