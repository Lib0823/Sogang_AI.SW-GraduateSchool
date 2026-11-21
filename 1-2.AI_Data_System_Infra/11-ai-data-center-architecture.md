# AI 데이터 시스템 및 인프라 — AI Data Centers and Disaggregated Architecture

> 과목: AI Data Systems & Infrastructure (김영재 교수)
> 강의일: 2026.11.21 / 강의자료: `7. AI_Datacenter_Disaggregated_Compute_Storage.pdf`
> 핵심 한 줄: **bandwidth-dominated 자원은 통합(integrate)하고, capacity-dominated 자원은 분리(disaggregate)한다.**

---

## 0. 전체 흐름

| 파트 | 주제 | 핵심 키워드 |
|---|---|---|
| 도입 | AI 데이터센터는 무엇이 다른가 | Accelerator-centric, 3개의 fabric, synchronous, tail latency |
| 도입 | Monolithic 서버의 한계 | Resource stranding, 고정 비율, lock-step refresh, data silo |
| 도입 | Disaggregation 핵심 아이디어 | GPU/Memory/Storage pool, latency budget |
| 사례 | Frontier 슈퍼컴퓨터, Lustre | HPC 노드 구성, Parallel File System |
| Part I | Storage Disaggregation | DAS→SAN/NAS→NVMe-oF, GPUDirect Storage, DPU, Storage tiering |
| Part II | Checkpointing at Scale | 장애율, 체크포인트 크기, Young/Daly 공식, async/multi-level/JIT |
| Part III | Memory Disaggregation | CXL, memory pooling |
| Part IV | Inference Disaggregation | Prefill/Decode 분리, KV cache pool (Mooncake) |
| 정리 | Trade-off, 결론 | Latency tax, fabric bottleneck, failure domain |

---

## 1. AI 데이터센터는 무엇이 다른가

### 1.1 전통 클라우드 DC vs AI DC ("AI Factory")

전통적인 클라우드 데이터센터는 **CPU 중심**이고, AI 데이터센터는 여기에 GPU가 들어가면서 **가속기(GPU) 중심**으로 바뀐 구조임.

| 항목 | Traditional Cloud DC (CPU-centric) | AI DC / AI Factory (Accelerator-centric) |
|---|---|---|
| Rack 전력 | 5–10 kW | 40–130 kW (예: NVIDIA GB200 NVL72) |
| 서버 구성 | 2-socket CPU 서버 + local disk(DAS) | GPU tray × 8 (HBM 3–8 TB/s) |
| 네트워크 | 단일 Ethernet plane (25–100 GbE) | **3개의 fabric** (아래 참고) |
| 스토리지 | NAS/SAN (ms 단위) | NVMe-oF (µs 단위, disaggregated) |
| 냉각 | 공랭 (Air-cooled) | 수랭 (Liquid-cooled) |
| 실행 모델 | 독립적인 VM 여러 개, 비동기 | **하나의 거대한 job**을 gang-scheduling, 동기식 |
| 느린 노드 1개의 영향 | VM 하나만 느려짐 | **16K GPU job 전체가 멈춤** |
| 최적화 목표 | 다수 tenant, vCPU당 비용 | 하나의 거대 job, **토큰당 비용 (cost per token)** |

**AI DC의 3개 fabric**

1. **Scale-up**: NVLink / NVSwitch — rack(또는 노드) 내부 GPU 간 point-to-point 통신, TB/s 급. NVIDIA 고유 기술로, Intel 등 다른 제조사의 interconnect가 따라오기 힘들 정도로 대역폭이 높음
2. **Scale-out**: InfiniBand / RoCE — rack을 넘어 노드 간 통신, GPU rail당 400 Gb/s
3. **Storage fabric**: NVMe-oF — µs 단위, 스토리지를 분리(disaggregate)해서 붙임

> Scale-out용 InfiniBand, RoCE, NVMe-oF는 사실 전통 HPC/DC에서도 이미 쓰던 기술임. AI DC에서 새로운 건 NVLink 같은 scale-up fabric과 그 규모임.

**핵심 포인트**

- **Accelerator-centric**: CPU, DRAM, 스토리지는 GPU에 데이터를 먹이기 위해 존재함 → 평가 지표는 IOPS가 아니라 **"sustained GB/s per GPU"**
- **Fabric이 하나가 아니라 셋**: 스토리지 트래픽이 scale-up(NVLink) 도메인을 지나가면 안 됨 → 별도의 storage fabric이 필수
- **Synchronous execution**: straggler(느린 노드) 하나, 느린 I/O 하나가 전체 job을 멈춤 → 설계 목표는 평균 latency가 아니라 **tail latency**
- **전력도 I/O 문제가 됨**: 16K GPU가 동시에 checkpoint에 들어가고 나올 때 수십 MW의 전력 변동이 발생함 (Llama 3 논문)

### 1.2 응용 도메인의 변화: 과학 계산 → 과학 계산 + AI

- 2015년 전후의 HPC 주 응용은 **과학용 시뮬레이션(scientific computing)** 이었음
  - 물리적으로 실험할 수 없는 현상(예: 폭발)을 수학적으로 모델링한 뒤, Δt 시간이 지날 때마다 현상이 어떻게 변하는지를 물리 법칙 기반으로 계산하는 방식
- 지금은 **과학 계산 + AI (학습·추론)** 가 같은 인프라 위에서 돌아감

### 1.3 Training vs Inference 자원 요구

AI 워크로드는 크게 **Training(학습)** 과 **Inference(추론, = Serving)** 로 나뉨.

| 항목 | Training | Inference / Serving |
|---|---|---|
| 지배적 자원 | GPU FLOPs + **GPU 간 대역폭** (all-reduce) | **GPU 메모리 용량·대역폭** (KV cache) |
| I/O 패턴 | 큰 sequential read (data loading) + 주기적 대용량 write (checkpoint) | 작은 random read (weight, embedding, KV) + 엄격한 tail latency |
| 데이터 양 | PB급 dataset, checkpoint ≈ 16 B/param (405B 모델 → 약 6.5 TB) | Weight 0.1–1 TB, 요청당 KV cache 수십 MB ~ 수 GB |
| 시간 특성 | 수 주~수 개월, batch, throughput 최적화 | 24/7 online, SLO 최적화 (TTFT, TPOT) |
| 장애 비용 | checkpoint에서 재시작 → **write 대역폭이 실질 가용성을 결정** | 요청 재시도 → latency spike가 곧바로 SLO 위반 |

> **Key point**: 학습과 추론의 최적 GPU : DRAM : Storage : Network 비율이 다름 → **고정 비율의 서버 하나로는 둘 다 만족시킬 수 없음.** 이게 disaggregation의 동기임.

- 학습은 단일 노드의 GPU 1개가 아니라 **multi-GPU**로 하므로 GPU 간(inter-GPU) 대역폭이 매우 중요함
- KV cache 크기는 batch × context length에 비례함. 70B급 모델(GQA 적용)은 요청당 1K 토큰마다 약 0.1–0.3 GB

