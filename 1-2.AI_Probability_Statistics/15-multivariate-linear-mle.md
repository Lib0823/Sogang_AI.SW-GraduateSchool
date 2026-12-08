# 인공지능 확률통계 — 15주차 (2026.12.08)

## Multivariate Gaussian의 Marginal/Conditional · Linear Gaussian System · MLE

> 참고 교재: Murphy, *Probabilistic Machine Learning: An Introduction* (PML1) Ch.3.2–3.3, Ch.4.2
> ⭐ **시험 출제 예고: 4.2.3 Bernoulli 분포의 MLE 유도** (마지막 섹션)

---

## 0. 오늘 수업 흐름 한눈에 보기

```
[1] MVN(다변량 정규분포)을 두 덩어리로 나눔
     → Marginal p(x1), Conditional p(x1 | x2) 공식
     → 핵심 도구: Schur complement, 블록 행렬의 역행렬
[2] Linear Gaussian System:  z(숨은 값) → y(관측값)
     → y를 보고 z를 추정 = "Bayes rule for Gaussians"
     → Posterior precision = Prior precision + 측정 precision
     → 스칼라 예시, 센서 퓨전, 칼만 필터
[3] MLE (Maximum Likelihood Estimation)
     → NLL 최소화 = KL divergence 최소화
     → ⭐ Bernoulli MLE 유도 → θ̂ = N1 / N  (= Binary Cross Entropy 최소화)
```

전체를 관통하는 질문은 하나임:
**"직접 관측 가능한 y를 보고, 직접 볼 수 없는 것(latent variable 또는 parameter)을 어떻게 추정하는가?"**

---

## 1. 기호 읽는 법 (먼저 익숙해질 것)

| 기호 | 읽는 법 | 의미 |
|---|---|---|
| $\mathcal{N}(\mathbf{x} \mid \boldsymbol\mu, \boldsymbol\Sigma)$ | 노멀 x 기븐 뮤, 시그마 | 평균 $\mu$, 공분산 $\Sigma$인 정규분포 |
| $\boldsymbol\Sigma$ | 시그마 (대문자) | Covariance matrix (공분산 행렬) — "얼마나 퍼져 있는가" |
| $\boldsymbol\Lambda = \boldsymbol\Sigma^{-1}$ | 람다 | **Precision matrix** — "얼마나 확실한가" (공분산의 역수 개념) |
| $\lambda = 1/\sigma^2$ | 람다 (스칼라) | 스칼라 precision. 분산이 작을수록 λ가 큼 |
| $\mathbf{x}^\top$ | x 트랜스포즈 | 전치 (열벡터 ↔ 행벡터) |
| $\mathbf{A}^{-1}$ | A 인버스 | 역행렬 |
| $\|\mathbf{A}\|$ | A의 determinant | 행렬식 |
| $\mathbb{I}(y_n = 1)$ | 인디케이터 | 조건이 참이면 1, 거짓이면 0 |
| $\hat\theta_{\text{mle}}$ | 세타 햇 MLE | MLE로 추정한 θ값 |
| $\arg\max_\theta f(\theta)$ | 아그맥스 | f를 최대로 만드는 **θ 값 자체** (최댓값이 아님) |

**precision 감각 잡기**: 분산 $\sigma^2 = 4$ → $\lambda = 0.25$ (불확실), 분산 $\sigma^2 = 0.25$ → $\lambda = 4$ (확실).
→ "정보가 들어오면 precision이 더해진다"는 게 오늘 Gaussian 파트의 핵심임.

---

## 2. 사전 지식: Positive Definite / Semi-definite

공분산 행렬 $\Sigma$가 가져야 하는 성질임.

- **Positive Definite (PD, 양의 정부호)**: $\mathbf{x} \neq 0$인 모든 벡터에 대해
  $$\mathbf{x}^\top \boldsymbol\Sigma \mathbf{x} > 0$$
- **Positive Semi-Definite (PSD, 양의 준정부호)**: 모든 $\mathbf{x}$에 대해
  $$\mathbf{x}^\top \boldsymbol\Sigma \mathbf{x} \ge 0$$
  즉 0이 되는 경우(= 등호)가 허용되면 semi-definite임.

**왜 공분산은 항상 PSD인가?**
아무 벡터 $\mathbf{a}$로 새 확률변수 $s = \mathbf{a}^\top \mathbf{x}$ (x 성분들의 가중합)를 만들면,
$$\text{Var}(s) = \mathbf{a}^\top \boldsymbol\Sigma \mathbf{a}$$
이고, **분산은 절대 음수가 될 수 없으므로** $\mathbf{a}^\top \boldsymbol\Sigma \mathbf{a} \ge 0$ 이다.

- 1차원으로 생각하면 "$\sigma^2 \ge 0$"과 같은 말임. 벡터 버전에서는 $\Sigma$가 identity 형태는 아니지만 계산해 보면 결국 "분산 같은 양"이 나와서 항상 0 이상임.
- 정규분포 pdf에는 $\Sigma^{-1}$과 $|\Sigma|$가 들어가므로 실제로는 역행렬이 존재하는 **PD**여야 함.

---

## 3. 사전 지식: Schur Complement와 블록 행렬의 역행렬

선형대수·고차원 확률 모델링·수치해석에서 반드시 나오는 도구임. MVN의 conditional 공식이 여기서 나옴.

### 3.1 Schur complement 정의

행렬을 4개 블록으로 나눔:
$$\mathbf{M} = \begin{pmatrix} \mathbf{E} & \mathbf{F} \\ \mathbf{G} & \mathbf{H} \end{pmatrix}$$

