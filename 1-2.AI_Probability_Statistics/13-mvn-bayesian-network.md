# 인공지능확률통계 13주차 — 다변량 정규분포(MVN), 공분산, 확률변수 변환, Bayesian Network

> 2026.11.24 (화) 강의
> 참고 교재: Murphy, *Probabilistic Machine Learning: An Introduction* (PML1) — Ch.2.8 (Transformations of random variables), Ch.3.1~3.3 (Multivariate models, MVN, Linear Gaussian systems), Ch.3.6 (Probabilistic graphical models)

---

## 🔥 시험 포인트 모아보기

| 표시 | 내용 | 비고 |
|---|---|---|
| 🔥🔥 | **확률변수 변환 (Transformation of random variables)** — 확률 보존 원리, 변환 공식, Jacobian | 과제로 냈던 내용이고 시험에 주로 나온다고 함 → **4장** |
| ⭐ | MVN의 **marginal / conditional** 공식과 의미 (정보가 들어오면 분산이 줄어듦) | 수업 처음과 끝에 반복함 → **5장** |
| ⭐ | 공분산 행렬 모양 ↔ 분포(등고선) 모양, 비대각 원소의 의미 | → **2장, 3장** |
| ⭐ | Pearson 상관계수 정의와 범위 | → **1장** |
| ⭐ | Mahalanobis distance와 eigen decomposition 해석 | → **3장** |
| ⭐ | Bayesian network(DAG)로 joint distribution 분해하기 | → **7장** |

교수님 강조: "가우시안 분포에서 변수가 여러 개인 경우를 **직접 계산하면서 수식 형태를 확인**하는 게 중요함." → 이 노트의 숫자 예시는 직접 손으로 따라 해 볼 것.

---

## 0. 오늘 수업 전체 흐름

```
 공분산 / 상관계수 (변수 2개 이상의 관계)
        │
        ▼
 다변량 정규분포 MVN  ──  공분산 행렬 Σ 가 분포 "모양"을 결정
        │                    │
        │                    ▼
        │            Mahalanobis distance, eigen decomposition
        │            (타원의 축 방향 = 고유벡터, 길이 = √고유값)
        ▼
 확률변수 변환 (y = g(x)) ── 선형 변환하면 가우시안은 여전히 가우시안
        │
        ▼
 Marginal / Conditional  ── "일부를 측정하면 나머지 분포가 좁아짐"
        │
        ├─▶ Gaussian Process (함수 위의 가우시안)
        ├─▶ Linear Gaussian system (잠재변수 추정)
        └─▶ Kalman filter (시간에 따라 반복)
                │
                ▼
 Bayesian network (DAG) — 확률 모형을 그래프로 표현
```

---

## 1. 공분산과 상관계수 (PML1 3.1)

### 1.1 공분산 (Covariance)

두 확률변수 $X, Y$가 **같이 어떻게 움직이는지**를 나타내는 값이다.

$$
\text{Cov}[X, Y] = \mathbb{E}\big[(X - \mathbb{E}[X])(Y - \mathbb{E}[Y])\big] = \mathbb{E}[XY] - \mathbb{E}[X]\,\mathbb{E}[Y]
$$

- 읽는 법: "X의 편차 곱하기 Y의 편차의 평균"
- $X$가 평균보다 클 때 $Y$도 평균보다 큰 경우가 많으면 → 편차 곱이 양수 → **Cov > 0**
- $X$가 클 때 $Y$가 작은 경우가 많으면 → **Cov < 0**
- 아무 경향이 없으면 → **Cov ≈ 0**
- $\text{Cov}[X, X] = \mathbb{V}[X]$ (자기 자신과의 공분산 = 분산)

### 1.2 공분산 행렬 (Covariance matrix)

변수가 $D$개인 벡터 $\mathbf{x} = (X_1, \dots, X_D)^\top$에 대해 모든 쌍의 공분산을 행렬로 모은 것이다.

$$
\boldsymbol{\Sigma} = \text{Cov}[\mathbf{x}] = \mathbb{E}\big[(\mathbf{x} - \boldsymbol{\mu})(\mathbf{x} - \boldsymbol{\mu})^\top\big]
= \begin{pmatrix}
\mathbb{V}[X_1] & \text{Cov}[X_1, X_2] & \cdots \\
\text{Cov}[X_2, X_1] & \mathbb{V}[X_2] & \cdots \\
\vdots & \vdots & \ddots
\end{pmatrix}
$$

- **대각 원소** = 각 변수의 분산 (그 방향으로 얼마나 퍼졌나)
- **비대각 원소** = 두 변수의 공분산 (두 변수가 얼마나 같이 움직이나)
- 항상 **대칭** ($\Sigma_{ij} = \Sigma_{ji}$)이고 **positive semi-definite**(PSD)임
  - 이유: 아무 벡터 $\mathbf{a}$에 대해 $\mathbf{a}^\top \boldsymbol{\Sigma} \mathbf{a} = \mathbb{V}[\mathbf{a}^\top\mathbf{x}] \ge 0$ (분산은 음수가 될 수 없음)

### 1.3 ⭐ Pearson 상관계수 (Correlation coefficient)

공분산은 단위에 따라 크기가 바뀐다 (두 변수를 모두 m 대신 cm로 재면 100 × 100 = 10000배, 한 변수만 바꾸면 100배). 그래서 **각자의 표준편차로 나눠서 단위를 없앤 값**이 상관계수다.

$$
\rho = \text{corr}[X_1, X_2] = \frac{\text{Cov}[X_1, X_2]}{\sqrt{\mathbb{V}[X_1]}\,\sqrt{\mathbb{V}[X_2]}}
$$

- 범위: $-1 \le \rho \le 1$
- $\rho = 1$: 완전한 양의 직선 관계 ($X_2 = aX_1 + b$, $a > 0$)
- $\rho = -1$: 완전한 음의 직선 관계 ($a < 0$)
- $\rho = 0$: 직선 관계 없음 (uncorrelated)
- 주의: $\rho$는 **직선 관계의 강도**만 본다. 기울기 크기와는 무관함 ($Y = 0.001X$도 $\rho = 1$)

**숫자 예시**: $\mathbb{V}[X_1] = 2,\ \mathbb{V}[X_2] = 2,\ \text{Cov}[X_1, X_2] = -1$ 이면