### 1.4 [보충] 병렬화 방식과 인터커넥트 (수업 중 실습 서버 예시)

수업에서 연구실 서버 예시(타워형 서버, GPU 슬롯 8개 중 2장만 장착)를 들어 설명한 내용임.

- **한 서버 안의 GPU 2장** → **Tensor Parallelism**이 더 빠름
  - 하나의 레이어(행렬 연산)를 여러 GPU가 쪼개서 계산 → 레이어마다 GPU 간 통신이 매우 잦음 → 노드 내부의 고대역폭 연결(PCIe/NVLink)이 있을 때 유리
- **서버 2대에 걸쳐 학습** → **Pipeline Parallelism** 권장
  - 레이어 묶음(stage) 단위로 서버에 나눠 배치하고, 경계에서 activation만 주고받음 → 통신량이 적어 상대적으로 느린 노드 간 네트워크에서도 견딜 만함
- 정리: **통신이 많은 병렬화는 대역폭이 높은 scale-up 도메인 안에, 통신이 적은 병렬화는 scale-out으로**

**노드 간 연결 방식**

- **Direct 연결**: 두 서버를 케이블로 바로 연결 (2대일 때는 가장 단순)
- **Switch 연결**: 네트워크 스위치를 두면 여러 노드가 임의로 서로 통신 가능 → 확장성 있음
- **InfiniBand switch vs Ethernet switch**: InfiniBand가 성능은 좋지만 비쌈 → 비용을 줄이려면 Ethernet switch(+ RoCE)를 사용함

---

## 2. Monolithic(DAS) 서버의 한계: Resource Stranding

모든 자원(GPU, CPU/DRAM, NVMe SSD, NIC)이 서버 한 대 안에 묶여 있는 구조를 **monolithic 서버**라 함.

```
 Server 1          Server 2          Server 3
 GPU×8             GPU×8             GPU×8
 CPU/DRAM          CPU/DRAM          CPU/DRAM
 NVMe SSD          NVMe SSD          NVMe SSD
 NIC               NIC               NIC
 DRAM 고갈         SSD 90% idle      GPU idle
```

| 문제 | 설명 |
|---|---|
| **Resource stranding** | 한 자원(예: GPU)이 다 쓰이면, 그 서버에 남은 DRAM·SSD는 다른 누구도 못 씀. Azure 측정 결과 **DRAM의 최대 ~25%가 이렇게 낭비**됨 (DRAM은 서버 비용의 약 50%) — Pond, ASPLOS '23 |
| **Fixed provisioning ratio** | GPU : DRAM : SSD 비율이 구매 시점에 고정됨 → 워크로드가 바뀌면 어떤 자원은 남고 어떤 자원은 부족한 상황(over/under-provisioning)이 동시에 발생 |
| **Lock-step refresh** | GPU 세대는 약 2년, SSD는 약 5년, DRAM은 더 오래 감 → 서버 통째로 교체하면 멀쩡한 부품까지 버림 |
| **Data silos** | local disk는 공유가 안 됨 → 같은 dataset을 클러스터에 N번 복사해야 함 |
| **Coupled failure domain** | 서버 하나가 죽으면 GPU·메모리·데이터가 같이 죽음 → 어차피 remote checkpoint에서 재시작해야 함 |

### 2.1 창고 비유: DAS vs Disaggregated Storage Pool

| Direct-Attached Storage (DAS) | Disaggregated Storage Pool |
|---|---|
| 서버마다 개인 창고 — 용량을 "소유"하고 공유하지 않음 | fabric(NVMe-oF) 뒤의 중앙 공용 창고 |
| 독립·전용 사용 → 남는 공간이 다른 노드에 보이지 않음 | 필요할 때 동적 할당 — 용량이 job을 따라감 |
| 용량 활용 비효율 | 모든 빈 공간에 접근 가능 → 효율적 |
| 확장하려면 서버 통째로 구매 | GPU 노드와 독립적으로 스토리지 노드만 추가 |

- 예: 창고 A 80% 사용, B 20%, C 50% → 평균 50%지만, Server 1은 B의 남는 80%를 못 씀 → **stranded capacity**
- 공유 창고(Storage Pool)로 만들면 같은 총 용량을 필요한 곳에 나눠줄 수 있어 utilization이 100%에 가까워짐

---

## 3. Disaggregated Architecture의 핵심 아이디어

### 3.1 정의

> 물리 서버를 해체해서, 자원을 **종류별 pool**(GPU pool / Memory pool / Storage pool)로 묶고, fabric 위에서 **논리적인 서버를 필요할 때 조립(compose)** 하는 구조.
> "as much as needed, when needed"

```
 [GPU/Accelerator Pool]   [Memory Pool]        [Storage Pool]
  Compute nodes            CXL memory nodes     NVMe-oF targets / Parallel FS
  (stateless)
        └──────────── High-Performance Fabric ────────────┘
             InfiniBand / RoCE (Ethernet) / PCIe · CXL
```

- Disaggregated architecture의 철학은 **"자원을 공유(share)하자"** 는 것임
- 예: Remote storage pool을 하나 만들어 두고 여러 사용자가 필요할 때마다 가져다 쓰게 하면 **storage utilization을 최대화**할 수 있음

**장점**

- **Independent scaling**: 용량이 부족하면 스토리지 노드만, 연산이 부족하면 GPU 노드만 추가
- **Higher utilization**: stranding된 자원을 회수해서 job·tenant 간 공유
- **Fault isolation**: compute 노드는 **stateless**가 됨 → 데이터는 storage pool에 살아 있고, job은 다른 노드에서 재시작

**비용 (핵심 설계 문제)**

- 로컬 PCIe 접근이 **네트워크 왕복(round trip)** 으로 바뀜 → 이 **"latency / bandwidth tax"** 를 숨기는 게 핵심 과제

> **Core premise**: 서버 경계가 아니라 **네트워크 경계**에서 자원을 pool로 묶음. 단, **원격 접근 latency가 그 자원의 원래 접근 latency에 비해 작을 때만 유효함.**

### 3.2 무엇을 분리할 수 있나? — Latency Budget

| 자원 | 접근 latency | Interconnect | 성숙도 / 대표 기술 |
|---|---|---|---|
| Register, cache | < 10 ns | on-chip | **분리 불가** |
| Local DRAM | ~80–100 ns | DDR5 | 기준선 (baseline) |
| Remote memory (CXL) | ~200–400 ns (로컬의 2–4배) | CXL 2.0/3.x over PCIe PHY | 초기 상용 — memory pooling |
| Remote memory (RDMA) | ~1–2 µs | InfiniBand / RoCE | 연구 및 제한적 production (far memory) |
| Local NVMe SSD | ~10–100 µs | PCIe Gen4/Gen5 | 성숙 |
| Remote NVMe (NVMe-oF) | **local + ~10 µs** | RDMA / TCP / FC | 성숙 — **사실상 표준** |
| Remote file / object | ~1–10 ms | Ethernet (NFS, S3) | 성숙 — capacity tier |

