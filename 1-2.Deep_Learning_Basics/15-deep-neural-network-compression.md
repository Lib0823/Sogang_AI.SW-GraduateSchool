# 딥러닝기초 15주차 — Deep Neural Network Compression (경량화)

> 강의자료: Lecture 13 Deep Neural Network Compression
> 강의일: 2026.12.14 (월)
> 주제: 경량화 필요성, Network Pruning, Sparse Representation, Bit Precision(Quantization·Binarization), Knowledge Distillation, NAS

---

## 0. 큰 그림

대형 DNN을 메모리·연산·전력이 제한된 기기(Edge, IoT)에서 돌릴 수 있게 **경량 DNN**으로 바꾸는 기법들을 다룸.

```
대형 DNN ──(경량화 기법 적용)──▶ 경량 DNN ──▶ Edge / IoT 기기(Resource-Constrained Devices)
```

| 기법 | 핵심 아이디어 | 줄이는 것 |
|---|---|---|
| **Network Pruning** (가지치기) | 기여가 낮은 연결·필터·채널·레이어를 제거 | 파라미터 수, 연산량 |
| **Sparse Representation** (희소 표현·가중치 공유) | 0인 weight는 저장 안 함, 비슷한 값은 대표값 하나만 저장 | 저장 공간 |
| **Bit Precision** (비트 정밀도 축소) | weight·activation을 더 적은 비트로 표현 (FP32 → FP16/INT8 → 1bit) | 저장 공간, 연산 비용 |
| **Knowledge Distillation** (지식 증류) | 큰 Teacher 모델의 출력(지식)으로 작은 Student 모델을 학습 | 모델 크기 (정확도 손실 보완) |
| (기타) **NAS** | 작은 네트워크 구조를 자동으로 탐색 | 구조 설계 비용 |

- 실제 배포할 때는 **정확도 ↔ 모델 크기 ↔ 추론 지연시간(latency) ↔ 사용 메모리** 사이의 균형을 보고 기법을 조합함.

---

## 1. Introduction — 왜 경량화가 필요한가

### 1.1 DNN의 장점과 문제
- 장점: 사람이 도메인 feature를 직접 설계할 필요 없이(CNN, FC, RNN 등) 높은 성능을 냄.
- 문제: **에너지, 연산 능력, 저장 공간**을 많이 요구함.
  - IoT의 **Resource-Constrained Devices(RCDs)** 에 올리기 부적합함.
  - RCD에서 **실시간 추론(real-time inference)의 병목**이 됨.

### 1.2 학습(Training) vs 추론(Inference)
- **학습**: 학습 데이터에 대해 가장 정확한 답을 내는 **w(가중치)의 조합을 찾는 과정**임. 시간이 오래 걸려도 서버/클라우드에서 한 번 하면 됨.
- **추론**: 학습된 w로 새 입력에 대해 답을 내는 것. **실시간**이어야 함.
  - 예: 이미지 classification 추론은 보통 **20~30ms** 수준이 요구됨.
- 따라서 경량화는 주로 **추론 단계의 메모리·연산량을 줄이는 것**이 목적임.

### 1.3 Edge Computing과 Privacy
- DNN을 클라우드에서 돌리면 입력 데이터(개인 데이터)가 클라우드로 전송·저장됨 → 프라이버시 문제.
- 단말(스마트폰, IoT 기기) 쪽에서 직접 추론하는 것을 **Edge Computing**이라고 함 → 이를 위해 경량 네트워크가 필요함.

### 1.4 경량화의 이점 (슬라이드 4)
1. **Storage capacity** — 저장 공간 감소
2. **Computation requirements** — 연산량 감소
3. **Earliness** — 학습·추론 모두 더 빨라짐
4. **Privacy** — 단말에서 처리 가능