$$
\rho = \frac{-1}{\sqrt{2}\sqrt{2}} = -\frac{1}{2}
$$

→ 약한~중간 정도의 음의 상관관계임. (이 공분산 행렬은 3장에서 그림으로 다시 봄)

### 1.4 비상관(uncorrelated) vs 독립(independent)

- **독립이면 → 비상관**: 항상 성립
- **비상관이면 → 독립**: 일반적으로는 **성립하지 않음**
  - 반례: $X \sim \text{Uniform}(-1, 1)$, $Y = X^2$. $Y$는 $X$에 의해 완전히 결정되지만 $\text{Cov}[X, Y] = \mathbb{E}[X^3] - \mathbb{E}[X]\mathbb{E}[X^2] = 0 - 0 = 0$
  - 상관계수는 "직선 관계"만 잡기 때문임
- **단, jointly Gaussian(MVN)이면 비상관 ⇔ 독립**
  - 공분산 행렬의 비대각 원소가 0 → 공분산 행렬이 대각 행렬 → pdf가 각 변수 pdf의 곱으로 쪼개짐 → 독립
  - 그래서 MVN에서는 "비대각 원소가 0이냐 아니냐"가 곧 "독립이냐 아니냐"를 결정함

---

## 2. 다변량 정규분포 (Multivariate Normal, MVN) (PML1 3.2)

### 2.1 정의

$$
\mathcal{N}(\mathbf{x} \mid \boldsymbol{\mu}, \boldsymbol{\Sigma}) = \frac{1}{(2\pi)^{D/2}\,|\boldsymbol{\Sigma}|^{1/2}} \exp\left[-\frac{1}{2}(\mathbf{x} - \boldsymbol{\mu})^\top \boldsymbol{\Sigma}^{-1} (\mathbf{x} - \boldsymbol{\mu})\right]
$$

기호 읽는 법:

| 기호 | 의미 |
|---|---|
| $D$ | 변수 개수 (차원) |
| $\boldsymbol{\mu}$ | 평균 벡터 ($D \times 1$) — 분포의 중심 |
| $\boldsymbol{\Sigma}$ | 공분산 행렬 ($D \times D$) — 분포의 퍼짐과 기울어짐 |
| $\lvert\boldsymbol{\Sigma}\rvert$ | 공분산 행렬의 행렬식(determinant) — "얼마나 넓게 퍼졌나"의 부피 |
| $\boldsymbol{\Sigma}^{-1}$ | 공분산 행렬의 역행렬 (precision matrix라고도 부름) |
| $(\mathbf{x}-\boldsymbol{\mu})^\top \boldsymbol{\Sigma}^{-1} (\mathbf{x}-\boldsymbol{\mu})$ | 숫자 하나(스칼라)가 나옴. 3장의 Mahalanobis distance의 제곱 |

**1차원과 비교**: $D = 1$이면 $\boldsymbol{\Sigma} = \sigma^2$이므로

$$
\mathcal{N}(x \mid \mu, \sigma^2) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left[-\frac{(x-\mu)^2}{2\sigma^2}\right]
$$

로 익숙한 정규분포가 된다. 즉 "$(x-\mu)^2 / \sigma^2$"를 행렬 버전으로 바꾼 것이 $(\mathbf{x}-\boldsymbol{\mu})^\top \boldsymbol{\Sigma}^{-1} (\mathbf{x}-\boldsymbol{\mu})$임.

### 2.2 Bivariate Gaussian (변수 2개)

"bivariate" = 변수가 두 개라는 뜻이다. 공분산 행렬을 표준편차와 상관계수로 쓰면

$$
\boldsymbol{\Sigma} = \begin{pmatrix} \sigma_1^2 & \rho\sigma_1\sigma_2 \\ \rho\sigma_1\sigma_2 & \sigma_2^2 \end{pmatrix}
$$

이고 pdf는

$$
p(x_1, x_2) = \frac{1}{2\pi\sigma_1\sigma_2\sqrt{1-\rho^2}} \exp\left(-\frac{1}{2(1-\rho^2)}\left[\frac{(x_1-\mu_1)^2}{\sigma_1^2} + \frac{(x_2-\mu_2)^2}{\sigma_2^2} - 2\rho\frac{(x_1-\mu_1)(x_2-\mu_2)}{\sigma_1\sigma_2}\right]\right)
$$

- $\rho = 0$이면 마지막 교차항이 사라지고 $p(x_1)\,p(x_2)$로 쪼개짐 → 독립 (1.4와 연결)
- $\rho \ne 0$이면 교차항 때문에 등고선이 **기울어진 타원**이 됨

### 2.3 ⭐ 공분산 행렬 모양에 따라 분포 모양이 달라짐

| 공분산 종류 | 행렬 모양 | 등고선 모양 | 파라미터 수 ($D$차원) |
|---|---|---|---|
| **Full** | 비대각 원소 있음 | 기울어진 타원 | $D(D+1)/2$ |
| **Diagonal** | 비대각 = 0, 대각 값은 서로 다름 | 축에 나란한 타원 | $D$ |
| **Spherical (isotropic)** | $\sigma^2 \mathbf{I}$ (대각 값 모두 같음) | 원 | $1$ |

- 비대각 원소의 **부호**가 기울어지는 방향을 정함
  - 양수 → 오른쪽 위로 기울어짐 ($x_1$이 크면 $x_2$도 큼)
  - 음수 → 오른쪽 아래로 기울어짐 ($x_1$이 크면 $x_2$는 작음)
- 비대각 원소의 **크기**(정확히는 $\rho$의 크기)가 클수록 타원이 더 납작해짐
- 정확히 어느 방향으로 얼마나 기울어지는지는 숫자 하나가 아니라 **행렬 전체**(고유벡터)로 결정됨 → 3장

---

## 3. ⭐ Mahalanobis distance와 Eigen decomposition

### 3.1 log를 씌우면 보이는 구조

MVN pdf에 log를 씌우면

$$
\log p(\mathbf{x}) = -\frac{1}{2}\underbrace{(\mathbf{x}-\boldsymbol{\mu})^\top \boldsymbol{\Sigma}^{-1} (\mathbf{x}-\boldsymbol{\mu})}_{\Delta^2} \underbrace{- \frac{1}{2}\log\big|2\pi\boldsymbol{\Sigma}\big|}_{\text{상수}}
$$