- **H에 대한 Schur complement**: $\mathbf{M}/\mathbf{H} \triangleq \mathbf{E} - \mathbf{F}\mathbf{H}^{-1}\mathbf{G}$
- **E에 대한 Schur complement**: $\mathbf{M}/\mathbf{E} \triangleq \mathbf{H} - \mathbf{G}\mathbf{E}^{-1}\mathbf{F}$

**스칼라로 감 잡기** ($2\times2$ 행렬 $\begin{pmatrix} a & b \\ c & d\end{pmatrix}$):
$M/d = a - \dfrac{bc}{d} = \dfrac{ad - bc}{d}$ → 분자가 바로 determinant임.

### 3.2 블록 행렬의 역행렬

$$\mathbf{M}^{-1} = \begin{pmatrix} (\mathbf{M}/\mathbf{H})^{-1} & -(\mathbf{M}/\mathbf{H})^{-1}\mathbf{F}\mathbf{H}^{-1} \\ -\mathbf{H}^{-1}\mathbf{G}(\mathbf{M}/\mathbf{H})^{-1} & \mathbf{H}^{-1} + \mathbf{H}^{-1}\mathbf{G}(\mathbf{M}/\mathbf{H})^{-1}\mathbf{F}\mathbf{H}^{-1} \end{pmatrix}$$

- 큰 행렬의 역행렬을 직접 구하는 건 매우 힘듦 → 블록 단위로 쪼개서 구하는 공식임.
- **핵심 포인트**: 역행렬의 왼쪽 위 블록 = $(\mathbf{M}/\mathbf{H})^{-1}$
- 스칼라 확인: 왼쪽 위 = $\dfrac{1}{a - bc/d} = \dfrac{d}{ad-bc}$ → 우리가 아는 $2\times2$ 역행렬 공식과 일치함.

### 3.3 Determinant 분해
$$|\mathbf{M}| = |\mathbf{M}/\mathbf{H}| \cdot |\mathbf{H}|$$

### 3.4 Matrix Inversion Lemma (Woodbury identity)

$$(\mathbf{A} + \mathbf{U}\mathbf{C}\mathbf{V})^{-1} = \mathbf{A}^{-1} - \mathbf{A}^{-1}\mathbf{U}(\mathbf{C}^{-1} + \mathbf{V}\mathbf{A}^{-1}\mathbf{U})^{-1}\mathbf{V}\mathbf{A}^{-1}$$

- 블록 역행렬을 두 가지 순서(E 먼저 / H 먼저)로 계산한 결과를 같다고 놓으면 나오는 항등식임.
- 쓰임새: Linear Gaussian System에서 **"precision 형태" ↔ "covariance 형태"** 두 공식이 같다는 걸 보일 때 사용함 (5.3절).

---

## 4. Multivariate Gaussian의 Marginal과 Conditional

리서치에서도, probability model을 만들 때도 아주 흔하게 쓰는 결과임. 그림(그래프 모델)에 맞게 공분산/precision 행렬을 어떻게 잘 만드느냐가 중요함.

### 4.1 설정: 벡터를 두 덩어리로 나누기

$\mathbf{x} = (\mathbf{x}_1, \mathbf{x}_2)$가 jointly Gaussian일 때,

$$\boldsymbol\mu = \begin{pmatrix} \boldsymbol\mu_1 \\ \boldsymbol\mu_2 \end{pmatrix}, \quad
\boldsymbol\Sigma = \begin{pmatrix} \boldsymbol\Sigma_{11} & \boldsymbol\Sigma_{12} \\ \boldsymbol\Sigma_{21} & \boldsymbol\Sigma_{22} \end{pmatrix}, \quad
\boldsymbol\Lambda = \boldsymbol\Sigma^{-1} = \begin{pmatrix} \boldsymbol\Lambda_{11} & \boldsymbol\Lambda_{12} \\ \boldsymbol\Lambda_{21} & \boldsymbol\Lambda_{22} \end{pmatrix}$$

Joint density는 항상 **marginal × conditional** 로 쪼갤 수 있음 (product rule):
$$p(\mathbf{x}_1, \mathbf{x}_2) = p(\mathbf{x}_2)\, p(\mathbf{x}_1 \mid \mathbf{x}_2)$$

### 4.2 결과 (⭐ 암기)

**Marginal** — 그냥 해당 블록만 뽑으면 됨:
$$p(\mathbf{x}_1) = \mathcal{N}(\mathbf{x}_1 \mid \boldsymbol\mu_1, \boldsymbol\Sigma_{11}), \qquad p(\mathbf{x}_2) = \mathcal{N}(\mathbf{x}_2 \mid \boldsymbol\mu_2, \boldsymbol\Sigma_{22})$$

**Conditional** — $\mathbf{x}_2$를 관측했을 때 $\mathbf{x}_1$의 분포:
$$p(\mathbf{x}_1 \mid \mathbf{x}_2) = \mathcal{N}(\mathbf{x}_1 \mid \boldsymbol\mu_{1|2}, \boldsymbol\Sigma_{1|2})$$
$$\boldsymbol\mu_{1|2} = \boldsymbol\mu_1 + \boldsymbol\Sigma_{12}\boldsymbol\Sigma_{22}^{-1}(\mathbf{x}_2 - \boldsymbol\mu_2)$$
$$\boldsymbol\Sigma_{1|2} = \boldsymbol\Sigma_{11} - \boldsymbol\Sigma_{12}\boldsymbol\Sigma_{22}^{-1}\boldsymbol\Sigma_{21} = \boldsymbol\Sigma / \boldsymbol\Sigma_{22} = \boldsymbol\Lambda_{11}^{-1}$$