### 1.5 NN에서 메모리를 차지하는 것
- **weight(파라미터) 저장**
- **neuron activation 값 저장**
- 레이어 중에서는 **Fully Connected 레이어**가 파라미터가 가장 많아 메모리를 가장 많이 차지함. (모든 뉴런끼리 연결되므로 입력 뉴런 수 × 출력 뉴런 수만큼 w가 필요)

---

## 2. 경량화 기법 분류 (Categorization)

1. **Network Pruning**: 부적절한(기여가 낮은) channel, filter, neuron, layer를 제거
   - channel pruning, filter pruning, connection pruning, layer pruning
2. **Sparse Representation**: 0 또는 0에 가까운 weight를 weight matrix에서 제거 → weight matrix의 **sparsity(희소성)** 를 활용
   - Multiplexing, Weight Sharing
3. **Bit Precision**: weight 저장에 필요한 비트 수를 줄임
   - Low-bit representation (32bit FP → 16bit FP, INT8), Binarization
4. **Knowledge Distillation**: 큰 DNN(Teacher)의 일반화 능력을 작은 DNN(Student)으로 전이
   - 경량화로 인한 **정확도 손실을 보완하는 메커니즘** 역할
5. **Miscellaneous**: NAS 등

---

## 3. Network Pruning (가지치기)

### 3.1 전제: DNN은 Over-Parameterized 되어 있음
- 현대 NN은 **파라미터 수가 학습 데이터 크기보다 큰** 상태(over-parameterized regime)로 학습됨.
- 그래서 원리적으로 어떤 label(심지어 순수 노이즈)도 (과)적합할 수 있는 용량을 가짐.
- 증거: 뉴런·연결을 **10배 이상 pruning해도 성능 차이가 거의 없음** → 쓸데없는(redundant) 연결이 많다는 뜻.
- 그럼 처음부터 작은 모델을 쓰면 되지 않나?
  - 작은 모델에도 좋은 가중치 조합이 **존재할 수는 있지만**, 학습 과정에서 그 조합을 **찾기 어려움**.
  - 그래서 **큰 모델을 먼저 학습 → pruning + 재학습(+지식 증류)** 으로 줄여 나가는 것이 현실적인 방법임.

> 뇌에서도 성장 과정에서 불필요한 시냅스를 제거하는 'pruning'이 일어남 — 이름의 유래.

### 3.2 어디를 pruning하나
- **FC 레이어 pruning**: 대부분의 결정적 기여는 소수의 주요 뉴런·연결에서 나오므로, dense(FC) 레이어 파라미터를 잘라내면 모델을 쉽게 얇게 만들 수 있음 → **메모리 절감** 효과 큼.
- **Conv 레이어 pruning**: 파라미터나 필터를 잘라 **연산 비용**을 줄임.
  - 필터를 제거하면 conv 단계의 **MAC(Multiply-and-Accumulate) 연산 수**가 줄어 **추론 시간**이 개선됨.
- Pruning은 **RNN, LSTM**에도 잘 동작함.

### 3.3 Pruning + Retraining (재학습이 중요한 이유)

**왜 재학습하나?** pruning 후 남은 가중치(connection)가 **제거된 연결이 하던 기여(역할)를 보완하도록 조정**하기 위함임.

반복 절차 (Iterative Pruning):

```
① 원래 네트워크 학습
      ↓
② 중요도가 낮은 뉴런/weight(필터) 결정
      ↓
③ 해당 뉴런/weight 제거
      ↓
④ Fine-tuning (= Retraining)
      ↓
⑤ 성능이 충분한가? ── 예 → ②로 돌아가 더 pruning
                    └ 아니오(정확도가 갑자기 크게 떨어짐) → 직전 단계에서 STOP
```

- 재학습을 하면서 pruning을 반복하면 파라미터를 **10배 이상** 줄여도 성능이 비슷한 네트워크를 만들 수 있음.
- Pruning 연구의 두 가지 과제:
  1. 압축으로 인한 **정확도 손실 완화**
  2. **fine-tuning에 드는 시간 단축**

