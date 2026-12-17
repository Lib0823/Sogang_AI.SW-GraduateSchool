# 딥러닝기초 14주차 — 조건부 GAN·StyleGAN과 Diffusion / Stable Diffusion

> 강의자료: Lecture 12 Generative Models (Image) — VAE, GAN, Diffusion 후반부 (Conditional GAN ~ Concluding Remarks, CLIP 참고자료)
> 강의일: 2026.12.07 (월)

---

## 0. 이번 주 흐름 한눈에 보기

```
Conditional GAN → pix2pix(paired) → Cycle GAN(unpaired) → StyleGAN (스타일 기반 생성기)
   → GAN vs VAE vs Diffusion 비교 (Trilemma)
   → Diffusion: Forward(잡음 추가) / Reverse(잡음 제거), U-Net 노이즈 예측기
   → Stable Diffusion = Diffusion + Latent Space + Text Conditioning(CLIP)
   → 유명 모델(DALL·E 2, Imagen, Midjourney, Stable Diffusion)
   → 응용(Img2Img, Inpainting, Outpainting, Text-to-Video) → 멀티모달 생성
```

---

## 1. 조건부 생성과 스타일 변환 — Conditional GAN, pix2pix, Cycle GAN

### 1.0 Conditional GAN (CGAN)
- **표준 GAN은 생성되는 이미지를 제어할 수 없음**. 이유:
  ① 생성기 입력이 랜덤 초기화된 잡음 z뿐이고
  ② 생성기는 "실제와 비슷한" 데이터를 만들려고만 할 뿐, **어떤 데이터인지는 신경 쓰지 않음** (MNIST라면 숫자 몇이 나올지 모름)
- CGAN: **생성기와 판별자 모두에 조건 c(클래스 라벨, 속성 등)를 추가 입력**으로 줌 → 원하는 특성의 데이터를 "내 입맛대로" 생성
  - 생성기: $G(z, c)$, 판별자: $D(x, c)$ → "조건 c에 맞는 진짜 이미지인가"를 판별
  - 예: MNIST에서 c = "7"을 주면 숫자 7만 생성

### 1.1 pix2pix — Paired Image-to-Image Translation
- 영상처리의 많은 작업(필터링, 엣지 검출, 컬러화, 복원, 잡음 제거, 분할, 깊이 추정 등)은 **입력 이미지 → 출력 이미지 변환**으로 볼 수 있음
- pix2pix: **입력 이미지 자체를 조건으로** 쓰는 Conditional GAN → 이미지 생성을 랜덤 잡음에서 시작하지 않음
- 구조
  - **Generator: U-Net (AutoEncoder + skip connection)** — 입력 이미지의 구조를 유지하며 변환
  - **Discriminator: CNN 분류기** (출력 뉴런 1개, 진짜/가짜)
- Loss = **cGAN loss** + **L1 loss(만들어진 이미지와 실제 정답 이미지의 차이)**
- 예: 스케치 → 사진(Sketch2Image), 흑백 → 컬러, 지도 ↔ 항공사진
- **문제점**: 학습하려면 입력 이미지에 대한 **정답 이미지가 항상 쌍(paired)으로 필요**함 → Cycle GAN 등장 배경

### 1.2 Cycle GAN 핵심
- **Unpaired image-to-image translation**: 입력–정답 쌍(pair) 없이, **두 도메인의 이미지 집합**(예: 말 사진 묶음 / 얼룩말 사진 묶음)만으로 스타일 변환 생성기를 학습함
- 즉, **어떤 두 클래스의 이미지를 모아놓느냐**에 따라 그 두 스타일 사이를 변환하는 생성기를 만들 수 있음 (말↔얼룩말, 여름↔겨울, 사진↔모네 그림 등)
- 양방향 생성기 2개(G: X→Y, F: Y→X) + 도메인별 판별자 2개를 동시에 학습함
- **Cycle consistency loss**: X → Y → X로 한 바퀴 돌린 결과가 원본과 같아야 함
  - 정답 이미지가 없으니 "복원된 이미지 vs 원본 입력"을 비교해서 차이가 크면 벌점을 줌
  - $\mathcal{L}_{cyc} = \|F(G(x)) - x\|_1 + \|G(F(y)) - y\|_1$

### 1.3 Cycle GAN 문제점
- **모양(형태) 변화가 어려움**: 주로 색감·질감(텍스처)만 바꾸는 방식이라, 사과→오렌지는 되지만 개↔고양이처럼 형태가 달라야 하는 변환은 잘 안 됨
- **학습 데이터 분포에 민감함**: 학습 데이터에 없던 상황이 들어오면 엉뚱하게 변환됨
  - 예: 말 위에 탄 사람 사진을 넣으면 사람까지 얼룩말 무늬로 바뀜 → 얼룩말 학습 데이터에 "사람이 말을 탄" 사진이 없었기 때문

---

## 2. StyleGAN [CVPR 2019]

> *A Style-Based Generator Architecture for Generative Adversarial Networks* (NVIDIA)

### 2.1 기본 아이디어
- 기존 GAN에서 **판별자(Discriminator)나 Loss는 그대로 두고 오로지 생성기(Generator) 구조만 수정**함
- Style transfer 분야에서 쓰던 **AdaIN(Adaptive Instance Normalization)** 을 처음으로 생성기 구조에 도입함
- 결과: 고해상도(1024×1024) 얼굴 이미지를 생성하면서, **자세·얼굴형·머리색 같은 스타일을 층(해상도)별로 따로 조절**할 수 있게 됨

