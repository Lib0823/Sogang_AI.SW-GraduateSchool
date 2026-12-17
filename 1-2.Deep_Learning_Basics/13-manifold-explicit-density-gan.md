# 딥러닝기초 13주차 — 생성 모델(Image): Manifold, Explicit Density, AutoEncoder, VAE, GAN

> 강의자료: Lecture 12 *Generative Models (Image): VAE, GAN, Diffusion* (1~44p)
> 강의일: 2026.11.30 (월)
> 범위: 생성 모델 개요 → Manifold Hypothesis → Explicit Density Model(PixelRNN/PixelCNN) → AutoEncoder → VAE → GAN 기본 구조
> Conditional GAN, CycleGAN, StyleGAN, Diffusion은 14주차에서 이어서 다룸

---

## 1. Introduction — 생성형 AI의 위치

### 1.1 AI 발전 4단계 (Jensen Huang, CES 2025)

| 단계 | 의미 | 예 |
|---|---|---|
| 인식 AI (Perception AI) | 세상을 보고 듣고 읽으며 **이해**하는 AI | 이미지·음성 인식 |
| 생성형 AI (Generative AI) | 새로운 텍스트·이미지·음악 등을 **창조**하는 AI | ChatGPT, 이미지 생성 |
| 에이전트 AI (Agentic AI) | 스스로 계획·실행하며 **문제 해결**하는 AI | 업무 자동화, AI 비서 |
| 물리적 AI (Physical AI) | 로봇처럼 실제 세계에서 **행동**하는 AI | 자율주행차, 산업 로봇 |

- Generative AI 범위: text generation, image generation, video/audio synthesis 모두 포함
- 11주차(LLM)는 텍스트 생성, 이번 주는 **이미지 생성** 모델임

### 1.2 생성 AI의 기본 동작
1. **학습**: 학습 데이터(이미지)를 보고 픽셀 값들이 어떤 분포를 갖는지(**data distribution**)를 학습함
2. **생성**: 학습이 끝나면 보통 **랜덤 값(noise)** 에서 출발해 (조건이 있으면 조건에 맞게) 새 이미지를 만들어냄
- 결국 생성 AI는 학습 데이터에 있던 특징·패턴을 **조합**해서 새 데이터를 만드는 것임 → 학습 데이터에 없는 종류는 잘 못 만듦

### 1.3 Unsupervised Learning 관점 — "hidden structure of data"
생성 모델 학습은 사용자가 label을 주지 않는 **unsupervised learning**이며, 데이터의 **hidden structure**를 학습하는 것임. hidden structure의 종류:

| # | 방법 | 찾는 것 | 용도 |
|---|---|---|---|
| ① | K-means Clustering | 어떤 metric으로 봤을 때 비슷한 데이터들의 **group** | Classification |
| ② | Dimensionality Reduction | 학습 데이터가 가장 많이 변하는(variation이 큰) **axes** | 차원의 저주 해결용 전처리 (데이터를 axes로 mapping 후 처리) |
| ③ | Feature Learning | label 없이 학습한 **feature representation** | Image/Video Retrieval (검색) → **AutoEncoder** |
| ④ | Density Estimation | 데이터의 **underlying distribution** | Image Generation → **VAE 등 생성 모델** |

- AutoEncoder: 고차원 입력 이미지에 대한 **저차원 특징 벡터(latent vector)** 를 학습 → 이미지 검색/생성 등에 사용
- VAE: latent의 분포를 **Gaussian으로 맞춤(fit)** → 정규분포에서 sampling해서 원하는 이미지를 만들 수 있음

---

## 2. Manifold Hypothesis (매니폴드 가설)

### 2.1 Manifold
- **고차원 공간에 내재한 저차원 공간**
- 보통 비선형 구조지만, 특정 점 주변만 보면 선형 구조로 볼 수 있음
- 예: 2차원 평면 위에 데이터가 1차원 직선(linear manifold)이나 곡선(non-linear manifold)을 따라 분포하는 경우
- 기계학습의 학습 데이터들은 manifold 위 혹은 그 주변에 존재함