- **Disaggregation 성립 조건: (원격 접근 latency) ≪ (자원 원래의 접근 latency)**
  - SSD: 원래 10–100 µs인데 네트워크가 +10 µs만 더함 → 부담 작음 → **스토리지가 가장 먼저 분리됨**
  - DRAM: 원래 100 ns인데 네트워크를 거치면 µs 단위 → 상대적으로 너무 큼 → **메모리는 가장 늦게 분리됨**
  - 단, 최근에는 네트워크 대역폭이 400G → 800G(BlueField-4 등)로 Tb/s급에 근접하면서 memory disaggregation도 점점 현실화되는 중
- **GPU 자체는 분리하지 않음**: GPU는 HBM과 3–8 TB/s로 묶여 있고, 이런 대역폭을 실어 나를 fabric은 없음 → 대신 GPU 노드를 **stateless**로 만들고 모든 state를 바깥으로 밀어내는 게 추세

### 3.3 [보충] 아키텍처 중심의 변화: CPU-centric → Memory-centric

- 기존에는 CPU를 중심으로 모든 자원을 정렬(align)했음
- DRAM 주변에 GPU, CXL 메모리, SSD 등 여러 장치가 붙으면서 "메모리가 중심이 돼야 하지 않나" 하는 방향(memory-centric)으로 진화 중
- 참고로 메모리 pooling으로 utilization을 높이면 **클라우드 회사는 반기지만**, 메모리 제조사 입장에서는 고객이 메모리를 덜 사게 되는 셈이라 기술과 실제 시장 사이에 미묘한 차이가 있음

---

## 4. 사례: 전통 HPC 슈퍼컴퓨터 — Frontier

### 4.1 시스템 개요

| 항목 | 내용 |
|---|---|
| 사이트 | DOE/SC/Oak Ridge National Laboratory (2021 설치) |
| 제조사 | HPE (HPE Cray EX 아키텍처) |
| 규모 | 74 cabinet, 총 **9,408 노드** (cabinet당 최대 128 노드 — 74 × 128 = 9,472이므로 모든 cabinet이 꽉 찬 것은 아님) |
| 노드 구성 | 3세대 AMD EPYC 64-core CPU 1개 + **AMD Instinct MI250X GPU 4개** |
| Interconnect | HPE Slingshot |
| 성능 | Rmax(Linpack) 1,353 PFlop/s, Rpeak 2,055.72 PFlop/s |
| 전력 | 24,607 kW (약 24.6 MW) |
| 스토리지 | **Orion — 700 PB multi-tier Lustre** (11.5 PB Flash tier), 노드당 4 TB local SSD, NFS (/ccs/home, /ccs/proj) |

### 4.2 Frontier 노드 설계

- CPU: AMD EPYC 64-core 1개 (코어당 HW thread 2개, 2.0 GHz base / 3.7 GHz boost)
- 메모리: 512 GB DDR4, 205 GB/s
- 로컬 SSD: NVMe 2 TB × 2, Read 8 GB/s / Write 4 GB/s, 1.5M IOPS 이상
- GPU: MI250X × 4 — 각각 128 GB HBM2E, 3.2 TB/s, FP64 53 TFLOPS, GCD 2개
- CPU ↔ GPU: AMD Infinity Fabric, 링크당 36+36 GB/s (H2D/D2H)
- GPU ↔ GPU: AMD Infinity Fabric, 링크당 50+50 GB/s
- NIC: HPE Slingshot 200 GbE × 4 → 포트당 25 GB/s, 총 100 GB/s
  - **NIC 4개 = GPU 4개** → GPU마다 NIC 하나씩 바인딩해서 빠르게 통신하도록 구성됨

> HPC 머신은 보통 **5–6년 주기**로 새로 deploy(업그레이드)함. 렉 안에 여러 서버가 들어가고 노드들끼리 interconnect로 연결되며, 스토리지 클러스터는 별도로 구성함(DDN EXAScaler 같은 Lustre 기반 병렬 파일 시스템 제품이 대표적).

### 4.3 Lustre Parallel File System 구조

```
 [MGT] [MDT0] [MDT1..j]              [OST] [OST] [OST] [OST]
   │     │       │ (DNE)                │     │     │     │
 Management &  Additional            Object Storage Servers (OSS)
 Metadata Servers (MGS/MDS)          (failover pair로 묶임)
 ──────────── Management Network ────────────
 ───── High Performance Data Network (Omni-Path / InfiniBand / Ethernet) ─────
            Lustre Clients (1 ~ 100,000+)
```

| 구성요소 | 역할 |
|---|---|
| **MGT / MGS** (Management Target/Server) | 파일 시스템 설정 정보 관리 |
| **MDT / MDS** (Metadata Target/Server) | 파일 이름, 디렉터리, 권한, **파일 데이터가 어느 OST에 있는지(layout)** 등 메타데이터 |
| **DNE** (Distributed Namespace) | 메타데이터 서버를 여러 대(MDT1~j)로 늘려 메타데이터 처리 확장 |
| **OST / OSS** (Object Storage Target/Server) | 실제 파일 데이터 저장 |
| **Client** | 계산 노드. 최대 10만 대 이상 |

- **동작 흐름**: Client는 먼저 MDS에 메타데이터를 물어보고(점선), 그다음 **OSS들과 직접 병렬로 데이터를 주고받음**(실선) → 데이터 경로에 메타데이터 서버가 끼지 않아 대역폭이 확장됨
- **Striping**: 큰 파일을 일정 크기(Lustre 기본 stripe size = **1 MB**)로 쪼개 여러 OST에 나눠 저장 → 여러 OST에서 동시에 읽어 대역폭을 합산
- 이런 striping·layout을 관리하는 소프트웨어가 PFS의 핵심이고, AI DC에서 GPU로 데이터를 로딩할 때도 같은 방식으로 동작함
- 용량이 차면 OSS/OST를 추가해 확장함 (스토리지만 독립적으로 확장 — disaggregation의 장점)
- 스토리지 서버는 **failover pair**로 묶여 하나가 죽어도 짝이 이어받음

---

## 5. Part I — Storage Disaggregation

### 5.1 스토리지 연결 방식의 진화: DAS → SAN/NAS → NVMe-oF

| 모델 | Protocol / Transport | Semantics | Latency | AI 클러스터에서의 역할 |
|---|---|---|---|---|
| **DAS** | PCIe (NVMe) | Block | 10–100 µs | 노드 로컬 scratch / cache tier |
| **SAN** | iSCSI / FC (SCSI) | Block | 수백 µs ~ ms | 레거시 엔터프라이즈, **AI에는 부적합** |
| **NAS** | NFS / SMB | File | ~1–10 ms | 홈 디렉터리, 작은 공유 dataset |
| **NVMe-oF** | RDMA (RoCE v2, IB) / TCP / FC | Block (NVMe queue를 fabric으로 전달) | **local + ~10 µs** | Disaggregated SSD pool — 원격 디스크를 로컬처럼 |
| **Object** | S3 / HTTP | Object | 수십 ms | Data lake, cold checkpoint, archive |

