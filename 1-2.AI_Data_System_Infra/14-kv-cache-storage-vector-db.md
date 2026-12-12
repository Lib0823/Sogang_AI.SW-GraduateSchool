# AIDS-W10. KV Cache Storage & VectorDB and Beyond

> AI 데이터 시스템 및 인프라 (GITF345-01) · 김영재 교수 · 2026.12.12 강의
> 강의자료: 10. KV Cache Storage / 11. VectorDB and Beyond / 12. GPUDirect (시험 범위 외 → 마지막에 간단 정리)

---

## 0. 이번 강의의 큰 흐름

```
LLM 추론 (Prefill / Decode)
   └─ KV cache가 계속 커짐 → GPU HBM 부족 (메모리 문제)
        ├─ 서빙 측 대응: admission control, continuous batching, preemption
        ├─ 모델 측 대응: MoE expert offloading, I/O–연산 overlap
        └─ 스토리지 측 대응: KV 전용 스토리지 (G3.5 tier, NVIDIA CMX + DOCA Memos)

RAG (외부 지식 검색)
   └─ VectorDB = ANN 인덱스 (HNSW가 사실상 표준)
        ├─ HNSW 한계: 전부 DRAM에 있어야 함 → 메모리 부족
        ├─ 해결: SSD를 고려해 설계한 인덱스 (DiskANN), GPU/전용 SoC 가속
        └─ 한계 보완: Knowledge Graph / GraphRAG

공통 결론: "메모리가 부족하다" → 기존 기술(NFS, local SSD, FS, index DB)을
           고속 인터커넥트로 조합해서 AI 전용 데이터 계층을 새로 만드는 중
```

---

# PART A. KV Cache Storage (강의자료 10)

## 1. Transformer Self-Attention과 KV Cache 복습

### 1.1 Q, K, V

- 입력 토큰 각각에 학습된 가중치 행렬 $W_Q, W_K, W_V$를 곱해서 세 벡터를 만듦
  - **Q (Query)**: "내가 찾는 것"
  - **K (Key)**: "나는 무엇인가"
  - **V (Value)**: "내가 담고 있는 내용"
- 시스템 관점에서는 Q/K/V가 의미적으로 무엇인지는 크게 중요하지 않음. **K, V가 저장해야 하는 데이터**라는 점이 중요함

### 1.2 Attention 식

$$
\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d}}\right) V
$$

| 구성 요소 | 의미 |
|---|---|
| $QK^T$ | 모든 토큰 쌍의 유사도 점수 ("토큰 j가 토큰 i에 얼마나 관련 있나") |
| $\sqrt{d}$로 나눔 | 차원 d가 크면 내적 값이 너무 커져서 softmax가 한쪽으로 쏠림 → 스케일 조정 |
| softmax | 점수를 확률 분포로 바꿈 (가중치 합 = 1) |
| $\times V$ | Value 벡터들의 가중합 → 시퀀스 전체를 섞은 출력 |

- **Multi-head**: 레이어마다 서로 다른 $(W_Q, W_K, W_V)$ 세트 H개를 병렬로 돌림
- **레이어 반복**: 최신 LLM은 attention을 32~80번(레이어 수만큼) 수행하고, **레이어마다 자기 KV를 가짐**

### 1.3 왜 K, V만 캐시하나

- **Q는 매 스텝 새로 계산**(새 토큰의 Q만 필요)하지만, **K와 V는 과거 토큰에만 의존** → 한 번 계산하면 변하지 않음
- 그래서 과거 토큰의 K, V를 저장해 두고 재사용함 → 이것이 **KV cache**
- KV cache가 없으면 매 스텝마다 모든 이전 토큰을 다시 계산해야 함 (O(N²) 재계산)

---

## 2. 추론 2단계: Prefill vs Decode

### 2.1 Prefill

- 사용자 프롬프트 전체를 **한 번에** 처리하는 단계
- 모든 입력 토큰의 Q/K/V를 병렬로 계산 → 토큰 간 attention 계산 → 모든 레이어(예: 48개)를 통과 → **첫 출력 토큰** 생성
  - 예: "What is the capital of France?" → 첫 토큰 "Paris"
- 입력 토큰 전부의 K, V가 KV cache에 기록됨

| 특성 | 내용 |
|---|---|
| Compute-heavy | 모든 토큰 × 모든 레이어를 한 번에 → GPU 병렬성을 최대로 씀. 추론 중 FLOP이 가장 많은 구간 |
| 요청당 1회 | 새 프롬프트가 올 때 딱 한 번 실행. 결과 = 첫 토큰 + 프롬프트 전체의 KV cache |
| KV cache 채움 | 크기 = $2 \times L \times H_{kv} \times d \times T_{prompt} \times \text{dtype}$, 프롬프트 길이에 선형 비례 |
| Latency = **TTFT** | Time To First Token. 프롬프트가 길수록 사용자가 첫 출력까지 오래 기다림 |

### 2.2 Decode

- 출력 토큰을 **하나씩** 생성하는 단계 (auto-regressive)
- 각 스텝: 새 토큰 하나에 대해서만 Q/K/V 계산 → 그 K, V를 캐시에 **append** → 캐시된 모든 K, V로 다음 토큰 예측
- KV cache는 스텝마다 (K, V) 한 쌍씩 증가
  - $T_{prompt} + N$ 스텝 후: KV 크기 $\propto (T_{prompt} + N) \times L$
  - 1M 토큰 컨텍스트면 **요청 하나에 수십~수백 GB**

| 특성 | 내용 |
|---|---|
| Memory-bound | 읽기가 지배적 |
| Sequential | 한 번에 한 토큰 |
| Cache-heavy | 매 스텝 캐시 전체를 읽음, 재계산하지 않음 |
| Read-mostly | 캐시는 커지기만 함 (수정 없음) |

### 2.3 왜 Prefill은 compute-bound, Decode는 memory-bound인가

| 구분 | Prefill | Decode |
|---|---|---|
| 연산 형태 | **GEMM** (행렬 × 행렬) | **GEMV** (행렬 × 벡터) |
| 이유 | 토큰들 간의 관계를 한꺼번에 계산 | 새 토큰 하나(벡터)만 생성 |
| 병목 | 연산량 → 강력한 GPU 연산력 필요 | 연산량은 적고, 가중치 + KV cache를 **계속 메모리에 유지하고 읽어야** 함 |
| 분류 | **Compute-bound** | **Memory-bound** |

- GEMV는 읽어온 데이터 1바이트당 연산이 적음(arithmetic intensity 낮음) → 연산 유닛이 놀고 메모리 대역폭이 병목이 됨

---

## 3. LLM 서빙 스케줄링: Admission Control, Continuous Batching, Preemption

### 3.1 두 가지 제어 기법

- **Admission control**: 새 요청을 지금 받아들일지(GPU 메모리에 KV를 올릴 수 있는지) 결정
- **Continuous batching**: 배치를 고정하지 않고, 끝난 요청 자리에 대기 중인 요청을 바로 끼워 넣음
  - 예: batch size = 8이면 동시에 최대 8개 요청까지 들어갈 수 있음
  - 요청 하나가 끝나면(EOS) 다음 요청을 뒤에서 dispatch해서 밀어 넣음 → GPU를 쉬지 않게 함

### 3.2 Prefill/Decode가 섞일 때의 문제

- 시간에 따라 보면 어떤 요청은 prefill 중, 어떤 요청은 decode 중임
- **Compute-bound 스텝과 memory-bound 스텝이 한 GPU에서 섞이면** 서로 간섭함 → GPU 입장에서 비효율
  - (이 문제 때문에 W07/W08에서 본 것처럼 prefill 노드와 decode 노드를 분리하는 disaggregation이 나옴)

### 3.3 메모리가 꽉 차면: Preemption

- Continuous batching을 계속하다 보면 KV cache용 메모리 블록을 다 써버리는 순간이 옴 (예: 블록 26개를 모두 사용)
  - Decode는 매 스텝 KV가 늘어나기 때문에, 받아들일 때는 괜찮았던 요청들도 진행하면서 메모리가 터질 수 있음
- 이때 실행 중인 요청 일부를 **죽여서(preempt) 메모리를 free**시킴
- **누구를 죽이나**: 명확한 최적 알고리즘은 없음. vLLM 등은 보통 **가장 마지막에 들어온 요청**을 먼저 죽임 (먼저 온 요청을 먼저 끝내기 위함, FCFS 우선순위의 역순)
- **얼마나 죽이나**: 죽였을 때 확보되는 메모리 양과 지금 필요한 메모리 양의 균형을 맞추는 것이 가장 좋음
  - 너무 많이 죽이면 → 처리량 손실, 재계산 낭비
  - 너무 적게 죽이면 → 곧 다시 터짐
- 죽인 요청의 처리 방식 (보충)
  - **Recompute**: KV를 버리고 나중에 prefill부터 다시 함 (KV는 재계산 가능한 데이터이므로 가능)
  - **Swap**: KV를 CPU 메모리/스토리지로 내렸다가 다시 올림 → 이것이 KV offloading/KV 스토리지로 이어짐

### 3.4 결론: 메모리가 핵심 이슈

- 메모리가 작으면 동시에 처리할 수 있는 요청이 1~2개밖에 안 됨 → 처리량(throughput) 급감
- 즉, **LLM 서빙 성능 = GPU 메모리에 KV cache를 얼마나 담을 수 있느냐**의 문제

---

## 4. KV Cache 크기 계산 (계산 문제 대비)

### 4.1 토큰당 KV 크기

$$
\text{Per-token KV size} = 2 \times L \times H_{kv} \times d \times \text{dtype\_bytes}
$$

- 2 = K와 V 두 개
- L = 레이어 수, $H_{kv}$ = KV head 수 (GQA 사용 시 query head보다 적음), d = head dimension
- dtype = BF16이면 2 bytes

### 4.2 예시 (BF16)

| Model | Layers | KV heads | head dim | 토큰당 KV | KV @128K | KV @1M | 모델 가중치 |
|---|---|---|---|---|---|---|---|
| Llama-3-8B | 32 | 8 | 128 | 128 KiB | 16 GiB | 128 GiB | ≈ 16 GB |
| Llama-3-70B | 80 | 8 | 128 | 320 KiB | 40 GiB | 320 GiB | ≈ 140 GB |
| Llama-3.1-405B | 126 | 8 | 128 | 504 KiB | 63 GiB | 504 GiB | ≈ 810 GB |