### 3.4 Unstructured vs Structured Pruning

| 구분 | 방식 | 특징 |
|---|---|---|
| **Non-structured (Unstructured)** | 임의의 개별 weight를 제거 (예: magnitude-based weight pruning — 절댓값 작은 weight 제거) | 압축률은 높지만 남은 weight가 불규칙하게 흩어져 있어 하드웨어 가속(실제 속도 향상)이 어려움 |
| **Structured** | filter 단위, channel 단위, filter shape 단위 등 **규칙적인 덩어리**로 제거 | 행렬 크기 자체가 줄어 실제 연산/시간 감소가 확실함 |

- 실제로는 **filter 단위 등 규칙적으로 구조화된(structured) pruning**을 가장 많이 씀.

### 3.5 Channel Pruning & Filter Pruning
- **Channel pruning**: 중간 레이어에 들어가는 입력의 **채널 수를 줄이는** 것.
- **Filter pruning**: 중요하지 않은 **필터를 제거** → 연산량 감소에 결정적.
- 둘의 관계: **레이어 i의 필터 하나를 제거하면, 그 필터가 만들던 레이어 i+1의 feature map 채널 하나가 사라짐.**
  - → 다음 레이어 입력 채널이 줄어들고, 그 채널을 처리하던 다음 레이어 필터의 크기(depth)도 작아짐
  - → 처리·계산 시간도 줄어듦.

**어떤 필터를 지우나? → weight 절댓값 합(L1 norm)이 가장 작은 필터**

$$\text{중요도}(F_j) = \|F_j\|_1 = \sum |w|$$

- 이유: 필터 weight 값이 작으면 convolution(weighted sum) 결과도 작음 → 다음 뉴런에 들어가는 값이 작음 → **전체 NN에 미치는 영향이 작음**.
- 관찰: **상위 레이어의 필터**는 pruning해도 상대적으로 성능에 영향을 덜 줌.

### 3.6 Connection Pruning
- 개별 연결(weight)을 제거하는 방식. 대표적으로 magnitude-based(절댓값이 작은 weight 제거) 방식이며 unstructured pruning에 해당함.

### 3.7 Layer Pruning
- 레이어 자체를 통째로 제거.
- 슬라이드 그림의 방식:
  1. 원래 모델의 중간 레이어마다 **linear classifier**를 붙여 각 레이어 feature가 얼마나 쓸모 있는지 진단(feature diagnosis)
  2. 진단 결과를 보고 제거할 레이어를 정해 **layer-wise pruning**
  3. 원래 모델의 출력(soft label)을 이용해 **knowledge distillation으로 재학습**
- 계산량과 accuracy의 관계 (DeepZero, DeepFusion, DeepSense에서 conv 레이어 pruning 비율별 비교):
  - 80% pruning 시 **FLOPs(계산량)는 약 85% 감소**, **정확도는 약 43~51% 감소**
  - 20% pruning 시 FLOPs 약 18~19% 감소, 정확도 약 3~6% 감소
  - → 계산량을 85% 줄여도 정확도는 50% 정도만 감소 — 즉 계산량 감소와 정확도 감소가 1:1 비례하지 않음. 다만 레이어 단위는 제거 단위가 커서 정확도 손실 자체는 큰 편임.

---

## 4. Sparse Representation (희소 표현)

- DNN의 **전체 구조는 유지**하면서, 표현의 **sparsity**를 이용해 에너지·저장·처리 요구량을 줄이는 기법.
- 레이어와 레이어 사이 연결(weight)은 **행렬**로 표현되는데, pruning·양자화 후에는 **0이 대부분**임.

### 4.1 희소 저장 (Sparse Storage)
- 0을 모두 저장하지 말고, **0이 아닌 값만 (위치, 값) 형태로 저장**.
  - 예: `[0, 0, 0.8, 0]` → `(위치 3, 값 0.8)`
  - 0이 아닌 값이 10개 정도면 "0.5는 어디에, 0.6은 어디에" 식으로 그 10개만 기록하면 됨.