### 2.2 Manifold Hypothesis
- 학습 샘플 $x = (x_1, x_2, \dots, x_d)$는 d차원 공간의 한 점이고, 데이터는 보통 매우 높은 차원에 있음
- 가설: **"실제 데이터는 d차원 전체에 무작위로 퍼져 있지 않고, d보다 훨씬 낮은 차원의 manifold 위(근처)에 몰려 있다"**
- 즉, 고차원 데이터라도 모든 차원이 의미 있는 게 아니라 **몇 개의 중요한 차원만 의미가 있음**
- manifold 위에 있는 데이터 = 우리가 생각하는 "실제 데이터", manifold에서 멀리 떨어진 것 = **noise 데이터**
- 대부분의 차원 축소 알고리즘은 이 manifold를 모델링하는 방식으로 동작함 → **Manifold Learning**

> **Q. 데이터 차원을 줄여도 정보 loss가 심하지 않은가?**
> → 괜찮음. 실제 데이터가 원래 저차원 manifold에 놓여 있기 때문에, 그 manifold 좌표로 옮겨도 중요한 정보는 거의 보존됨

### 2.3 이미지 예시 — 고차원 이미지도 저차원에 모여 있음
- 640×480 컬러 이미지: 640 × 480 × 3 = **921,600차원** 데이터임 (픽셀당 RGB 3개 값)
- CNN(예: AlexNet·VGG의 FC7 layer)을 통과시키면 **4096차원** 특징 벡터가 됨
- 이를 다시 **PCA / t-SNE**로 2차원으로 줄여 이미지 한 장을 점 하나(숫자 2개)로 찍어보면 **비슷한 이미지끼리 모여 있음**
- MNIST(28×28×1), CIFAR-10도 t-SNE로 2차원에 찍어보면 **같은 class 데이터가 모여 있음**
- 반대로, 921,600차원 공간에서 **아무 점이나 랜덤으로 뽑은 이미지는 거의 확실히 실제 장면처럼 보이지 않음** (= noise) → 실제 이미지는 거대한 공간의 극히 일부(manifold)에만 존재한다는 증거

### 2.4 차원의 저주 (Curse of Dimensionality)
- 차원이 커질수록 공간 부피가 지수적으로 커져, 공간을 충분히 채우는 데 필요한 학습 데이터 수가 **지수적(exponential)으로 증가**함
  - 예: 각 축을 10칸으로 나누면 1차원 10칸, 2차원 100칸, d차원 $10^d$칸 → 칸마다 샘플이 있으려면 데이터가 $10^d$개 필요
- 그래서 차원을 줄여서 처리함 → **학습에 필요한 데이터 양을 줄이기 위해서**
- 차원을 줄여도 되는 근거가 바로 Manifold Hypothesis임
- CNN 분류기가 고차원 이미지를 저차원 특징 벡터로 바꿔도 분류가 잘되는 이유도 같음

---

## 3. Generative Models 개요

### 3.1 Discriminative Model vs. Generative Model

| | Discriminative (분류) Model | Generative (생성) Model |
|---|---|---|
| 학습하는 것 | class 사이의 **경계(boundary)** | 데이터가 공간에 **어떻게 분포(embedded)되어 있는지** |
| 예 | CNN 분류기 | VAE, GAN, Diffusion |

### 3.2 Generative Model의 정의
- 데이터를 **생성/합성(generating/synthesizing)** 하도록 설계된 통계 모델로, 하는 일은 **"noise를 대표적인 데이터 샘플로 변환"** 하는 것임
- 먼저 학습 데이터의 **data distribution**을 모델링하도록 학습하고, 학습이 끝나면 그 분포를 근사해 새 데이터(이미지)를 원하는 만큼 생성함
- **학습의 목적: 생성 모델이 만든 데이터의 분포가 학습 데이터의 분포와 유사해지는 것**

### 3.3 Latent Space와 생성
- 실제 데이터는 latent space 상에서 특정 영역에 모여 분포함
- 생성 과정: **Random latent vector → Decoder(혹은 Generator) → 생성된 이미지 (Data/Image space)**
- 생성 모델이 만든 데이터가 이 실제 분포와 비슷한 분포를 갖도록 만드는 것이 목표임

### 3.4 분포 학습 방식에 따른 분류
- **명시적(Explicit)**: 픽셀들 사이의 관계(확률 분포)를 직접 수식으로 모델링 → PixelRNN, PixelCNN
- **간접적(Implicit/근사)**: VAE, GAN, Diffusion
  - Diffusion 중에서도 **Stable Diffusion**이 현재 가장 많이 쓰이는 모델임