**검산 (Llama-3-8B)**
- $2 \times 32 \times 8 \times 128 \times 2 = 131{,}072$ B $= 128$ KiB/토큰
- $128\text{ KiB} \times 128\text{K} = 128 \times 2^{10} \times 128 \times 2^{10} = 2^{34}$ B $= 16$ GiB

**Llama-2-7B (GQA 없음, hidden=4096) 예시** — 11강에서 사용
- 식: $\text{bytes} = \text{batch} \times \text{seq\_len} \times 2 \times n_{layers} \times \text{hidden} \times 2\text{B}$
- 토큰당: $32 \times 4096 \times 2 \times 2 = 524{,}288$ B $= 512$ KB

### 4.3 GPU HBM과 비교

- 405B, 1M 토큰의 KV = 504 GiB
- A100(80GB), H100(80GB), H200(141GB), B200(192GB) → **어느 GPU도 사용자 한 명분 KV조차 못 담음**
- 결론: 긴 컨텍스트에서는 모델 가중치 + KV cache가 GPU HBM 용량을 크게 초과함 → PagedAttention(메모리 단편화 해결)만으로는 부족하고 **새로운 스토리지 tier가 필요**함

---

## 5. Agentic 시대: KV Cache가 새 병목이 됨

### 5.1 Agentic shift

- **response → result**: 반복적 추론, 다단계 계획
- **더 긴 세션, 더 많은 토큰**: 최신 모델은 1M+ 컨텍스트(Llama 4 Scout는 10M), 에이전트 세션 하나가 100K~500K 토큰 소비, 멀티턴은 세션 간 메모리가 필요
- **KV cache = 영속적인 작업 메모리(persistent working memory)**: KV cache가 transformer의 상태(state)를 **저장·공유 가능한 데이터 객체**로 바꿈

### 5.2 KV cache 재사용이 핵심

- 추론 컨텍스트는 **크고, 불변(immutable)이며, 재계산 가능(re-computable)**함
- 재사용하면 TTFT(latency)와 throughput 모두 좋아짐
- 시스템 메모리는 한계가 있음: LLaMA-65B + A100×4는 KV를 약 **13.9 GiB/s**로 생성 → 남은 HBM을 수십 초 만에 소진
- 기존 스토리지를 단순 확장하면 비용·전력만 늘고, POSIX semantics·메타데이터 오버헤드·CPU 중심 스택이 KV에는 가치 없는 latency만 추가함

### 5.3 실제 효과 사례

| 시스템 | 효과 |
|---|---|
| AttentionStore | TTFT 88% 감소, prefill throughput 8.2×, 전체 비용 56% 감소 |
| LMCache + vLLM | 최대 15× throughput (Google GKE, CoreWeave, Cohere에서 사용) |
| VAST × NVIDIA | TTFT 65초 → 3초 (20×), GPU 시간 약 90% 절약 |

> **결론**: KV cache 관리는 시스템 병목이 됐고, HBM을 더 사는 것이 아니라 **스토리지 스택을 다시 설계**해야 해결됨

---

## 6. 모델 관점: MoE Offloading과 이기종 디바이스 컴퓨팅

### 6.1 Dense 모델 vs MoE(Mixture of Experts) 모델

- **Dense 모델**: 추론 시 모든 파라미터를 사용 → 가중치 전부가 GPU에 올라가 있어야 함
- **MoE 모델**: 레이어마다 여러 expert 중 일부만 활성화됨 → 최근 추세(예: DeepSeek)
  - DeepSeek MoE 모델은 약 400GB가 필요 → GPU 하나에 안 들어감. 그래도 돌리고 싶음
- **Expert offloading**: expert 전체를 GPU에 올리지 않고, CPU 메모리/SSD에 두었다가 **필요할 때마다 해당 expert만 당겨오는** 연구가 많음

### 6.2 I/O와 연산의 overlap

- expert/가중치/KV를 가져오는 I/O 시간과 GPU 계산 시간을 **최대한 겹쳐서(overlap)** 돌리는 것이 핵심
  - 예: 레이어 i를 계산하는 동안 레이어 i+1에 필요한 expert를 미리 prefetch
- CPU, GPU, SSD 같은 **이기종 디바이스를 함께 써서 best-effort로 돌리는** 연구들이 진행 중임

### 6.3 두 가지 시나리오

| 시나리오 | 가정 | 문제 | 대응 |
|---|---|---|---|
| 1 | 모델 가중치 자체가 GPU에 안 들어감 | 가중치 offloading 필요 | MoE expert offloading, 레이어 단위 offloading (DeepSpeed, FlexGen) |
| 2 | 모델 가중치는 이미 GPU에 다 올라와 있음 | 남은 공간에 요청이 오면 KV cache로 변환되어 쌓임 → 결국 터짐 | 실행 중인 요청을 하나씩 죽여 메모리 free (preemption) 또는 KV를 하위 계층으로 offload |

---

## 7. 기존 스토리지의 한계

### 7.1 범용 스토리지 vs KV cache 특성

| 구분 | 범용 스토리지 (POSIX 파일시스템) | KV cache |
|---|---|---|
| 설계 목표 | 작은 R/W, 큰 R/W 모두 잘 되게 | 큰 블록 I/O 위주 (> 1 MB 가정) |
| 데이터 변경 | Mutable, 유연한 I/O | **Immutable** (write-once, read-many). 한 번 쓰면 업데이트할 일이 없음 |
| 일관성 | 강한 일관성(strong consistency) | 필요 없음 |
| 메타데이터 | 무거움 (디렉터리, inode, 권한 등) | 최소 (**prefix hash가 곧 key**) |
| 데이터 손실 | 허용 안 됨 → 저널링, 복제 | **Recomputable**: 없어져도 다시 계산하면 됨 |

- 범용 스토리지는 데이터 손실 방지(data loss)와 메타데이터 일관성(metadata consistency)을 지키기 위한 소프트웨어 오버헤드가 큼 → KV에는 불필요한 비용
- 핵심 아이디어: **가볍게(lightweight) KV 블록을 그냥 저장하고, 그냥 읽을 수 있게 하자**

### 7.2 Block-level I/O trace 분석 (Ren et al., CHEOPS '25)

DeepSpeed, FlexGen이 LLM 모델과 KV cache를 NVMe SSD로 offload할 때의 I/O를 측정 (SSD 기준 5.3 GiB/s)

| # | 발견 | 의미 |
|---|---|---|
| 1 | **128 KiB 요청이 지배적** | 벤더 백서의 ">1 MB" 가정보다 훨씬 작음. 프레임워크에 block size를 조절할 옵션 자체가 없음 |
| 2 | **Read ≫ Write** (KV offload) | 평균 read 2.0 GiB/s vs write 11 MiB/s (약 180배) → KV는 **read-mostly** 워크로드 |
| 3 | 모델 가중치는 **시작 시에만 write** | 한 번 쓰고 반복해서 읽음 → "immutable" 특성의 실증 근거 |
| 4 | **SSD가 포화되지 않음** | DeepSpeed 4.9 GiB/s, FlexGen 2.6 GiB/s < 5.3 GiB/s → 병목은 디바이스가 아니라 **소프트웨어 스택** |

### 7.3 소프트웨어 스택이 디바이스를 못 살림

- 동기식 POSIX 텐서 전송은 NVMe 경로를 제대로 못 씀
- 비동기 **libaio**로 바꾸면 대역폭이 최대 **5.5×** 향상
- 그래도 libaio조차 fio(디바이스 한계 측정 도구)보다 낮음 → 병목은 **end-to-end 소프트웨어 스택 전체**
- → 비동기, DPU로 offload된 KV 전용 데이터 플레인(DOCA Memos)이 필요하다는 동기가 됨

---

## 8. KV-Native Architecture: 새로운 Context Memory Hierarchy

### 8.1 스토리지 계층 관점에서 본 KV cache

- 기존 스토리지 계층: volatile(휘발성: 레지스터, 캐시, DRAM) → persistent(비휘발성: SSD, HDD, 네트워크 스토리지)
- 각 요청(input/output 토큰)은 결국 **KV cache**로 바뀌고, 이 KV cache를 계층 어디에 둘지가 문제가 됨

### 8.2 G1 ~ G4 + G3.5 (NVIDIA가 정리)

| Tier | 위치 | 용도 |
|---|---|---|
| **G1** | GPU HBM | Active KV (지금 계산에 쓰는 것) |
| **G2** | 로컬 시스템 메모리 (CPU DRAM) | Staging / spillover KV |
| **G3** | 로컬 스토리지 (NVMe) | Warm KV 재사용 |
| **G3.5** | **CMX (Ethernet-attached flash, BlueField-4 fronted)** | **KV 전용**. 로컬 NVMe급 속도 + pod 단위 공유 |
| **G4** | 데이터센터 네트워크 스토리지 | Cold / 공유 KV |

- **왜 G3.5가 필요한가**: G4는 G3에 비해 너무 느림. 그 사이를 메워 줄 KV 전용 tier를 만들자는 것

### 8.3 왜 노드 로컬 SSD(G3)만으로는 안 되나

- 내 질문으로 만들어진 KV cache를 노드 A의 로컬 SSD에 저장했는데, 다음 요청이 노드 B로 라우팅되면 **노드 B에서는 그 KV가 안 보임** → 재사용 불가
- 그래서 여러 노드가 공유할 수 있는 **remote storage**가 필요함
- 그런데 새로운 기술이 아님: NFS, 노드 로컬 SSD, 파일시스템, 인덱스 데이터베이스 → **이미 있는 기술들을 조합해서 고속 인터커넥트(RDMA)로 연결**한 것임

### 8.4 학계 시스템과 비교