**DAS / SAN / NAS 구분**

- **DAS (Direct-Attached Storage)**: 서버에 직접 붙은 디스크. OS가 **block device**로 보고 그 위에 로컬 파일 시스템을 올림
- **SAN (Storage Area Network)**: 네트워크로 연결되지만 여전히 **block device**로 보임 (iSCSI, FC). 파일 시스템은 호스트 쪽에서 올림
- **NAS (Network-Attached Storage)**: 네트워크 너머의 **파일 시스템**을 그대로 마운트해서 씀 (NFS, SMB). 요즘은 SAN보다 NAS로 구성하는 경우가 많음
- → 즉 **SAN은 block 단위 공유, NAS는 file 단위 공유**

**NVMe-oF (NVMe over Fabrics)**

- NVMe SSD와 호스트 간 프로토콜인 **NVMe를 네트워크 위에서 그대로 구동**하는 기술
- NVMe의 **submission/completion queue pair 모델을 네트워크에 직접 매핑**함
- 효과: 원격 디스크를 마치 **로컬 디스크처럼** 쓸 수 있게 함 (disaggregation)
- **SCSI 변환 계층이 없음** → 프로토콜 오버헤드가 작음. 호스트는 평범한 NVMe namespace로 보므로 **애플리케이션 수정 불필요**
- **Transport 선택**
  - RDMA (RoCE v2 / InfiniBand): latency 최저, CPU 사용 거의 0
  - TCP: 기존 Ethernet 재사용 가능, CPU 비용 높음
  - FC: 레거시 SAN 자산 재사용
- **결론**: SSD를 GPU 서버에서 빼내도 **~10 µs** 추가될 뿐 → 원래 NVMe 접근 10–100 µs에 비하면 무시할 수준 → **스토리지 disaggregation이 실용적인 이유**

### 5.2 [보충] NFS와 pNFS, Parallel File System

- **NFS (Network File System)**: 원격 서버의 파일 시스템을 **네트워크를 통해 마운트**하는 것. 서버 쪽에 NFS 서버 프로세스(nfsd)가 돌고 있어 클라이언트가 바로 붙을 수 있음
- **pNFS (parallel NFS, NFSv4.1)**: NFS의 병렬 버전. 메타데이터 서버와 데이터 서버를 분리하고, 클라이언트가 여러 데이터 서버에 **직접 병렬로** 접근 → 단일 NFS 서버 병목 해소
- 클라우드 등에서 쓰는 원격 파일 시스템 종류
  - **NFS**: Network File System
  - **PFS**: Parallel File System (Lustre, GPFS/IBM Storage Scale, WekaFS, DDN EXAScaler 등)
  - **DFS**: Distributed File System
  - 공통점: 네트워크로 연결된 원격 파일 시스템을 내 것처럼 끌어다 씀
- PFS는 논리적으로 보면 **병렬 서버 + 서버 안의 병렬 디스크**이고, 이들끼리 **고속 interconnect**로 연결됨

### 5.3 [보충] 데이터센터 vs 클라우드의 근본 원칙 차이

- **HPC/AI 데이터센터**: 고속 interconnect가 핵심 요구사항
- **클라우드**: 원래 출발점이 "남는 자원을 한데 모아(aggregate) 올려서 쓰자"는 것 → 요구 조건이 고속이라기보다 **탄력적(elastic)으로 서비스를 제공**하는 것
- 그래서 클라우드는 latency 요구가 상대적으로 느슨하고, AI 학습처럼 동기식·고대역폭이 필요한 워크로드와는 설계 철학이 다름

### 5.4 데이터 경로: GPUDirect Storage (GDS)와 DPU Offload

**(a) 기존 경로 — CPU bounce buffer 경유**

```
 SSD(원격) → Fabric → NIC → CPU/DRAM(bounce buffer) → GPU(HBM)
```

- CPU가 데이터 경로에 끼고, **메모리 복사가 2번** 발생 → **CPU가 병목**

**(b) GPUDirect Storage — CPU bypass (zero-copy DMA)**

```
 SSD(원격) → Fabric → NIC/DPU ──DMA──→ GPU(HBM)
                       CPU는 control path만 담당
```

- **NIC과 GPU 메모리 사이를 DMA로 직접** 전송 → 40+ GB/s (PCIe Gen5 NVMe 드라이브 하나 ≈ 14 GB/s)
- Bounce buffer 제거 → **대역폭↑, latency↓, CPU 사용률 대폭↓**
- **DPU offload**: NVMe-oF initiator/target을 DPU(예: NVIDIA BlueField)에서 실행 → CPU 코어를 데이터 전처리에 돌려줌
  - GDS + DPU 기반 NVMe-oF를 쓰면 원격 NVMe가 로컬 NVMe와 거의 동등한 성능
- 스토리지 노드의 namespace를 여러 GPU 서버에 export → **하나의 SSD pool, 여러 소비자**
- **다음 단계 — GPU-initiated I/O**: GPU가 직접 I/O 명령을 발행. 추론·벡터 검색처럼 **작은(512 B) random access**를 목표로 함

### 5.5 Storage Tiering

| Tier | 구성 | 용도 | 성능/비용 |
|---|---|---|---|
| **Tier 0** | Node-local NVMe | scratch, 최신 checkpoint, prefix/KV cache | 10–100 µs, 노드당 수십 GB/s |
| **Tier 1** | Disaggregated NVMe pool (NVMe-oF) | hot dataset, 공유 cache, 빠른 checkpoint landing zone | local + ~10 µs, 대역폭 공유 |
| **Tier 2** | Parallel FS (Lustre, WekaFS, GPFS) | 공유 학습 dataset, POSIX, 대규모 병렬 read | 수백 µs ~ ms, 최대 ~4 TB/s aggregate |
| **Tier 3** | Object storage (S3 호환) | data lake, archive, 장기/cold checkpoint | 수십 ms, **$/TB 최저** |

- **설계 원칙**: 어떤 단일 tier도 모든 요구를 만족 못 함 → **대역폭은 PFS, 용량은 Object store, latency는 local NVMe**에서 얻음
- 예: DDN EXAScaler가 NVIDIA Eos 슈퍼컴퓨터(DGX H100 576대)에 ~4 TB/s 제공
- **DASE (Disaggregated Shared-Everything, VAST Data)**: 스토리지 시스템 내부까지 disaggregation — controller(로직)와 media(SSD)를 독립적으로 확장
- AI 스토리지는 IOPS가 아니라 **"sustained GB/s per GPU"** 와 **"checkpoint 완료 시간"** 으로 평가해야 함