- exp 안에 있던 항만 남고 나머지는 $\mathbf{x}$와 무관한 **상수**가 됨
- 따라서 **pdf 값이 같은 점들(등고선) = $\Delta$가 같은 점들**

$$
\Delta = \sqrt{(\mathbf{x}-\boldsymbol{\mu})^\top \boldsymbol{\Sigma}^{-1} (\mathbf{x}-\boldsymbol{\mu})}
$$

이 $\Delta$를 **Mahalanobis distance**라고 한다.

- 의미: "분포의 퍼짐을 고려한 거리". 많이 퍼진 방향으로 1만큼 떨어진 것과 좁은 방향으로 1만큼 떨어진 것을 다르게 취급함
- $\boldsymbol{\Sigma} = \mathbf{I}$이면 그냥 유클리드 거리가 됨
- Mahalanobis distance는 정규분포에서만 쓰는 개념이 아님. 공분산을 고려한 일반적인 거리 척도이고 (이상치 탐지, 클러스터링 등), 정규분포의 log-pdf에 자연스럽게 등장하는 것임

### 3.2 Eigen decomposition으로 타원 해석하기

공분산 행렬은 대칭 행렬이므로 고유값 분해(eigen decomposition)를 할 수 있다.

$$
\boldsymbol{\Sigma} = \mathbf{U}\boldsymbol{\Lambda}\mathbf{U}^\top = \sum_{d=1}^{D} \lambda_d\, \mathbf{u}_d \mathbf{u}_d^\top
$$

- $\mathbf{U}$: 열이 고유벡터 $\mathbf{u}_d$인 **직교 행렬** ($\mathbf{U}^\top\mathbf{U} = \mathbf{I}$, 즉 $\mathbf{U}^{-1} = \mathbf{U}^\top$) — "회전"
- $\boldsymbol{\Lambda}$: 고유값 $\lambda_d$를 대각에 놓은 대각 행렬 — "축 방향 크기"

**역행렬 구하기** — 곱의 역행렬은 순서가 뒤바뀐다는 공식 $(\mathbf{A}\mathbf{B}\mathbf{C})^{-1} = \mathbf{C}^{-1}\mathbf{B}^{-1}\mathbf{A}^{-1}$을 쓰면

$$
\boldsymbol{\Sigma}^{-1} = (\mathbf{U}^\top)^{-1}\,\boldsymbol{\Lambda}^{-1}\,\mathbf{U}^{-1} = \mathbf{U}\boldsymbol{\Lambda}^{-1}\mathbf{U}^\top = \sum_{d=1}^{D} \frac{1}{\lambda_d}\mathbf{u}_d\mathbf{u}_d^\top
$$

($\mathbf{U}^{-1} = \mathbf{U}^\top$이고 $(\mathbf{U}^\top)^{-1} = \mathbf{U}$이기 때문)

**좌표 바꾸기** — $z_d = \mathbf{u}_d^\top(\mathbf{x} - \boldsymbol{\mu})$ (= 중심을 원점으로 옮기고 고유벡터 방향으로 회전한 좌표)라고 두면

$$
\Delta^2 = (\mathbf{x}-\boldsymbol{\mu})^\top \left(\sum_d \frac{1}{\lambda_d}\mathbf{u}_d\mathbf{u}_d^\top\right)(\mathbf{x}-\boldsymbol{\mu}) = \sum_{d=1}^{D} \frac{z_d^2}{\lambda_d}
$$

이것은 타원의 방정식이다 ($\frac{z_1^2}{a^2} + \frac{z_2^2}{b^2} = 1$ 꼴). 따라서

- 타원의 **축 방향** = 고유벡터 $\mathbf{u}_d$
- 타원의 **반축 길이** ∝ $\sqrt{\lambda_d}$ (고유값이 큰 방향으로 길게 늘어남)
- 새 좌표 $\mathbf{z}$에서는 공분산 행렬이 대각 행렬 $\boldsymbol{\Lambda}$가 됨 → $z_1, z_2$ 사이에 **상관관계가 없음** → 가우시안이므로 **독립**

정리: "기울어진 타원 = 서로 독립인 축 방향 정규분포들을 회전시켜 놓은 것"임.

### 3.3 숫자 예시 (직접 계산해 보기)

$$
\boldsymbol{\mu} = \begin{pmatrix} 0 \\ 0 \end{pmatrix}, \quad \boldsymbol{\Sigma} = \begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}
$$

**① 고유값** — $\det(\boldsymbol{\Sigma} - \lambda\mathbf{I}) = 0$

$$
(2-\lambda)^2 - (-1)^2 = 0 \;\Rightarrow\; 2 - \lambda = \pm 1 \;\Rightarrow\; \lambda_1 = 3,\ \lambda_2 = 1
$$

**② 고유벡터**

- $\lambda_1 = 3$: $\begin{pmatrix} -1 & -1 \\ -1 & -1 \end{pmatrix}\mathbf{u} = 0 \Rightarrow \mathbf{u}_1 = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 \\ -1 \end{pmatrix}$ (오른쪽 아래 방향)
- $\lambda_2 = 1$: $\begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}\mathbf{u} = 0 \Rightarrow \mathbf{u}_2 = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 \\ 1 \end{pmatrix}$ (오른쪽 위 방향)

**③ 해석** — $\Delta = 1$인 등고선은

- $(1, -1)$ 방향으로 반축 길이 $\sqrt{3} \approx 1.73$ (길게)
- $(1, 1)$ 방향으로 반축 길이 $\sqrt{1} = 1$ (짧게)

인 타원이다. 즉 **오른쪽 아래로 기울어진 타원**이고, 비대각 원소 $-1$(음의 상관, $\rho = -0.5$)과 일치함.

```
   x2
    │   ·
    │     ·  ·
 ───┼──────·──────── x1      ← (1,-1) 방향으로 길쭉한 타원
    │        ·  ·
    │            ·
```

---

## 4. 🔥🔥 확률변수 변환 (Transformation of random variables) (PML1 2.8)

> **과제로 냈던 내용이고 시험에 주로 나온다고 함. 반드시 손으로 풀 수 있어야 함.**

문제 상황: $X$의 분포 $p_x(x)$를 알고 있을 때, $Y = g(X)$의 분포 $p_y(y)$는?