### 4.3 공식 해석

- **Conditional의 공분산 = Schur complement** 임. 3.2절에서 "역행렬의 왼쪽 위 블록 = Schur complement의 역"이었으니, $\Lambda_{11} = (\Sigma/\Sigma_{22})^{-1}$ → $\Sigma_{1|2} = \Lambda_{11}^{-1}$ 이 됨.
- **평균** = 원래 평균 $\mu_1$ + (보정항). 보정항은 "$\mathbf{x}_2$가 예상($\mu_2$)보다 얼마나 벗어났나" × "$\mathbf{x}_1$과 $\mathbf{x}_2$가 얼마나 엮여 있나($\Sigma_{12}$)"임.
- **공분산이 줄어듦**: $\Sigma_{11}$에서 양수(PSD)인 $\Sigma_{12}\Sigma_{22}^{-1}\Sigma_{21}$을 빼므로 $\Sigma_{1|2} \preceq \Sigma_{11}$.
  → **정보($\mathbf{x}_2$)가 들어왔기 때문에 불확실성이 줄어든다**는 뜻임.
- 공분산 $\Sigma_{1|2}$는 **관측값 $\mathbf{x}_2$의 실제 값과 무관**함 (평균만 $\mathbf{x}_2$에 따라 움직임).

### 4.4 2차원 예시 (작은 숫자로)

$\Sigma = \begin{pmatrix} \sigma_1^2 & \rho\sigma_1\sigma_2 \\ \rho\sigma_1\sigma_2 & \sigma_2^2 \end{pmatrix}$ ($\rho$ = 상관계수)이면 위 공식이 아래처럼 단순해짐:

$$\mu_{1|2} = \mu_1 + \rho\frac{\sigma_1}{\sigma_2}(x_2 - \mu_2), \qquad \sigma_{1|2}^2 = \sigma_1^2(1 - \rho^2)$$

**숫자 대입**: $\mu_1 = \mu_2 = 0$, $\sigma_1 = \sigma_2 = 1$, $\rho = 0.8$, 관측 $x_2 = 1$
- $\mu_{1|2} = 0 + 0.8 \times 1 \times (1 - 0) = 0.8$
- $\sigma_{1|2}^2 = 1 \times (1 - 0.64) = 0.36$

→ $x_2$를 모를 땐 $x_1 \sim \mathcal{N}(0, 1)$이었는데, $x_2 = 1$을 보고 나니 $x_1 \sim \mathcal{N}(0.8, 0.36)$이 됨. 평균은 $x_2$ 쪽으로 끌려가고, 분산은 1 → 0.36으로 줄어듦.
→ $\rho = 0$ (상관 없음)이면 $\mu_{1|2} = 0$, $\sigma^2_{1|2} = 1$ 그대로임. 관련 없는 정보는 도움이 안 됨.

### 4.5 응용: Missing value imputation (결측값 채우기)

- 10차원 Gaussian에서 벡터들을 샘플링한 뒤, 일부 성분을 일부러 지워서 빈칸을 만듦.
- 남아 있는 성분(관측된 부분 $\mathbf{x}_v$)이 주어졌을 때 빈칸(숨은 부분 $\mathbf{x}_h$)의 conditional density $p(\mathbf{x}_h \mid \mathbf{x}_v)$를 4.2 공식으로 계산함.
- 그 conditional의 **평균** $\mathbb{E}[\mathbf{x}_h \mid \mathbf{x}_v]$로 빈칸을 채움. 분산으로는 "그 추정이 얼마나 믿을 만한지"도 알 수 있음.

---

## 5. Linear Gaussian System

### 5.1 설정

- $\mathbf{z}$: **latent variable** (직접 볼 수 없는 진짜 값, 예: 물체의 실제 위치)
- $\mathbf{y}$: **관측값** (센서로 직접 측정 가능한 값, 노이즈 섞임)

$$\text{Prior:}\quad p(\mathbf{z}) = \mathcal{N}(\mathbf{z} \mid \boldsymbol\mu_z, \boldsymbol\Sigma_z)$$
$$\text{Likelihood:}\quad p(\mathbf{y} \mid \mathbf{z}) = \mathcal{N}(\mathbf{y} \mid \mathbf{W}\mathbf{z} + \mathbf{b}, \boldsymbol\Sigma_y)$$

- $\mathbf{W}\mathbf{z} + \mathbf{b}$: z를 선형 변환한 것이 y의 평균 (그래서 "linear")
- $\boldsymbol\Sigma_y$: **측정 노이즈의 공분산** (센서가 얼마나 부정확한가)
- 정리하면 필요한 재료는 $\mathbf{W}, \mathbf{b}, \boldsymbol\Sigma_y$, 그리고 prior의 $\boldsymbol\mu_z, \boldsymbol\Sigma_z$임.

**핵심 질문**: y를 관측했을 때 z는 어떻게 될 것인가? → $p(\mathbf{z} \mid \mathbf{y})$
y를 통해 측정하면 latent variable을 어떻게 추정할 수 있는지가 핵심 이슈임.

> 이런 깔끔한 closed-form 공식은 **분포가 Gaussian이기 때문에** 나오는 것임. Gaussian이 아니면 이런 공식 자체가 안 나옴. 그래서 많은 경우 Gaussian으로 모델링해서 사용함.

### 5.2 결과: Bayes Rule for Gaussians (⭐)