| 시스템 | Tier 1 | Tier 2 | Tier 3 | Tier 4 | 범위 |
|---|---|---|---|---|---|
| LMCache | GPU HBM | CPU DRAM (pinned) | Local NVMe (GDS) | Redis / Mooncake / InfiniStore | 단일 노드 → 클러스터 |
| Mooncake | GPU HBM | CPU DRAM | SSD + NIC pool (RDMA) | KVCache.Store, 클러스터 간 | 클러스터 / GPU pool |
| AttentionStore | HBM | Host DRAM | Local SSD | — | 단일 노드 |
| **NVIDIA CMX** | G1: HBM | G2: 시스템 메모리 | G3 로컬 NVMe + **G3.5 CMX** | G4: 네트워크 스토리지 | Pod 단위 (BF-4 + RDMA) |

**CMX의 새로운 점**
1. **DPU-fronted** (CPU가 아니라 DPU가 앞단을 처리)
2. **RDMA로 pod 공유** (노드 로컬이 아님)
3. **KV 전용 데이터 경로**, POSIX 오버헤드 없음

> 학계 시스템들도 같은 계층 구조에 소프트웨어로 도달했음. CMX는 그 계층을 **DPU·스위치·SSD가 협조하는 하드웨어 스택 위로 옮긴 것**

### 8.5 ICMS → CMX: 새로운 스토리지 클래스의 등장

| 시기 | 사건 |
|---|---|
| 2024~2025 | 1M+ 컨텍스트 + agentic 워크플로우로 KV가 지배적 메모리 부하가 됨. LMCache, Mooncake, AttentionStore 등 소프트웨어 tiered KV cache 제안 |
| 2026.01 CES | **ICMS** (Inference Context Management Storage) 발표. BlueField-4 DPU 기반. "TTFT 20× 향상" |
| 2026.03 GTC | **CMX** (Context Memory)로 이름 변경 — 이름에서 "storage"를 뺌. 14+ 스토리지 벤더, 8+ 클라우드 채택 |

**CMX를 가능하게 한 3가지 힘**
1. **수요**: 컨텍스트 윈도우 18개월 만에 32K → 1M. KV가 "GPU 내부 세부사항"에서 "주요 워크로드 데이터 클래스"가 됨
2. **하드웨어**: BlueField-3(16코어)로는 KV 플레인을 칩에 올릴 여유가 없었음 → BlueField-4(64코어 Grace 기반, ConnectX-9 800 Gb/s)
3. **생태계**: NIXL, DOCA Memos, Dynamo를 공개 → vLLM/SGLang/LMCache와 통합. 명목상 하드웨어 독립, 실제로는 NVIDIA 최적화 (소프트웨어로 lock-in)

### 8.6 CMX (Context Memory Storage Platform)

- **AI-native 컨텍스트 스토리지 tier**: GPU 간 공유 → pod 단위 컨텍스트 재사용. GPU 메모리, 로컬 NVMe, 네트워크 스토리지를 **보완**함
- 성능(NVIDIA 주장): token throughput 최대 5×, 전력 효율 최대 4~5× (비교 기준인 CPU 기반 스토리지 구성은 비공개)
- 통합 스택: **BlueField-4 + Spectrum-X Ethernet + DOCA + Dynamo**
- 기존 소프트웨어 스펙을 다 버리고, **KV-native 아키텍처의 새 스토리지**를 만들어 관리하자는 제안

---

## 9. DOCA Memos & CMX Co-Design

### 9.1 DOCA

- **DOCA : BlueField DPU = CUDA : GPU** (DPU용 프로그래밍 추상화)
- DOCA 3.0 for Storage: 분리·가상화된 대규모 스토리지, BlueField-4 하드웨어 가속 데이터 경로, 보안·격리된 고성능 접근, 단순한 운영

### 9.2 BlueField-3 → BlueField-4

| 항목 | BlueField-3 | BlueField-4 | 변화 |
|---|---|---|---|
| CPU | 16-core ARM Cortex-A78 | 64-core NVIDIA Grace 기반 | 연산 ≈ 6× |
| NIC | ConnectX-7 (400 Gb/s) | ConnectX-9 (800 Gb/s) | 대역폭 2× |
| 메모리 대역폭 | 1× | 3× | 3× |
| GPU 스토리지 접근 | 1× | 2× | 2× |
| 역할 | 네트워킹/보안 가속 | **완전한 스토리지 컨트롤러 + KV 플레인** | 새로운 카테고리 |

- 6× 연산 여유 덕분에 DOCA Memos가 **hash lookup, key routing, 무결성 검사, batching을 DPU 안에서** 수행 → 호스트 CPU를 완전히 우회

### 9.3 DOCA Memos

- KV cache 데이터 이동·공유용 SDK
- 컴퓨트 노드와 context-memory(스토리지) 노드 양쪽의 BlueField에서 동작
- KV cache 추론 전용, **key-value API로 컨텍스트를 AI 연산에 직접 노출**
- 개발자는 "소프트웨어 API(key-value)로 개발하면 된다" 정도로 이해하면 됨

**구성 (Disaggregated KV plane)**
- **Compute Node**: Host = Dynamo / NIXL (추론 스택), DOCA KV API / DPU = DOCA SDK, DOCA Memos
- **Storage Node (CMX)**: BlueField 스토리지 컨트롤러, DOCA Memos (원격 KV store), KV 저장·서빙
- **Datapath**: Host → KV 요청 → DPU가 KV lookup/전송 → DPU ↔ DPU (RDMA / NVMe-oF)
- 스토리지 매체(CMX NVMe)와 스토리지 로직(BF-4 DPU)이 RDMA fabric 양쪽에 분리되어 있음

### 9.4 KV block의 5가지 특성 → POSIX를 걷어낼 수 있는 이유 (중요)

| 특성 | 의미 | 덕분에 없앨 수 있는 것 |
|---|---|---|
| **Prefix-shareable** | 같은 system prompt → 같은 prefix KV | 자연스러운 블록 중복 제거(dedup) |
| **Immutable** | Write-once | WAL/저널링, lock 경합 |
| **Recomputable** | 잃어버려도 다시 계산 가능 | 복제(replication), parity |
| **Large-block** | 1 MB+ 청크로 batch/coalesce | 작은 I/O 오버헤드 |
| **Hash-addressable** | prefix hash가 곧 key | 디렉터리, 경로 변환 |

→ 5가지가 함께 있으니 POSIX 대부분을 걷어내고 **"key → bytes"의 얇고 빠른 경로**(read-heavy 재사용에 최적화)만 남길 수 있음

### 9.5 BlueField-4의 3가지 역할

| 위치 | 역할 |
|---|---|
| **Compute node (호스트 쪽 DPU)** | KV API endpoint. NIXL로 추론 엔진 요청을 라우팅, 최적 전송 방식(UCX / RDMA / GDS) 선택 |
| **Network fabric (Spectrum-X)** | RoCE 기반 RDMA fabric. adaptive routing, 혼잡 제어, 고부하에서도 lossless |
| **CMX storage node (스토리지 DPU)** | KV target. **Hash → SSD LBA 매핑**, 무결성·암호화·GC, RDMA로 read 응답 |

### 9.6 네트워크 연결 KV cache ≈ 로컬 NVMe 속도

- RDMA(RoCE): TCP보다 latency 10× 낮음
- Spectrum-X: AI 튜닝 라우팅, 낮은 jitter
- BlueField-4: 800 Gb/s ≈ 노드당 100 GB/s
- 측정: VAST + 200 GbE 거의 포화 시 TTFT 65초 → 3초, GPU 시간 약 90% 절약

### 9.7 CMX 스토리지 랙

- JBOF(Just-a-Bunch-of-Flash), 액체 냉각 E3.S NVMe SSD
- CMX 노드당 BlueField-4 약 4개, BlueField-4당 컨텍스트 메모리 약 150 TB
- Spectrum-X CPO 스위치
- **열린 문제**: TTL/eviction 정책, 멀티테넌트 격리, 일시적 데이터의 GC, 장애 시 semantics(복제 vs 재계산)

### 9.8 호스트 애플리케이션 통합 시 설계 원칙

| 항목 | 설계 |
|---|---|
| Key | ≤ 128 bit, prefix hash 기반 (content-addressable) |
| Metadata | KV별 메타데이터 없음, KV 블록 수는 사실상 무제한 |
| Access | `exists()` 호출 회피 → 바로 `Retrieve()` (2 RTT → **1 RTT**) |
| Failure | Retrieve miss → 다음 tier 검색 또는 재계산 |
| Memory | huge page 사용 → 페이지 변환 오버헤드 최소화 |
| Workload | 컨텍스트 "hole" 계산 지원 (perforated KV reuse), 공유 스토리지를 쓰도록 라우팅 수정 |

### 9.9 Pod 단위 전체 구조와 NIXL

- **KV Manager** (Dynamo / LMCache): NIXL 기반 KV 접근, 128-bit key, 호스트 메타데이터 최소화
- **KV Tiering**: GPU HBM → Host → Local SSD → **CMX** → Network. DOCA Memos = 공유 KV 계층
- **Future work**: partial KV retrieval, eviction/offload 정책, KV-aware 스케줄링
- **NIXL (NVIDIA Inference Xfer Library)**
  - 벤더 중립적 AI 추론용 데이터 이동 라이브러리
  - GPU 메모리, CPU 메모리, NVMe(GDS), S3/Azure Blob을 **하나의 API**로 (backend는 plug-in)
  - Dynamo, TensorRT-LLM, vLLM, SGLang, LMCache, Ray에 통합. 오픈소스

---

## 10. Part A 요약

1. **KV cache = LLM 추론의 작업 메모리**. Prefill이 만들고 decode가 재사용(O(N²) 재계산 회피). 1M+ 컨텍스트에서는 서빙 중 가장 크고 성능에 중요한 데이터
2. **기존 스토리지는 KV용으로 설계되지 않음**. 128 KiB 요청 단위, 범용 POSIX 스택 어디도 KV에 최적화되지 않음 → 병목은 디바이스가 아니라 소프트웨어
3. **CMX = 새로운 G3.5 tier**. BlueField-4 + DOCA Memos + Spectrum-X RDMA + NIXL → pod 공유, 로컬 NVMe급, agentic 추론용
4. **단일 제품이 아니라 HW-SW co-design**. 학계(LMCache, Mooncake, AttentionStore)는 소프트웨어로 같은 계층에 도달, CMX는 그걸 pod 규모 하드웨어 스택으로 옮김