### 4.1 확률 보존의 법칙 (핵심 아이디어)

$x$ 축의 작은 구간 $[x, x + dx]$가 함수 $g$를 거쳐 $y$ 축의 작은 구간 $[y, y + dy]$로 매핑된다고 하자. **같은 사건**이므로 들어 있는 확률은 같아야 한다.

$$
\underbrace{p_y(y)\,|dy|}_{y\text{ 구간의 확률}} = \underbrace{p_x(x)\,|dx|}_{x\text{ 구간의 확률}}
$$

- 확률 = (확률밀도) × (구간 길이) — 두 개를 곱한 것
- 구간 길이가 늘어나거나 줄어들면 밀도가 반대로 줄어들거나 늘어나야 확률이 보존됨
- 길이는 음수가 될 수 없으므로 절댓값을 씀

이 식을 $p_y(y)$에 대해 정리하면 **변환 공식**:

$$
\boxed{\,p_y(y) = p_x\big(g^{-1}(y)\big)\left|\frac{dx}{dy}\right| = p_x\big(g^{-1}(y)\big)\left|\frac{d}{dy}g^{-1}(y)\right|\,}
$$

(조건: $g$가 단조 증가 또는 단조 감소여서 역함수 $x = g^{-1}(y)$가 존재할 것)

**왜 절댓값인가?** $g$가 감소함수면 $dx/dy < 0$인데, 밀도는 음수가 될 수 없으므로 절댓값이 필요하다.

**CDF로 유도하는 방법** ($g$가 증가함수일 때)

$$
P_y(y) = \Pr(Y \le y) = \Pr(g(X) \le y) = \Pr(X \le g^{-1}(y)) = P_x\big(g^{-1}(y)\big)
$$

양변을 $y$로 미분하면 (chain rule)

$$
p_y(y) = p_x\big(g^{-1}(y)\big)\cdot\frac{d}{dy}g^{-1}(y)
$$

감소함수면 부등호 방향이 뒤집혀서 $1 - P_x(\cdot)$이 되고, 미분하면 마이너스가 붙음 → 둘을 합쳐 절댓값으로 씀.

### 4.2 풀이 순서 (시험용)

1. $y = g(x)$를 $x$에 대해 풀어서 $x = g^{-1}(y)$를 구한다
2. $\frac{dx}{dy}$를 구한다
3. $p_x(\cdot)$에 $x = g^{-1}(y)$를 대입하고 $\left|\frac{dx}{dy}\right|$를 곱한다
4. **$y$의 범위(support)**를 적는다
5. (검산) $\int p_y(y)\,dy = 1$인지 확인한다

### 4.3 예제 ① 선형 변환: $X \sim \mathcal{N}(0, 1)$, $Y = 3X + 2$

1. $x = \frac{y - 2}{3}$
2. $\frac{dx}{dy} = \frac{1}{3}$
3. $p_y(y) = \frac{1}{\sqrt{2\pi}}\exp\left[-\frac{1}{2}\left(\frac{y-2}{3}\right)^2\right]\cdot\frac{1}{3} = \frac{1}{\sqrt{2\pi\cdot 9}}\exp\left[-\frac{(y-2)^2}{2\cdot 9}\right]$
4. $y \in (-\infty, \infty)$

→ $Y \sim \mathcal{N}(2, 9)$. 평균은 $3\cdot 0 + 2 = 2$, 분산은 $3^2 \cdot 1 = 9$로 $\mathbb{V}[aX+b] = a^2\mathbb{V}[X]$와 일치함.

일반화: $Y = aX + b$이면 $p_y(y) = \frac{1}{|a|}p_x\left(\frac{y - b}{a}\right)$

### 4.4 예제 ② 비선형 변환: $X \sim \text{Uniform}(0, 1)$, $Y = X^2$

1. $x \in (0, 1)$에서 $g$는 증가함수. $x = \sqrt{y}$
2. $\frac{dx}{dy} = \frac{1}{2\sqrt{y}}$
3. $p_x(x) = 1$ (구간 안에서) 이므로 $p_y(y) = 1 \cdot \frac{1}{2\sqrt{y}} = \frac{1}{2\sqrt{y}}$
4. $y \in (0, 1)$
5. 검산: $\int_0^1 \frac{1}{2\sqrt{y}}dy = \big[\sqrt{y}\big]_0^1 = 1$ ✓

해석: $X$는 균일하지만 제곱하면 작은 값 쪽으로 몰림. 예를 들어 $\Pr(0.25 < Y < 0.5) = \sqrt{0.5} - \sqrt{0.25} \approx 0.207$ (균일분포였다면 0.25)

### 4.5 예제 ③ 감소함수: $X \sim \text{Uniform}(0, 1)$, $Y = -\ln X$

1. $x = e^{-y}$
2. $\frac{dx}{dy} = -e^{-y}$ ← **음수** → 절댓값 필요
3. $p_y(y) = 1 \cdot \left|-e^{-y}\right| = e^{-y}$
4. $x \in (0, 1)$이면 $y \in (0, \infty)$

→ $Y \sim \text{Exponential}(1)$. (균일분포 난수로 지수분포 난수를 만드는 방법이기도 함)

### 4.6 다변량 변환: Jacobian

$\mathbf{y} = g(\mathbf{x})$, $\mathbf{x}, \mathbf{y} \in \mathbb{R}^D$이면 "구간 길이" 대신 "부피"가 바뀌고, 부피 변화율이 **Jacobian 행렬식**이다.

$$
p_y(\mathbf{y}) = p_x\big(g^{-1}(\mathbf{y})\big)\,\left|\det \mathbf{J}\right|, \qquad \mathbf{J} = \frac{\partial \mathbf{x}}{\partial \mathbf{y}} = \begin{pmatrix} \frac{\partial x_1}{\partial y_1} & \cdots & \frac{\partial x_1}{\partial y_D} \\ \vdots & \ddots & \vdots \\ \frac{\partial x_D}{\partial y_1} & \cdots & \frac{\partial x_D}{\partial y_D} \end{pmatrix}
$$