### 2.2 Style Transfer와 AdaIN
- Style transfer: **콘텐츠 이미지 + 스타일 이미지**를 주면, 콘텐츠(형태)는 유지하고 스타일(화풍·색감)만 바꾼 그림을 만들어줌
  - Content loss $L_c$: 결과가 콘텐츠 이미지의 형태를 유지하도록
  - Style loss $L_s$: 결과가 스타일 이미지의 통계(화풍)를 따르도록
- **AdaIN 수식**

$$
\text{AdaIN}(x, y) = \sigma(y)\left(\frac{x - \mu(x)}{\sigma(x)}\right) + \mu(y)
$$

  - 읽는 법: x(콘텐츠 특징 맵)를 **자기 평균 μ(x)·표준편차 σ(x)로 정규화**해서 원래 스타일을 지우고, **스타일 쪽 표준편차 σ(y)를 곱하고 평균 μ(y)를 더해** 새 스타일을 입힘
  - 채널별로 수행함 (Instance Normalization 기반)
  - StyleGAN에서는 μ(y), σ(y) 대신, 스타일 벡터 w를 affine 변환(A)해서 얻은 **스케일 $y_s$(γ)와 바이어스 $y_b$(β)** 를 사용함

$$
\text{AdaIN}(x_i, y) = y_{s,i}\,\frac{x_i - \mu(x_i)}{\sigma(x_i)} + y_{b,i}
$$

  - 간단 예시: 어떤 채널 값이 평균 10, 표준편차 2라면 값 14는 정규화 후 (14−10)/2 = 2. 새 스타일이 γ=3, β=5이면 3×2+5 = 11이 됨 → **분포의 모양(상대 위치)은 유지하고 평균·분산(스타일)만 교체**하는 것임

### 2.3 StyleGAN 생성기 구성 요소 (6가지)

| # | 구성 요소 | 역할 |
|---|---|---|
| ① | **Mapping Network** | 잠재 벡터 z(512차원)를 8층 FC 네트워크로 **중간 잠재 벡터 w** 로 변환. z 공간의 얽힘(entanglement)을 풀어서 각 차원이 특징을 더 독립적으로 표현하게 함 |
| ② | **AdaIN** | w를 affine 변환한 γ, β로 각 합성 층의 특징 맵 스타일을 조절 |
| ③ | **Noise Injection** (stochastic variation) | 층마다 랜덤 노이즈를 더해 머리카락 결, 주근깨, 모공 같은 **확률적 세부 표현**을 만듦 |
| ④ | **Constant Input** | 생성기 입력을 z가 아니라 **학습된 4×4 상수 텐서**로 시작. 이미지 내용은 오직 스타일(w)과 노이즈로 결정됨 |
| ⑤ | **Progressive Growing** | ProGAN 방식처럼 저해상도(4×4)부터 고해상도(1024×1024)로 점진적으로 층을 키우며 학습 |
| ⑥ | **Style Mixing** | 서로 다른 두 잠재 벡터(w₁, w₂)를 층마다 나눠 적용해 두 이미지의 스타일을 섞음 |

- 생성 흐름: `잠재 벡터 z → 매핑 네트워크 → 중간 잠재 벡터 w → (해상도별 합성 층에 AdaIN으로 주입) → 학습된 4×4 상수에서 시작해 저해상도→고해상도 → 생성 이미지`
- 해상도를 높일 때는 업샘플링 후 합성곱(conv)으로 처리함

### 2.4 층(해상도)별로 조절되는 스타일

| 층 구분 | 해상도 | 조절되는 특징 |
|---|---|---|
| **Coarse** (거친 특징) | 4² ~ 8² | 자세(pose), 전체 헤어스타일, 얼굴형, 안경 유무 |
| **Middle** (중간 특징) | 16² ~ 32² | 세부 헤어스타일, 눈 뜸/감음 등 얼굴 부분 특징 |
| **Fine** (세부 특징) | 64² ~ 1024² | 색상 전반(눈·머리색, 조명), 질감 |

- **Style Mixing 예**: A 이미지의 코드를 저해상도 층(1~3층)에, B 이미지의 코드를 고해상도 층(4~6층)에 넣으면 → **A의 구도·형태 + B의 색감·질감**을 가진 이미지가 나옴
- 즉, 두 개의 잠재 벡터를 합쳐서 새로운 그림을 만들어내는 것임

### 2.5 GAN 학습 방식 (복습)
- 판별자 D 업데이트: G는 고정, 실제 이미지는 "진짜", 생성 이미지는 "가짜"로 판별하도록 학습
- 생성자 G 업데이트: D는 고정, 생성 이미지가 D에게서 높은 "진짜 점수"를 받도록 학습
- 이 두 단계를 번갈아 반복함
- 응용: 가상 인물 생성, 얼굴 속성 편집(나이·표정), 스타일 혼합, 전신 인물 생성(StyleGAN-Human)

---

## 3. GAN vs VAE vs Diffusion — Generative Model Trilemma

### 3.1 구조 비교

| 모델 | 구조 | 학습 방식 |
|---|---|---|
| **GAN** | 생성기 G(z) → x′, 판별자 D(x) → 0/1 | 적대적 학습(Adversarial training) |
| **VAE** | 인코더 $q_\phi(z\|x)$ → z → 디코더 $p_\theta(x\|z)$ | 변분 하한(ELBO) 최대화 = 재구성 손실 + KL divergence |
| **Flow 기반** | 가역 변환 f(x) → z, 역변환 $f^{-1}(z)$ → x | 정확한 likelihood 최대화 |
| **Diffusion** | x₀ → x₁ → … → z (잡음 추가) 후 역방향으로 복원 | 가우시안 잡음을 점진적으로 더한 뒤 되돌리는 법을 학습 |