| 모델 | 핵심 아이디어 | 한 줄 요약 |
|---|---|---|
| VAE | 잠재(latent) 분포를 학습하고 거기서 sampling | 잠재 분포와 복원 |
| GAN | 생성자 G와 판별자 D의 경쟁 | 경쟁 |
| Diffusion | 잡음 제거를 학습하고 반복 생성 | 점진적 잡음 제거 |

---

## 4. Explicit Density Models — PixelRNN, PixelCNN

### 4.1 아이디어
- 학습 데이터 이미지의 **픽셀 분포(pixel distribution)를 명시적으로 표현하는 모델**을 만들고, 그 모델을 neural network로 표현해 학습함
- 질문: "앞쪽에 (혹은 주위에) 이런 pixel 값들이 나왔을 때, 다음 pixel 값은 무엇인가?"
- 이미지 전체의 확률을 **chain rule**로 분해함

$$
P(X) = P(x_1)\,P(x_2 \mid x_1)\,P(x_3 \mid x_1, x_2)\,P(x_4 \mid x_1, x_2, x_3)\cdots = \prod_{k} P(x_k \mid x_1, \dots, x_{k-1})
$$

- 읽는 법: "이미지 X가 나올 확률 = 첫 픽셀 확률 × (첫 픽셀이 주어졌을 때 둘째 픽셀 확률) × …"
- 이 계산을 하려면 **픽셀 생성 순서(ordering)** 를 정해야 함 → 순서를 정하는 방법에 따라 **PixelRNN / PixelCNN**
- LLM의 **next word prediction**과 같은 방식임 (단어 대신 픽셀을 하나씩 예측, auto-regressive)

### 4.2 학습과 생성(Inference)
**① 학습**
- RNN·CNN 학습에는 정답이 필요함
  - 입력: 학습 이미지의 앞쪽 (k−1)개 pixel 값 (previous pixels)
  - 정답: 그 이미지의 k번째 pixel 값
- 학습되는 것: **인접 픽셀 값들 사이의 분포** — "주변(CNN) 혹은 순서상 앞(RNN)에 이런 픽셀들이 있으면 다음 픽셀은 이 값(0~255)일 확률이 높다"
- 정답이 데이터 자체에서 자동으로 만들어지므로 사실상 self-supervised 방식임

**② 생성**
- 지금까지 생성한 previous pixel 값들을 바탕으로 현재 pixel 값을 생성함
- 출력: 다음 픽셀의 intensity 0~255 각각에 대한 **Softmax 확률** → 출력층 뉴런 **256개**

### 4.3 PixelRNN vs. PixelCNN

| k번째 pixel에 영향을 주는 pixel | 학습 (Learning) | 생성 (Inference) |
|---|---|---|
| **PixelRNN** | 1 ~ (k−1)번째 pixel 전부 | 1 ~ (k−1)번째 pixel 전부 |
| **PixelCNN** | **receptive field 안**의 pixel만 | 1 ~ (k−1)번째 pixel 전부 |

- PixelRNN: 이전 픽셀을 순서대로 RNN에 넣어 모두 고려함 (느림)
- PixelCNN: **Masked convolution**을 사용해 아직 생성되지 않은(미래) 픽셀은 보지 않도록 가림
  - 학습 시: 정답 이미지가 다 있으므로 receptive field 안의 픽셀만 보고 모든 위치를 한꺼번에 계산할 수 있음
  - 생성 시: 픽셀을 하나씩 만들고 그 값을 다음 픽셀 생성에 다시 쓰므로, 결과적으로 **앞에서 만든 모든 픽셀의 영향을 받음** (k번째 픽셀의 receptive field 안 픽셀들도 그 이전 픽셀들로부터 만들어졌기 때문)

### 4.4 시험 대비 포인트 (슬라이드 질문)
- **Q. PixelCNN으로 640×480 이미지를 생성할 때 CNN forward는 몇 번 일어나나?**
  → 픽셀 하나당 한 번 → **640 × 480번** (픽셀 수에 의해 결정됨)
- **Q. PixelCNN 출력 layer의 뉴런 개수와 의미는?**
  → **256개**, 다음 픽셀이 가질 수 있는 256개 값(0~255) 각각에 대한 예측 확률