**Posterior**:
$$p(\mathbf{z} \mid \mathbf{y}) = \mathcal{N}(\mathbf{z} \mid \boldsymbol\mu_{z|y}, \boldsymbol\Sigma_{z|y})$$
$$\boldsymbol\Sigma_{z|y}^{-1} = \boldsymbol\Sigma_z^{-1} + \mathbf{W}^\top \boldsymbol\Sigma_y^{-1} \mathbf{W}$$
$$\boldsymbol\mu_{z|y} = \boldsymbol\Sigma_{z|y}\left[\mathbf{W}^\top \boldsymbol\Sigma_y^{-1}(\mathbf{y} - \mathbf{b}) + \boldsymbol\Sigma_z^{-1}\boldsymbol\mu_z\right]$$

**Normalization constant (evidence)**:
$$p(\mathbf{y}) = \mathcal{N}(\mathbf{y} \mid \mathbf{W}\boldsymbol\mu_z + \mathbf{b},\ \boldsymbol\Sigma_y + \mathbf{W}\boldsymbol\Sigma_z\mathbf{W}^\top)$$

### 5.3 유도 아이디어 (4장과 연결)

1. $(\mathbf{z}, \mathbf{y})$를 하나의 큰 Gaussian 벡터로 보면 joint 분포는:
$$\begin{pmatrix}\mathbf{z}\\ \mathbf{y}\end{pmatrix} \sim \mathcal{N}\left(\begin{pmatrix}\boldsymbol\mu_z\\ \mathbf{W}\boldsymbol\mu_z + \mathbf{b}\end{pmatrix}, \begin{pmatrix}\boldsymbol\Sigma_z & \boldsymbol\Sigma_z\mathbf{W}^\top \\ \mathbf{W}\boldsymbol\Sigma_z & \boldsymbol\Sigma_y + \mathbf{W}\boldsymbol\Sigma_z\mathbf{W}^\top\end{pmatrix}\right)$$
2. 여기에 **4.2절 conditional 공식**을 그대로 적용하면 ($x_1 = z$, $x_2 = y$):
$$\boldsymbol\mu_{z|y} = \boldsymbol\mu_z + \mathbf{K}(\mathbf{y} - \mathbf{W}\boldsymbol\mu_z - \mathbf{b}), \qquad \boldsymbol\Sigma_{z|y} = \boldsymbol\Sigma_z - \mathbf{K}\mathbf{W}\boldsymbol\Sigma_z$$
$$\mathbf{K} = \boldsymbol\Sigma_z\mathbf{W}^\top(\boldsymbol\Sigma_y + \mathbf{W}\boldsymbol\Sigma_z\mathbf{W}^\top)^{-1} \quad (\text{Kalman gain})$$
3. 이 covariance 형태에 **Woodbury identity**(3.4절)를 적용하면 5.2절의 precision 형태 $\boldsymbol\Sigma_{z|y} = (\boldsymbol\Sigma_z^{-1} + \mathbf{W}^\top\boldsymbol\Sigma_y^{-1}\mathbf{W})^{-1}$와 같아짐.

→ 결국 **"joint를 만들고 → conditional 공식 적용"** 이 전부임. 오늘 배운 4장이 5장의 도구인 셈.

### 5.4 공식의 의미: Precision이 더해진다

$$\underbrace{\boldsymbol\Sigma_{z|y}^{-1}}_{\text{posterior precision}} = \underbrace{\boldsymbol\Sigma_z^{-1}}_{\text{prior precision}} + \underbrace{\mathbf{W}^\top\boldsymbol\Sigma_y^{-1}\mathbf{W}}_{\text{측정 노이즈의 precision}}$$

- y가 주어졌을 때 z의 precision = latent의 precision + 측정 노이즈의 precision
- Σ가 크다 = 정규분포가 넓게 퍼져 있다 = 불확실하다
- Precision이 커진다 = 공분산이 작아진다 = 분포가 **좁고 뾰족해진다** (원래 넓던 prior 그래프가 관측 후 좁아짐)
- 정보를 더할수록 precision은 계속 커지기만 함 → 관측할수록 확실해짐

---

## 6. 예시: 스칼라 값 추정하기 (Inferring an unknown scalar)

스칼라는 외우기 쉬움. 벡터 형태는 익숙해지는 데 시간이 걸리므로 스칼라부터 확실히 잡을 것.

### 6.1 설정

- Prior: $p(z) = \mathcal{N}(z \mid \mu_0, \lambda_0^{-1})$ — 평균 $\mu_0$, precision $\lambda_0$
- 측정: $y_n \sim \mathcal{N}(z, \lambda_y^{-1})$, 측정 N번 (서로 독립)
- 즉 W = 1, b = 0인 linear Gaussian system임.

### 6.2 관측 1개일 때

$$\lambda_1 = \lambda_0 + \lambda_y$$
$$\mu_1 = \frac{\lambda_0\mu_0 + \lambda_y y_1}{\lambda_1} = \underbrace{\frac{\lambda_0}{\lambda_0 + \lambda_y}}_{w}\mu_0 + \underbrace{\frac{\lambda_y}{\lambda_0 + \lambda_y}}_{1 - w} y_1$$

- **Convex combination**: 두 가중치가 0~1 사이이고 합이 1임. 따라서 posterior 평균 $\mu_1$은 **항상 prior 평균 $\mu_0$와 측정값 $y_1$ 사이**에 놓임 (두 값의 interpolation).
- 가중치는 **precision 비율**: 더 확실한 쪽으로 더 많이 끌려감.