### 3.2 Trilemma — 세 가지 목표를 동시에 만족하기 어려움
세 가지 바람직한 성질:
1. **High Quality Samples** (고품질)
2. **Fast Sampling** (빠른 생성)
3. **Mode Coverage / Diversity** (다양성, 학습 데이터 분포를 골고루 커버)

| 모델 | 고품질 | 빠른 샘플링 | 다양성(Mode coverage) |
|---|:---:|:---:|:---:|
| **GAN** | O | O | X (mode collapse — 비슷한 이미지만 생성되는 문제) |
| **VAE / Flow** | X (흐릿한 이미지) | O | O |
| **Diffusion** | O | X (스텝이 많아 느림) | O |

- 정리: **GAN = 품질+속도, VAE = 속도+다양성, Diffusion = 품질+다양성(학습도 안정적)이지만 느림**

---

## 4. Diffusion Model

### 4.1 Diffusion이란?
- 원래 **비평형 통계물리학**의 개념: "입자/분자가 **농도가 높은 곳에서 낮은 곳으로** 농도 기울기에 의해 이동하는 현상"
  - 예: 물에 잉크 한 방울을 떨어뜨리면 점점 퍼져서 결국 균일해짐
- 이미지에 적용: 이미지(정돈된 상태)에 잡음을 계속 더하면 결국 **완전한 랜덤 잡음(균일한 상태)** 이 됨 → 이 과정을 **거꾸로 되돌리는 법**을 학습하면 잡음에서 이미지를 만들 수 있음

### 4.2 기본 아이디어: 잡음에서 이미지를 만든다

**① Forward Diffusion (정방향 확산)**
- 원본 이미지 $x_0$에 가우시안 잡음을 조금씩 단계별로 추가 → $x_1, x_2, \dots, x_T$
- 충분히 반복하면 $x_T$는 순수 잡음(정규분포)이 됨
- 이 과정은 **정해진 규칙**으로 잡음을 섞는 것이라 **학습할 필요가 없음**

**② Reverse Diffusion (역방향, Denoising)**
- 순수 잡음 $x_T$에서 시작해 단계마다 **"이 단계에서 제거해야 할 잡음"을 예측해서 빼줌** → $x_{T-1}, \dots, x_0$
- 이 잡음 예측을 신경망(Denoising Network, 주로 **U-Net**)이 담당하며, **이 부분만 학습 대상**임
- 잡음을 걷어내며 데이터가 있는 공간(manifold)으로 다시 돌아오게 하는 과정임

**핵심**: "잡음 제거"를 학습하면, 잡음에서 시작해 **학습 데이터에 없던 새로운 이미지**를 생성할 수 있음

### 4.3 Self-Supervised Learning으로 학습
- 학습 데이터의 모든 이미지에 대해 Forward 과정을 돌려서 **각 단계에서 추가한 잡음을 미리 만들어 둠**
- 이 "추가한 잡음"이 곧 각 Denoising step에서 신경망이 맞혀야 할 **정답**임
- 사람이 라벨을 달 필요 없이 데이터에서 정답을 자동 생성하므로 **자기지도학습(Self-supervised learning)** 임

### 4.4 Denoising Network = Noise Predictor (U-Net)
- 일종의 **AutoEncoder 형태의 Image-to-Image 변환기** 를 학습함
  - **입력**: t단계의 잡음 섞인 이미지 $x_t$ (+ 단계 t, + 조건 c)
  - **출력**: 제거해야 할 잡음 이미지 $\hat{\epsilon}$
- 학습 목표: 예측한 잡음과 실제로 넣은 잡음의 차이를 최소화

$$
\mathcal{L} = \mathbb{E}_{x_0, \epsilon, t}\left[\,\|\epsilon - \epsilon_\theta(x_t, t)\|^2\,\right]
$$

  - 읽는 법: ε = Forward에서 실제로 넣은 잡음(정답), $\epsilon_\theta(x_t, t)$ = U-Net이 예측한 잡음. 둘의 차이 제곱(MSE)을 줄이도록 학습함
- 얼굴 이미지만으로 학습하면 추론 시 얼굴 이미지가 생성됨 (단, 조건이 없으면 **어떤 얼굴이 나올지는 제어 불가** → Unconditional generation)

### 4.5 왜 여러 단계(step)로 나누는가?
1. **점진적 변화로 더 정밀한 생성**: 한 번에 많은 잡음을 제거하려 하면 예측이 어렵고 불안정해 **아티팩트(artifact)** 가 생기기 쉬움. 조금씩 제거하면 자연스럽고 세밀하게 복원됨
2. **학습 안정성과 생성 품질 향상**: 각 단계는 "약간의 잡음만 제거"하는 비교적 쉬운 문제라 학습이 안정적임
3. **확률적 모델링을 위한 중간 상태 유지**: 각 단계가 확률분포 기반 중간 상태를 가져서 다양한 샘플 생성 가능 → 생성 다양성 증가
4. **시간–품질 trade-off 조절**: 스텝이 많을수록 품질은 좋아지지만 시간이 오래 걸림. 사용자가 속도와 품질 사이에서 선택 가능
   - 예: **DDIM**(Denoising Diffusion Implicit Models)은 적은 스텝으로도 빠르게 샘플링하도록 설계됨