---

# PART B. VectorDB and Beyond (강의자료 11)

## 1. RAG (Retrieval-Augmented Generation)

### 1.1 LLM 단독 추론의 한계

- **모델 크기 증가**: GPT-1 117M → GPT-2 1.5B → GPT-3 175B → GPT-4 (추정 1.8T). 하지만 가중치 안 지식은 학습이 끝난 시점에 **고정(frozen)**
- **Knowledge cutoff**: 학습 데이터 시점 이후는 모름
- **Hallucination**: 유창하고 자신 있게 틀린 답을 냄. 모델에게 "출처" 개념이 없음
- 두 문제 모두 특정 모델의 버그가 아니라 **지식을 가중치로만 저장하기 때문**에 생김
- **재학습은 해결책이 아님**: 100B+ 모델 재학습에 갱신마다 수백만 GPU-hour. fine-tuning으로도 출처 제시나 지식 삭제가 불가능

### 1.2 RAG의 아이디어

- 모델은 고정하고, **추론 시점에 외부 지식을 검색해서 프롬프트에 넣음**
- 지식을 가중치에서 검색 시스템으로 옮김 → **VectorDB가 서빙 스택의 1급 구성 요소**가 됨
- 예: "Milvus 인덱스 종류는?" → 검색 없이: 옛날 가중치로 "158개" (틀림) / 검색 후: 최신 문서 기반 "11개"

### 1.3 RAG 파이프라인

| 경로 | 동작 | 빈도 |
|---|---|---|
| **Offline indexing** | 문서 → chunk로 분할 → 각 chunk를 embedding 벡터로 → ANN 인덱스에 삽입 (= DB를 미리 구축) | 문서당 1회 |
| **Online retrieval** | 질의를 같은 embedding 모델로 벡터화 → VectorDB에서 k개 최근접 chunk 반환 → 질의와 이어 붙여 프롬프트 구성 → LLM | 요청마다 |

- **서로 다른 두 시스템**: LLM = compute-bound GPU 워크로드 / VectorDB = **memory·I/O-bound 검색 워크로드**. RAG는 매 요청마다 둘을 결합함

### 1.4 RAG의 이점

| 이점 | 내용 |
|---|---|
| 최신 지식 | 지식 갱신 = 재인덱싱(분 단위), 재학습(주 단위)이 아님 |
| 근거 있는 답변 | 실제 문서를 조건으로 생성 → hallucination 감소, chunk id로 출처 제시 가능 |
| 도메인 적응 | fine-tuning 없이 사내 매뉴얼·코드·계약서 주입. 인덱스만 바꿔 여러 도메인 서빙 |
| 데이터 보안 | 민감 문서가 가중치에 들어가지 않음. 검색 시점에 tenant/사용자별 접근 제어 |

> RAG 시스템에서 **답변 품질의 상한 = 검색 recall**, **TTFT의 하한 = 검색 latency**

### 1.5 RAG의 비용: 프롬프트가 길어지고 KV cache가 커짐

- 검색된 chunk를 질의 앞에 붙이므로 **prefill 입력이 매우 길어짐** → KV cache가 커질 수밖에 없음
- **예제 (Llama-2-7B)**
  - 토큰당 KV = 512 KB (4.2절)
  - top-5 chunk × 800 토큰 ≈ 4K 토큰 → 요청당 KV 약 **2 GB**
  - batch 32면 **64 GB** → 80 GB GPU의 대부분을 사용자 질문이 아니라 검색된 컨텍스트에 씀
  - 4K 토큰 prefill이 첫 토큰도 늦춤 → top-k, chunk 크기 선택은 **메모리·latency 결정**이기도 함
- RAG는 재학습 비용을 요청별 메모리·prefill 비용으로 바꾼 것 → 그래서 **KV cache offloading/재사용이 VectorDB 옆에 위치**함 (Part A와 연결)

---

## 2. Vector Database

### 2.1 개요

- **저장 내용**: 레코드 = (id, vector[d], payload). payload = 메타데이터(출처, tenant, 시각) + 보통 chunk 원문
  - 텍스트 embedding은 384~3072 차원의 dense float 배열
- **기능**: top-k 유사도 질의 (query 벡터와 가장 가까운 k개), 메타데이터 필터, 키워드(sparse) 검색과 결합
- **대표 제품**
  - **FAISS** (Meta): ANN 인덱스 라이브러리, in-process, GPU 지원
  - **Milvus**(Zilliz), **Qdrant**, **Weaviate**: 완전한 DB (영속성, 샤딩, 필터링, 복제)
  - **pgvector**: PostgreSQL 안의 ANN
  - (참고) Elasticsearch/OpenSearch도 `dense_vector` 필드로 HNSW 기반 kNN 검색을 지원함 (Lucene HNSW)
- 모든 VectorDB의 기반 = **ANN 인덱스**: recall을 조금 포기하고 정확 검색보다 수십~수천 배 빠르게 응답. in-memory 인덱스 중에서는 **HNSW가 가장 빠름**

### 2.2 거리 척도

| 척도 | 정의 | 쌍당 비용 | 사용처 |
|---|---|---|---|
| **Cosine similarity** | $\cos\theta = \frac{a \cdot b}{\lVert a \rVert \lVert b \rVert}$ | d 곱셈 + norm 2개 | 텍스트 embedding 기본 (크기는 의미 없음) |
| **Inner product (IP)** | $a \cdot b = \sum a_i b_i$ | d FMA | 길이 1로 정규화된 벡터 — 가장 저렴, cosine과 동일 |
| **Euclidean (L2)** | $\lVert a-b \rVert^2 = \sum (a_i - b_i)^2$ | d 뺄셈 + 제곱 | 이미지/센서처럼 크기가 의미 있는 경우 |
| **Hamming** | popcount(a XOR b) | d/64 XOR + popcount | 이진/해시 코드 (fp32 대비 32배 작음) |

- **단위 벡터라면 cosine, IP, L2의 순위는 동일함**
  - 이유: $\lVert a-b \rVert^2 = \lVert a \rVert^2 + \lVert b \rVert^2 - 2a\cdot b = 2 - 2\cos\theta$
- **주의**: 척도는 인덱스 빌드 시점에 정함. L2로 만든 HNSW 그래프는 재인덱싱 없이 cosine으로 질의할 수 없음

### 2.3 차원과 크기

- 대표 차원: 384 (MiniLM), 768 (BERT-base), 1024 (BGE-large), 1536/3072 (OpenAI text-embedding-3)
- 1536-d fp32 벡터 1개 = 1536 × 4 B = **6 KB** → 1억 chunk = **614 GB** (인덱스 구조 제외, 순수 벡터만)
- fp16 또는 SQ8(8-bit scalar quantization)로 줄여도 recall 손실 작음. PQ는 30~60배 더 압축

### 2.4 왜 정확한 k-NN은 확장이 안 되나

- Brute force = 질의당 O(N·d): 1억 × 1536 ≈ 1.5×10¹¹ FLOPs → CPU 코어 하나로 수 초, GPU로도 수십 ms
- **차원의 저주**: 약 20차원 이상이면 거리 값들이 서로 비슷해짐(concentration) → KD-tree, R-tree 같은 공간 분할 트리가 결국 선형 스캔으로 퇴화
- 그래서 **근사 검색(ANN)**: recall 100% 미만을 받아들이고 sub-ms 응답을 얻음

$$
\text{Recall@}k = \frac{|\text{반환된 결과} \cap \text{실제 k-NN}|}{k}
$$

- 예: 실제 top-10 중 반환된 10개에 8개가 들어 있으면 Recall@10 = 0.8

### 2.5 ANN 인덱스 계열: Partition, Compress, Connect

| 인덱스 | 핵심 아이디어 | 질의 비용 | 메모리 | Recall | 적합한 곳 |
|---|---|---|---|---|---|
| **Flat** (brute force) | 모든 벡터와 일일이 비교 | O(N·d) | N·d·4 B | 100% | 100만 개 미만, GPU re-ranking |
| **IVF** (inverted file) | k-means로 nlist개 cell로 나누고, 가장 가까운 nprobe개 cell만 스캔 | O(nprobe·N/nlist·d) | N·d·4 B + centroid | nprobe로 조절 | CPU에서 큰 N, IVF_PQ의 기반 |
| **PQ** (product quantization) | d차원을 m개 sub-vector로 쪼개고 각각 256개 centroid 중 하나로 → 벡터당 m bytes | 테이블 lookup (ADC) | N·m B (32~64×↓) | 낮음 → re-rank로 보완 | 메모리 내 billion 규모 |
| **HNSW** (graph) | 다층 근접 그래프, 성긴 층 → 조밀한 층으로 greedy 탐색 | O(log N) hop × ef·M 거리 계산 | N·(d·4 + ~2M·4) B | 저지연에서 최고 | Milvus, Qdrant, pgvector, Lucene 기본값 |
| **DiskANN / Vamana** | SSD 위 단층 그래프 + RAM에 PQ 코드, beam search | 질의당 ~100 SSD read | RAM: N·m B / SSD: 전체 | ≈ HNSW | 단일 노드 billion 규모 |

- **PQ 예시**: d=128, m=8 → 16차원짜리 sub-vector 8개. 각 sub-vector를 256개 centroid 중 가장 가까운 것의 번호(0~255, 1 byte)로 저장 → 벡터당 8 bytes (원래 512 B → 64배 압축)
- 계열들은 경쟁이 아니라 **조합**됨: IVF + PQ = **IVF_PQ**, HNSW를 IVF 앞단의 coarse quantizer로 사용

### 2.6 VectorDB 내부 구조: Milvus (Disaggregated Architecture)

```
Client SDK / gRPC
   ↓
Access layer: Proxy (stateless)
   ↓
Coordinator: Root / Query / Data / Index coord
   ↓
Worker: Query node (검색·필터) / Data node (WAL → segment) / Index node (HNSW, IVF_PQ 빌드)
   ↓
Storage: Meta store (etcd) / Log broker (Pulsar, Kafka) / Object storage (S3, MinIO: segment + index)
```