- 1차원의 $\left|\frac{dx}{dy}\right|$이 $|\det\mathbf{J}|$로 바뀐 것뿐임
- 선형 변환 $\mathbf{y} = \mathbf{A}\mathbf{x} + \mathbf{b}$이면 $\mathbf{x} = \mathbf{A}^{-1}(\mathbf{y} - \mathbf{b})$, $\mathbf{J} = \mathbf{A}^{-1}$, $|\det\mathbf{J}| = 1/|\det\mathbf{A}|$

### 4.7 가우시안의 선형 변환은 가우시안

$\mathbf{x} \sim \mathcal{N}(\boldsymbol{\mu}, \boldsymbol{\Sigma})$, $\mathbf{y} = \mathbf{A}\mathbf{x} + \mathbf{b}$이면

$$
\mathbf{y} \sim \mathcal{N}\big(\mathbf{A}\boldsymbol{\mu} + \mathbf{b},\ \mathbf{A}\boldsymbol{\Sigma}\mathbf{A}^\top\big)
$$

유도 (기댓값의 선형성):

- 평균: $\mathbb{E}[\mathbf{y}] = \mathbf{A}\mathbb{E}[\mathbf{x}] + \mathbf{b} = \mathbf{A}\boldsymbol{\mu} + \mathbf{b}$
- 공분산: $\text{Cov}[\mathbf{y}] = \mathbb{E}[(\mathbf{A}(\mathbf{x}-\boldsymbol{\mu}))(\mathbf{A}(\mathbf{x}-\boldsymbol{\mu}))^\top] = \mathbf{A}\,\mathbb{E}[(\mathbf{x}-\boldsymbol{\mu})(\mathbf{x}-\boldsymbol{\mu})^\top]\,\mathbf{A}^\top = \mathbf{A}\boldsymbol{\Sigma}\mathbf{A}^\top$
  - 여기서 $(\mathbf{A}\mathbf{v})^\top = \mathbf{v}^\top\mathbf{A}^\top$ (전치도 순서가 뒤바뀜)

**숫자 예시**: $\mathbf{x} \sim \mathcal{N}(\mathbf{0}, \mathbf{I})$ (독립인 두 표준정규), $y_1 = x_1$, $y_2 = x_1 + x_2$

$$
\mathbf{A} = \begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}, \quad \mathbf{A}\mathbf{I}\mathbf{A}^\top = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}
$$

→ 독립이었던 변수가 섞이면서 비대각 원소(공분산 1)가 생김. $\rho = 1/\sqrt{1\cdot2} \approx 0.71$

**응용 — MVN 샘플링**: 반대로 $\mathbf{z} \sim \mathcal{N}(\mathbf{0}, \mathbf{I})$를 뽑고 $\mathbf{x} = \boldsymbol{\mu} + \mathbf{U}\boldsymbol{\Lambda}^{1/2}\mathbf{z}$로 변환하면 $\text{Cov}[\mathbf{x}] = \mathbf{U}\boldsymbol{\Lambda}^{1/2}\boldsymbol{\Lambda}^{1/2}\mathbf{U}^\top = \boldsymbol{\Sigma}$이므로 $\mathcal{N}(\boldsymbol{\mu}, \boldsymbol{\Sigma})$ 샘플이 됨. (3장의 eigen decomposition을 반대로 쓴 것. Cholesky 분해 $\boldsymbol{\Sigma} = \mathbf{L}\mathbf{L}^\top$로 $\mathbf{x} = \boldsymbol{\mu} + \mathbf{L}\mathbf{z}$를 써도 됨)

---

## 5. ⭐ MVN의 Marginal과 Conditional (PML1 3.2.3)

### 5.1 변수 나누기 (partition)

$\mathbf{x}$를 두 덩어리 $\mathbf{x}_1, \mathbf{x}_2$로 나누고 평균·공분산도 블록으로 나눈다.

$$
\mathbf{x} = \begin{pmatrix} \mathbf{x}_1 \\ \mathbf{x}_2 \end{pmatrix}, \quad
\boldsymbol{\mu} = \begin{pmatrix} \boldsymbol{\mu}_1 \\ \boldsymbol{\mu}_2 \end{pmatrix}, \quad
\boldsymbol{\Sigma} = \begin{pmatrix} \boldsymbol{\Sigma}_{11} & \boldsymbol{\Sigma}_{12} \\ \boldsymbol{\Sigma}_{21} & \boldsymbol{\Sigma}_{22} \end{pmatrix}
$$

### 5.2 Marginal — 그냥 가져오면 됨

$$
p(\mathbf{x}_1) = \mathcal{N}(\mathbf{x}_1 \mid \boldsymbol{\mu}_1, \boldsymbol{\Sigma}_{11}), \qquad p(\mathbf{x}_2) = \mathcal{N}(\mathbf{x}_2 \mid \boldsymbol{\mu}_2, \boldsymbol{\Sigma}_{22})
$$

- joint의 평균과 공분산을 알고 있으면, marginal의 평균과 공분산은 **해당 블록을 그대로 떼어 오면 됨**
- 이때 $\boldsymbol{\Sigma}_{12}$(두 덩어리 사이 공분산)는 아무 역할을 하지 않음 — marginal은 다른 변수에 대해 적분해서 없애 버린 것이므로 관계 정보가 필요 없기 때문

### 5.3 Conditional — 측정한 정보를 반영

$\mathbf{x}_2$를 측정해서 값을 알았을 때 $\mathbf{x}_1$의 분포:

$$
p(\mathbf{x}_1 \mid \mathbf{x}_2) = \mathcal{N}(\mathbf{x}_1 \mid \boldsymbol{\mu}_{1|2}, \boldsymbol{\Sigma}_{1|2})
$$

$$
\boldsymbol{\mu}_{1|2} = \underbrace{\boldsymbol{\mu}_1}_{\text{모를 때 평균}} + \underbrace{\boldsymbol{\Sigma}_{12}\boldsymbol{\Sigma}_{22}^{-1}(\mathbf{x}_2 - \boldsymbol{\mu}_2)}_{\text{측정으로 인한 보정}}
$$

$$
\boldsymbol{\Sigma}_{1|2} = \underbrace{\boldsymbol{\Sigma}_{11}}_{\text{원래 공분산}} - \underbrace{\boldsymbol{\Sigma}_{12}\boldsymbol{\Sigma}_{22}^{-1}\boldsymbol{\Sigma}_{21}}_{\text{측정된 쪽 효과만큼 빼기}}
$$

해석:

- **조건부 평균 = 두 항의 합** — ($\mathbf{x}_2$를 모를 때의 $\mathbf{x}_1$ 평균) + (측정값이 예상보다 얼마나 벗어났나 × 둘 사이의 관계)
  - $\mathbf{x}_2 - \boldsymbol{\mu}_2$: 측정값이 예상(평균)에서 벗어난 정도
  - $\boldsymbol{\Sigma}_{12}\boldsymbol{\Sigma}_{22}^{-1}$: 그 벗어남을 $\mathbf{x}_1$ 쪽으로 얼마나 옮길지 정하는 계수 (회귀 계수와 같은 역할)
- **조건부 공분산 = 원래 공분산 − 측정 쪽 효과**
  - 빼는 항은 PSD이므로 공분산은 **줄어들거나 그대로**임 → **정보가 들어오면 불확실성이 줄어들고 분포가 좁아짐**
  - 조건부 공분산에는 측정값 $\mathbf{x}_2$가 **들어 있지 않음** — 어떤 값이 측정되든 줄어드는 양은 같음
  - 이 식은 $\boldsymbol{\Sigma}_{22}$에 대한 **Schur complement**임 (15주차 노트에서 자세히)
- **가우시안의 marginal은 가우시안이고, 가우시안의 conditional도 가우시안**임. 결과가 다시 평균·공분산 두 개로 깔끔하게 표현되기 때문에 계산하기 "nice"한 분포임

### 5.4 2차원(스칼라) 버전

$x_1, x_2$가 각각 스칼라이면 $\Sigma_{12} = \rho\sigma_1\sigma_2$, $\Sigma_{22} = \sigma_2^2$이므로

$$
\mu_{1|2} = \mu_1 + \rho\frac{\sigma_1}{\sigma_2}(x_2 - \mu_2), \qquad \sigma_{1|2}^2 = \sigma_1^2 - \frac{(\rho\sigma_1\sigma_2)^2}{\sigma_2^2} = \sigma_1^2(1 - \rho^2)
$$

**숫자 예시**: $\mu_1 = \mu_2 = 0$, $\sigma_1 = \sigma_2 = 1$, $\rho = 0.5$, 측정값 $x_2 = 2$

$$
\mu_{1|2} = 0 + 0.5 \cdot \frac{1}{1}\cdot(2 - 0) = 1, \qquad \sigma_{1|2}^2 = 1\cdot(1 - 0.25) = 0.75
$$

- 측정 전: $x_1 \sim \mathcal{N}(0, 1)$
- 측정 후: $x_1 \mid x_2 = 2 \ \sim\ \mathcal{N}(1, 0.75)$ → 평균이 측정값 쪽으로 이동하고, 분산이 1 → 0.75로 줄어듦

극단적인 경우로 확인:

| $\rho$ | $\sigma_{1\mid2}^2$ | 의미 |
|---|---|---|
| $0$ | $\sigma_1^2$ (그대로) | 상관없는 변수를 측정해 봤자 정보 없음 |
| $0.5$ | $0.75\sigma_1^2$ | 조금 좁아짐 |
| $\pm 1$ | $0$ | $x_2$를 알면 $x_1$이 확정됨 |

그림으로 보면: 기울어진 타원을 $x_2 = 2$인 가로선으로 자른 단면이 조건부 분포다. 단면은 원래 $x_1$ marginal보다 좁고, 중심이 타원의 기울기 방향으로 이동해 있음.

### 5.5 활용: 측정되지 않은 값 추정 (missing value imputation)

여러 변수 중 일부만 측정한 상황에서 **측정되지 않은 것들의 확률분포**를 알고 싶을 때, 측정된 것 = $\mathbf{x}_2$, 측정 안 된 것 = $\mathbf{x}_1$로 두고 5.3 공식을 쓰면 된다. 평균 $\boldsymbol{\mu}_{1|2}$는 최선의 추정값, 공분산 $\boldsymbol{\Sigma}_{1|2}$는 그 추정의 불확실성임.

---

## 6. 응용: Gaussian Process, Linear Gaussian system, Kalman filter

### 6.1 Gaussian Process (GP) — 맛보기

- 함수 $f(x)$를 여러 입력점 $x_1, \dots, x_N$에서 본 값 $(f(x_1), \dots, f(x_N))$이 **MVN을 따른다**고 가정하는 모델임
- 공분산 행렬은 "입력이 가까운 점끼리는 출력도 비슷하다"는 성질을 담도록 커널 함수로 만듦 (예: $\Sigma_{ij} = \exp(-(x_i - x_j)^2 / 2\ell^2)$)
- **샘플링**: 이 MVN에서 샘플을 하나 뽑으면 (4.7의 방법) 곡선 하나가 나옴 → 샘플을 여러 개 뽑으면 여러 개의 매끄러운 곡선
- **관측 후**: 어떤 위치에서 측정값이 하나 생기면 → 그 위치에서 곡선이 가져야 할 값이 확정되고 → 나머지 위치의 값은 5.3의 conditional로 구함
  - 측정점 근처: 분산이 작아짐 (곡선들이 측정점을 지나감)
  - 측정점에서 먼 곳: 분산이 원래대로 큼
- 즉 GP = "함수 공간 위에서 하는 MVN conditional"임

### 6.2 Linear Gaussian system (PML1 3.3)

모르는 값(**latent variable**, 잠재변수) $\mathbf{z}$가 있고, 그것을 선형 변환 + 노이즈로 관측한다.

$$
p(\mathbf{z}) = \mathcal{N}(\mathbf{z} \mid \boldsymbol{\mu}_z, \boldsymbol{\Sigma}_z) \qquad \text{(prior)}
$$
$$
p(\mathbf{y} \mid \mathbf{z}) = \mathcal{N}(\mathbf{y} \mid \mathbf{W}\mathbf{z} + \mathbf{b}, \boldsymbol{\Sigma}_y) \qquad \text{(측정 모델, likelihood)}
$$

이렇게 두면 $(\mathbf{z}, \mathbf{y})$가 jointly Gaussian이 되므로 5장 공식으로 다음 두 가지를 계산할 수 있다.

- **Inference (추정)**: 관측 $\mathbf{y}$를 보고 잠재변수 $\mathbf{z}$의 posterior $p(\mathbf{z} \mid \mathbf{y})$ 구하기