### 4.6 이미지 생성 과정 (조건 없음 → 랜덤 이미지)
1. 완전한 랜덤 잡음 이미지를 만들고, 노이즈 예측기에게 잡음을 예측하게 함
2. 예측한 잡음을 이미지에서 뺌
3. 1~2를 정해진 횟수만큼 반복 → 개 또는 고양이 이미지가 나옴 (어느 쪽이 나올지는 제어 불가)

### 4.7 표준 Diffusion의 한계와 해결책

| 문제 | 해결 방법 |
|---|---|
| ① 무엇을 생성할지 **제어할 수 없음** (개냐 고양이냐) | **Conditioning / Guided Denoising** (텍스트 조건 등) |
| ② 픽셀 공간에서 동작해 **계산이 매우 느림** (512×512×3 = 786,432차원) | **Latent Space Diffusion** (→ Stable Diffusion) |
| ③ **Denoising 스텝이 너무 많음** (생성/학습 시간 김) | **DDPM**의 한 번에 계산하는 학습 방식, **DDIM** 등 빠른 샘플링 |

---

## 5. 빠른 학습 — 표준 확산 vs DDPM

### 5.1 표준 확산(순방향 과정)
- $x_0 \to x_1 \to x_2 \to \cdots \to x_t$ 로 **가우시안 잡음을 단계별로 하나씩** 추가
- t단계 이미지를 얻으려면 t번 반복해야 해서 느림

### 5.2 DDPM(Denoising Diffusion Probabilistic Models)의 실제 학습
- 임의의 단계 t의 잡음 이미지를 **원본 $x_0$에서 한 번에 계산**함

$$
x_t = \sqrt{\bar{\alpha}_t}\,x_0 + \sqrt{1-\bar{\alpha}_t}\,\epsilon, \qquad \epsilon \sim \mathcal{N}(0, I)
$$

  - 읽는 법: $\bar{\alpha}_t$("알파 바 t")는 t가 커질수록 1에서 0으로 줄어드는 값(누적 신호 비율)
  - t가 작으면 $\bar\alpha_t \approx 1$ → 거의 원본, t가 크면 $\bar\alpha_t \approx 0$ → 거의 잡음
  - 예시: $\bar\alpha_t = 0.64$ 이면 $x_t = 0.8\,x_0 + 0.6\,\epsilon$ (원본 80% + 잡음 60% 비율로 섞음, 0.8² + 0.6² = 1)
- 같은 원본 $x_0$에서 출발하면 **단계별로 더한 결과와 한 번에 계산한 결과는 같은 확률분포**를 따름 → 학습 때는 랜덤한 t를 뽑아 바로 계산하면 됨
- 학습: 신경망에 $(x_t, t)$를 입력해 잡음 ε을 예측
- **이미지 생성은 여전히 역순으로 한 단계씩**: $x_T$(무작위 잡음) → $x_{T-1}$ → … → $x_0$(새 이미지)

### 5.3 대표적인 Diffusion 방법/구조

| 이름 | 특징 |
|---|---|
| **DDPM** | 반복적인 잡음 제거로 이미지를 생성하는 기본 방법 |
| **DDIM** | 같은 학습된 denoiser를 쓰되 **더 적은 샘플링 스텝**으로 생성 |
| **DiT** (Diffusion Transformer) | Denoising 네트워크로 U-Net 대신 **Transformer** 사용 |

---

## 6. Stable Diffusion (Text-Guided Image Generation)

$$
\text{Stable Diffusion} = \text{Basic Diffusion} + \text{Diffusion in Latent Space} + \text{(Text) Guided Diffusion (Prompt, CLIP)}
$$

### 6.1 (1) Latent Diffusion Model
- 고차원 픽셀 공간(512×512×3 = 786,432차원) 대신 **VAE로 이미지를 잠재 공간(4×64×64 = 16,384차원)으로 압축**한 뒤 거기서 Diffusion을 수행함 → 약 48배 작아져 **훨씬 빠름**
- **VAE 구성**
  - **Encoder**: 이미지 → 저차원 잠재 표현(latent vector z). 이미지에 꼭 필요한 정보만 저차원으로 담은 벡터임
  - **Decoder**: 잠재 표현 → 이미지 복원
- Forward/Reverse diffusion은 모두 **잠재 공간에서** 일어남
  - 학습 시 이미지에 잡음을 넣는 대신 **잠재 표현에 latent noise를 넣음**

**왜 잠재 공간으로 압축해도 정보가 거의 손실되지 않는가? → Manifold Hypothesis**
- 자연 이미지는 랜덤하지 않고 **규칙성이 높음**
  - 얼굴은 눈·코·뺨·입 사이에 정해진 공간 관계가 있고, 개는 다리가 4개이고 특정한 모양을 가짐
- 따라서 고차원 데이터도 실제로는 훨씬 낮은 차원의 매니폴드 위에 놓여 있어 저차원으로 표현 가능함

**잠재 공간에서의 Reverse Diffusion (생성 과정)**
1. 랜덤 잠재 행렬(latent noise)을 생성
2. 노이즈 예측기(U-Net)가 잠재 행렬의 잡음을 예측
3. 예측한 잡음을 잠재 행렬에서 뺌
4. 2~3을 정해진 sampling step만큼 반복
5. **VAE 디코더**가 최종 잠재 행렬을 이미지로 변환