- 생성 결과 예: 이미지 위쪽(A)은 비슷하게 주고 아래쪽을 생성시키면, 학습 데이터에서 "(A) 같은 픽셀 분포 아래에는 (B) 같은 분포가 많았다"는 통계에 따라 서로 다른 아래쪽이 만들어짐 → **실제 세상에 없는 객체 이미지**가 생성될 수 있음
- 단점: 픽셀을 하나씩 순차적으로 생성하므로 **생성 속도가 매우 느림**

---

## 5. AutoEncoder

### 5.1 구조
- **Encoder**(convolution 기반): 고차원 이미지 → 저차원 **latent vector** (특징 벡터)
- **Decoder**(deconvolution = transposed convolution 기반): latent vector → 다시 고차원 이미지
- 학습 목표: **출력 이미지가 입력 이미지와 같아지도록** (입력=정답) → 원래는 이미지 **복원**이 목적
- label이 필요 없는 **unsupervised learning** 모델임
- 효과: **Dimension Reduction / (저차원) Feature Extraction** — 의미 있게 변하는 요소만 뽑아냄
- 저차원으로 압축하므로 어느 정도 **정보 loss**는 발생함

### 5.2 강의 예시 (MNIST, 28×28)
- 입력: 28 × 28 = **784차원**
- Encoder: convolution을 거쳐 1152차원 벡터 → FC로 **10차원 latent vector**
- Decoder: 10차원 → 1152차원 → deconvolution으로 **28×28 이미지 복원**
- 학습이 진행될수록(weight가 바뀔수록) decoder 출력이 입력과 점점 비슷해짐
- 슬라이드 데모(Karpathy ConvNetJS): FC 구조 encoder/decoder로 AutoEncoder 학습 → 학습 후 같은 종류 이미지의 **noise 제거** 용도로 사용 가능

### 5.3 AutoEncoder의 용도 (이미지 생성 외)
**네트워크 구조는 같고, 학습 시 정답(출력)을 무엇으로 주느냐에 따라 용도가 달라짐**

| 입력 | 정답(출력) | 용도 |
|---|---|---|
| 이미지 | 같은 이미지 | 차원 축소, 대표 특징 추출 (검색/retrieval) |
| noise 낀 이미지 | 깨끗한 이미지 | 화질 개선 (Denoising) |
| 저해상도 이미지 | 고해상도 이미지 | Super-Resolution |
| 이미지 | segmentation 결과 | Image Segmentation (9주차 encoder-decoder 구조와 동일) |

- 요즘은 encoder/decoder 대부분 FC 대신 **convolution**을 씀

### 5.4 AutoEncoder로 이미지 생성?
- 아이디어: 학습 땐 encode → decode로 복원을 배우고, 생성할 땐 **latent vector(10차원)를 랜덤하게 주고 decoder만 통과**시키면 학습 데이터와 비슷한 이미지가 나올 것
- **Standard AutoEncoder의 문제점**
  1. latent의 분포에 **아무 제약이 없음(unconstrained)** — 오직 복원 오차(reconstruction error)만 최소화하도록 압축함
  2. 그래서 학습 데이터의 latent 값들이 각 차원별로 **불규칙(irregular)하고 연속적이지 않게(not continuous)** 흩어짐
     - 예: 학습 이미지들의 2차원 latent가 <0.5, 2.0>, <3.0, 9.0>, <1.1, 3.1> … 처럼 제멋대로 퍼짐
  3. latent 분포를 모르니 **어디서 seed를 sampling해야 의미 있는 이미지가 나올지 알 수 없음** → decoder만으로 새 샘플 생성이 어려움
- 해결책 → **VAE**

---

## 6. VAE (Variational AutoEncoder)

### 6.1 핵심 아이디어
- bottleneck(latent) layer에 **제약(constraint)** 을 추가함: encoder가 만드는 latent 값들의 분포가 **단순한 확률분포(보통 표준정규분포 N(0,1), unit Gaussian)** 를 최대한 따르도록 학습함
- → **sampling하기 좋은 분포**로 만들어 두는 것이 VAE를 standard AutoEncoder와 구별하는 특징임
- 새 이미지 생성: **unit Gaussian에서 latent vector를 sampling → decoder 통과** 끝
- 예: 2차원 latent의 각 차원 값이 정규분포(대략 −3~3 범위)를 가지면, 그 범위에서 latent를 sampling해 다양한 이미지를 만들 수 있음
- latent vector 값을 조금씩 조절하면 생성 이미지가 **연속적으로** 바뀜 (숫자 1이 점점 7로 변하는 식)
- 단점: 생성 이미지가 **흐릿함(blurry image)**