- **연산(query node)과 저장(object store)을 분리**
- **Write path**: insert → proxy → log broker(WAL) → data node가 growing segment에 버퍼링 → 크기 한도에서 sealed → object storage로 flush → index node가 segment별 ANN 인덱스 빌드
- **Read path**: query node가 sealed + growing segment를 로드 → 각 segment에서 ANN 검색 → segment별 top-k를 합쳐 global top-k (검색 엔진의 scatter/gather와 같음)
- **Filtering**: scalar 필터로 허용 id의 bitmap 생성 → ANN 탐색 중 비허용 id 건너뜀 (pre-filtering)
- 정리: **VectorDB = ANN 라이브러리를 감싼 데이터베이스**. FAISS는 인덱스만 제공, Milvus는 영속성(WAL), 샤딩, 필터링, ingest/인덱싱/질의의 독립 확장을 추가

---

## 3. HNSW (Hierarchical Navigable Small World)

> 벡터 DB에서 가장 많이 사용되는 알고리즘. 시험 중요도 높음

### 3.1 기반 아이디어 두 가지

**① NSW 그래프 (2014)**
- 각 벡터 = 노드, 가까운 이웃끼리 연결 + 초기 삽입 때(그래프가 성길 때) 생긴 장거리 링크 몇 개
- **Greedy routing**: 현재 노드에서 query에 가장 가까운 이웃으로 이동, 더 가까운 이웃이 없으면 멈춤
- hop 수는 polylog지만, 노드 degree와 hop 수가 N에 따라 늘고 **무작위 노드에서 시작**함

**② Skip list (1990)**
- 정렬된 linked list + "급행 차선": 각 원소가 확률 p(보통 ½)로 위층에 승격
- 가장 성긴 최상층에서 시작 → 다음 key가 작으면 오른쪽으로, 아니면 한 층 내려감 → 반복
- 기대 O(log N): **계층 구조가 선형 탐색을 로그 탐색으로 바꿈**

**HNSW = 층마다 NSW + skip list식 계층 구조**

### 3.2 Local optima 문제와 계층 구조의 역할

- 단층 그래프에서 greedy 탐색만 하면 **local optimum**에 빠질 수 있음: 주변 이웃 중에는 더 가까운 게 없지만, 실제 최근접점은 멀리 떨어진 다른 영역에 있는 경우
- 비유: 서울에서 부산의 어느 집을 찾을 때, 서울 골목을 한 칸씩 걸어서 가면 엉뚱한 막다른 길에 갇힐 수 있음. **서울역에서 KTX를 타고 부산에 먼저 도착한 다음 부산 안에서 찾는 것**이 찾을 확률이 높음
  - 상위층 = KTX (장거리 점프, coarse search, "zoom out")
  - layer 0 = 동네 골목 (정확한 이웃, fine search, "zoom in")

### 3.3 층 배정 (Level assignment)

$$
l = \lfloor -\ln(U) \cdot m_L \rfloor, \quad U \sim \text{Uniform}(0,1), \quad m_L = \frac{1}{\ln M}
$$

- 기하분포가 됨: layer 0에는 모든 노드, 위층으로 갈수록 아래층의 약 **1/M**만 존재 → 기대 높이 O(log N)
- 예: M = 16이면 layer 1 도달 확률 1/16, layer 2 도달 확률 1/256
- **진입점(entry point) 고정**: 최상층 노드 → 모든 검색이 좋은 위치에서 시작

### 3.4 인덱스 빌드 (Insert, Algorithm 1)

새 벡터에 무작위 최대 층 l을 배정하고, l층부터 layer 0까지 각 층에서 최근접 이웃과 연결함

1. **Phase 1 — 내려가기(descend)**: 진입점에서 출발, l보다 위의 층에서는 ef = 1로 greedy 탐색 → 가장 가까운 노드 = phase 2의 진입점
2. **Phase 2 — 연결(connect)**: l층 ~ 0층에서 efConstruction 크기의 beam search → M개 이웃 선택 → **양방향 edge** 추가
3. **Prune**: 이웃 노드의 링크가 $M_{max}$(layer 0은 $M_{max0} = 2M$)를 넘으면 그 이웃 목록을 다시 선택

**이웃 선택 휴리스틱 (Algorithm 4)** — 중요
- 단순히 가장 가까운 M개를 고르면 클러스터 안쪽끼리만 연결되어 greedy 탐색이 클러스터를 빠져나오지 못함
- 대신: 후보를 거리순으로 보면서, 후보 e가 **이미 선택된 어떤 이웃보다 새 노드에 더 가까울 때만** 선택
- 결과: edge가 다양한 방향을 향하고, 클러스터끼리 몇 개의 다리(bridging edge)로 연결됨 (relative neighborhood graph 아이디어)

> **휴리스틱 → 클러스터가 있는 실데이터에서도 robust(높은 recall)**, **계층 → 빠름(O(log N))**. 둘 다 빌드 시점에 정해지고 재빌드 없이는 못 바꿈

### 3.5 검색 (Search)

1. **상위층**: 진입점에서 query에 더 가까운 이웃이 없을 때까지 이동 (ef = 1) → 그 노드를 아래층 진입점으로
2. **Layer 0**: 크기 ef(≥ k)의 동적 후보 리스트로 beam search → 가장 가까운 미방문 후보를 확장, 그 이웃을 삽입, ef번째보다 나쁜 것은 버림 → top-k 반환

- 기대 hop: O(log N), 질의당 거리 계산 ≈ hops × M + ef × M
- **ef가 recall/latency trade-off를 조절**: ef = k가 가장 빠름, 실무는 64~512. ef↑ → recall 단조 증가, latency 거의 선형 증가
- **질의 하나는 N개 중 ~ef·M개 노드만 건드리지만, 그 하나하나가 random memory access**

### 3.6 파라미터 정리

| 파라미터 | 설정 시점 | 의미 | 올리면 | 일반값 |
|---|---|---|---|---|
| **M** | build | 층별 노드당 최대 링크 수 (layer 0은 2M) | 어려운 데이터에서 recall↑, 메모리 선형↑, 빌드↑ | 12~48 (16) |
| **efConstruction** | build | 삽입 시 후보 리스트 크기 | 그래프 품질↑, 빌드 시간↑, 질의 메모리 변화 없음 | 100~500 (200) |
| **ef (efSearch)** | **query** | layer 0 후보 리스트 크기 | recall↑, latency 거의 선형↑, k 이상이어야 함 | k ~ 512 |
| **m_L** | build | 층 배정 배수 | 층이 많아짐 | 1/ln(M) |

> **질의 시점에 바꿀 수 있는 건 ef뿐**. M과 efConstruction은 그래프에 박혀 있으므로 billion 단위로 인덱싱하기 전에 recall 목표에 맞춰 튜닝해야 함

### 3.7 복잡도와 시간이 드는 곳

- **검색**: O(log N) hop, ≈ ef·M번의 d차원 거리 계산. d=1536, ef=128, M=16이면 약 2K × 1536 ≈ 3M FLOPs → 코어 하나로 sub-ms
- **빌드**: O(N log N) 삽입 × efConstruction·M. 1억 벡터(M=16, efC=200)는 다코어 머신에서 몇 시간 → **가장 큰 운영 비용**
- **노드당 메모리**: d·4 B + (2M + M·(L−1))·4 B
  - d=128, M=16: 512 B + ~136 B (오버헤드 27%)
  - d=1536: 6,144 B + ~136 B (오버헤드 2%)
- **시간이 드는 곳**
  - 거리 계산 자체는 SIMD(AVX-512, NEON)로 잘 벡터화됨
  - 하지만 hop마다 **무작위 노드의 벡터와 인접 리스트를 DRAM에서 읽음** → miss당 ~100 ns, 질의당 수십 번
  - prefetch로 일부 숨기고, fp16/SQ8로 hop당 바이트를 절반으로 줄임
- **병렬성**: 질의 하나는 single-thread, 질의 간에는 완전 병렬 → 처리량은 코어 수에 비례, latency는 안 줄어듦
  - 예: CPU 코어가 16개면 16개 스레드가 동시에 거리 비교(comparison)를 수행

### 3.8 HNSW의 한계: 모든 게 DRAM에 있어야 함

- 노드마다 full-precision 벡터 + id + **층마다 인접 리스트** (L개 층에 있는 노드는 인접 리스트 L개)
- 장점: 낮은 latency에서 높은 recall (대부분 벤치마크에서 최고의 in-memory 인덱스)
- 단점: **메모리 사용량이 큼** → 그래프와 벡터가 모두 메모리에 상주해야 함

**계산**
- 128-d fp32 (SIFT): 512 B + ~136 B ≈ 650 B/노드 → 10억 벡터 = **650 GB**
- 1536-d: 6,144 B + ~136 B ≈ 6.3 KB/노드 → 10억 벡터 = **6.3 TB** → 단일 서버 불가
- 비교: 같은 10억 벡터를 PQ(m=64)로 = **64 GB** → 가장 빠른 인덱스와 메모리에 들어가는 인덱스 사이에 **약 100× 차이**

**왜 그냥 paging(swap)하면 안 되나**
- Greedy 탐색 = **pointer chasing**: 매 hop이 앞 hop이 끝나야 주소를 아는 dependent random access
- DRAM random read ≈ 100 ns vs NVMe random read ≈ 100 μs → **hop당 1,000×**, 캐시가 활용할 locality도 없음

> HNSW 메모리 = O(N·(d + M)), latency 가정 = DRAM 속도의 random access. 둘 중 하나라도 깨지면 더 이상 빠른 인덱스가 아님

### 3.9 HNSW 일부를 디스크에 두면: Swapping이 안 되는 이유

- **단순 접근**: 노드 배열을 mmap하거나, 인덱스보다 작은 RAM으로 DB를 돌리고 page cache에 맡김 → hot working set이 메모리에 들어갈 때만 동작. 그런데 HNSW에서 무작위 질의 스트림의 working set은 **그래프 전체**
- **실제로 일어나는 일**
  - 질의가 ~ef·M개 노드를 방문, 각각 ~650 B 노드를 위해 4 KB 페이지를 읽음 → **6× read amplification**, 매 페이지가 page fault
  - 한 질의 때문에 쫓겨난 페이지를 다음 질의가 다시 필요로 함 → SSD에서 swap-in/out **thrashing**
  - Latency 예측 불가: 그래프가 RAM을 넘는 순간 중앙값은 괜찮아 보여도 **p99가 100~1,000× 폭증**