**학습 파이프라인 (2단계)**

```
[Data x] → Encoder q(z₀|x) → z₀ → Diffusion(가우시안 잡음 추가) → z_T
[복원 x] ← Decoder p(x|z₀) ← z₀ ← Denoising ← z_T
   └ VAE 학습: 재구성 손실 + KL-Divergence      └ Noise Predictor 학습: 잡음 차이(Noise Difference)
```

1. **VAE 학습**: 이미지 ↔ 잠재 공간 변환 담당. 일반 VAE Loss(재구성 손실 + KL-divergence)로 대규모 이미지 데이터셋(예: LAION)에서 **먼저** 학습
2. **Diffusion Model(U-Net) 학습**: 학습된 VAE로 이미지 → latent 변환 후, latent에 잡음을 넣고 이를 예측하도록 학습. **이때 VAE는 고정(freeze)** 되어 학습되지 않음

### 6.2 (2) Conditioning — 잡음 제거를 원하는 방향으로
- 목적: 노이즈 예측기를 **원하는 방향으로 조종(steer)** 해서, 예측한 잡음을 빼고 나면 우리가 원하는 이미지가 나오도록 함
- 학습 데이터: **<이미지, 텍스트 캡션> 쌍** (예: "Giant oak tree in a sunlit meadow"와 그 사진)
- 조건 정보로 텍스트, 이미지, 의미 지도(semantic map) 등을 쓸 수 있음

**Stable Diffusion 학습 과정 (Training)**
1. 학습 이미지 → **VAE Encoder** → 잠재 벡터
2. 랜덤 단계 t를 뽑고, Noise Scheduler로 잡음을 섞어 **t-step의 noisy latent** 를 만듦 (이때 넣은 잡음 = 정답)
3. 텍스트 캡션 → **CLIP Text Encoder** → 텍스트 임베딩
4. **U-Net(학습 대상)** 이 noisy latent + t + 텍스트 임베딩을 받아 **주어진 텍스트 조건 하에서** 잡음을 예측
5. 예측한 잡음 vs t-step에서 넣은 잡음 → **Loss** → 역전파로 U-Net 업데이트

**텍스트 조건부 Diffusion 상세 — CLIP으로 문장을 이미지 생성에 연결**
- ① 텍스트 처리 (조건 c 생성)
  - 프롬프트(예: "a cat wearing a yellow hat") → **토크나이저**로 토큰화 → **사전학습된 CLIP Text Encoder (고정)** → 토큰별 임베딩 시퀀스 c
  - 문장 전체를 하나의 번호로 바꾸는 게 아니라 **문맥을 담은 토큰 벡터 시퀀스**로 표현함 (SD 1.x 기준 77토큰 × 768차원)
- ② 이미지 생성 (조건부 Diffusion)
  - 무작위 잡음 $z_T$ → U-Net이 $\epsilon_\theta(z_t, t, c)$ 예측 → 스케줄러가 잡음 제거 → … 반복 → 최종 $z_0$ → **VAE 디코더** → 이미지
  - **같은 문장 조건 c를 매 단계마다 사용**함
- ③ **Cross-Attention** 이 하는 일
  - **Q** = 잠재 이미지 특징, **K, V** = 텍스트 임베딩 c
  - 이미지의 각 위치가 "어떤 단어와 관련 있는지"를 골라서 그 정보를 결합함 → 텍스트가 반영된 이미지 특징
  - 예: 고양이 모양 영역은 "cat"을, 머리 위 영역은 "yellow hat"을 참조함
- ④ 학습 단계 정리
  - (1) CLIP 사전학습: 맞는 이미지–문장 쌍을 가깝게 (CLIP 자체가 그림을 그리지는 않음)
  - (2) 조건부 확산 모델 학습: (설명문, 잡음 섞인 이미지, 정답 잡음)으로 **U-Net 학습**
  - 대표적 구성: **CLIP은 보통 고정, U-Net과 Cross-Attention 가중치 갱신**
- 텍스트 인코더·조건 결합 방식은 모델마다 다르며, 모든 Diffusion 모델이 CLIP을 쓰는 것은 아님 (예: Imagen은 T5)

**이미지 생성 (Inference) 흐름**

```
Prompt "A dog wearing a hat"
  → CLIP Tokenizer → Token to Embedding → Text Embeddings (1×77×768)
Gaussian Noise Latent (1×4×64×64)
  → U-Net (텍스트 조건) + Scheduler(잡음 제거 알고리즘)  ── N번 반복
  → Conditioned Latents (1×4×64×64)
  → VAE Decoder → Output Image (3×512×512)
```

### 6.3 Stable Diffusion 학습 데이터
- 대규모 **이미지–텍스트 쌍**으로 학습 → 텍스트 설명을 이해하고 그에 맞는 이미지를 생성하는 능력을 학습함
- 대표 데이터셋
  - **LAION-5B**: 독일 비영리단체 LAION(Large-scale AI Open Network)이 2022년 3월 공개. CLIP으로 필터링한 약 **58억 5천만 개 이미지–텍스트 쌍** (영어 23억 쌍, 100개 이상 비영어 22억 쌍, 언어 무관 텍스트 약 10억 쌍)
  - **COCO**: 일상 사물 이미지 + 캡션
  - **Flickr30K**: Flickr 이미지 3만 장, 이미지당 캡션 5개
- 전처리: 이미지 크기 통일(예: 512×512), 텍스트 정제
- 학습 데이터에 다양한 스타일·장르·사물이 포함되어 있어 폭넓은 텍스트 설명에 대응 가능함