$$
\boldsymbol{\Sigma}_{z|y}^{-1} = \boldsymbol{\Sigma}_z^{-1} + \mathbf{W}^\top\boldsymbol{\Sigma}_y^{-1}\mathbf{W}, \qquad
\boldsymbol{\mu}_{z|y} = \boldsymbol{\Sigma}_{z|y}\big[\mathbf{W}^\top\boldsymbol{\Sigma}_y^{-1}(\mathbf{y} - \mathbf{b}) + \boldsymbol{\Sigma}_z^{-1}\boldsymbol{\mu}_z\big]
$$

  (posterior precision = prior precision + 측정 precision. 자세한 유도·예시는 15주차 노트)

- **Prediction (예측)**: 관측값의 분포 $p(\mathbf{y}) = \mathcal{N}(\mathbf{W}\boldsymbol{\mu}_z + \mathbf{b},\ \boldsymbol{\Sigma}_y + \mathbf{W}\boldsymbol{\Sigma}_z\mathbf{W}^\top)$
  - 4.7의 선형 변환 공식에 측정 노이즈 공분산을 더한 형태임

### 6.3 Kalman filter

- Linear Gaussian system을 **시간에 따라 반복**하는 것임
- 매 시점마다
  1. **Predict**: 이전 상태 분포를 동역학 모델로 한 스텝 이동 (불확실성 증가)
  2. **Update**: 새 측정값으로 conditional 계산 (불확실성 감소)
- 모든 것이 선형·가우시안이므로 매 단계 결과가 다시 가우시안 → 평균·공분산만 업데이트하면 됨

**예: 비행기 위치 추적**

- 상태 $\mathbf{x}_t = (\text{위치}, \text{속도})^\top$, 시간 간격 $\Delta t = 1$초
- 동역학: $\text{위치}_t = \text{위치}_{t-1} + \text{속도}_{t-1}\cdot\Delta t$ → $\mathbf{x}_t = \mathbf{F}\mathbf{x}_{t-1} + \text{노이즈}$, $\mathbf{F} = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$
- 측정: 레이더로 위치만 측정 → $\mathbf{y}_t = \mathbf{H}\mathbf{x}_t + \text{노이즈}$, $\mathbf{H} = (1\ \ 0)$
- 비행기가 가속하거나 회전하거나 방향을 바꾸면 이 단순한 등속 모델로는 부족하고 더 복잡한 모델링이 필요함

---

## 7. ⭐ Bayesian Network (Directed Graphical Model) (PML1 3.6)

### 7.1 개념

- 확률 모형을 그래프로 나타낸 것을 **directed graphical model** 또는 **Bayesian network**라고 부름
- **노드** = 확률변수, **화살표** = 의존 관계 (부모 → 자식: "부모 값에 따라 자식 분포가 정해짐")
- 화살표를 따라가서 자기 자신으로 돌아오는 **cycle이 없어야 함** → **DAG** (Directed Acyclic Graph)
- 그래프가 joint distribution의 **분해 방법**을 알려줌:

$$
p(x_1, \dots, x_N) = \prod_{i=1}^{N} p\big(x_i \mid \text{pa}(x_i)\big)
$$

  ($\text{pa}(x_i)$ = $x_i$의 부모 노드들)

### 7.2 예제: 세 변수 $a, b, c$

```
   a ───▶ b
    \     │
     \    ▼
      ──▶ c
```

- $a$: 부모가 없음 → 그 자체로 하나의 랜덤 변수, $p(a)$
- $b$: 부모가 $a$ 하나 → $b$는 $a$에 의해서만 값이 결정됨, $p(b \mid a)$
- $c$: 부모가 $a, b$ → $p(c \mid a, b)$

$$
p(a, b, c) = p(a)\,p(b \mid a)\,p(c \mid a, b)
$$

이 그래프는 모든 쌍이 연결된 경우라서 일반적인 chain rule(product rule을 반복 적용한 것)과 똑같다. 그래프가 의미를 가지는 건 **화살표가 빠질 때**다.

**화살표 하나를 빼면** ($a \to c$ 제거, 즉 $a \to b \to c$):

$$
p(a, b, c) = p(a)\,p(b \mid a)\,p(c \mid b)
$$

→ "$b$를 알면 $c$는 $a$와 무관하다" (조건부 독립)는 가정이 들어간 것임.

**파라미터 수 비교** (세 변수가 모두 0/1 binary일 때):

| 모델 | 필요한 확률 개수 |
|---|---|
| joint 표 그대로 | $2^3 - 1 = 7$ |
| $p(a)p(b\mid a)p(c\mid a,b)$ | $1 + 2 + 4 = 7$ (같음) |
| $p(a)p(b\mid a)p(c\mid b)$ | $1 + 2 + 2 = 5$ (줄어듦) |

변수가 많아질수록 차이가 기하급수적으로 커짐 → 그래프 모델을 쓰는 이유.

### 7.3 Markov chain / State space model — 비행기 예제를 그래프로

```
 x1 ──▶ x2 ──▶ x3 ──▶ ...      (숨은 상태: 실제 위치·속도)
 │      │      │
 ▼      ▼      ▼
 y1     y2     y3              (관측: 레이더 측정값)
```

- 각 시점 상태는 직전 상태에만 의존함 (비행기 동역학) → $p(\mathbf{x}_{1:T}) = p(\mathbf{x}_1)\prod_{t=2}^{T}p(\mathbf{x}_t \mid \mathbf{x}_{t-1})$
- 관측은 그 시점 상태에만 의존함 → $p(\mathbf{y}_t \mid \mathbf{x}_t)$
- cycle 없음, 방향 있음 → DAG
- 이 그래프에서 분포가 모두 linear Gaussian이면, 관측을 보고 상태를 추정하는 것이 바로 Kalman filter임 (6.3)

### 7.4 Plate notation — 반복된 Bernoulli 실험

동전을 $N$번 던지는 실험(repeated Bernoulli experiment)을 생각하자. 앞면 확률 $\theta$는 모르는 값이고, 각 결과 $y_n$은 $\theta$에만 의존한다.

```
   θ
   │
 ┌─▼──────┐
 │  y_n   │
 │      N │   ← 상자(plate) 안의 노드가 N번 반복된다는 뜻
 └────────┘
```