### 4.2 Multiplexing
- weight 행렬에 **비슷한 값**이 많을 때 효과적 → 그 weight들을 **하나의 weight + multiplexed connection**으로 대체.
- 예: Zhang et al. — 하나의 backbone 네트워크로 여러 인식·예측 task를 동시에 처리하는 multi-branch CNN 구조.

### 4.3 Quantization + Weight Sharing (가중치 공유)
- weight를 각각 다 저장하지 말고 **이미 있는 weight를 공유**. (예: (i−1)번째 레이어용으로 저장된 weight를 i번째 레이어가 재사용)
- 핵심 방식: **weight를 clustering해서 center(대표값)만 table(codebook)에 저장하고, 각 weight는 index로 표현**.

**예시 (슬라이드 18): 4×4 FP32 weight 16개**

```
원래 가중치                 양자화 후 희소 행렬          희소 저장 + 가중치 공유
 0.1  -0.9  0.1  0.1         0  -1   0   0            코드북: A → -1, B → +1
 0.1   0.1  0.1 +0.9   →     0   0   0  +1     →      (1,2) → A
-0.9   0.1  0.1  0.1        -1   0   0   0            (2,4) → B
 0.1   0.1 +0.9  0.1         0   0  +1   0            (3,1) → A
                                                       (4,3) → B
가장 가까운 대표값으로 근사   0이 12개, 희소도 75%       행렬 크기 4×4, 나머지는 0
```

- **희소 저장**: 0인 위치는 생략.
- **가중치 공유**: 같은 대표값(-1, +1)은 **코드북에 한 번만 저장**하고, 각 위치는 짧은 **index**(A, B)만 가짐.
- 4.0 같은 실수를 매번 32bit로 저장하는 것보다 "테이블의 2번째 값"이라는 index를 저장하는 쪽이 **비트 수가 훨씬 적음**.

**Weight Sharing의 학습 과정 (슬라이드 19, Deep Compression 방식)**
- **Forward**: 4×4 weight를 k-means 등으로 **clustering**(예: 4개 cluster) → 각 weight 자리에는 cluster **index**(1~4)만 저장, 각 cluster의 **centroid** 값(예: 4.00, 3.00, 1.00, 0.00)만 테이블에 저장. 16개 실수 대신 2bit index 16개 + 실수 4개만 저장하면 됨.
- **Backward**: 각 weight의 gradient를 **같은 cluster끼리 group by → 합산(reduce)** → 그 값에 learning rate를 곱해 **centroid를 업데이트**(fine-tuned centroid, 예: 4.00→3.96, 3.00→2.94, 1.00→0.97, 0.00→−0.03).
  - 즉 공유된 weight들은 같은 값을 유지하면서 함께 학습됨.

### 4.4 저장 용량 계산 감각
- 예: 4×4 = 16개 weight를 FP32로 저장 → 16 × 32bit = 512bit(64byte).
- 코드북이 2개 값이면 index는 1bit면 충분 → 0이 아닌 4개에 대해 (위치 + 1bit index) + 코드북 2개 × 32bit 정도로 크게 줄어듦.
- 일반화: cluster 수가 k개면 index는 $\lceil \log_2 k \rceil$ bit만 필요함. (예: 16개 cluster → 4bit)
- **정확도는 약간 떨어지지만 훨씬 적은 storage**로 저장 가능함.

---

## 5. Bit Precision (비트 정밀도 축소)

- weight 행렬을 표현하는 **비트 수를 줄여** 저장량과 연산량을 줄임.
  - 32bit floating point → **16bit FP**
  - 32bit FP → **8bit integer(INT8)** 연산 (정수 연산은 부동소수점보다 빠르고 싸다)
  - 극단적으로 → **1bit(binary)**