**학습 데이터가 결과를 결정함**
- 생성되는 이미지의 스타일은 **학습 데이터의 스타일**을 따름
  - 애니메이션 그림만으로 학습(또는 파인튜닝)하면 애니메이션 그림이 나옴
- 오픈소스이므로 특정 스타일 데이터로 파인튜닝한 변형 모델이 많음 (Hugging Face에 수만 개)
  - **Anything V3**: 애니메이션 캐릭터 스타일
  - **Robo Diffusion**: 로봇 이미지
  - **Arcane Diffusion**: TV 시리즈 Arcane 화풍
  - **Open Journey**: Midjourney가 생성한 이미지로 학습해 Midjourney 스타일 재현
  - **Mo-Di Diffusion**: Pixar 풍 캐릭터
  - **disney_style_xl**: 디즈니 풍
- (참고) 생성 이미지 판별 단서: 손가락 개수가 이상하거나, 양쪽 눈 색깔이 다른 경우가 많았음. 다만 모델이 개선되면서 이런 오류는 점점 줄어듦

### 6.4 (3) 생성 시 주요 파라미터

| 파라미터 | 의미 |
|---|---|
| **Prompt** | 생성할 이미지를 설명하는 텍스트 (조건) |
| **Inference steps (Diffusion steps)** | Denoising을 몇 단계로 할지. 많을수록 정밀하지만 느림 (예: 10 / 25 / 50 steps) |
| **Resolution** | 생성 이미지 해상도(가로×세로) |
| **Guidance scale** | 텍스트 조건을 **얼마나 강하게** 반영할지 |
| **Seed** | 초기 잡음을 정하는 난수 시드 |

**Guidance scale (Classifier-Free Guidance, CFG)**
- U-Net으로 **조건 있는 잡음 예측**과 **조건 없는 잡음 예측**을 둘 다 계산하고, 그 차이를 w배 키워서 씀

$$
\hat{\epsilon} = \epsilon_\theta(z_t, t, \varnothing) + w\,\big(\epsilon_\theta(z_t, t, c) - \epsilon_\theta(z_t, t, \varnothing)\big)
$$

  - 괄호 안 = "텍스트 조건 때문에 생긴 방향". w(guidance scale)가 클수록 프롬프트를 더 충실히 따름
  - w가 너무 크면 색이 과포화되거나 부자연스럽고 다양성이 줄어듦, 너무 작으면 프롬프트를 잘 안 따름 (보통 7 안팎을 많이 씀)

**Step 수에 따라 결과가 다른 이유**
- 시드를 고정하면 같은 초기 잡음에서 출발하지만, Step 수를 바꾸면 잡음 → 이미지로 가는 **계산 경로가 달라져서** 최종 이미지도 달라질 수 있음

---

## 7. CLIP (Contrastive Language-Image Pre-Training)

### 7.1 개요
- OpenAI, 2021년 1월 공개. 비전+텍스트를 다룬 대표적인 **멀티모달 모델**
- 인터넷에서 수집한 **(이미지, 텍스트) 쌍 4억 개**로 학습 (웹 이미지 + alt 태그/캡션). 참고로 ImageNet은 약 1,400만 장
- 구성: **Image Encoder** (ResNet 또는 Vision Transformer) + **Text Encoder** (Transformer)
- 두 인코더가 이미지와 텍스트를 **같은 512차원 임베딩 공간**으로 보냄

### 7.2 학습 방법 — Contrastive Learning(대조 학습)
1. 배치에 N개의 (이미지, 설명문) 쌍을 구성
2. 이미지 인코더 → 이미지 벡터 $I_1, \dots, I_N$ / 텍스트 인코더 → 문장 벡터 $T_1, \dots, T_N$ (각각 정규화)
3. 배치의 **모든 조합의 코사인 유사도** $I_i \cdot T_j$ 를 N×N 행렬로 계산
4. **대각선(맞는 쌍, $I_1T_1, I_2T_2, \dots$)은 유사도를 높이고, 나머지(틀린 쌍)는 낮추도록** 두 인코더를 동시에 학습
   - 행 방향(이미지 → 올바른 문장 찾기)과 열 방향(문장 → 올바른 이미지 찾기) 각각 Softmax·교차엔트로피를 구하고 **두 손실을 평균**냄 (온도 파라미터로 유사도 스케일 조절)
- 학습 비용: 592개 V100 GPU로 30일 (AWS 기준 약 100만 달러 수준)

**Contrastive Learning 일반 개념**
- 기준(Anchor)과 **같은 쌍(Positive)은 가깝게**, **다른 것(Negative)은 멀게** 임베딩하도록 학습
- 예: 같은 이미지를 증강(augmentation)한 두 버전은 Positive, 다른 이미지는 Negative

### 7.3 학습 후 얻는 것과 활용
- 이미지와 문장을 **같은 임베딩 공간에서 비교** 가능
  - 이미지 → 가장 잘 맞는 설명 찾기 (Image captioning/검색), 문장 → 이미지 찾기
- **Zero-shot 분류**: 별도 학습 없이 클래스 이름을 "a photo of a {class}" 같은 문장으로 만들어 텍스트 인코더에 넣고, 이미지와 가장 유사한 문장을 정답으로 선택
  - 한 단어 대신 문장 형태로 넣는 이유: 사전학습 때 문장 형태 텍스트를 더 많이 봤기 때문