---

## 6. Part II — Checkpointing at Scale

### 6.1 왜 Checkpoint가 필요한가: 대규모에선 장애가 일상

학습은 시간이 매우 오래 걸리므로 중간중간 **state를 저장(checkpoint)** 해 두고, 장애가 나면 **마지막 checkpoint(snapshot)부터 복구해서 그 step부터 학습을 재개**함.

**Llama 3 405B 사전학습 사례 (Meta, 54일 구간)**

| 항목 | 값 |
|---|---|
| 클러스터 | NVIDIA H100 (80 GB HBM3) × **16,384** |
| 전체 중단 | **466회** (예기치 못한 중단 419 + 계획된 중단 47) |
| MTBF | **≈ 3시간** (하루 7.76회 장애) |
| 원인: GPU (NVLink 포함) | 예기치 못한 중단의 30.1% |
| 원인: HBM3 메모리 | 17.2% (GPU 관련 원인 전체 합 ≈ **58.7%**) |
| 원인: 소프트웨어, 케이블, NIC 등 | 41.3% |
| 실질 학습 시간 | **> 90%** (= 수십억 달러 클러스터의 ~10%를 잃은 셈) |

> 계산 확인: 54일 × 24시간 / 419회 ≈ 3.09시간 → MTBF ≈ 3시간

- **장애의 scaling law**: 중단 빈도는 부품 수에 대략 **선형 비례**
  - 현재 GPU 장애율이면 **10만 GPU 클러스터는 약 30분마다** 장애 예상
  - Meta RSC-1/RSC-2 (~24K A100)도 같은 경향
- 학습은 **동기식 + gang-scheduled** → GPU 하나만 고장나도 job 전체가 멈춤 → **유일한 방어는 최근 checkpoint**

### 6.2 Checkpoint 크기: 몇 바이트를 써야 하나?

Adam mixed-precision 학습 기준 (Megatron-LM / DeepSpeed ZeRO 표준 레시피)

| 학습 state 구성 | 정밀도 | Bytes/param |
|---|---|---|
| Model weights (연산용 사본) | BF16/FP16 | 2 |
| Master weights (FP32 사본) | FP32 | 4 |
| Adam 1차 moment m (momentum) | FP32 | 4 |
| Adam 2차 moment v (variance) | FP32 | 4 |
| Gradients (저장 시) | FP32 | (+4) |
| **합계** | — | **≈ 14–16 (경험칙: 16)** |

> 2 + 4 + 4 + 4 = 14, gradient 등까지 포함하면 약 16 B/param

**Worked example — Llama 3 405B**

1. 전체 checkpoint 크기: 405 × 10⁹ × 16 B ≈ **6.5 TB** (BF16 weight만이면 405 × 10⁹ × 2 B ≈ 0.81 TB)
2. 16,384 GPU에 shard로 나누면: 6.5 TB / 16,384 ≈ **400 MB per rank** → 각자는 가볍지만 **총합(aggregate)이 문제**
3. 30초 안에 쓰려면: 6.5 TB / 30 s ≈ **220 GB/s** burst write 대역폭 필요
4. 10초 안에 쓰려면: ≈ **650 GB/s**
5. 이 burst가 checkpoint 주기마다 발생하고, **data loading 경로를 방해하면 안 됨**

- 1T 파라미터 모델 → checkpoint ≈ 16 TB. **Checkpoint 크기는 모델 크기에 선형 증가하지만, 노드당 로컬 SSD 용량은 그렇지 않음** → 로컬만으로는 감당 불가

### 6.3 얼마나 자주 Checkpoint 해야 하나: Young/Daly 공식

$$T^* \approx \sqrt{2\,\delta\,M}, \qquad \text{낭비 비율} \approx \sqrt{\frac{2\,\delta}{M}}$$

- **δ (delta)**: checkpoint 한 번 쓰는 데 걸리는 시간
- **M**: MTBF (평균 장애 간격)
- **T\***: 최적 checkpoint 간격
- δ와 M은 같은 시간 단위로 맞춰야 함

**직관**

- 너무 자주 하면 → δ 비용을 계속 냄
- 너무 드물게 하면 → 장애 한 번에 **평균 간격의 절반**만큼 작업이 날아감
- 최적점은 둘의 균형

**[보충] 공식 유도 (간단 버전)**

1. 간격 T마다 checkpoint 1번 → 시간당 checkpoint 오버헤드 비율 = δ / T
2. 장애는 평균 M마다 1번, 장애 시 평균 T/2 만큼 작업 손실 → 손실 비율 = (T/2) / M = T / (2M)
3. 총 낭비 f(T) = δ/T + T/(2M)
4. 미분해서 0으로: −δ/T² + 1/(2M) = 0 → T² = 2δM → **T\* = √(2δM)**
5. 대입: f(T\*) = δ/√(2δM) + √(2δM)/(2M) = √(δ/2M) + √(δ/2M) = 2√(δ/2M) = **√(2δ/M)**

**계산 표 (M = 3 h = 10,800 s, Llama 3 기준)**

| 시나리오 | δ | T\* = √(2δM) | 낭비 ≈ √(2δ/M) |
|---|---|---|---|
| Naïve 동기식 PFS write | 600 s (10분) | √(2·600·10800) = √12,960,000 ≈ **3,600 s (60분)** | √(1200/10800) = √0.111 ≈ **33%** |
| Tuned 동기식 write | 60 s | √1,296,000 ≈ **1,140 s (19분)** | √(120/10800) ≈ **10.5%** |
| Async / multi-level (GPU→DRAM 단계) | 5 s | √108,000 ≈ **330 s (5.5분)** | √(10/10800) ≈ **3.0%** |
| In-memory / JIT | < 1 s | √21,600 ≈ **150 s (2.5분)** | √(2/10800) ≈ **1.4%** |

- **해석**: MTBF 3시간에서 Meta가 보고한 ~10% 학습 시간 손실은 **δ ≈ 60 s일 때의 예측과 정확히 일치** → 이 모델은 학술적 장난감이 아니라 실제를 설명함
- **레버는 딱 두 개**: δ를 줄이기(빠른/비동기 write) 또는 M을 늘리기(더 좋은 HW, straggler 제거, health check)
- **δ 줄이기는 스토리지 시스템 문제** → disaggregated 고대역폭 스토리지가 제값을 하는 지점
- **주의**: 10만 GPU (M ≈ 30분 = 1,800 s)에서는 δ = 60 s여도 √(120/1800) ≈ **26% 낭비** → **동기식 checkpoint는 확장 불가**

### 6.4 Checkpoint를 싸게 만드는 기법