### 5.1 Low-Bit Representation
- FP32 → INT8이면 값 하나당 비트가 32 → 8로 **4배 감소**.
- FP32 → FP16(또는 INT8) 정도는 **정확도가 약간 떨어지지만 전체 성능에 큰 영향이 없음**.
- 실제 추론 속도는 기기가 해당 저정밀 연산(FP16, INT8)을 **하드웨어로 지원하는지**에 따라 달라짐.
- 슬라이드 23 (ImageNet, Top-1 정확도 저하): weight(W)와 activation(A)에 **각각 몇 bit를 쓰느냐**에 따른 성능 비교.
  - ResNet-50: W/A = **16/16bit → 정확도 저하 거의 0%** (−0.1% 수준), 8/8bit도 0.1~0.3% 정도
  - W/A를 4bit 이하로 줄이면 저하가 1~2%대, **1~2bit까지 줄이면 약 5~7%** 저하
  - MobileNetV2처럼 원래 작은 모델은 같은 비트에서도 저하가 더 큼 (4bit에서 약 5~10%)
  - → 비트를 줄일수록 압축은 커지지만 정확도는 떨어짐. 16bit·8bit는 사실상 손실 없이 쓸 수 있음.

### 5.2 Binarization (BNN, Binarized Neural Network)
- 부동소수점 연산(FLOPs)을 **binary 연산**으로 바꿔 저장·처리량을 줄임.
- BNN 학습 시 **weight와 activation 모두 +1 또는 −1**로 제한함 → 하드웨어 관점에서 매우 유리.
  - 값 하나당 **1bit**면 됨 → FP32 대비 저장량 32배 감소.
  - 곱셈이 필요 없음: 실수 뉴런은 `multiplier + accumulator(Σ)` 구조인데, binary 뉴런은 **XNOR + bit count** 로 대체 가능함.
  - activation 함수도 **sign(step) 함수**(+1/−1)를 사용.
- BNN은 학습은 더 느리지만, **32bit float DNN과 거의 비슷한 정확도**를 낼 수 있음(슬라이드 기준).
- 슬라이드 22 그림: BNN이 학습한 kernel과 feature는 흑백(이진) 형태지만, 32bit 모델과 비슷한 형태의 특징을 잡아냄.

```
실수 뉴런:  y = f( Σ w_i · x_i + b )      ← 곱셈 + 덧셈
이진 뉴런:  y = sign( bitcount( XNOR(w, x) ) )   ← 비트 연산만
```

---

## 6. Knowledge Distillation (지식 증류)

### 6.1 개념
- **증류(Distillation)**: 끓는점 차이를 이용해 액체 혼합물(원유 등)에서 원하는 성분만 분리하는 방법.
- **지식 증류**: 큰 모델(**Teacher Network**)에서 얻은 **증류된 지식**을 작은 모델(**Student Network**)을 학습하는 데 사용하는 학습 방법. [Hinton et al., NIPS 2014 workshop]
- 순서: **큰 모델을 먼저 학습** → 그 모델의 출력(또는 중간 값)을 이용해 **작은 모델을 학습**.
- Student를 GT(Ground Truth, 정답 label)만으로 학습시키는 것보다, **Teacher의 결과(증류된 지식)로 loss를 계산해 학습**시키는 것이 더 똑똑한 Student를 만듦.

### 6.2 Hard Target vs Soft Target

| 구분 | 내용 | 예 (고양이 이미지) |
|---|---|---|
| **Hard target** | GT의 one-hot label | 고양이 = 1, 나머지 = 0 |
| **Soft target** | Teacher가 출력한 **확률 분포**(예측 결과의 확률분포) | 고양이 0.85, 호랑이 0.10, 개 0.04, 기타 0.01 |

### 6.3 지식 증류가 효과적인 이유
1. **Soft target이 더 많은 정보를 줌**
   - 정답뿐 아니라 **클래스 간 유사도, 모호함**까지 담고 있음.
   - "호랑이는 고양이와 조금 비슷하고, 개는 훨씬 덜 비슷하다"라는 추론 구조를 Student가 배울 수 있음.
   - hard label만 쓰면 이 정보가 모두 사라짐.