- **Diffusion과의 연결**: 사전학습된 CLIP Text Encoder로 문장을 조건 임베딩으로 만들어 잡음 예측기에 넣음 (Diffusion 학습에서는 CLIP을 고정하는 구성이 흔함)
- Stable Diffusion v1은 OpenAI CLIP의 텍스트 인코더(ClipText)를, v2는 더 큰 텍스트 모델인 **OpenCLIP**을 텍스트 인코더로 사용
  - 참고로 원래 Latent Diffusion 논문에서는 BERT 계열 텍스트 인코더를 사용함
  - Imagen 논문: **언어 모델을 키우는 것이 이미지 생성 부분을 키우는 것보다 품질 향상 효과가 큼**

### 7.4 CLIP이 해결한 문제
1. **비싼 데이터셋**: ImageNet은 25,000명이 1,400만 장에 22,000개 카테고리를 수작업 라벨링. CLIP은 인터넷에 이미 있는 이미지–텍스트 쌍을 활용
2. **좁은 용도**: ImageNet 모델은 1,000개 클래스만 예측 가능. 새 작업엔 데이터셋 구축·출력 head 추가·파인튜닝 필요. CLIP은 클래스 이름만 텍스트로 알려주면 다양한 분류 작업에 바로 적용
3. **벤치마크 성능 vs 실제 성능 차이**: 기존 모델은 벤치마크에 최적화(기출문제만 공부한 학생처럼)돼 실제 환경에선 성능이 떨어짐. CLIP은 벤치마크 데이터로 학습하지 않고 평가하므로 실제 성능을 더 잘 반영함

### 7.5 한계
- 물체 **개수 세기**, 가장 가까운 차까지의 **거리 추정** 같은 추상적·체계적 작업은 거의 랜덤 수준
- 차 모델, 비행기 기종, 꽃 종류 같은 **세밀한 분류(fine-grained)** 는 전용 모델보다 약함
- 사전학습 데이터에 없던 이미지에 대한 일반화가 약함 (MNIST 손글씨 zero-shot 정확도 88%, 사람은 99.75%)
- 문구(wording)에 민감해서 **프롬프트 엔지니어링**이 필요할 때가 있음

---

## 8. 대표적인 이미지 생성 Diffusion 모델

| 모델 | 개발 | 특징 |
|---|---|---|
| **DALL·E 2** (2022.4) | OpenAI | GLIDE·CLIP·DALL·E 기반. **CLIP + Prior 네트워크 + Decoder** 3개 모델의 조합: 텍스트 → CLIP 이미지 임베딩(Prior) → 확산 디코더로 이미지 생성. 파라미터 35억 개 (DALL·E는 120억 개) |
| **Imagen** (2022.4) | Google | 대형 Transformer 언어 모델 **T5-XXL** 로 텍스트 인코딩 → 64×64 이미지 생성 → 초해상도(super-resolution) 확산 모델로 256×256 → 1024×1024. 즉 **작게 만든 뒤 단계적으로 키우는 방식**이며 픽셀 공간에서 동작 |
| **Midjourney** | Midjourney | 표현력 있는 화풍으로 인기. 완전한 비공개(closed source), 논문 없음. Discord 봇으로 사용 |
| **Stable Diffusion** | StabilityAI | Rombach et al.의 *Latent Diffusion Models* 기반. 이 중 **유일하게 완전 오픈소스**. 잠재 공간에서 동작 |

**Stable Diffusion의 3가지 구성 모델**
1. **Text Encoder**: 텍스트 프롬프트 → 컴퓨터가 읽을 수 있는 벡터
2. **U-Net**: 이미지를 생성하는 Diffusion 모델 본체 (작은 잠재 차원에서 동작)
3. **VAE (Encoder + Decoder)**: 인코더로 이미지 차원 축소, 디코더로 원래 크기 이미지로 복원

---

## 9. Diffusion 모델의 응용

| 응용 | 설명 |
|---|---|
| **Text-to-Image** | 텍스트 프롬프트로 이미지 생성 (예: Stable Diffusion 3.5 Large, 8B 파라미터) |
| **Image-to-Image (Img2Img)** | 기존 이미지의 내용은 유지하면서 텍스트로 원하는 변환 적용 (예: 열기구 축제 사진 → 디즈니·픽사 스타일) |
| **Image Inpainting** | ① 바꿀 영역을 마스크로 지정 → ② 마스크 영역을 어떻게 바꿀지 지시. 불필요한 물체 제거/교체 |
| **Image Outpainting** | 원본 이미지 **바깥 영역**을 이어서 생성해 이미지를 확장 (infinity painting) |
| **Infinite Zoom In/Out** | Inpainting을 응용: 이미지 생성 → 축소해 중앙에 붙여넣기 → 바깥 테두리 마스크 → Inpainting으로 채우기 반복. Zoom Out은 Outpainting의 확장(이미지 크기는 유지) |
| **Palette** | Image-to-Image Diffusion (색 입히기, 인페인팅, 복원 등) |
| **Image Search / Reverse Image Search** | Lexica(생성 이미지와 프롬프트 검색), Ternaus 등 |
| **Text-to-Video** | 텍스트 프롬프트로 영상 생성 |