- **필요한 것**: SSD 한 번 읽기로 노드의 벡터와 이웃을 같이 가져오도록 그래프 레이아웃을 설계 + RAM에는 압축된 안내 정보만 둬서 대부분의 hop이 디스크를 안 건드리게 → **DiskANN의 설계**

### 3.10 In-memory ANN이 TTFT 병목이 됨

$$
\text{TTFT} = t_{embed} + t_{retrieve} + t_{prefill}
$$

- 문서가 늘고 embedding 차원이 커지면 GPU보다 **RAM 한계에 먼저** 부딪힘
- Swapping하는 VectorDB는 $t_{retrieve}$를 1 ms → 수백 ms로 늘릴 수 있음 → 그 뒤의 prefill보다 더 오래 걸림
- RAG 서비스에서 VectorDB는 **모든 요청의 critical path**에 있음 → VectorDB의 tail latency = 사용자의 tail latency
- 그래서 **storage-efficient ANN**(RAM은 작게, SSD 접근을 설계의 일부로)이 필요함

### 3.11 하드웨어 가속: GPU와 전용 SoC (강의 내용)

- 벡터 DB의 핵심 작업 = 자료구조에서 가장 가까운 것을 찾는 거리 비교 → 대량 병렬 연산
- 메모리에 충분히 올라와 있다면, 그다음엔 검색(거리 계산) 시간이 중요해짐
- CPU(코어 수만큼의 스레드) 대신 **GPU로 하면 훨씬 빠름** (예: NVIDIA CAGRA 같은 GPU 그래프 인덱스는 HNSW보다 10~100× 빠르게 그래프를 빌드)
- 이 아이디어를 더 밀어서 **벡터 검색 전용 SoC**를 만들고, 병렬성을 최대한 확보해 동시에 검색하는 제품화 시도도 있음
- 자료구조 + 메모리/스토리지 레이아웃까지 함께 고려해서 설계하는 연구 → DiskANN

---

## 4. SSD를 위한 인덱스: DiskANN 계열

### 4.1 설계 원칙: 한 번 순차적으로 쓰고, hop당 한 페이지만 읽기

| 항목 | HNSW를 SSD에서 직접 빌드 (naive) | DiskANN bulk build | FreshDiskANN (업데이트 가능) | SPANN |
|---|---|---|---|---|
| 빌드 위치 | 디스크 위 그래프에서 직접 | DRAM에서 shard 단위(k-means, 겹치는 클러스터) 후 병합 | DRAM의 작은 delta 인덱스 + 장기 디스크 인덱스 | DRAM에서 계층적 균형 클러스터링 |
| 빌드 중 read | 삽입당 10³~10⁴번의 dependent 4 KB random read | DRAM random read, 병합 시에만 SSD 순차 스캔 | delta는 DRAM, 병합 시 디스크 인덱스를 순차 스트리밍 | DRAM, posting list 1회 기록 |
| SSD write | 삽입당 M+1번의 흩어진 read-modify-write (in-place) | 최종 레이아웃 1회 순차 write, 인덱스는 immutable | 주기적 StreamingMerge로 그래프 순차 재작성, 삭제 = tombstone + 영향 노드 재빌드 | posting list 순차 append, centroid는 DRAM |
| 질의 시 SSD 패턴 | OS page cache를 통한 random page fault | hop당 정렬된 페이지 1회 read (벡터 + 이웃 리스트 같이), W개 병렬 beam | DiskANN과 같음 + delta 인덱스 DRAM lookup | DRAM에서 centroid 검색 → k개 posting list 순차 read |
| Write amplification | ~250× (4 KB 페이지에 4 B edge) + FTL GC | ≈ 1 | 병합 배치(수천 삽입)로 분산 | ≈ 1 |

- **읽기를 위한 레이아웃**: 노드의 full 벡터와 이웃 id를 **연속·4 KB 정렬**로 저장 → 모든 hop이 정확히 SSD read 1회. PQ 코드는 DRAM에 둬서 대부분 후보는 SSD read 없이 순위 매김
- **쓰기를 위한 불변성**: LSM-tree 레벨처럼 다룸 → 메모리에서 빌드, 순차 flush, **in-place 업데이트 금지**. 삽입은 DRAM delta에서 받아 배치 병합(FreshDiskANN), 또는 클러스터로 나눠 posting list에 append(SPANN)
- **비용**: 빌드에 shard 하나 분량의 DRAM(또는 GPU) 필요, 병합 = 전체 순차 재작성, PQ 안내만으로는 recall이 약간 떨어져서 re-rank 필요

> SSD 상주 ANN 인덱스 = **write-once, page-aligned, 일괄 재빌드**. LSM-tree와 log-structured FS가 flash에서 배운 규칙(W06 FTL과 같은 맥락)을 그래프 인덱스에 적용한 것

### 4.2 DiskANN 상세

- **해결하는 문제**: HNSW는 낮은 latency·높은 recall을 위해 RAM에 의존 → 데이터나 차원이 커지면 비용 폭증. DiskANN은 그래프와 full 벡터를 **SSD**에, **압축 벡터(PQ)만 RAM**에 둠
- **Vamana 그래프**
  - **단층(single-layer)** 그래프, degree 상한 R (64~128)
  - **α-RNG pruning** (α ≈ 1.2): 일부 긴 edge를 남겨서 순수 근접 그래프보다 hop 수를 줄임 (HNSW의 상위층 역할을 긴 edge가 대신함)
  - shard별로 RAM에서 빌드(k-means, 겹치는 클러스터) → 하나의 디스크 그래프로 병합
- **SSD 위 검색**
  - RAM에 PQ 코드 (예: 32 B/벡터 → 10억 벡터 ≈ 32 GB) → 근사 거리로 후보 순위
  - hop마다 노드의 full 벡터 + 이웃 리스트를 **4 KB SSD read 1회**로 읽음, W(4~8)개 read를 병렬로 (beam)
  - 마지막 top-k는 full 벡터로 re-rank
- **결과**: SIFT-1B에서 64 GB RAM 머신으로 **1-recall@1 > 95%, ~5 ms** (in-memory HNSW였다면 TB급 필요)
- 채택: Milvus(DiskANN 인덱스), Azure Cognitive Search, Bing

> **DiskANN은 "디스크 위의 HNSW"가 아님**: SSD 접근 비용에 맞춰 그래프(단층, 긴 edge, ~100 hop)와 레이아웃(벡터 + 이웃을 한 페이지에)을 다시 설계한 것

| 비교 | HNSW | DiskANN |
|---|---|---|
| 그래프 | 다층 (skip list식) | 단층 Vamana (긴 edge로 hop 감소) |
| 저장 위치 | 전부 DRAM | 그래프 + full 벡터 = SSD, PQ 코드 = DRAM |
| hop당 비용 | DRAM random access ~100 ns | SSD 4 KB read ~100 μs (W개 병렬) |
| 규모 | RAM 한계 (10억 × 1536-d = 6.3 TB) | 단일 노드 billion |
| 업데이트 | insert 쉬움, delete 어려움 | 기본은 immutable (FreshDiskANN으로 보완) |

---

## 5. top-k를 넘어서: 필터, 업데이트, Hybrid 검색

### 5.1 메타데이터 필터링

- **Post-filter**: top-k′를 찾은 뒤 조건 안 맞는 걸 버림 → 필터 선택도가 1%면 k′가 ~10만이어야 하고, 매칭이 query에서 멀면 recall 붕괴
- **Pre-filter**: scalar 인덱스로 허용 id bitmap을 만들고, 그래프 탐색은 비허용 노드도 지나가되 결과로는 허용 노드만 반환 (Milvus, Qdrant)
- **그래프 문제**: 선택도가 매우 높으면 허용 노드끼리의 부분 그래프가 끊어짐 → Filtered-DiskANN, ACORN이 필터 인식 edge를 만듦

### 5.2 삽입과 삭제

- HNSW는 **insert-only 구조**: 추가는 쉽지만 노드를 지우면 그 노드를 지나는 경로가 끊김
- **삭제 = tombstone**: 결과에서는 빼지만 탐색에서는 여전히 지나감 → tombstone이 쌓일수록 recall·latency 악화 → 주기적 재빌드
- **Segment 모델 (Milvus)**: 새 데이터 → growing segment (brute force로 검색) / sealed segment는 immutable + 인덱싱 / compaction이 병합하며 tombstone 제거

### 5.3 Hybrid 검색과 Re-ranking

- **Dense + Sparse**: embedding 검색과 BM25/SPLADE 키워드 검색을 함께 돌리고 **RRF(Reciprocal Rank Fusion)**로 순위 결합 → 정확한 용어, id, 희귀 단어는 dense 벡터가 놓치는 부분
  - RRF 점수 = $\sum_{\text{검색기}} \frac{1}{k + \text{rank}}$ (보통 k = 60)
- **Re-rank**: cross-encoder가 top 50~100개 (query, chunk) 쌍을 채점. 쌍당 10~100× 비싸지만 shortlist에만 적용
- **역할 분담**: VectorDB = 높은 recall의 후보 집합, precision = reranker

> 세 가지(필터, 삭제, 키워드) 모두 ANN 라이브러리가 아니라 **DB 계층**에서 처리함. FAISS에는 필터·삭제·키워드 인덱스가 없음 → Milvus, Qdrant, Weaviate, pgvector가 존재하는 이유

---

## 6. Knowledge Graph와 GraphRAG

### 6.1 Knowledge Graph / Graph DB 기본

- **Property graph**: 노드는 label + key-value 속성, edge는 타입·방향이 있고 속성을 가질 수 있음
  - 예: (Alice)-[:WORKS_AT {since:2021}]->(Acme), (Acme)-[:SUPPLIES {qty:5k}]->(Widget-X)