2. **Teacher가 이미 '정답의 구조'를 잘 정리해 둠**
   - Student는 Teacher를 모방하면서 데이터의 중요한 특징이 무엇인지 빠르게 배움.
3. **범주 간 경계가 부드러워져 일반화 성능 개선**
   - 모델이 지나치게 확신하는 것을 막아 과적합을 줄임 → 자연스러운 **regularization 효과**.
4. **적은 데이터로도 성능 유지**
   - Teacher가 어려운 패턴을 이미 학습했기 때문에 Student는 적은 데이터로도 Teacher 성능의 일부를 재현할 수 있음.

### 6.4 무엇을 증류할 것인가 (지식의 종류)

설계 질문: "Teacher/Student의 **어떤 정보**를 증류하고, **어떻게 loss를 측정**할 것인가?" (loss: **MSE, KL-Divergence** 등)

| 종류 | 사용하는 지식 | 비고 |
|---|---|---|
| **Response-based** (Logit-based, Logits Transfer) | **마지막 레이어** 출력(logit, soft target) | 가장 기본 형태 |
| **Feature-based** (Representation-based) | **중간 레이어**의 feature map / attention map | 중간 결과도 활용 |
| **Relation-based** | 샘플(또는 레이어) 사이의 **관계(유사도)** | similarity matrix 비교 |

### 6.5 (1) Response-based KD (Logits Transfer)

Teacher의 최종 결과(soft target)와 GT(hard target)를 **둘 다** 학습에 참조함.

**Temperature softmax** — soft target을 더 부드럽게 만들기 위해 온도 T(τ)를 사용:

$$q_i = \frac{\exp(z_i / T)}{\sum_j \exp(z_j / T)}$$

- $z_i$: logit (softmax 들어가기 전 값)
- **T = 1** 이면 일반 softmax.
- **T가 커질수록** 분포가 평평(soft)해져서 작은 확률을 가진 클래스 간 관계 정보가 더 잘 드러남.
  - 예: hard [0, 1, 0, 0] (cow, dog, cat, car) vs soft [10⁻⁶, 0.9, 0.1, 10⁻⁹] → "dog인데 cat과 조금 닮았고 cow·car와는 전혀 안 닮음"이라는 정보.

**Loss 함수**

$$L_{soft} = \sum_{x_i \in X} KL\Big(\text{softmax}\big(\tfrac{f_T(x_i)}{\tau}\big),\ \text{softmax}\big(\tfrac{f_S(x_i)}{\tau}\big)\Big)$$

$$L_{task}\ (=L_{hard}) = \text{CrossEntropy}\big(\text{softmax}(f_S(x_i)),\ y_{truth}\big)$$

$$L_{total} = L_{task} + \lambda \cdot L_{soft}$$

- $f_T(x_i)$: Teacher의 logit, $f_S(x_i)$: Student의 logit, $\tau$: scaling 역할의 하이퍼파라미터(temperature).
- 다른 표기: $L = (1-\rho) L_{hard} + \rho L_{soft}$, 또는 $L = \dfrac{\lambda_1 T^2 L_{soft} + \lambda_2 L_{hard}}{\lambda_1 + \lambda_2}$
  - $T^2$를 곱하는 이유: T로 나눈 softmax의 gradient 크기가 약 $1/T^2$로 작아지므로, 이를 보정해 두 loss의 비중을 맞추기 위함.
- Keras 등 딥러닝 라이브러리에서 Knowledge Distillation 예제를 제공함.