### 6.2 학습 — 두 개의 Loss
정확한 복원과 latent가 unit Gaussian에 가까운 것 사이에 **trade-off**가 있어서, 두 loss 항을 합쳐 네트워크가 스스로 균형을 찾게 함

$$
\mathcal{L}_{VAE} = \underbrace{\text{Generative(Reconstruction) Loss}}_{\text{MSE}} + \underbrace{\text{Latent Loss}}_{\text{KL Divergence}}
$$

| Loss | 측정하는 것 | 주로 바꾸는 쪽 |
|---|---|---|
| ① **Generative (Reconstruction) Loss** | 복원 이미지가 원본과 얼마나 같은가 — **MSE (L2 loss)** | **Decoder**: latent로부터 만든 이미지가 원본과 비슷하도록 |
| ② **Latent Loss** | latent 분포가 unit Gaussian과 얼마나 가까운가 — **KL Divergence** | **Encoder**: 학습 데이터의 latent가 N(0,1)을 따르도록 |

- 둘 다 backpropagation으로 encoder·decoder를 함께 학습시킴

### 6.3 Encoder 출력과 Reparameterization Trick
- VAE의 encoder는 latent 값 하나를 바로 내는 게 아니라, 각 차원마다 **평균 μ와 표준편차 σ**를 출력함
  - 예: 2차원 latent (Z1, Z2) → < [μ₁, σ₁], [μ₂, σ₂] > = < [6, 1], [5, 2] >
- 그 분포에서 latent를 sampling해 decoder에 넣음. 그런데 "sampling" 자체는 미분이 안 되므로 backpropagation이 끊김
- **Reparameterization trick**: 랜덤성은 따로 떼어 ε로 뽑고, μ·σ와는 덧셈·곱셈으로만 연결

$$
z = \mu + \sigma \cdot \varepsilon, \qquad \varepsilon \sim N(0, 1)
$$

- 숫자 예: ε₁ = −0.5, ε₂ = 0.3이 뽑혔다면
  - z₁ = 6 + 1 × (−0.5) = **5.5**
  - z₂ = 5 + 2 × 0.3 = **5.6**
  - → latent < 5.5, 5.6 >를 Decoder CNN에 넣어 이미지 생성, 원본과 비교해 reconstruction loss 계산
- 이렇게 하면 z가 μ, σ에 대해 미분 가능하므로 encoder까지 gradient가 흘러감

### 6.4 Encoder와 Decoder가 각각 배우는 것
- **Encoder CNN**: batch 안의 학습 이미지들의 latent (Z1, Z2) 분포 $q_\varphi^1, q_\varphi^2$가 각각 **N(0, 1)** 이 되도록 weight를 수정함
- **Decoder CNN**: 각 차원의 정규분포 $p_\theta^1, p_\theta^2$에서 sampling한 latent로 이미지를 만들 때, **비슷한 latent 값을 갖는 학습 이미지와 최대한 비슷하게** 생성하도록 weight를 수정함
- 생성 단계: $p_\theta^1$에서 Z1(예: 10.2), $p_\theta^2$에서 Z2(예: 0.5)를 sampling → < 10.2, 0.5 > → Decoder → 생성 이미지

### 6.5 KL Divergence (Latent Loss)
$$
D_{KL}(P \,\|\, Q) = \int_{-\infty}^{\infty} p(x) \log\frac{p(x)}{q(x)}\,dx
$$
- 읽는 법: "P의 Q에 대한 KL 발산" — 두 확률분포 P, Q가 **얼마나 다른지** 재는 값
- 두 분포가 같으면 log(1) = 0이라 **0**, 다를수록 커짐 (항상 ≥ 0, 대칭은 아님)
- VAE에서는 encoder가 만든 latent 분포 $q_\varphi$와 표준정규분포 사이의 KL divergence를 latent loss로 씀