$$
p(\theta, \mathcal{D}) = p(\theta)\prod_{n=1}^{N}\text{Ber}(y_n \mid \theta), \qquad \mathcal{D} = \{y_1, \dots, y_N\}
$$

- 같은 구조가 반복될 때 노드를 $N$개 그리는 대신 상자(plate) 하나로 표현함
- 지금까지 했던 **Bayesian inference**가 바로 이 그래프에서 관측된 노드(데이터 $\mathcal{D}$)를 보고 숨은 노드($\theta$)의 posterior $p(\theta \mid \mathcal{D}) \propto p(\theta)\prod_n p(y_n \mid \theta)$를 구하는 것임 (5주차 Beta-Binomial과 같은 구조)

---

## 8. 용어 정리

| 영어 | 뜻 |
|---|---|
| Covariance / Covariance matrix | 공분산 / 공분산 행렬 |
| Pearson correlation coefficient | 피어슨 상관계수, $-1 \le \rho \le 1$ |
| Uncorrelated / Independent | 비상관 / 독립 (MVN에서는 같은 말) |
| Multivariate normal (MVN) | 다변량 정규분포 |
| Bivariate Gaussian | 변수 2개짜리 정규분포 |
| Precision matrix | 공분산 행렬의 역행렬 $\boldsymbol{\Sigma}^{-1}$ |
| Full / Diagonal / Spherical covariance | 공분산 행렬의 세 가지 형태 |
| Mahalanobis distance | 공분산을 고려한 거리 $\Delta$ |
| Eigen decomposition | 고유값 분해 $\boldsymbol{\Sigma} = \mathbf{U}\boldsymbol{\Lambda}\mathbf{U}^\top$ |
| Transformation of random variables | 확률변수 변환 |
| Change of variables / Jacobian | 변수 변환 공식 / 편미분 행렬 |
| Marginal / Conditional | 주변 분포 / 조건부 분포 |
| Missing value imputation | 측정 안 된 값 추정 |
| Latent variable | 잠재변수 (직접 관측되지 않는 변수) |
| Linear Gaussian system | 잠재변수 + 선형 측정 + 가우시안 노이즈 모델 |
| Gaussian process (GP) | 함수 값들이 MVN을 따른다고 보는 모델 |
| Kalman filter | 시간에 따라 linear Gaussian 추정을 반복하는 알고리즘 |
| Directed graphical model / Bayesian network | 확률 모형을 DAG로 나타낸 것 |
| DAG (Directed Acyclic Graph) | 방향이 있고 cycle이 없는 그래프 |
| Plate notation | 반복 구조를 상자로 표시하는 표기법 |

---

## 9. 셀프 체크리스트

- [ ] 공분산과 상관계수의 정의를 쓰고, 상관계수로 나누는 이유(단위 제거)를 말할 수 있다
- [ ] "비상관이지만 독립이 아닌" 예를 들 수 있고, MVN에서는 왜 비상관 = 독립인지 설명할 수 있다
- [ ] MVN pdf를 보지 않고 쓸 수 있고, $D = 1$일 때 일반 정규분포가 되는 것을 확인할 수 있다
- [ ] Full / Diagonal / Spherical 공분산이 각각 어떤 등고선 모양인지 그릴 수 있다
- [ ] 비대각 원소의 부호로 타원이 어느 방향으로 기울어지는지 말할 수 있다
- [ ] log-pdf에서 Mahalanobis distance가 나오는 과정을 보일 수 있다
- [ ] $\boldsymbol{\Sigma}^{-1} = \mathbf{U}\boldsymbol{\Lambda}^{-1}\mathbf{U}^\top$를 역행렬 순서 공식으로 유도할 수 있다
- [ ] $\boldsymbol{\Sigma} = \begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$의 고유값·고유벡터를 구하고 타원을 그릴 수 있다
- [ ] 🔥🔥 확률 보존 $p_y(y)|dy| = p_x(x)|dx|$에서 변환 공식을 유도할 수 있다 (CDF 방법 포함)
- [ ] 🔥🔥 절댓값이 필요한 이유를 감소함수 예시로 설명할 수 있다
- [ ] 🔥🔥 $Y = 3X + 2$, $Y = X^2$, $Y = -\ln X$ 세 예제를 빈 종이에 풀 수 있다 (support와 적분 검산까지)
- [ ] 🔥🔥 다변량 변환에서 Jacobian 행렬식이 들어가는 이유를 말할 수 있다
- [ ] $\mathbf{y} = \mathbf{A}\mathbf{x} + \mathbf{b}$의 평균과 공분산 $\mathbf{A}\boldsymbol{\Sigma}\mathbf{A}^\top$를 유도할 수 있다
- [ ] MVN marginal은 "블록을 떼어 오면 된다"는 것을 설명할 수 있다
- [ ] MVN conditional 평균·공분산 공식을 쓰고, 각 항의 의미를 말로 설명할 수 있다
- [ ] 조건부 공분산이 측정값에 의존하지 않고, 항상 줄어드는(또는 그대로인) 이유를 설명할 수 있다
- [ ] 스칼라 예시($\rho = 0.5$, $x_2 = 2$ → $\mathcal{N}(1, 0.75)$)를 직접 계산할 수 있다
- [ ] GP에서 측정점 근처의 분산이 작아지는 이유를 conditional로 설명할 수 있다
- [ ] Linear Gaussian system에서 inference와 prediction이 각각 무엇인지 말할 수 있다
- [ ] Bayesian network 그래프를 보고 joint distribution을 분해해 쓸 수 있다
- [ ] 화살표를 빼면 파라미터 수가 줄어드는 것을 binary 예시로 보일 수 있다
- [ ] 동전 $N$번 던지기를 plate notation으로 그리고 식으로 쓸 수 있다

---

## 10. 다음 할 일

- 🔥🔥 확률변수 변환 과제 다시 풀어 보기 (시험 대비)
- 가우시안 프로세스 샘플링 결과 확인 — 직접 MVN 샘플을 뽑아 곡선 그려 보기
- 공분산 행렬의 비대각 값을 바꿔 가며 등고선이 어떻게 변하는지 확인 (그림 + 수식)
- 정규분포 conditional 공식을 2차원 예시로 손계산 연습
- 복습 교재: PML1 2.8, 3.1, 3.2 (특히 3.2.3~3.2.4), 3.3, 3.6