같은 식을 다르게 쓰면 (칼만 필터 형태):
$$\mu_1 = \mu_0 + \frac{\lambda_y}{\lambda_1}(y_1 - \mu_0)$$
→ "예측값 + (가중치) × (관측값 − 예측값)". 이 가중치가 칼만 이득(Kalman gain)의 스칼라 버전임.

### 6.3 관측 2개 → N개

$y_2$가 추가로 들어오면 $\mu_1, \lambda_1$이 새로운 prior가 되어 한 번 더 업데이트함 (sequential update). 정리하면 분모·분자가 약분되어:
$$\lambda_2 = \lambda_0 + 2\lambda_y, \qquad \mu_2 = \frac{\lambda_0\mu_0 + \lambda_y y_1 + \lambda_y y_2}{\lambda_0 + 2\lambda_y}$$

일반화 (N개, $\bar y = \frac{1}{N}\sum y_n$):
$$\lambda_N = \lambda_0 + N\lambda_y$$
$$\mu_N = \frac{N\lambda_y \bar y + \lambda_0\mu_0}{\lambda_N} = \frac{N\lambda_y}{N\lambda_y + \lambda_0}\bar y + \frac{\lambda_0}{N\lambda_y + \lambda_0}\mu_0$$

**데이터가 많아지면?** $N \to \infty$이면 $\bar y$의 가중치 → 1, $\mu_0$의 가중치 → 0.
→ prior 정보는 사라지고 **$\bar y$ (데이터 평균 = MLE)만 남음**. 데이터가 충분하면 prior는 중요하지 않게 됨.

> 참고: 한 번에 N개로 계산(batch)하든, 하나씩 순서대로 업데이트(sequential)하든 결과가 같음 (4주차 과제 내용과 동일한 성질).

### 6.4 숫자 예시: Prior 강도에 따른 차이

관측값 $y = 3$, 측정 분산 $\sigma_y^2 = 1$ ($\lambda_y = 1$), prior 평균 $\mu_0 = 0$

| | Strong prior (분산 1) | Weak prior (분산 5) |
|---|---|---|
| $\lambda_0$ | 1/1 = **1** | 1/5 = **0.2** |
| $\lambda_1 = \lambda_0 + \lambda_y$ | 2 | 1.2 |
| posterior 분산 $1/\lambda_1$ | 0.5 | ≈ 0.83 |
| $\mu_1 = \dfrac{\lambda_0\mu_0 + \lambda_y y}{\lambda_1}$ | $\dfrac{0 + 3}{2} = $ **1.5** | $\dfrac{0 + 3}{1.2} = $ **2.5** |

- Strong prior: prior와 관측값을 반반 믿음 → 딱 중간(1.5)
- Weak prior: prior의 uncertainty가 큼 = 옆으로 넓게 퍼짐 = 불확실함 → prior 정보가 별로 반영 안 되고 관측값(3) 쪽으로 많이 끌려감(2.5)
- 두 경우 모두 posterior 분산은 prior·측정 분산 둘 다보다 작아짐.

---

## 7. 예시: 센서 퓨전 (Sensor Fusion)

같은 2차원 값 $\mathbf{z}$를 **센서 두 개**로 측정하는 상황임.
$$\mathbf{y}_1 \sim \mathcal{N}(\mathbf{z}, \boldsymbol\Sigma_1), \qquad \mathbf{y}_2 \sim \mathcal{N}(\mathbf{z}, \boldsymbol\Sigma_2)$$

prior 정보가 거의 없다고 하면, posterior는 **precision-weighted average**가 됨:
$$\boldsymbol\Sigma_{post} = (\boldsymbol\Sigma_1^{-1} + \boldsymbol\Sigma_2^{-1})^{-1}, \qquad \boldsymbol\mu_{post} = \boldsymbol\Sigma_{post}(\boldsymbol\Sigma_1^{-1}\mathbf{y}_1 + \boldsymbol\Sigma_2^{-1}\mathbf{y}_2)$$

경우별 결과:
1. **두 센서 정확도가 같으면** ($\Sigma_1 = \Sigma_2$): 정확히 두 측정값의 중간에 위치
2. **한 센서의 공분산이 더 크면(불확실하면)**: posterior는 **공분산이 작은 쪽(더 믿을 만한 센서) 쪽으로 이동**함. 수식상 둘 사이 중간쯤에 들어가되, 정확한 센서에 가깝게 위치함.
3. **센서마다 정확한 방향이 다르면** (예: 센서1은 가로 방향이 정확, 센서2는 세로 방향이 정확): posterior는 각 방향에서 정확한 센서의 값을 따름 → 두 센서의 장점만 합친 결과가 나옴.

posterior 공분산은 두 센서 각각의 공분산보다 작아짐 → 센서를 합치면 항상 더 확실해짐.

---

## 8. 칼만 필터 (Kalman Filter) 개념

- 시간에 따라 변하는 숨은 상태 $\mathbf{z}_t$를, 매 시점 관측값 $\mathbf{y}_t, \mathbf{y}_{t+1}, \dots$로 추정하는 방법임.
- 매 시점마다 두 단계를 반복함:
  1. **Predict**: 이전 시점 posterior를 시스템 동역학($\mathbf{z}_t = \mathbf{F}\mathbf{z}_{t-1} + $ 노이즈)으로 밀어서 현재 시점의 prior를 만듦
  2. **Update**: 새 관측 $\mathbf{y}_t$로 업데이트 → **5장의 Bayes rule for Gaussians 그 자체**임