### 6.6 Latent 차원의 크기
- MNIST VAE 데모: 2차원 latent로 인코딩 vs. 10차원 latent로 인코딩 비교
- **latent 차원이 클수록**: 정보를 덜 잃어버려 **복원이 더 잘 됨** (선명)
- **latent 차원이 작을수록**: 압축·sampling·시각화가 쉬움 (차원의 저주 회피), 대신 정보 loss가 커서 흐릿해짐
- → 데이터 특성에 따라 적절한 latent 차원을 선택해야 함
- 2D latent space 데모(MNIST, Fashion-MNIST): latent 평면 위 위치에 따라 생성 이미지가 연속적으로 바뀌고, 같은 class가 모여 있는 것을 볼 수 있음

### 6.7 AutoEncoder vs. VAE 정리

| | AutoEncoder | VAE |
|---|---|---|
| Encoder 출력 | latent 값 하나 | 각 차원의 μ, σ (분포) |
| latent 분포 | 제약 없음 (불규칙) | N(0,1)에 가깝게 강제 |
| Loss | Reconstruction (MSE) | Reconstruction (MSE) + Latent (KL) |
| 주 용도 | 차원 축소, 특징 추출, denoising, SR, segmentation | **이미지 생성** (sampling) |
| 생성 | 어려움 (어디서 sampling할지 모름) | N(0,1)에서 sampling → decoder |

---

## 7. GAN (Generative Adversarial Networks, 적대적 생성 신경망)

### 7.1 개념
- 서로 다른 두 네트워크를 **적대적(adversarial)** 으로 학습시키며 실제 데이터와 비슷한 데이터를 **생성(generative)** 하는 모델
- **Generator (생성자, G)**: random noise z를 받아 가짜(fake) 이미지를 만듦 → 판별자를 속이는 게 목표
- **Discriminator (판별자, D)**: 이미지가 진짜(학습 데이터)인지 가짜(G가 만든 것)인지 판별 → 출력 **Real → 1, Fake → 0** (0~1 사이 값)
- 생성자는 판별자를 속이기 위해 계속 새 기술을 개발하고, 판별자는 생성자가 만든 이미지를 더 잘 구분하도록 발전하는 경쟁 관계 (위조지폐범 vs. 경찰 비유)
- G와 D를 **번갈아 가며 한 번씩** 학습함
- **학습이 끝나면 Generator만 사용**해, random noise를 입력받아 학습 데이터와 비슷한 이미지를 생성함

### 7.2 Loss와 학습 방향
- Discriminator: 진짜엔 1, 가짜엔 0을 내도록 → 판별 정확도를 **크게** 하려고 노력 (error를 minimize)
- Generator: 자기 이미지에 대한 D의 판별이 틀리도록 → D의 성능을 **작게** 하려고 노력 (D의 error를 maximize, 즉 D(G(z))를 1로 만들려고 함)
- 표준 목적함수 (minimax game):

$$
\min_G \max_D V(D, G) = \mathbb{E}_{x \sim p_{data}}[\log D(x)] + \mathbb{E}_{z \sim p_z}[\log(1 - D(G(z)))]
$$

  - 읽는 법: "G는 V를 최소화, D는 V를 최대화"
  - 첫 항: 진짜 x에 대해 D(x)가 1에 가까울수록 커짐
  - 둘째 항: 가짜 G(z)에 대해 D(G(z))가 0에 가까울수록 커짐 → D는 키우고, G는 D(G(z))를 1에 가깝게 만들어 줄이려 함

### 7.3 왜 학습 데이터와 비슷한 이미지가 나오는가
- 판별자는 학습 데이터(진짜)를 보고 진짜의 특징을 배움
- 그래서 생성자는 **학습 데이터와 비슷한 종류·스타일의 이미지를 만들어야만** 판별자를 속일 수 있음
- 결과적으로 생성자가 만든 데이터의 분포가 학습 데이터 분포에 가까워짐
- 학습 데이터가 사람 얼굴뿐이면, 학습 후 random noise에서 생성된 이미지도 **사람 얼굴**임 (실존하지 않는 얼굴)