| # | 기법 | 내용 | 효과 / 리스크 |
|---|---|---|---|
| ① | **Asynchronous, pipelined staging** (CheckFreq, FAST '21) | GPU HBM → pinned host DRAM으로 빠르게 복사(PCIe 수십 GB/s) 후, 백그라운드 스레드가 스토리지로 flush. 학습은 **복사 끝나면 바로 재개** (flush 완료 기다리지 않음) | δ가 "분" → "초". 단, 백그라운드 flush가 data loading의 PCIe/NIC 대역폭을 뺏을 수 있음 |
| ② | **Multi-level / tiered checkpointing** | L1: 노드 로컬 NVMe (수 분마다) → L2: 공유 PFS (~30분마다) → L3: Object store (매시간, 보관용) | 대부분 장애는 단일 노드 → L1이나 peer 사본에서 복구. 상관 장애(correlated failure)만 L2/L3 필요 |
| ③ | **In-memory checkpointing + peer redundancy** (GEMINI, SOSP '23) | checkpoint를 **다른 노드의 DRAM**에 RDMA로 저장, 학습 통신 사이사이에 트래픽을 끼워 넣음 | 복구 시간 ~1,000 s → **수 초** |
| ④ | **Just-in-time (reactive) checkpointing** (EuroSys '24) | 주기적 checkpoint를 아예 안 함. 장애 감지 시점의 state를 잡아서 **현재 mini-batch만 replay** | 손실 작업을 **iteration 1회분**으로 제한 |
| ⑤ | **Sharded / distributed checkpoint format** | 각 rank가 자기 shard만 병렬로 write (405B → rank당 ~400 MB) | 총 write가 빠르려면 **storage pool이 burst를 흡수**해야 함 (30초 목표 시 ≈ 220 GB/s) |

### 6.5 Checkpoint는 Disaggregated Storage를 정당화하는 논거

Checkpoint 트래픽은 **bursty**함: 수 분간 거의 0이다가, 몇 초 동안 수백 GB/s로 치솟음.

- 모든 서버가 자기 burst를 감당할 만큼 로컬 SSD 대역폭을 갖추면 → 그 대역폭은 **95% 이상 놀고 있음** → write 경로에서의 **stranding**
- **공유 disaggregated pool**은 burst를 **통계적으로 흡수**: 모든 job이 동시에 checkpoint하지 않으므로, 노드별 peak가 아니라 **전체 합(aggregate)** 기준으로 provisioning 가능
- **Stateless compute**: checkpoint가 장애 노드 밖에 있으므로 예비 노드가 다시 읽어서 재개 가능 → 16K GPU에서 >90% 실질 학습 시간이 가능한 이유
- **단, pool이 실제로 성능을 내야 함**: 경로(NFS/RPC, queueing)가 튜닝되지 않으면 checkpoint burst가 프로비저닝된 write 대역폭의 **~16%밖에 못 냄** (Lablup, 504 GPU 운영 분석)
- **실전 구성**: 로컬 NVMe를 **L1 landing zone**(PCIe 속도로 burst 흡수) + NVMe-oF/PFS를 **내구성 있는 L2**(비동기로 drain)

### 6.6 Read Path: GPU를 멈추지 않고 먹이기

**요구사항**: 현재 step이 끝나기 전에 다음 mini-batch가 GPU 메모리에 올라와 있어야 함

$$\text{필요 read 대역폭} \approx (\text{GPU당 samples/s}) \times (\text{bytes/sample}) \times (\text{GPU 수})$$

- 이미지/비디오 파이프라인은 GPU당 수 GB/s에 쉽게 도달

| 실패 모드 | 원인 | 해결 |
|---|---|---|
| ① **Small-file problem** | 수백만 개 작은 파일(이미지, 토큰 shard) → 대역폭이 아니라 **메타데이터 연산이 병목**. 수십억 엔트리의 POSIX namespace 자체가 분산 시스템 문제 | 100 MB–1 GB의 **큰 sequential shard로 묶어서** 순차 read (WebDataset .tar, TFRecord, Parquet) |
| ② **Random shuffling이 캐시를 무력화** | PB급 corpus 전역 random shuffle → 순수 random read | shard 내부에서 approximate/windowed shuffle → 통계적 손해 거의 없이 locality 유지 |
| ③ **CPU 전처리가 너무 느림** | CPU decode/augment가 H100을 못 따라감 | GPU(NVIDIA DALI)나 DPU로 offload, prefetch와 연산을 overlap |

**Disaggregation이 도움 되는 지점**

- 모든 노드가 같은 dataset을 읽음 → N개 로컬 복사본 대신 **pool에 공유 복사본 1개** (수백 PB corpus를 노드마다 복제하는 건 불가능)
- 노드 로컬 NVMe는 dataset의 **복사본(copy)이 아니라 pool의 캐시(cache)** 가 됨 → GDS가 캐시된 블록을 GPU 메모리로 직접 전달

---

## 7. Part III — Memory Disaggregation (CXL)

### 7.1 왜 메모리인가

- DRAM은 **서버 비용의 약 절반**인데, 상당 부분이 stranding되어 못 쓰임 (Azure: 최대 ~25%)
- 16–32 socket 단위로 pooling하면 대부분 회수 가능 (Pond, ASPLOS '23)

### 7.2 CXL (Compute Express Link)

- **PCIe 물리 계층(PHY) 위에 올린 cache-coherent 프로토콜**
- 3개의 하위 프로토콜

| 프로토콜 | 역할 |
|---|---|
| **CXL.io** | 장치 탐색(discovery), 설정(config) — PCIe와 유사 |
| **CXL.cache** | 장치 → 호스트 메모리를 캐시 (device가 host cache에 coherent하게 접근) |
| **CXL.mem** | 호스트 → 장치 메모리 접근 (host가 device 메모리를 자기 메모리처럼 사용) |

- **일반 load/store 명령으로 접근** → 원격 메모리가 block I/O가 아니라 **느린 NUMA 노드**처럼 보임
- 여기서 "remote"는 노드 밖이 아니라, **CPU의 PCIe 슬롯에 꽂힌 카드(CXL memory expander)에 있는 메모리**를 말함 (CXL 1.1 기준). 메모리 용량 한계를 PCIe 카드에 DRAM을 여러 개 꽂아 확장하는 기술
- **세대별 발전**

| 세대 | 기능 |
|---|---|
| CXL 1.1 | Memory expansion (단일 호스트) |
| CXL 2.0 | Switch 기반, **여러 호스트 간 memory pooling** |
| CXL 3.x | Multi-level switching, **memory sharing**, fabric |

```
  Host 1        Host 2        Host 3        GPU node
 (CPU+DRAM)    (CPU+DRAM)    (CPU+DRAM)
      └────────── CXL Switch (2.0 / 3.x) ──────────┘
          Shared Memory Pool (CXL memory expander / memory node)
```

- **장점**: stranding된 DRAM 회수, 호스트마다 과잉 프로비저닝 중단
- **과제**: 로컬 대비 **2–4배 latency** → **NUMA-aware 배치**와 **hot/cold page migration**(자주 쓰는 페이지는 로컬, 덜 쓰는 페이지는 CXL)이 필수

### 7.3 [보충] 메모리 계층 access latency 정리

| 계층 | Latency |
|---|---|
| Register | ns 이하 |
| DRAM | ~100 ns |
| CXL 메모리 | ~200–400 ns |
| RDMA 원격 메모리 | ~1–2 µs |
| Local NVMe | ~10–100 µs |

---

## 8. Part IV — Inference Disaggregation

### 8.1 Prefill / Decode 분리

LLM 추론은 하드웨어 특성이 **정반대인 두 단계**로 이뤄짐.

| 단계 | 특성 | 결정하는 지표 |
|---|---|---|
| **Prefill** (프롬프트 처리) | **Compute-bound**, 큰 GEMM | **TTFT** (Time-To-First-Token) |
| **Decode** (토큰 생성) | **Memory-bandwidth-bound**, 토큰 하나마다 KV cache 전체를 읽음 | **TPOT** (Time-Per-Output-Token) |

- 한 GPU에 같이 두면 prefill 작업이 decode step을 선점(preempt) → 부하가 걸리면 latency SLO가 깨짐 (DistServe OSDI '24, Splitwise ISCA '24)

```
 Prefill Cluster  ──KV transfer──▶  KV Cache Pool/Store  ──KV load──▶  Decode Cluster
 (compute-bound,                    GPU HBM → CPU DRAM → NVMe SSD        (memory-bound,
  연산 최적화 GPU)                   (tiered cache, prefix reuse)          HBM 큰 GPU)
                       KV 블록을 RDMA / NVMe-oF로 이동·재사용
```

- **장점**: 단계별로 GPU 종류, 병렬화 전략, batching 정책을 **독립적으로** 선택 → 같은 SLO에서 goodput 크게 증가
- **KV cache를 storage tier로 취급**: GPU 클러스터의 놀고 있는 CPU DRAM, SSD, NIC를 묶어 disaggregated KV store로 만듦 (**Mooncake Store**, FAST '25)
- **설계 철학: "trade more storage for less computation"** — prefix cache hit이면 **prefill 연산을 통째로 건너뜀**
  - Mooncake: 실제 트레이스에서 SLO 내 유효 요청 처리량 59%–498% 증가
- **새로운 병목**: prefill ↔ decode 노드 간 **KV 전송 대역폭** → 배치(placement)와 스케줄링이 핵심 연구 주제

---

## 9. 역설: Disaggregation과 Rack-Scale Integration의 공존

| Scale-UP 도메인 — **더 강하게 통합** | Scale-OUT 도메인 — **더 강하게 분리** |
|---|---|
| NVLink/NVSwitch가 rack 전체 GPU를 하나의 메모리 도메인으로 묶음 (GB200 NVL72: GPU 72개를 소프트웨어에 하나의 큰 GPU처럼 보여줌) | Dataset, checkpoint, KV cache, embedding index가 pool로 이동 |
| HBM 3–8 TB/s, NVLink 수백 GB/s — 어떤 fabric도 못 실어 나름 | NVMe-oF, PFS, Object store, CXL 메모리로 서비스 |
| Tensor-parallel, Expert-parallel 트래픽은 이 도메인 안에 있어야 함 | Compute 노드는 stateless — 교체·재시작 가능 |
| → **연산과 그 메모리가 더 가까워짐** | → **State가 연산에서 멀어짐** |

> **Architectural principle: bandwidth-dominated는 통합(scale-up), capacity-dominated는 분리(scale-out)**

- 설계 질문은 항상 **"이 자원은 대역폭이 지배적인가, 용량이 지배적인가?"**
  - HBM, NVLink → bandwidth-dominated → **integrate**
  - Dataset, checkpoint, KV cache, embedding → capacity-dominated → **disaggregate**
- 1.4절의 병렬화 예시도 같은 원리: 통신 많은 tensor parallel은 scale-up 안에, 통신 적은 pipeline parallel은 scale-out으로

---

## 10. Trade-off와 실전 설계 고려사항

| Benefits | Costs and Risks |
|---|---|
| **높은 utilization** — stranding 자원 회수 | **Latency tax** — 로컬 PCIe 접근이 네트워크 왕복으로 |
| **독립적 확장** — storage, memory, GPU 따로 | **Fabric이 병목** — 대역폭과 혼잡 제어(congestion control)가 성능을 좌우 |
| **데이터 공유** — PB급 dataset 사본 1개 | **Tail-latency 증폭** — 동기식 학습에서 느린 I/O 몇 개가 모든 GPU를 멈춤 |
| **Stateless compute** — 장애 후 빠른 failover/재스케줄링 | **Failure domain 이동** — storage pool 장애가 클러스터 전체에 영향 |
| **낮은 TCO** — 과잉 프로비저닝 감소, 세대 독립적 교체 | **복잡도** — orchestration, multi-tenant QoS/격리, 보안·암호화 |

**실전 체크리스트**

- **Fabric**: InfiniBand vs RoCE (lossless Ethernet 튜닝 필요) vs NVMe/TCP → latency, 비용, 운영 복잡도의 trade-off
- **QoS**: checkpoint burst(대역폭 많이 씀)와 data loading(latency 민감)이 fabric을 공유하면 **격리가 필수**
- **Caching**: 원격 pool 위에 **로컬 NVMe를 캐시**로 두는 것이 거의 모든 배포에서 실용적 최적해
- **Durability 정책**: storage pool의 replication vs erasure coding 선택이 checkpoint 재시작 시간(**MTTR**)을 직접 결정

---

## 11. 결론 요약

1. AI DC의 근본 긴장: **GPU를 계속 먹이되, 먹이는 자원은 낭비하지 말 것**
2. Monolithic 서버는 GPU : DRAM : SSD 비율을 구매 시점에 고정 → stranding과 과잉 프로비저닝이 불가피
3. Disaggregation은 자원을 **종류별 pool로 재구성하고 fabric 위에서 조립**함
   - **Storage**: NVMe-oF(+~10 µs)와 GDS로 원격 SSD가 로컬처럼 동작 → **실제로 가장 먼저 분리된 자원**
   - **Memory**: CXL이 load/store 단위 원격 메모리를 제공하지만, 2–4배 latency 때문에 **배치(placement) 문제**로 남음
4. **Checkpointing이 disaggregation의 가장 명확한 경제적 근거**
   - 16K GPU에서 MTBF ~3시간, 405B checkpoint ~6.5 TB를 수십 초 안에 써야 함 → 수백 GB/s의 bursty write
   - Young/Daly: 낭비 ≈ √(2δ/M). δ 줄이기(async, multi-level, in-memory, JIT)는 스토리지 문제이며, **클러스터 전체의 ~10% 가치**가 있음
5. **추론 disaggregation**(prefill/decode 분리 + KV cache tiering)도 같은 원리: 연산 대신 스토리지를 씀
6. **통합 규칙: bandwidth-dominated는 integrate, capacity-dominated는 disaggregate**

---

## 12. 용어 정리 (English / 한국어)

| 용어 | 뜻 |
|---|---|
| Disaggregated architecture | 자원을 서버에서 분리해 종류별 pool로 묶고 네트워크로 조립하는 구조 |
| Resource stranding | 한 자원이 바닥나 같은 서버의 다른 자원이 놀게 되는 현상 |
| Monolithic server | 모든 자원이 한 서버에 묶인 전통 구조 |
| DAS / SAN / NAS | 직접 연결 block / 네트워크 block / 네트워크 file 스토리지 |
| NVMe-oF | NVMe 프로토콜을 네트워크(RDMA/TCP/FC) 위로 확장한 것 |
| RDMA / RoCE | CPU 개입 없이 원격 메모리 직접 접근 / RDMA over Converged Ethernet |
| GPUDirect Storage (GDS) | 스토리지 ↔ GPU 메모리 직접 DMA, CPU bounce buffer 제거 |
| DPU | 네트워크·스토리지 프로토콜 처리를 맡는 데이터 처리 장치 (예: BlueField) |
| Bounce buffer | 데이터가 GPU로 가기 전 CPU 메모리에 임시로 거치는 버퍼 |
| Parallel File System (PFS) | 파일을 여러 서버·디스크에 striping해 병렬 접근하는 FS (Lustre, GPFS, WekaFS) |
| MDS / OSS / OST | Lustre의 메타데이터 서버 / 오브젝트 스토리지 서버 / 그 저장 대상 |
| pNFS | 병렬 NFS, 메타데이터와 데이터 경로 분리 |
| DASE | VAST Data의 Disaggregated Shared-Everything 구조 |
| Gang scheduling | 한 job의 모든 프로세스를 동시에 스케줄 |
| Straggler | 혼자 느려서 동기식 job 전체를 지연시키는 노드 |
| Tail latency | 상위 percentile(p99 등) latency |
| MTBF / MTTR | 평균 장애 간격 / 평균 복구 시간 |
| Checkpoint / Snapshot | 학습 state의 주기적 저장본 |
| Young/Daly formula | 최적 checkpoint 간격 T\* ≈ √(2δM) |
| CXL | PCIe PHY 위의 cache-coherent 인터커넥트 (CXL.io / .cache / .mem) |
| Memory pooling | 여러 호스트가 공유 메모리 pool을 나눠 쓰는 것 |
| NUMA | Non-Uniform Memory Access, 위치에 따라 메모리 접근 속도가 다른 구조 |
| Prefill / Decode | 프롬프트 처리 단계(compute-bound) / 토큰 생성 단계(memory-bound) |
| TTFT / TPOT | 첫 토큰까지 시간 / 출력 토큰당 시간 |
| KV cache | Attention의 Key/Value를 저장해 재계산을 피하는 캐시 |
| Goodput | SLO를 만족한 유효 처리량 |
| Scale-up / Scale-out | 노드(rack) 내부 결합 강화 / 노드 수를 늘려 확장 |
| Tensor / Pipeline parallelism | 레이어 내부 연산 분할 / 레이어 묶음 단위 분할 |

---

## 13. 계산 연습

**Q1.** 70B 모델을 Adam mixed-precision으로 학습할 때 전체 checkpoint 크기는? (16 B/param)
> 70 × 10⁹ × 16 B = 1.12 × 10¹² B ≈ **1.12 TB**

**Q2.** Q1의 checkpoint를 20초 안에 쓰려면 필요한 aggregate write 대역폭은?
> 1.12 TB / 20 s = **56 GB/s**

**Q3.** MTBF가 6시간(21,600 s), checkpoint 쓰기 시간이 30 s일 때 최적 간격과 낭비 비율은?
> T\* = √(2 × 30 × 21,600) = √1,296,000 ≈ **1,138 s (약 19분)**
> 낭비 ≈ √(60 / 21,600) = √0.00278 ≈ **5.3%**

**Q4.** Q3에서 δ를 4배(120 s)로 늘리면 낭비 비율은 어떻게 변하나?
> 낭비 ∝ √δ 이므로 √4 = 2배 → 약 **10.5%**

**Q5.** 10만 GPU 클러스터(M ≈ 30분)에서 δ = 60 s일 때 낭비 비율은?
> √(2 × 60 / 1,800) = √0.0667 ≈ **25.8% (≈ 26%)** → 동기식 checkpoint는 확장 불가

---

## 14. 복습 체크리스트

- [ ] 전통 클라우드 DC와 AI DC의 차이를 rack 전력, fabric 수, 실행 모델, 최적화 목표로 설명할 수 있다
- [ ] AI DC의 3개 fabric(scale-up / scale-out / storage)과 각각의 대표 기술을 말할 수 있다
- [ ] AI DC에서 평균 latency가 아니라 tail latency가 설계 목표인 이유를 설명할 수 있다
- [ ] Training과 Inference의 지배 자원·I/O 패턴 차이를 비교할 수 있다
- [ ] Resource stranding을 포함한 monolithic 서버의 5가지 한계를 말할 수 있다
- [ ] Disaggregation이 성립하는 조건(latency budget)과, 스토리지가 먼저·메모리가 나중에 분리된 이유를 설명할 수 있다
- [ ] GPU 자체는 왜 분리하지 않는지 설명할 수 있다
- [ ] DAS / SAN / NAS / NVMe-oF / Object를 semantics와 latency로 구분할 수 있다
- [ ] NVMe-oF가 SCSI 기반 SAN보다 빠른 이유와 transport 3종의 특징을 말할 수 있다
- [ ] Lustre의 MGS/MDS/OSS/OST 역할과 데이터 접근 흐름을 그릴 수 있다
- [ ] GDS의 기존 경로 대비 장점과 DPU offload의 의미를 설명할 수 있다
- [ ] Storage tier 0~3의 용도와 성능 특성을 말할 수 있다
- [ ] Adam mixed-precision의 16 B/param 구성을 설명하고 checkpoint 크기·필요 대역폭을 계산할 수 있다
- [ ] Young/Daly 공식을 유도하고 주어진 δ, M으로 T\*와 낭비 비율을 계산할 수 있다
- [ ] Checkpoint 비용을 줄이는 5가지 기법(async, multi-level, in-memory, JIT, sharded)을 설명할 수 있다
- [ ] Checkpoint가 disaggregated storage의 경제적 근거가 되는 이유(bursty → 통계적 흡수)를 설명할 수 있다
- [ ] Read path의 3가지 실패 모드와 해결책을 말할 수 있다
- [ ] CXL의 3개 하위 프로토콜과 세대별(1.1/2.0/3.x) 기능 차이를 말할 수 있다
- [ ] Prefill과 Decode의 특성 차이, 분리했을 때의 이점, 새로운 병목을 설명할 수 있다
- [ ] "bandwidth-dominated는 integrate, capacity-dominated는 disaggregate" 원칙을 예시와 함께 설명할 수 있다