- 6.2절의 "예측값 + 칼만 이득 × (관측값 − 예측값)" 구조가 매 시점 반복된다고 보면 됨.
- 전통적으로 확률·통계·랜덤 프로세스 과목에서 항상 다루던 주제임. 요즘은 비중이 줄었지만 multivariate Gaussian을 다루는 대표 응용으로서 여전히 중요함.

---

## 9. MLE (Maximum Likelihood Estimation)

### 9.1 문제 설정 — Bayesian statistics와의 관계

- 정규분포 같은 확률분포에서 샘플링하면 데이터가 나옴.
- 반대로, **데이터가 주어졌을 때 데이터를 생성한 확률분포의 모르는 파라미터 θ를 조정해서, 그 데이터가 나올 확률 전체가 최대가 되게** 만드는 것이 MLE임.

$$\hat\theta_{\text{mle}} \triangleq \arg\max_\theta p(\mathcal{D} \mid \theta)$$

### 9.2 iid 가정 → 곱 → 로그 → NLL

데이터 $\mathcal{D} = \{y_1, \dots, y_N\}$이 서로 **independent**하고 같은 분포에서 나왔다고 가정함 (iid). 이 가정이 중요한 이유는 joint 확률을 **각 확률의 곱**으로 쪼갤 수 있게 해주기 때문임:
$$p(\mathcal{D} \mid \theta) = p(y_1 \mid \theta)\, p(y_2 \mid \theta) \cdots p(y_N \mid \theta) = \prod_{n=1}^N p(y_n \mid \theta)$$

**로그를 취함** → Log-likelihood:
$$\text{LL}(\theta) = \log p(\mathcal{D} \mid \theta) = \sum_{n=1}^N \log p(y_n \mid \theta)$$

**마이너스를 붙임** → **NLL (Negative Log-Likelihood)**:
$$\text{NLL}(\theta) = -\sum_{n=1}^N \log p(y_n \mid \theta), \qquad \hat\theta_{\text{mle}} = \arg\min_\theta \text{NLL}(\theta)$$

**왜 log를 쓰나?**
1. 0~1 사이 확률을 수천 개 곱하면 컴퓨터에서 0으로 뭉개짐(underflow) → 로그는 덧셈이라 안전함
2. log는 단조증가 함수라서 최댓값의 **위치(argmax)는 그대로** 유지됨
3. 곱보다 합이 미분하기 훨씬 쉬움

**왜 마이너스를 붙이나?** 최적화 도구(경사하강법 등)는 보통 "최소화"를 하므로, 최대화 문제를 최소화 문제로 바꾸는 것임. → 딥러닝에서 말하는 **loss function** 이 바로 NLL임.

### 9.3 MLE를 바라보는 또 하나의 관점: KL Divergence

**Empirical distribution**: 데이터 자체를 하나의 확률분포로 표현할 수 있음.
$$p_{\mathcal{D}}(y) \triangleq \frac{1}{N}\sum_{n=1}^N \delta(y - y_n)$$

- $\delta$: delta function — 그 점에만 뾰족하게 솟은 함수
- y축 위 데이터 샘플 위치마다 delta를 세움 → 샘플이 많이 나온 곳은 촘촘하게, 적게 나온 곳은 듬성듬성 → 이 delta들의 합(summation)이 empirical distribution임

**KL divergence**: 두 확률분포가 얼마나 다른지 비교할 때 사용함.
$$D_{\text{KL}}(p \,\|\, q) = \sum_y p(y)\log\frac{p(y)}{q(y)} \ \ (\ge 0, \text{ 같으면 } 0)$$

데이터 분포 $p_{\mathcal{D}}$와 모델 분포 $q(y \mid \theta)$를 비교하면:
$$D_{\text{KL}}(p_{\mathcal{D}} \,\|\, q) = \underbrace{\sum_y p_{\mathcal{D}}(y)\log p_{\mathcal{D}}(y)}_{-\mathbb{H}(p_\mathcal{D}),\ \theta\text{와 무관한 상수}} \ \underbrace{-\ \frac{1}{N}\sum_{n=1}^N \log q(y_n \mid \theta)}_{\frac{1}{N}\text{NLL}(\theta)}$$

→ **NLL을 최소화하는 것 = 모델 분포를 데이터 분포에 KL 의미에서 가장 가깝게 만드는 것**임.
→ 두 번째 항은 **cross-entropy** $\mathbb{H}_{ce}(p_\mathcal{D}, q)$이기도 함. 그래서 MLE = cross-entropy 최소화.

---

## 10. ⭐⭐ Bernoulli 분포의 MLE (시험 출제 예고)

> 교수님이 직접 별표 치고 시험에 낸다고 하신 부분임. **4.20 → 4.25 전 과정을 손으로 유도할 수 있어야 함.**

### 10.1 설정

- 동전 던지기 확률변수 Y: $Y=1$ 앞면(heads), $Y=0$ 뒷면(tails)
- $\theta = p(Y = 1)$: 앞면이 나올 확률 (Bernoulli 분포는 θ 하나로 만들어짐)
- 한 번 던졌을 때의 확률을 한 줄로 쓰면:
$$p(y \mid \theta) = \theta^{\mathbb{I}(y=1)}(1-\theta)^{\mathbb{I}(y=0)} = \theta^{y}(1-\theta)^{1-y}$$
  - $y = 1$이면: $\theta^1(1-\theta)^0 = \theta$ ✔
  - $y = 0$이면: $\theta^0(1-\theta)^1 = 1-\theta$ ✔
  - 인디케이터 지수 트릭: 해당하는 쪽만 살아남고 나머지는 지수가 0이 되어 1이 됨