### 7.4 네트워크 구조
- 정해진 구조가 따로 있는 게 아니라, **분류(classification) 네트워크와 생성(generation) 네트워크 두 개면 무엇을 써도 됨**
- 일반적으로 (DCGAN 등)
  - **Generator**: upsampling network — **fractional-strided convolution (Transposed Convolution)** 으로 작은 noise 벡터를 큰 이미지로 키움
  - **Discriminator**: 일반 **CNN 분류기** (출력 뉴런 1개, 진짜일 확률)

### 7.5 학습 과정 시각화 (GAN Lab 데모)
- 학습 데이터가 2차원 평면에 특정 모양으로 분포한다고 가정하고 G와 D를 학습시킴
- 처음엔 G가 만든 점들이 실제 데이터와 멀리 떨어져 있음
- 학습이 진행될수록 G가 만든 데이터의 분포가 **real data 분포와 비슷해짐**
- 참고 데모: GAN Lab (poloclub.github.io/ganlab), GAN Playground

### 7.6 VAE vs. GAN 간단 비교

| | VAE | GAN |
|---|---|---|
| 구성 | Encoder + Decoder | Generator + Discriminator |
| 학습 | Reconstruction loss + KL loss | G와 D의 적대적 경쟁 (minimax) |
| 생성 | N(0,1)에서 z sampling → Decoder | random noise → Generator |
| 장점 | 학습 안정적, latent 분포가 정돈됨, 빠른 sampling | **고화질(선명)**, 빠른 sampling |
| 단점 | **blurry** | 학습 불안정, mode collapse(다양성 부족) |

> 14주차: Conditional GAN, pix2pix, CycleGAN, StyleGAN, GAN/VAE/Diffusion trilemma, Diffusion, Stable Diffusion으로 이어짐

---

## 자가 점검 체크리스트

- [ ] AI 발전 4단계(인식 → 생성 → 에이전트 → 물리적)를 말할 수 있는가?
- [ ] unsupervised learning이 찾는 hidden structure 4가지(clustering, dimensionality reduction, feature learning, density estimation)와 각각의 용도를 말할 수 있는가?
- [ ] Manifold Hypothesis를 설명하고, 차원 축소를 해도 정보 loss가 크지 않은 이유를 말할 수 있는가?
- [ ] 차원의 저주가 무엇이고, 왜 차원을 줄여 처리하는지 설명할 수 있는가?
- [ ] 640×480×3 이미지가 몇 차원인지, CNN·PCA/t-SNE로 어떻게 줄어드는지 설명할 수 있는가?
- [ ] Discriminative model과 Generative model의 차이, 생성 모델 학습의 목적을 말할 수 있는가?
- [ ] Explicit density model의 확률 분해식 $P(X)=\prod P(x_k|x_1..x_{k-1})$을 쓰고 의미를 설명할 수 있는가?
- [ ] PixelRNN과 PixelCNN이 학습/생성 시 참고하는 픽셀 범위를 표로 비교할 수 있는가?
- [ ] PixelCNN으로 640×480 이미지 생성 시 forward 횟수(640×480번)와 출력 뉴런 수(256개)·의미를 답할 수 있는가?
- [ ] AutoEncoder의 구조와, 정답을 바꿔 쓰는 4가지 용도(차원 축소, denoising, super-resolution, segmentation)를 말할 수 있는가?
- [ ] Standard AutoEncoder로 이미지 생성이 어려운 이유(latent 분포가 불규칙·불연속)를 설명할 수 있는가?
- [ ] VAE의 핵심 아이디어와 두 loss(Reconstruction-MSE, Latent-KL)가 각각 무엇을 맞추는지 설명할 수 있는가?
- [ ] Reparameterization trick $z=\mu+\sigma\varepsilon$을 쓰고, 왜 필요한지와 숫자 예시를 계산할 수 있는가?
- [ ] latent 차원이 클 때/작을 때의 장단점을 말할 수 있는가?
- [ ] GAN의 Generator와 Discriminator의 역할, 출력(Real 1 / Fake 0), 학습 방식(번갈아 학습)을 설명할 수 있는가?
- [ ] GAN minimax 목적함수에서 D와 G가 각각 무엇을 최대화/최소화하는지 설명할 수 있는가?
- [ ] GAN 학습 후 무엇을 사용해 이미지를 생성하는지, Generator/Discriminator의 일반적 구조를 말할 수 있는가?
- [ ] VAE와 GAN의 장단점(blurry vs. 학습 불안정)을 비교할 수 있는가?