### 6.6 (2) Feature-based KD
- 같은 이미지를 Teacher와 Student에 넣고, 서로 다른 conv 레이어 그룹 뒤에서 나온 **feature map**들로 **attention map**을 만들어 둘 사이의 **MSE loss**를 계산함.
- 출력값만이 아니라 **중간 레이어의 값도 증류**하자는 것.
- 왜 feature map 절댓값을 직접 비교하지 않고 **attention map**을 비교하나?
  - Teacher와 Student는 채널 수·크기가 달라 feature map을 그대로 비교할 수 없고, 값의 스케일도 다름.
  - attention map(채널 방향으로 합쳐 정규화한 "어디를 중요하게 보는가" 지도)으로 바꾸면 **모양이 같아지고**, Student가 Teacher의 **"어디를 보는지"** 를 배울 수 있음.

### 6.7 (3) Relation-based KD (Similarity-preserving KD)
- mini-batch(b장)의 이미지를 두 네트워크에 입력.
- 절차:
  1. 중간 레이어 activation tensor (b × c × w × h)를 **b × (c·w·h)** feature matrix로 reshape
  2. feature matrix × 그 전치행렬 → **similarity matrix (b × b)**
     - (i, j) 원소 = i번째 이미지와 j번째 이미지 feature의 **inner product** = 두 이미지가 얼마나 비슷한가
     - 같은(비슷한) 값이면 similarity가 커짐
  3. Teacher와 Student의 similarity matrix 사이에서 **MSE loss** 계산
- 장점: 채널 수가 달라도 결과가 항상 b × b이므로 Teacher-Student 크기가 달라도 비교 가능함. "샘플들 사이의 관계"를 Student가 배우게 됨.

### 6.8 Knowledge Distillation의 문제점
1. **Teacher 모델 선택**
   - Teacher 선택이 Student 정확도에 큰 영향을 줌. **정확도가 가장 높은 Teacher가 꼭 최고의 Teacher는 아님.**
   - 적절한 Teacher를 찾으려면 실험이 많이 필요해 시간이 오래 걸림.
2. **지식 전이 효율**
   - Student가 항상 Teacher만큼의 정확도에 도달하지는 못함 → 추론 시 받아들이기 어려운 정확도 저하가 생길 수 있음.
   - 즉 **정확하고, 효율적이며, 작은** Student를 동시에 얻기는 여전히 어려움.

### 6.9 (4) Self Distillation [IEEE TPAMI 2022]
- 별도의 Teacher 없이 **자기 자신**으로 증류.
  1. 네트워크의 여러 깊이 중간 레이어 뒤에 **attention 기반 shallow classifier**를 여러 개 붙임.
  2. 학습 시 **깊은 쪽 classifier를 Teacher**로 보고, 얕은 classifier(Student)를 다음 두 loss로 가르침:
     - 출력에 대한 **KL divergence loss**
     - feature map에 대한 **L2 loss**
- **추론 시에는 추가한 shallow classifier를 모두 제거**할 수 있어 파라미터·연산이 늘지 않음.

### 6.10 Off-line vs On-line Distillation
| 구분 | 방식 |
|---|---|
| **Off-line** | Teacher를 **미리 학습**해 두고 고정한 채 Student 학습 (일반적인 KD) |
| **On-line** | Teacher와 Student를 **같이 학습** |

---

## 7. Neural Architecture Search (NAS)

- 자원 제약 기기·플랫폼에 맞는 **작은 네트워크 구조를 자동으로 설계**하는 방법.
- 핵심 문제: **Intractable Search Space**
  - N개의 conv 레이어, 각 레이어마다 K가지 kernel size 선택지가 있으면 가능한 구조는 **$K^N$** 개 → 지수적으로 커져서 전수 탐색이 불가능함.

---

## 8. 정리: 경량화 전체 흐름

- 작은 모델을 처음부터 잘 학습시키기는 어려움(좋은 조합이 있어도 찾기 어려움).
- 그래서 실제로는:
  1. **큰(over-parameterized) 모델**을 먼저 학습 → 학습이란 결국 **최적의 w 조합을 찾는 과정**
  2. **Pruning + Retraining**을 반복해 불필요한 연결/필터 제거
  3. **Quantization / Weight sharing / Sparse 저장**으로 저장 공간 축소
  4. **Bit precision 축소**(FP32 → FP16/INT8)로 연산 비용 축소
  5. **Knowledge Distillation**으로 줄어든 모델의 정확도 손실 보완
  - → 주어진 문제에 딱 맞는 **작은(tiny) 모델**을 얻음.