### 10.2 NLL 유도 (단계별)

**(4.20) 정의**: iid이므로 확률들의 곱에 −log
$$\text{NLL}(\theta) = -\log\prod_{n=1}^N p(y_n \mid \theta)$$

**(4.21) Bernoulli pmf 대입**
$$= -\log\prod_{n=1}^N \theta^{\mathbb{I}(y_n=1)}(1-\theta)^{\mathbb{I}(y_n=0)}$$

**(4.22) 로그 성질 적용**: $\log(ab) = \log a + \log b$ (곱 → 합), $\log a^k = k\log a$ (지수 → 앞으로)
$$= -\sum_{n=1}^N\left[\mathbb{I}(y_n=1)\log\theta + \mathbb{I}(y_n=0)\log(1-\theta)\right]$$

**(4.23) 개수로 묶기**: $\log\theta$, $\log(1-\theta)$는 n과 무관하니 밖으로 빼고 인디케이터 합 = 개수
$$= -\left[N_1\log\theta + N_0\log(1-\theta)\right]$$
$$N_1 = \sum_{n=1}^N \mathbb{I}(y_n = 1) \ (\text{앞면 개수}), \qquad N_0 = \sum_{n=1}^N \mathbb{I}(y_n = 0) \ (\text{뒷면 개수})$$

- 즉 데이터가 1인 경우엔 θ가, 0인 경우엔 (1−θ)가 개수만큼 튀어나옴.
- **Sufficient statistics (충분통계량)**: $N_1, N_0$ 두 숫자만 알면 데이터 $\mathcal{D}$에 대해 알아야 할 건 다 앎. 던진 순서 같은 건 필요 없음.
- **Sample size**: $N = N_0 + N_1$
- Binomial 분포의 NLL도 Bernoulli와 같음 — 앞에 붙는 $\binom{N}{N_1}$ 항은 θ와 무관한 상수라서 최적화에 영향 없음.

### 10.3 미분해서 최솟값 찾기

**(4.24) θ로 미분**: $\frac{d}{d\theta}\log\theta = \frac{1}{\theta}$, $\frac{d}{d\theta}\log(1-\theta) = -\frac{1}{1-\theta}$ (chain rule로 −1이 붙음)
$$\frac{d}{d\theta}\text{NLL}(\theta) = -\left[\frac{N_1}{\theta} - \frac{N_0}{1-\theta}\right] = \frac{-N_1}{\theta} + \frac{N_0}{1-\theta}$$

**= 0으로 놓고 풀기**:
$$\frac{N_0}{1-\theta} = \frac{N_1}{\theta}$$
$$N_0\theta = N_1(1-\theta) = N_1 - N_1\theta$$
$$N_0\theta + N_1\theta = N_1 \ \Rightarrow\ \theta(N_0 + N_1) = N_1$$

**(4.25) 결과**:
$$\boxed{\hat\theta_{\text{mle}} = \frac{N_1}{N_0 + N_1} = \frac{N_1}{N}}$$

→ 그냥 **앞면이 나온 비율(empirical fraction of heads)** 임. 직관과 정확히 일치하는 결과.

**최솟값이 맞는지 확인 (2차 미분)**:
$$\frac{d^2}{d\theta^2}\text{NLL}(\theta) = \frac{N_1}{\theta^2} + \frac{N_0}{(1-\theta)^2} > 0$$
→ 항상 양수 = 아래로 볼록(convex) → 기울기 0인 점이 최솟값임.

### 10.4 숫자 예시

10번 던져서 결과가 `1,0,1,1,0,1,1,0,1,1` 이면 $N_1 = 7$, $N_0 = 3$ → $\hat\theta_{\text{mle}} = 7/10 = 0.7$

NLL 값 비교로 확인:
- $\theta = 0.7$: $-(7\ln 0.7 + 3\ln 0.3) = -(7 \times (-0.357) + 3 \times (-1.204)) \approx 6.11$
- $\theta = 0.5$: $-(7\ln 0.5 + 3\ln 0.5) = 10 \times 0.693 \approx 6.93$

→ 0.7일 때 NLL이 더 작음 (= 데이터를 더 잘 설명함).

**주의할 점**: 3번 던져 3번 다 앞면이면 $\hat\theta = 3/3 = 1$ → "뒷면은 절대 안 나온다"는 극단적 결론이 나옴. 데이터가 적을 때 MLE가 overfitting되는 문제이고, 이를 prior로 보완하는 게 MAP / Beta prior (5주차 내용)임.

### 10.5 Binary Cross Entropy와의 연결

NLL을 데이터 개수 N으로 나누면:
$$\frac{1}{N}\text{NLL}(\theta) = -\frac{1}{N}\sum_{n=1}^N\left[y_n\log\theta + (1-y_n)\log(1-\theta)\right]$$

괄호 안의 한 샘플짜리 식 $-[y\log\theta + (1-y)\log(1-\theta)]$이 바로 **Binary Cross Entropy (BCE) loss** 임.
- 이진 분류(로지스틱 회귀, 신경망 출력 sigmoid)에서 θ 자리에 모델 예측 확률을 넣고 이 loss를 최소화함.
- 즉 **BCE loss를 θ에 대해 minimize하면 θ̂_MLE가 나옴** → 딥러닝의 BCE loss = Bernoulli 분포의 NLL = MLE.
- 9.3절의 "MLE = cross-entropy 최소화"가 이진 분류에서 구체적으로 나타난 모습임.

---