- **Knowledge graph = 사실을 triple로**: (subject, predicate, object). 엔티티 = 노드, 관계 = edge. **질문이 유사 텍스트 검색이 아니라 그래프 위의 경로가 됨**
- **스키마가 명시적** (엔티티 타입, 관계 타입) ↔ embedding은 의미가 1536개 float 안에 암묵적

| 데이터 모델 | 제품 | 질의 언어 |
|---|---|---|
| Property graph | Neo4j, TigerGraph, Memgraph, Neptune | Cypher / GQL (ISO 표준) |
| RDF triple store | GraphDB, Virtuoso, Blazegraph | SPARQL (W3C triple + OWL) |

```cypher
MATCH (c:Company)-[:SUPPLIES]->(p:Product) WHERE c.name = 'Acme' RETURN p.name
```
```sparql
SELECT ?p WHERE { :Acme :supplies ?p . }
```

- **Graph DB vs RDB**: k-hop 질문 = SQL에서는 self-join k번 / graph DB에서는 pointer hop k번 → hop당 비용 ∝ degree, **N과 무관**

> VectorDB: "이것과 **비슷한** 것은?" / Graph DB: "이것과 **연결된** 것은, 어떻게?" → GraphRAG는 둘 다 필요

### 6.2 Graph DB 내부: Index-free Adjacency

- Neo4j식 record store: 고정 크기 레코드, **id = 파일 offset**
  - Node record (15 B): inUse, 첫 relationship id, 첫 property id, label
  - Relationship record (34 B): 시작/끝 노드, 타입, 시작 노드 쪽 prev/next rel, 끝 노드 쪽 prev/next rel, 첫 property → **노드별 이중 연결 리스트**
  - Property record (41 B): key + 인라인 값 또는 string/array store 포인터
- **Traversal = 포인터 따라가기**: 노드 → 첫 relationship → 다음 relationship … → 상대 노드. 시작 노드를 찾은 뒤에는 인덱스를 안 봄
- 한 노드 확장 = **O(degree)**, O(log N) 아님 → 100억 edge 그래프에서도 3-hop 질의는 지나가는 이웃만 건드림
- 인덱스(B-tree, full-text, vector)는 **진입점 찾을 때만** 사용
- **또 pointer chasing임**: HNSW처럼 dependent random read의 연쇄 → page cache가 hot 그래프를 담지 못하면 latency 붕괴. DRAM은 잘 처리하지만 flash는 못 하는 패턴
- **Supernode** (edge 10⁶개 노드)는 O(degree)를 폭발시킴 → 관계 타입/방향 필터, 타입별 체인으로 fan-out 제한
- **OLTP graph DB** (Neo4j, Neptune: 트랜잭션, 소수 hop 패턴 질의) vs **그래프 분석 엔진** (GraphX, GraphBLAS, cuGraph, PageRank/Leiden: CSR 배열로 전체 그래프 알고리즘) → GraphRAG는 커뮤니티 탐지에 후자를 사용

### 6.3 Vector RAG가 부족한 곳과 그래프가 더하는 것

| 질문 유형 | 예시 | top-k chunk가 실패하는 이유 | 그래프가 주는 것 |
|---|---|---|---|
| Multi-hop | Acme의 공급업체 중 Globex도 진출한 나라에 있는 곳은? | 답이 3개 이상 chunk에 흩어져 있고 각각은 질문과 안 비슷함 | 하나의 경로, hop마다 사실 하나 |
| Global / 주제 | 전체 문서의 주요 테마는? | 답을 담은 chunk가 없음. top-k는 표본이지 요약이 아님 | 커뮤니티 구조 + 미리 계산한 요약 |
| Entity 중심 | Widget-X에 관한 모든 것 | 동의어·대명사로 언급이 흩어짐 → recall 부분적 | Entity resolution으로 언급을 한 노드로 병합 |
| 설명 가능성 | 왜 이 답이 맞나? | "이 5개 chunk가 비슷해서" | 검색된 경로가 곧 설명 (edge별 출처) |

- **근본 원인**: Vector RAG는 코퍼스를 ~500 토큰 passage의 bag으로 취급 → **passage 간 관계를 인덱싱 시점에 버림**. Embedding 유사도는 관련성의 proxy일 뿐 논리적 연결의 proxy가 아님
- **그래프는 chunking이 버린 것을 보존**: 엔티티·관계를 한 번 추출해 명시적으로 저장 → 질의는 텍스트에서 재발견하지 않고 걸어감
- **비용이 질의 시점 → 인덱스 시점으로 이동**: 추출은 LLM-heavy (chunk당 LLM 호출 1회), 그래프는 저장·탐색이 저렴

> Vector 검색은 질문과 **닮은** passage를, KG는 질문에 **연결되는** 사실을 찾음. **GraphRAG = vector 검색으로 그래프에 진입하고, traversal이나 커뮤니티 요약으로 답함**

### 6.4 비정형 데이터로 그래프 만들기 (강의 내용)

- 스키마가 있는 데이터는 그래프로 만들기 쉬움. 문제는 **스키마가 없는 비정형 데이터**(PDF, 이미지 등)
- 현재 쓰는 방법
  1. **OCR**로 PDF·이미지에서 텍스트 추출
  2. 추출한 텍스트를 **LLM**에 넣어 **스키마(엔티티·관계 타입)를 설계**하게 함
  3. 그 스키마로 **그래프를 빌드**
- VectorDB는 컨텍스트 embedding 매칭이라 그래프 비슷한 것을 만들 수는 있지만, 스키마 없는 비정형 데이터에서 관계를 정확히 뽑기는 어려움
- 실무는 **둘 다 씀**(vector + graph). 정확도를 더 높이려는 연구가 진행 중이지만 매우 어려움
- 남은 과제: **데이터 스키마가 없을 때 그래프를 어떻게 빌드할 것인가**

---

## 7. Beyond Retrieval

### 7.1 LMCache: 스토리지 계층 전반의 KV cache 재사용

- KV cache를 **GPU 메모리 → CPU DRAM → 로컬 디스크**의 여러 tier에 저장 → 재사용할 컨텍스트가 HBM에 다 안 들어가도 됨
- **인스턴스 간 재사용**: 캐시된 KV를 모든 서빙 인스턴스가 공유, 공통 prefix뿐 아니라 **재사용 가능한 모든 텍스트**에 대해 → 검색된 RAG chunk가 딱 이런 형태
- 효과 (vLLM, Llama-70B, A40×4): TTFT 25K 토큰 long-context에서 **7.7×**, RAG 케이스에서 **3.6×** 감소
- RAG는 같은 문서 chunk가 여러 프롬프트에 반복 등장 → 그 KV를 한 번 캐시해서 재사용하면 **prefill 비용이 스토리지 lookup으로 바뀜** (Part A와 연결)

### 7.2 Feature Store (Conclusion에만 언급, 간단히)

- ML 학습·서빙에 쓰는 feature 값을 **entity key로 정확히, point-in-time-correct하게** 조회하는 저장소 (예: Uber Michelangelo, Feast)
  - point-in-time correctness: 학습 시 "그 시점에 알 수 있었던 값"만 쓰도록 보장 → 데이터 누수 방지
- 유사도 검색(VectorDB)과는 다른 질문(정확 조회)에 다른 인덱스를 씀 → 상호 보완적이고 점점 같은 곳에 배치되는 추세

---

## 8. Part B 요약

1. **RAG는 지식을 가중치에서 검색 시스템으로 옮김** → VectorDB가 LLM의 요청별 의존성. recall이 답변 품질을, latency가 TTFT를, 검색된 토큰이 KV cache 비용을 결정
2. **ANN이 모든 VectorDB의 핵심** → Flat, IVF, PQ, HNSW, DiskANN은 recall과 속도·메모리의 서로 다른 trade-off이고 조합 가능 (IVF_PQ, HNSW를 coarse quantizer로)
3. **HNSW = skip list 계층 + NSW 그래프** → O(log N) 검색, 최고의 in-memory recall/latency. 빌드 시 M·efConstruction, 질의 시 ef. 대가는 O(N·(d+M)) DRAM과 random access
4. **인덱스가 RAM을 넘으면 paging하지 말고 SSD용으로 재설계** → DiskANN은 PQ 코드를 메모리에, 벡터 + 이웃 리스트를 SSD read 1회에. 부분 on-disk HNSW는 thrashing
5. **Knowledge graph는 chunking이 버린 관계를 보존** → index-free adjacency로 hop당 O(degree). GraphRAG는 vector 검색으로 진입, traversal/커뮤니티 요약으로 답함
6. **Feature store는 다른 질문에 다른 인덱스** → entity key 기반 정확 조회, 유사도 검색과 상호 보완

---

# PART C. 강의 마무리: 데이터 처리 패러다임의 변화

- 몇 년 전에는 **Near-Data Computing**(데이터가 있는 곳에서 계산), **빅데이터 인사이트**(데이터가 있는 곳에서 인사이트 도출)가 화두였음
- 지금은 패러다임이 바뀌고 있음 → **상태(state) 중심 컴퓨팅**으로 가야 한다는 것이 교수님 생각
  - LLM 추론에서 저장·관리해야 하는 핵심 데이터는 원본 데이터가 아니라 **연산의 상태(KV cache = context)**임
  - 이 상태 데이터는 기존 데이터와 성질이 다름: immutable, 재계산 가능, 잃어버려도 됨 → 출력한 것이 항상 영속적으로 보존해야 하는 데이터일 필요가 없음
  - 그래서 기존 스토리지의 무거운 보장(일관성, 내구성)을 버린 새로운 시스템(CMX 같은)이 나옴
- GPUDirect 같은 기술(CPU를 데이터 경로에서 배제)도 빠르게 변하고 있어서, 기존 인프라 개념 자체가 크게 바뀌는 중
- **향후 과제로 언급된 것**: AI 전용 스토리지 개발, GPU 메모리 부족 해결, KV cache 전용 스토리지, 비정형 데이터 OCR → 스키마 설계 → 그래프 빌드, 스키마 없는 그래프 빌드, 컴퓨팅 패러다임 변화 연구

---

# PART D. GPUDirect (강의자료 12) — 시험 범위 외, 간단 정리