---

## 9. (복습) 시퀀스 데이터와 Transformer — 강의 마무리 요약

- 시퀀스 데이터 처리 모델: **RNN → LSTM → Attention → Transformer** 순으로 발전.
- Transformer: 시퀀스가 입력되면 **attention한 결과를 또 attention**하는 과정을 여러 층 반복해, 입력 시퀀스를 **다른 종류의 출력 시퀀스로 변환(sequence-to-sequence)** 함.
- 결과적으로 각 위치의 벡터마다 **앞에 있던 정보들이 attention에 의해 모두 함축**된 형태가 됨 — 이것이 Transformer의 핵심임.

---

## 자가 점검 체크리스트

- [ ] 경량화가 필요한 이유 4가지(Storage, Computation, Earliness, Privacy)와 Edge Computing의 의미를 설명할 수 있다.
- [ ] 경량화 기법 4가지(Pruning, Sparse Representation, Bit Precision, Knowledge Distillation)의 핵심 아이디어를 한 줄로 말할 수 있다.
- [ ] "DNN이 over-parameterized 되어 있다"는 것의 의미와 그 근거(10배 이상 pruning해도 성능 유지)를 설명할 수 있다.
- [ ] 작은 모델을 처음부터 학습하지 않고 큰 모델을 줄이는 이유를 설명할 수 있다.
- [ ] Pruning 후 **재학습(retraining)이 필요한 이유**를 설명할 수 있다.
- [ ] Iterative pruning 절차(결정 → 제거 → fine-tuning → 반복 → 정확도 급락 시 중단)를 그릴 수 있다.
- [ ] Unstructured와 Structured pruning의 차이, 실제로 structured를 많이 쓰는 이유를 설명할 수 있다.
- [ ] 레이어 i의 filter pruning이 레이어 i+1에 미치는 영향을 설명할 수 있다.
- [ ] 필터 제거 기준으로 **L1 norm이 작은 필터**를 고르는 이유를 설명할 수 있다.
- [ ] 희소 저장(위치, 값)과 가중치 공유(코드북 + index)를 4×4 예시로 직접 해볼 수 있다.
- [ ] Weight sharing에서 forward(clustering)·backward(group by → reduce → centroid update) 과정을 설명할 수 있다.
- [ ] FP32 → FP16 → INT8 → Binary로 갈 때 저장량 변화(2배, 4배, 32배)를 계산할 수 있다.
- [ ] BNN에서 곱셈이 XNOR + bit count로 바뀌는 이유를 설명할 수 있다.
- [ ] Hard target과 Soft target의 차이, soft target이 더 많은 정보를 주는 이유를 예시로 설명할 수 있다.
- [ ] Temperature T가 커지면 softmax 분포가 어떻게 바뀌는지 설명할 수 있다.
- [ ] KD loss 식 $L_{total} = L_{task} + \lambda L_{soft}$의 각 항을 설명할 수 있다.
- [ ] Response-based / Feature-based / Relation-based KD의 차이를 구분할 수 있다.
- [ ] Feature-based KD에서 feature map 대신 attention map을 비교하는 이유를 설명할 수 있다.
- [ ] Relation-based KD의 similarity matrix 크기(b × b)와 각 원소의 의미를 설명할 수 있다.
- [ ] KD의 두 가지 문제점(Teacher 선택, 전이 효율)을 말할 수 있다.
- [ ] Self Distillation과 Off-line/On-line distillation을 구분할 수 있다.
- [ ] NAS의 탐색 공간이 왜 intractable한지($K^N$) 설명할 수 있다.