## 11. 판서 메모: 확률변수 변환과 Convolution

캡처 오른쪽 판서($X = 3Y + 2$, $p(X)$, Convolution)는 확률변수 변환 관련 메모임 (강의계획서 9주차 "Transformation of random variables" 주제).

- **선형 변환**: $X = aY + b$이면 Y의 분포로 X의 분포를 구할 수 있음
$$p_X(x) = p_Y\!\left(\frac{x - b}{a}\right)\frac{1}{|a|}$$
  예) $X = 3Y + 2$: $p_X(x) = \frac{1}{3}p_Y\!\left(\frac{x-2}{3}\right)$. 값이 3배로 늘어나니 밀도는 1/3로 낮아져야 전체 넓이가 1로 유지됨.
  Y가 Gaussian $\mathcal{N}(\mu, \sigma^2)$이면 X는 $\mathcal{N}(3\mu + 2, 9\sigma^2)$
- **Convolution**: 독립인 두 확률변수의 **합** $Z = X + Y$의 분포는 두 pdf의 convolution임
$$p_Z(z) = \int p_X(x)\,p_Y(z - x)\,dx$$

---

## 12. 핵심 공식 요약

| 주제 | 공식 |
|---|---|
| Schur complement | $\mathbf{M}/\mathbf{H} = \mathbf{E} - \mathbf{F}\mathbf{H}^{-1}\mathbf{G}$ |
| MVN marginal | $p(\mathbf{x}_1) = \mathcal{N}(\boldsymbol\mu_1, \boldsymbol\Sigma_{11})$ |
| MVN conditional 평균 | $\boldsymbol\mu_{1\|2} = \boldsymbol\mu_1 + \boldsymbol\Sigma_{12}\boldsymbol\Sigma_{22}^{-1}(\mathbf{x}_2 - \boldsymbol\mu_2)$ |
| MVN conditional 공분산 | $\boldsymbol\Sigma_{1\|2} = \boldsymbol\Sigma_{11} - \boldsymbol\Sigma_{12}\boldsymbol\Sigma_{22}^{-1}\boldsymbol\Sigma_{21} = \boldsymbol\Lambda_{11}^{-1}$ |
| 2D conditional | $\mu_{1\|2} = \mu_1 + \rho\frac{\sigma_1}{\sigma_2}(x_2-\mu_2)$, $\ \sigma^2_{1\|2} = \sigma_1^2(1-\rho^2)$ |
| Linear Gaussian posterior precision | $\boldsymbol\Sigma_{z\|y}^{-1} = \boldsymbol\Sigma_z^{-1} + \mathbf{W}^\top\boldsymbol\Sigma_y^{-1}\mathbf{W}$ |
| Linear Gaussian posterior 평균 | $\boldsymbol\mu_{z\|y} = \boldsymbol\Sigma_{z\|y}[\mathbf{W}^\top\boldsymbol\Sigma_y^{-1}(\mathbf{y}-\mathbf{b}) + \boldsymbol\Sigma_z^{-1}\boldsymbol\mu_z]$ |
| 스칼라 N개 관측 | $\lambda_N = \lambda_0 + N\lambda_y$, $\ \mu_N = \frac{N\lambda_y\bar y + \lambda_0\mu_0}{\lambda_N}$ |
| NLL | $\text{NLL}(\theta) = -\sum_n \log p(y_n \mid \theta)$ |
| MLE ⇔ KL | $D_{\text{KL}}(p_\mathcal{D}\|q) = \text{const} + \frac{1}{N}\text{NLL}(\theta)$ |
| Bernoulli NLL | $-[N_1\log\theta + N_0\log(1-\theta)]$ |
| Bernoulli MLE | $\hat\theta_{\text{mle}} = N_1 / N$ |

---

## 13. 셀프 체크리스트

- [ ] 공분산 행렬이 왜 항상 PSD인지 $\text{Var}(\mathbf{a}^\top\mathbf{x})$로 설명할 수 있다
- [ ] Schur complement 정의를 쓰고, $2\times2$ 스칼라 경우로 확인할 수 있다
- [ ] MVN의 marginal / conditional 공식을 쓰고, "conditional 공분산 = Schur complement"임을 설명할 수 있다
- [ ] 관측 후 공분산이 줄어드는 이유를 말로 설명할 수 있다
- [ ] 2D 예시($\rho = 0.8$, $x_2 = 1$)를 직접 계산할 수 있다
- [ ] Linear Gaussian system에서 posterior precision = prior precision + 측정 precision의 의미를 설명할 수 있다
- [ ] 스칼라 예시에서 posterior 평균이 prior 평균과 관측값의 convex combination임을 보이고, 숫자 예시(1.5 / 2.5)를 계산할 수 있다
- [ ] $N \to \infty$일 때 posterior 평균이 $\bar y$로 가는 이유를 설명할 수 있다
- [ ] 센서 퓨전에서 posterior가 어느 쪽으로 치우치는지 설명할 수 있다
- [ ] iid → 곱 → log → 합 → 마이너스 → NLL 흐름을 설명할 수 있다
- [ ] NLL 최소화 = KL divergence 최소화임을 empirical distribution으로 보일 수 있다
- [ ] ⭐ **Bernoulli NLL을 (4.20)부터 (4.25)까지 빈 종이에 유도할 수 있다** (미분, =0, 정리, 2차 미분 확인까지)
- [ ] ⭐ sufficient statistics와 sample size의 의미를 말할 수 있다
- [ ] ⭐ Bernoulli NLL과 Binary Cross Entropy loss의 관계를 설명할 수 있다