**Text-to-Video에서 추가되는 것**
- 이미지 생성에 **시간 축(프레임 간 관계)** 학습이 추가됨
  - NVIDIA **Video LDM**: 독립적으로 생성한 프레임 vs 시간 관계를 학습한 프레임 비교 → 시간적 파인튜닝(temporal fine-tuning)으로 프레임 간 일관성 확보
  - Google DeepMind **Veo 3**: 프롬프트에 적힌 인물·배경·대사가 영상과 **소리**에 함께 반영됨
  - OpenAI **Sora**: 장거리 일관성과 **객체 지속성(object permanence)** — 인물/물체가 잠깐 가려지거나 화면을 벗어났다 돌아와도 외형이 유지됨
- 이미지에서 얻은 잠재 벡터(비주얼 인코더)를 바탕으로 영상을 생성하는 방식으로 확장됨

---

## 10. 정리 — 이미지에서 멀티모달 생성으로

### 10.1 생성 모델의 발전 흐름

| 단계 | 대표 기술 | 내용 |
|---|---|---|
| 기초 이미지 생성 | VAE · GAN · Diffusion | 학습한 분포에서 정지 이미지 생성 |
| 조건부 이미지 생성 | Text-to-Image · LDM | 텍스트 등의 조건에 맞춰 이미지의 내용과 스타일 제어 |
| 비디오 생성 | Video Diffusion · DiT | 프레임의 순서를 모델링해 일관된 움직임 생성 |
| 멀티모달 생성 | Multimodal Generation | 여러 형식의 입력을 받아 서로 맞는 결과(영상+음성 등)를 함께 생성 |

- **모델 계열과 생성 범위를 구분할 것**: VAE·GAN·Diffusion은 **생성 방식**이고, DiT는 Diffusion을 구현하는 **Transformer 구조**의 한 예임. 위 흐름은 기능의 확장 방향이며 여러 모델 계열은 지금도 함께 쓰임
- 생성 모델은 **생성되는 데이터의 모달리티(Modality)** 에 따라 텍스트, 코드, 이미지, 음성, 비디오, 3D 등으로 분류할 수 있고, 점점 하나의 모델이 여러 모달리티를 생성하는 방향으로 바뀌고 있음
- NLP 모델 크기는 매년 약 10배씩 증가하는 추세 (BERT 0.34B → GPT-2 1.5B → GPT-3 175B → Switch Transformer 1.6T)

### 10.2 멀티모달 생성 결과의 평가 기준
- **품질**: 각 프레임/이미지를 얼마나 잘 만들었는가
- **시간적 일관성**: 프레임 간 인물·물체의 외형과 움직임이 일관되는가
- **모달리티 간 정합성**: 영상과 오디오(대사, 효과음)가 잘 맞는가
- **조건 충실도**: 프롬프트(텍스트 조건)가 결과에 잘 반영되었는가

---

## 자가 점검 체크리스트

- [ ] 표준 GAN이 생성 이미지를 제어할 수 없는 이유와 CGAN·pix2pix의 해결 방식을 설명할 수 있다
- [ ] Cycle GAN이 paired 데이터 없이 학습할 수 있는 이유(cycle consistency loss)와 한계 두 가지를 설명할 수 있다
- [ ] StyleGAN이 기존 GAN에서 무엇을 바꾸고(생성기만) 무엇을 유지했는지 말할 수 있다
- [ ] AdaIN 수식에서 정규화 부분과 스타일 주입 부분(γ, β)을 구분해서 설명할 수 있다
- [ ] StyleGAN의 6가지 구성 요소(Mapping network, AdaIN, Noise injection, Constant input, Progressive growing, Style mixing)를 나열할 수 있다
- [ ] Coarse / Middle / Fine 층이 각각 어떤 특징을 조절하는지 안다
- [ ] Generative Model Trilemma 세 가지 성질과 GAN·VAE·Diffusion이 각각 무엇을 만족하는지 표로 그릴 수 있다
- [ ] Forward diffusion과 Reverse diffusion의 차이, 그리고 어느 쪽이 학습 대상인지 안다
- [ ] Diffusion이 자기지도학습인 이유(정답 = Forward에서 넣은 잡음)를 설명할 수 있다
- [ ] U-Net(Noise Predictor)의 입력과 출력, Loss를 말할 수 있다
- [ ] 여러 step으로 나눠서 잡음을 제거하는 이유 4가지를 말할 수 있다
- [ ] DDPM의 $x_t = \sqrt{\bar\alpha_t}x_0 + \sqrt{1-\bar\alpha_t}\epsilon$ 식이 학습을 빠르게 하는 이유를 설명할 수 있다
- [ ] Stable Diffusion = Diffusion + Latent Space + Text Conditioning 세 요소를 설명할 수 있다
- [ ] Latent space가 가능한 이유(Manifold hypothesis)를 말할 수 있다
- [ ] Stable Diffusion 학습 시 VAE와 CLIP은 고정, U-Net이 학습 대상임을 안다
- [ ] Cross-Attention에서 Q, K, V가 각각 무엇인지 안다
- [ ] Inference steps, Guidance scale, Resolution, Seed 파라미터의 의미를 설명할 수 있다
- [ ] CLIP의 대조 학습 과정(N×N 유사도 행렬, 대각선 높이고 나머지 낮춤)을 설명할 수 있다
- [ ] CLIP의 zero-shot 분류 방법과 한계를 말할 수 있다
- [ ] DALL·E 2, Imagen, Midjourney, Stable Diffusion의 차이(특히 오픈소스 여부, 픽셀/잠재 공간)를 구분할 수 있다
- [ ] Img2Img, Inpainting, Outpainting의 차이를 안다
- [ ] 멀티모달 생성 결과의 평가 기준(품질, 시간적 일관성, 영상–오디오 정합성)을 말할 수 있다