## D.1 왜 GPUDirect인가: Bounce Buffer 문제

- 기존 경로: 스토리지 → GPU, 네트워크 → GPU, GPU → GPU 모두 **시스템 메모리(bounce buffer)를 경유**
  - Copy 1: 디바이스 → 호스트 DRAM (디바이스 DMA)
  - Copy 2: 호스트 DRAM → GPU (cudaMemcpy)
  - CPU가 쳐다보지도 않는 데이터 때문에 호스트 DRAM 대역폭과 CPU 사이클을 두 번 소모
- NVMe 읽기 흐름: 호스트가 SQ에 명령(목적지 주소는 PRP 필드) → doorbell(BAR) write → SSD가 명령 fetch → SSD DMA 엔진이 목적지 페이지에 데이터 write → completion
  - **NVMe 프로토콜 어디에도 목적지가 호스트 DRAM이어야 한다는 조건이 없음** → PRP가 GPU 메모리를 가리키면 SSD DMA가 GPU에 바로 씀
- **GPUDirect의 핵심**: 새 전송 엔진이 아니라 **주소 변경**. GPU 메모리를 PCIe 주소 공간에 노출하고 그걸 DMA 목적지로 등록 → 호스트를 데이터 경로에서 제거

## D.2 하드웨어 요구사항

- **BAR (Base Address Register)**: 디바이스 메모리 영역을 버스 주소로 만들어 줌. GPU의 BAR0 = 제어 레지스터, **BAR1 = VRAM으로 가는 창(window)** → 다른 디바이스가 여기로 DMA
- **BAR1 크기**: 소비자용/구형 GPU는 ~256 MB → 큰 전송은 창 안의 중간 버퍼를 거쳐 GPU 내부 복사 발생. A100/H100은 **Large BAR**로 HBM 전체 노출 (BIOS의 Above 4G Decoding 필요)
- **PCIe topology**: GPU와 NIC/SSD가 가까울수록 좋음

| 레벨 | 경로 | 효과 |
|---|---|---|
| PIX | 같은 PCIe 스위치 | 최상 |
| PXB | 여러 브리지, 호스트 브리지 미경유 | 좋음 |
| PHB | CPU 호스트 브리지(root complex) 경유 | 동작하지만 저하 |
| SYS | NUMA 노드 간 | 보통 비활성 (호스트 경유) |

## D.3 GPUDirect 패밀리

| | 로컬 스토리지 (NVMe) | NIC (네트워크) | Peer GPU |
|---|---|---|---|
| **CPU-initiated** | **GDS** (cuFile API, nvidia-fs.ko) | **GDR** (verbs API, nvidia-peermem.ko) | **P2P Transfer** (cudaMemcpyPeer) |
| **GPU-initiated** | **BaM / GIDS** (bam::array) | **GDAKI** (DOCA GPUNetIO) | **P2P Access** (UVA 포인터로 load/store) |

- **데이터 경로는 모두 동일**: 디바이스 DMA가 BAR1로 GPU 메모리를 직접 읽고 씀
- 차이는 **제어 경로**(누가 doorbell을 울리나)와 **등록 방식**

**GDS (GPUDirect Storage)**
- `cuFileRead`로 SSD → GPU 직접 전송, 파일은 **O_DIRECT**로 열어야 함 (page cache = 제거할 bounce buffer)
- nvidia-fs.ko 트릭: 같은 크기의 **shadow buffer**를 호스트에 잡아 파일시스템이 BIO를 만들게 하고, DMA 직전에 scatter-gather list의 주소를 **실제 GPU 버스 주소(BAR1)로 바꿔치기** → 파일시스템은 제어 경로에 남고 데이터 경로에서는 빠짐
- KV cache spill, 체크포인트, 학습 데이터 대용량 순차 읽기에서 효과

**GDR (GPUDirect RDMA)**
- GPU 버퍼를 NIC에 **memory region으로 미리 등록** (`ibv_reg_mr`) → 등록은 비싸고 전송은 저렴
- nvidia-peermem.ko가 GPU 페이지를 pin하고 BAR1 주소를 RDMA 스택에 알려줌. 그 위는 표준 verbs API
- NCCL/MPI 노드 간 collective, **prefill ↔ decode 노드 간 KV cache 전송**에 사용

**P2P**
- Transfer: GPU copy engine으로 bulk 복사 (`cudaMemcpyPeer`)
- Access: `cudaDeviceEnablePeerAccess` 후 커널이 peer GPU 포인터를 직접 load/store (UVA로 모든 GPU가 하나의 가상 주소 공간)
- 같은 드라이버가 양쪽을 소유하므로 별도 브리징 모듈 불필요

## D.4 GPU-Initiated Access

- **문제**: 데이터 경로는 GPUDirect로 해결됐지만, **제어 경로(다음에 뭘 가져올지 결정)**가 CPU에 있음
  - GNN 샘플링 예: CPU는 초당 4.1M 요청 생성 vs GPU 학습은 29M 요청 소비 (GPU 샘플링은 77M)
  - CPU 중심 루프: read → 커널 launch → 대기 → 반복. chunk마다 커널 launch + 호스트 왕복 → 크게 가져오면 sparse 접근에서 대부분 낭비
- **BaM / GIDS**: NVMe SQ/CQ를 GPU 메모리에 두고 SSD doorbell을 GPU 주소 공간에 매핑 → **GPU 스레드가 직접 NVMe 명령 생성·doorbell write**
  - `bam::array`: 스토리지를 배열처럼, GPU 메모리의 소프트웨어 캐시 miss 시 그 스레드가 NVMe read 발행
  - 파일시스템·커널 NVMe 드라이버 제거 (raw block)
- **GDAKI**: GDR에서 QP/CQ를 GPU 메모리로 옮기고 CUDA 커널이 WQE 작성·doorbell → **GDAKI : GDR = BaM : GDS**
  - 메모리 등록·연결 설정은 여전히 호스트(1회성), 메시지별 posting/polling만 GPU로 이동

## D.5 정리

- GPUDirect = GPU 메모리를 PCIe 주소 공간에 노출 → 전송 엔진은 그대로, DMA 목적지 주소만 바뀜
- 충분히 큰 BAR1과 짧은 PCIe 경로가 필요 (PIX > PXB > PHB > SYS)
- 대상 3가지: 스토리지(GDS, shadow buffer 주소 치환), NIC(GDR, nvidia-peermem MR 등록), peer GPU(P2P, UVA)
- 세밀한 데이터 의존 접근에서는 제어 경로가 병목 → BaM/GIDS, GDAKI가 큐와 doorbell을 GPU로 옮김 ("doorbell도 결국 BAR 주소일 뿐")

---

# 자가 점검 체크리스트

**KV Cache Storage**
- [ ] Attention 식의 각 항($QK^T$, $\sqrt{d}$, softmax, ×V) 의미를 설명할 수 있다
- [ ] Q는 캐시하지 않고 K, V만 캐시하는 이유를 설명할 수 있다
- [ ] Prefill(GEMM, compute-bound, TTFT)과 Decode(GEMV, memory-bound) 차이를 표로 쓸 수 있다
- [ ] Admission control, continuous batching, preemption(누구를·얼마나·recompute vs swap)을 설명할 수 있다
- [ ] 토큰당 KV 크기 식으로 Llama-3-8B 128K 컨텍스트의 KV(16 GiB)를 계산할 수 있다
- [ ] Dense vs MoE, expert offloading과 I/O–연산 overlap을 설명할 수 있다
- [ ] 범용 스토리지와 KV cache 특성 차이(immutable, recomputable, large-block, minimal metadata)를 쓸 수 있다
- [ ] CHEOPS '25 I/O trace의 4가지 발견과 "병목은 소프트웨어 스택"이라는 결론을 설명할 수 있다
- [ ] G1~G4, G3.5 계층과 노드 로컬 SSD만으로 부족한 이유를 설명할 수 있다
- [ ] CMX의 새로운 점 3가지(DPU-fronted, pod 공유 RDMA, KV 전용 경로)를 말할 수 있다
- [ ] DOCA Memos가 활용하는 KV block 5가지 특성과 각각이 없애는 것을 매칭할 수 있다
- [ ] BlueField-4의 3가지 역할(compute DPU, fabric, storage DPU)을 설명할 수 있다

**VectorDB and Beyond**
- [ ] LLM 단독 추론의 한계와 RAG가 해결하는 방식(offline indexing / online retrieval)을 설명할 수 있다
- [ ] RAG가 KV cache를 키우는 이유와 Llama-2-7B 예제(512 KB/토큰, 4K 토큰 ≈ 2 GB)를 계산할 수 있다
- [ ] Cosine, IP, L2, Hamming의 차이와 단위 벡터에서 순위가 같아지는 이유를 설명할 수 있다
- [ ] 정확한 k-NN이 확장 안 되는 이유(O(N·d), 차원의 저주)와 Recall@k를 정의할 수 있다
- [ ] Flat, IVF, PQ, HNSW, DiskANN의 핵심 아이디어와 trade-off를 표로 쓸 수 있다
- [ ] HNSW = NSW + skip list, 층 배정 식, local optima와 계층 구조의 역할을 설명할 수 있다
- [ ] HNSW 빌드 2단계, 이웃 선택 휴리스틱의 목적을 설명할 수 있다
- [ ] M, efConstruction, ef의 설정 시점과 효과를 구분할 수 있다 (질의 시 바꿀 수 있는 건 ef뿐)
- [ ] HNSW 메모리 계산(1536-d, 10억 개 ≈ 6.3 TB)과 swap이 안 되는 이유(pointer chasing, 1000×)를 설명할 수 있다
- [ ] DiskANN의 설계(Vamana 단층 그래프, PQ in RAM, hop당 4 KB read 1회)와 HNSW의 차이를 설명할 수 있다
- [ ] Pre-filter vs Post-filter, tombstone, hybrid(RRF) + re-rank를 설명할 수 있다
- [ ] Vector RAG가 실패하는 질문 유형과 GraphRAG가 보완하는 방식, index-free adjacency를 설명할 수 있다
- [ ] 비정형 데이터 → OCR → LLM 스키마 설계 → 그래프 빌드 과정을 말할 수 있다