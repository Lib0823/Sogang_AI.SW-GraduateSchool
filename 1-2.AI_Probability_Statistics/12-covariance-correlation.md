# 인공지능 확률통계 12주차 — Covariance, Correlation, 랜덤 벡터의 선형 변환

> 강의일: 2026.11.17 (화)
> 교재 범위: Murphy, *Probabilistic Machine Learning: An Introduction* (PML1)
> - 3.1 Joint distributions for multiple random variables (Covariance, Correlation, Uncorrelated ≠ Independent, Simpson's paradox)
> - 2.8 Transformations of random variables (change of variables, linear transformation)
>
> ⭐ 시험 출제 예고: **Rotation matrix의 determinant 계산**
> 📝 숙제: Gaussian PDF가 왜 그런 형태인지 (특히 앞의 상수 $\frac{1}{\sqrt{2\pi\sigma^2}}$) 찾아보기

---

## 0. 오늘 흐름 한눈에 보기

```
Gaussian PDF 복습 (숙제)
   ↓
Covariance  : 두 random variable이 "같이 움직이는 정도"
   ↓
Random vector + Covariance matrix : 변수가 여러 개면 행렬로
   ↓
선형 변환 y = Ax + b 에서 평균·공분산이 어떻게 변하나
   ↓
Pearson correlation : covariance를 -1 ~ 1로 정규화
   ↓
주의 ① correlation = 0 이어도 independent가 아닐 수 있음
주의 ② 그룹이 섞인 데이터의 전체 통계는 거꾸로 나올 수 있음 (Simpson's paradox)
   ↓
Random vector의 변수 변환 (Jacobian) → Rotation matrix 예시, determinant = 1
```

---

## 1. Gaussian 분포 복습 + 숙제

1차원 Gaussian(정규분포)의 PDF(Probability Density Function)는 다음과 같다.

$$
\mathcal{N}(x \mid \mu, \sigma^2) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left( -\frac{(x-\mu)^2}{2\sigma^2} \right)
$$

- 읽는 법: "x는 평균 뮤(μ), 분산 시그마 제곱(σ²)인 정규분포를 따른다"
- $\mu$: 평균 (종 모양의 중심 위치)
- $\sigma^2$: 분산 (종 모양이 얼마나 퍼졌는지), $\sigma$는 표준편차
- 평균 0, 분산 1이면 **standard normal** $\mathcal{N}(0, 1)$

### 숙제: 왜 앞에 $\frac{1}{\sqrt{2\pi\sigma^2}}$ 이 붙나?

이 공식은 보통 외워서 쓰지만, 앞의 상수는 **PDF 전체 넓이(적분)를 1로 만들기 위한 정규화 상수**임.

핵심은 다음 적분임 (Gaussian integral).

$$
I = \int_{-\infty}^{\infty} e^{-x^2/2}\, dx = \sqrt{2\pi}
$$

**유도 아이디어 (극좌표 변환 — 오늘 배우는 Jacobian과 연결됨)**

1. $I$를 바로 적분할 수 없으니 제곱해서 2차원 적분으로 만든다.
   $$I^2 = \int\!\!\int e^{-(x^2+y^2)/2}\, dx\, dy$$
2. 극좌표 $x = r\cos\theta,\ y = r\sin\theta$ 로 바꾼다. 이때 $dx\,dy = r\,dr\,d\theta$ (여기서 $r$이 Jacobian의 determinant임).
   $$I^2 = \int_0^{2\pi}\!\! \int_0^{\infty} e^{-r^2/2}\, r\, dr\, d\theta$$
3. $\int_0^\infty e^{-r^2/2} r\,dr = 1$ (치환 $u = r^2/2$), $\int_0^{2\pi} d\theta = 2\pi$
4. 따라서 $I^2 = 2\pi$, $I = \sqrt{2\pi}$
5. 일반형 $e^{-(x-\mu)^2/(2\sigma^2)}$ 는 $z = (x-\mu)/\sigma$ 로 치환하면 $dx = \sigma\, dz$ 이므로 적분값이 $\sigma\sqrt{2\pi} = \sqrt{2\pi\sigma^2}$
6. 그래서 이 값으로 나눠 줘야 전체 적분이 1이 됨 → $\frac{1}{\sqrt{2\pi\sigma^2}}$

---

## 2. Covariance (공분산)

### 2.1 정의

두 random variable $X$, $Y$가 있을 때,

$$
\mathrm{Cov}[X, Y] = \mathbb{E}\big[(X - \mathbb{E}[X])\,(Y - \mathbb{E}[Y])\big]
$$

말로 풀면: **각자 자기 평균을 빼고 → 둘을 곱하고 → 그 값의 평균(expectation)을 취한 것**이 covariance임.

- $\mathbb{E}[\cdot]$: expectation(기댓값), 즉 "평균"
- $X - \mathbb{E}[X]$: 평균에서 얼마나 벗어났는지 (편차)

### 2.2 부호의 의미

| 상황 | $(X-\mu_X)$ | $(Y-\mu_Y)$ | 곱 | 결과 |
|---|---|---|---|---|
| X가 크면 Y도 큼 | + | + | + | Cov > 0 |
| X가 작으면 Y도 작음 | − | − | + | Cov > 0 |
| X가 크면 Y는 작음 | + | − | − | Cov < 0 |
| 관계 없음 | 섞임 | 섞임 | 상쇄 | Cov ≈ 0 |

→ **같은 방향으로 움직이면 양수, 반대 방향이면 음수, 선형 관계가 안 보이면 0 근처**

### 2.3 계산용 공식 유도

정의를 전개하면 계산이 쉬운 형태가 나온다. ($\mu_X = \mathbb{E}[X]$, $\mu_Y = \mathbb{E}[Y]$는 상수)

$$
\begin{aligned}
\mathrm{Cov}[X,Y] &= \mathbb{E}[XY - \mu_Y X - \mu_X Y + \mu_X\mu_Y] \\
&= \mathbb{E}[XY] - \mu_Y\mathbb{E}[X] - \mu_X\mathbb{E}[Y] + \mu_X\mu_Y \\
&= \mathbb{E}[XY] - \mu_X\mu_Y - \mu_X\mu_Y + \mu_X\mu_Y \\
&= \mathbb{E}[XY] - \mathbb{E}[X]\,\mathbb{E}[Y]
\end{aligned}
$$

### 2.4 성질

- $\mathrm{Cov}[X, X] = \mathbb{E}[(X-\mu_X)^2] = \mathrm{Var}[X]$ → **자기 자신과의 covariance가 variance**
- $\mathrm{Cov}[X, Y] = \mathrm{Cov}[Y, X]$ (대칭)
- $\mathrm{Cov}[aX + b,\ cY + d] = ac\,\mathrm{Cov}[X, Y]$ (상수 더하기는 영향 없음, 곱하기는 그대로 곱해짐)
- 단점: **단위(scale)에 따라 값이 바뀜**. 키를 m에서 cm로 바꾸면 covariance가 100배가 됨 → 그래서 correlation이 필요함 (5장)

### 2.5 작은 숫자 예시

데이터 3개 (각 점의 확률은 1/3로 동일):

| | X | Y |
|---|---|---|
| 1 | 1 | 2 |
| 2 | 2 | 4 |
| 3 | 3 | 5 |

- $\mathbb{E}[X] = 2$, $\mathbb{E}[Y] = 11/3$
- $\mathbb{E}[XY] = (2 + 8 + 15)/3 = 25/3$
- $\mathrm{Cov}[X,Y] = 25/3 - 2 \cdot 11/3 = 25/3 - 22/3 = 1$ → 양수, 같이 증가함

---

## 3. Random Vector와 Covariance Matrix

### 3.1 Random vector

지금까지는 random variable 1개(스칼라)만 다뤘는데, **여러 개의 random variable을 하나로 묶은 것**을 random vector라고 함. 벡터는 기본적으로 **column vector(세로 벡터)** 로 쓴다.

$$
\mathbf{x} = \begin{pmatrix} X_1 \\ X_2 \\ \vdots \\ X_D \end{pmatrix}, \qquad
\boldsymbol{\mu} = \mathbb{E}[\mathbf{x}] = \begin{pmatrix} \mathbb{E}[X_1] \\ \vdots \\ \mathbb{E}[X_D] \end{pmatrix}
$$

예: 사람 한 명의 (키, 몸무게, 나이) → 3차원 random vector

### 3.2 Covariance matrix 정의

$$
\boldsymbol{\Sigma} = \mathrm{Cov}[\mathbf{x}] = \mathbb{E}\big[(\mathbf{x} - \boldsymbol{\mu})(\mathbf{x} - \boldsymbol{\mu})^\top\big]
$$

**왜 뒤쪽에 transpose($^\top$)를 붙이나?**

- 1차원이면 $(X-\mu)(X-\mu) = (X-\mu)^2$ → 그냥 제곱 → variance
- 벡터에서 $(\mathbf{x}-\boldsymbol\mu)$ 는 $D\times 1$ column vector임
  - $(\mathbf{x}-\boldsymbol\mu)^\top(\mathbf{x}-\boldsymbol\mu)$ : $(1\times D)(D\times 1) = 1\times 1$ → **스칼라 하나** (변수 간 관계 정보가 사라짐)
  - $(\mathbf{x}-\boldsymbol\mu)(\mathbf{x}-\boldsymbol\mu)^\top$ : $(D\times 1)(1\times D) = D\times D$ → **행렬** (outer product)
- 행렬로 만들어야 **모든 변수 쌍 $(i, j)$의 covariance**를 한 번에 담을 수 있음

### 3.3 2차원 예시로 풀어 보기

$\mathbf{x} = (X_1, X_2)^\top$ 이면

$$
(\mathbf{x}-\boldsymbol\mu)(\mathbf{x}-\boldsymbol\mu)^\top =
\begin{pmatrix}
(X_1-\mu_1)^2 & (X_1-\mu_1)(X_2-\mu_2) \\
(X_2-\mu_2)(X_1-\mu_1) & (X_2-\mu_2)^2
\end{pmatrix}
$$

여기에 expectation을 취하면

$$
\boldsymbol\Sigma =
\begin{pmatrix}
\mathrm{Var}[X_1] & \mathrm{Cov}[X_1, X_2] \\
\mathrm{Cov}[X_2, X_1] & \mathrm{Var}[X_2]
\end{pmatrix}
$$

- **대각선 = 각 변수의 variance**
- **대각선 밖 = 변수 쌍의 covariance**

### 3.4 Covariance matrix의 성질

- **대칭(symmetric)**: $\boldsymbol\Sigma = \boldsymbol\Sigma^\top$ (∵ $\mathrm{Cov}[X_i,X_j] = \mathrm{Cov}[X_j,X_i]$)
- **Positive semi-definite**: 모든 벡터 $\mathbf{a}$에 대해 $\mathbf{a}^\top\boldsymbol\Sigma\mathbf{a} \ge 0$
  - 이유: $\mathbf{a}^\top\boldsymbol\Sigma\mathbf{a} = \mathrm{Var}[\mathbf{a}^\top\mathbf{x}]$ 이고 variance는 음수가 될 수 없음
- 계산용 공식 (2.3과 같은 방식으로 전개):
  $$\boldsymbol\Sigma = \mathbb{E}[\mathbf{x}\mathbf{x}^\top] - \boldsymbol\mu\boldsymbol\mu^\top$$

---

## 4. 선형 변환 $\mathbf{y} = A\mathbf{x} + \mathbf{b}$ 의 평균과 공분산

random vector $\mathbf{x}$ (평균 $\boldsymbol\mu$, 공분산 $\boldsymbol\Sigma$)에 행렬 $A$를 곱하고 벡터 $\mathbf{b}$를 더해서 새 random vector $\mathbf{y}$를 만든다.

$$\mathbf{y} = A\mathbf{x} + \mathbf{b}$$

### 4.1 평균

expectation은 선형(linear)이라서 상수 행렬·상수 벡터는 그대로 밖으로 나옴.

$$
\mathbb{E}[\mathbf{y}] = A\,\mathbb{E}[\mathbf{x}] + \mathbf{b} = A\boldsymbol\mu + \mathbf{b}
$$

### 4.2 공분산 — 단계별 유도

1. $\mathbf{y}$에서 $\mathbf{y}$의 평균을 빼면 (b는 서로 빼져서 없어짐)
   $$\mathbf{y} - \mathbb{E}[\mathbf{y}] = (A\mathbf{x} + \mathbf{b}) - (A\boldsymbol\mu + \mathbf{b}) = A(\mathbf{x} - \boldsymbol\mu)$$
2. covariance 정의에 넣는다.
   $$\mathrm{Cov}[\mathbf{y}] = \mathbb{E}\big[A(\mathbf{x}-\boldsymbol\mu)\,\big(A(\mathbf{x}-\boldsymbol\mu)\big)^\top\big]$$
3. transpose 성질 $(AB)^\top = B^\top A^\top$ 를 쓰면 $\big(A(\mathbf{x}-\boldsymbol\mu)\big)^\top = (\mathbf{x}-\boldsymbol\mu)^\top A^\top$
   $$= \mathbb{E}\big[A(\mathbf{x}-\boldsymbol\mu)(\mathbf{x}-\boldsymbol\mu)^\top A^\top\big]$$
4. $A$, $A^\top$는 상수니까 expectation 밖으로
   $$= A\,\mathbb{E}\big[(\mathbf{x}-\boldsymbol\mu)(\mathbf{x}-\boldsymbol\mu)^\top\big]\,A^\top = A\boldsymbol\Sigma A^\top$$

$$
\boxed{\ \mathbb{E}[A\mathbf{x}+\mathbf{b}] = A\boldsymbol\mu + \mathbf{b}, \qquad \mathrm{Cov}[A\mathbf{x}+\mathbf{b}] = A\boldsymbol\Sigma A^\top\ }
$$

- **b(이동)는 공분산에 아무 영향 없음** → 데이터를 통째로 옮겨도 퍼진 모양은 그대로
- 1차원 버전 확인: $\mathrm{Var}[aX + b] = a\,\sigma^2\,a = a^2\sigma^2$ ✔

### 4.3 숫자 예시

$\boldsymbol\Sigma = \begin{pmatrix}1 & 0\\ 0 & 1\end{pmatrix}$ (서로 무관, 분산 1), $A = \begin{pmatrix}1 & 0\\ 1 & 1\end{pmatrix}$ 즉 $Y_1 = X_1,\ Y_2 = X_1 + X_2$

$$
A\boldsymbol\Sigma A^\top = \begin{pmatrix}1&0\\1&1\end{pmatrix}\begin{pmatrix}1&1\\0&1\end{pmatrix} = \begin{pmatrix}1 & 1\\ 1 & 2\end{pmatrix}
$$

- $\mathrm{Var}[Y_2] = 2$ (독립 변수 두 개 합 → 분산도 합)
- $\mathrm{Cov}[Y_1, Y_2] = 1$ → 원래는 무관했던 변수를 섞었더니 **상관관계가 생김**

---

## 5. Pearson Correlation Coefficient (피어슨 상관계수)

### 5.1 정의

covariance를 두 표준편차의 곱으로 나눠서 단위를 없앤 것.

$$
\rho = \mathrm{corr}[X, Y] = \frac{\mathrm{Cov}[X, Y]}{\sqrt{\mathrm{Var}[X]}\,\sqrt{\mathrm{Var}[Y]}} = \frac{\mathrm{Cov}[X,Y]}{\sigma_X\,\sigma_Y}
$$

- $\rho$: "로(rho)"라고 읽음
- 범위: $-1 \le \rho \le 1$ (Cauchy–Schwarz 부등식 $|\mathrm{Cov}[X,Y]| \le \sigma_X\sigma_Y$ 에서 나옴)
- 단위(scale)를 바꿔도 값이 안 변함: $\mathrm{corr}[aX+b, Y] = \mathrm{corr}[X,Y]$ ($a>0$일 때)

### 5.2 값의 해석

| $\rho$ | 산점도 모양 |
|---|---|
| 0 | x 방향 변화와 y 방향 변화가 서로 관계없어 보임 (둥근 구름) |
| 0.8 정도 | 오른쪽 위로 올라가는 경향이 확실히 보임 (기울어진 타원) |
| 1 | **모든 점이 한 직선 위**에 있음 ($Y = aX + b$, $a > 0$) |
| −1 | 오른쪽 아래로 내려가는 직선 위 ($a < 0$) |

- 주의: $|\rho| = 1$은 "직선 위에 있다"는 뜻이지 **기울기가 크다는 뜻이 아님**. 기울기가 0.01이든 100이든 직선 위에만 있으면 $\rho = 1$임. correlation은 "얼마나 직선에 가까운가(선형성의 강도)"를 재는 값임.

### 5.3 앞 예시(2.5)로 계산

- $\mathrm{Var}[X] = \mathbb{E}[X^2] - (\mathbb{E}[X])^2 = 14/3 - 4 = 2/3$
- $\mathrm{Var}[Y] = \mathbb{E}[Y^2] - (\mathbb{E}[Y])^2 = 45/3 - 121/9 = 135/9 - 121/9 = 14/9$
- $\rho = \dfrac{1}{\sqrt{2/3}\,\sqrt{14/9}} = \dfrac{1}{\sqrt{28/27}} \approx 0.98$ → 거의 직선

### 5.4 Correlation matrix

random vector일 때는 모든 쌍의 correlation을 행렬로 모은다. 대각선은 항상 1 (자기 자신과의 correlation).

$$
\mathbf{R} = \begin{pmatrix} 1 & \rho_{12} & \cdots \\ \rho_{21} & 1 & \cdots \\ \vdots & & \ddots \end{pmatrix}, \qquad \rho_{ij} = \frac{\Sigma_{ij}}{\sqrt{\Sigma_{ii}\Sigma_{jj}}}
$$

---

## 6. Correlation의 한계 ① — Uncorrelated ≠ Independent

correlation은 X, Y의 관련성을 보는 데 도움은 되지만, **선형 관계만** 잡아냄.
→ **correlation이 0이라고 해서 둘이 independent라고 판단하면 안 됨.**

### 6.1 반례: $Y = X^2$

$X \sim \text{Uniform}(-1, 1)$, $Y = X^2$ 라고 하자. $Y$는 $X$로 완전히 결정되므로 **절대 독립이 아님**.

- $\mathbb{E}[X] = 0$ (0을 중심으로 대칭)
- $\mathbb{E}[XY] = \mathbb{E}[X^3] = 0$ (홀수 차수라 대칭으로 상쇄)
- $\mathrm{Cov}[X,Y] = \mathbb{E}[XY] - \mathbb{E}[X]\mathbb{E}[Y] = 0 - 0 = 0$

→ 포물선(U자) 모양으로 완벽한 관계가 있는데 correlation = 0. 왼쪽 절반은 음의 기울기, 오른쪽 절반은 양의 기울기라서 서로 상쇄된 것임.

### 6.2 방향 정리

$$
\text{Independent} \ \Longrightarrow\ \text{Uncorrelated} \qquad (\text{반대 방향은 성립 안 함})
$$

- 증명: 독립이면 $\mathbb{E}[XY] = \mathbb{E}[X]\mathbb{E}[Y]$ 이므로 $\mathrm{Cov} = 0$
- 예외: X, Y가 **jointly Gaussian**이면 uncorrelated ⇔ independent (Gaussian은 평균과 공분산만으로 분포가 완전히 결정되기 때문)

### 6.3 Correlation ≠ Causation

correlation이 높아도 **원인과 결과 관계(인과)** 를 뜻하지 않음.
예: 아이스크림 판매량과 물놀이 사고 수는 양의 상관 → 원인은 둘 다 "더운 날씨"라는 제3의 변수(confounder)

---

## 7. Correlation의 한계 ② — Simpson's Paradox (통계치 만들 때 주의사항)

**데이터가 여러 그룹으로 섞여 있는 상황에서 전체 통계치만 보면, 그룹별로 봤을 때와 정반대의 결론이 나올 수 있음.**

### 7.1 숫자 예시 (신장결석 치료 사례)

| | 치료 A | 치료 B |
|---|---|---|
| 작은 결석 | **93%** (81/87) | 87% (234/270) |
| 큰 결석 | **73%** (192/263) | 69% (55/80) |
| **전체** | 78% (273/350) | **83%** (289/350) |

- 작은 결석에서도, 큰 결석에서도 **A가 더 좋음**
- 그런데 합쳐 놓으면 **B가 더 좋아 보임** ❗

**왜 이런 일이?**
- A는 주로 어려운 환자(큰 결석, 263명)를 치료했고, B는 주로 쉬운 환자(작은 결석, 270명)를 치료함
- 즉 "결석 크기"라는 숨은 변수가 그룹 구성 비율을 다르게 만들어서 전체 평균을 왜곡함

### 7.2 연속 데이터 버전

- 그룹 안에서는 X와 Y가 **음의 상관**인데
- 그룹들이 오른쪽 위 방향으로 배치돼 있으면, 전부 합쳐서 계산한 correlation은 **양수**로 나올 수 있음

### 7.3 교훈

- 데이터 안에 **어떤 그룹들이 섞여 있는지**, 그리고 **각 그룹별로 어떤 특성을 가지는지** 자세히 살펴봐야 함
- 전체 통계치만 계산해서 결론을 내리면 논문 결과가 아예 잘못될 수 있음

---

## 8. Random Vector의 변수 변환 (Change of Variables)

### 8.1 1차원 복습

$y = g(x)$ 이고 $g$가 역함수를 가지면

$$
p_y(y) = p_x\big(g^{-1}(y)\big)\,\left|\frac{dx}{dy}\right|
$$

- $\left|\frac{dx}{dy}\right|$ 가 붙는 이유: 변환하면서 구간 길이가 늘어나거나 줄어드는데, 확률(넓이)은 보존돼야 하니까 밀도를 그만큼 보정해야 함

### 8.2 다차원 버전 — Jacobian

$\mathbf{y} = g(\mathbf{x})$, 역변환 $\mathbf{x} = g^{-1}(\mathbf{y})$ 이면

$$
p_{\mathbf y}(\mathbf{y}) = p_{\mathbf x}\big(g^{-1}(\mathbf{y})\big)\,\left|\det \mathbf{J}\right|, \qquad
\mathbf{J} = \frac{\partial \mathbf{x}}{\partial \mathbf{y}} =
\begin{pmatrix}
\frac{\partial x_1}{\partial y_1} & \frac{\partial x_1}{\partial y_2} \\
\frac{\partial x_2}{\partial y_1} & \frac{\partial x_2}{\partial y_2}
\end{pmatrix}
$$

- $\mathbf{J}$: Jacobian(야코비안) 행렬 — 편미분을 모아놓은 행렬
- $|\det\mathbf{J}|$: 변환에 의해 **넓이(부피)가 몇 배로 변하는지**를 보정하는 값

### 8.3 선형 변환 $\mathbf{y} = A\mathbf{x}$ 의 경우

- 역변환: $\mathbf{x} = A^{-1}\mathbf{y}$
- Jacobian: $\dfrac{\partial \mathbf{x}}{\partial \mathbf{y}} = A^{-1}$ → **선형 변환은 미분하면 그냥 앞의 행렬이 튀어나옴**
- $\det(A^{-1}) = 1/\det A$ 이므로

$$
p_{\mathbf y}(\mathbf{y}) = p_{\mathbf x}(A^{-1}\mathbf{y})\,\frac{1}{|\det A|}
$$

---

## 9. Rotation Matrix 예시 ⭐ (시험 출제)

### 9.1 2D Rotation matrix

변수가 2개뿐이니 rotation matrix도 $2\times 2$ 임. 평면 위의 점을 원점 기준으로 각도 $\theta$만큼 반시계 방향으로 돌리는 행렬:

$$
A = R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}
$$

### 9.2 역행렬 = 전치행렬

$$
A^\top A = \begin{pmatrix} \cos\theta & \sin\theta \\ -\sin\theta & \cos\theta \end{pmatrix}\begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}
= \begin{pmatrix} \cos^2\theta + \sin^2\theta & 0 \\ 0 & \sin^2\theta + \cos^2\theta \end{pmatrix} = I
$$

→ $A^{-1} = A^\top$ (이런 행렬을 **orthogonal matrix**라고 함)
→ $\mathbf{y} = A\mathbf{x}$ 이면 $\mathbf{x} = A^\top\mathbf{y}$
→ Jacobian $\dfrac{\partial \mathbf{x}}{\partial \mathbf{y}} = A^\top$

### 9.3 Rotation matrix의 determinant = 1 ⭐

**방법 1: 직접 계산** ($2\times2$ 행렬 $\begin{pmatrix}a&b\\c&d\end{pmatrix}$의 determinant는 $ad - bc$)

$$
\det R(\theta) = \cos\theta\cdot\cos\theta - (-\sin\theta)\cdot\sin\theta = \cos^2\theta + \sin^2\theta = 1
$$

**방법 2: determinant 성질 이용**

- $\det(AB) = \det A \cdot \det B$, 확장하면 $\det(ABC) = \det A \cdot \det B \cdot \det C$
- $\det(A^\top) = \det A$
- $A^\top A = I$ 의 양변에 det를 취하면
  $$\det(A^\top)\det(A) = \det I = 1 \ \Rightarrow\ (\det A)^2 = 1 \ \Rightarrow\ \det A = \pm 1$$
- rotation은 $+1$ (참고: $-1$이면 reflection(뒤집기)이 섞인 것)

**의미**: 회전은 도형을 돌리기만 하고 **넓이를 늘리거나 줄이지 않음** → 넓이 배율 = 1

### 9.4 회전 변환 후의 density

$|\det A^\top| = 1$ 이므로 보정이 필요 없음.

$$
p_{\mathbf y}(\mathbf{y}) = p_{\mathbf x}(A^\top \mathbf{y}) \cdot 1 = p_{\mathbf x}(A^\top \mathbf{y})
$$

→ "y에서의 밀도 = y를 거꾸로 돌려서 원래 x 위치로 되돌린 곳의 밀도"

### 9.5 Gaussian에 적용 — 회전하면 correlation이 생김

$\mathbf{x} \sim \mathcal{N}\left(\mathbf{0}, \begin{pmatrix}\sigma_1^2 & 0 \\ 0 & \sigma_2^2\end{pmatrix}\right)$ (축에 나란한 타원, 서로 uncorrelated)
$\mathbf{y} = R(\theta)\mathbf{x}$ 이면 4장 공식에 의해 $\mathrm{Cov}[\mathbf{y}] = R\boldsymbol\Sigma R^\top$. $c = \cos\theta$, $s = \sin\theta$ 로 쓰면

$$
R\boldsymbol\Sigma R^\top =
\begin{pmatrix}
\sigma_1^2 c^2 + \sigma_2^2 s^2 & (\sigma_1^2 - \sigma_2^2)\,cs \\
(\sigma_1^2 - \sigma_2^2)\,cs & \sigma_1^2 s^2 + \sigma_2^2 c^2
\end{pmatrix}
$$

**숫자 예시**: $\sigma_1^2 = 4$, $\sigma_2^2 = 1$, $\theta = 45°$ ($c = s = 1/\sqrt2$, $c^2 = s^2 = cs = 1/2$)

$$
\mathrm{Cov}[\mathbf y] = \begin{pmatrix} 2.5 & 1.5 \\ 1.5 & 2.5 \end{pmatrix}, \qquad \rho = \frac{1.5}{\sqrt{2.5 \cdot 2.5}} = 0.6
$$

- 원래는 correlation 0이었는데 타원을 45° 기울이니 **correlation 0.6**이 생김
- 반대로 말하면, **correlated Gaussian = uncorrelated Gaussian을 회전시킨 것**이라고 볼 수 있음 (→ 이후 eigen-decomposition / PCA로 연결되는 아이디어)
- 검산: $\det \mathrm{Cov}[\mathbf y] = 2.5^2 - 1.5^2 = 4 = \sigma_1^2\sigma_2^2$ → $\det(R\Sigma R^\top) = \det R \cdot \det\Sigma \cdot \det R^\top = 1\cdot 4\cdot 1$ 과 일치 ✔ (회전은 퍼진 정도의 총량을 바꾸지 않음)

---

## 10. 공식 요약

| 항목 | 공식 |
|---|---|
| Covariance | $\mathrm{Cov}[X,Y] = \mathbb{E}[(X-\mu_X)(Y-\mu_Y)] = \mathbb{E}[XY] - \mathbb{E}[X]\mathbb{E}[Y]$ |
| Covariance matrix | $\boldsymbol\Sigma = \mathbb{E}[(\mathbf x-\boldsymbol\mu)(\mathbf x-\boldsymbol\mu)^\top] = \mathbb{E}[\mathbf x\mathbf x^\top] - \boldsymbol\mu\boldsymbol\mu^\top$ |
| 선형 변환 평균 | $\mathbb{E}[A\mathbf x + \mathbf b] = A\boldsymbol\mu + \mathbf b$ |
| 선형 변환 공분산 | $\mathrm{Cov}[A\mathbf x + \mathbf b] = A\boldsymbol\Sigma A^\top$ |
| Pearson correlation | $\rho = \dfrac{\mathrm{Cov}[X,Y]}{\sigma_X\sigma_Y},\ -1\le\rho\le 1$ |
| 독립과 상관 | Independent ⇒ Uncorrelated (역은 X, Gaussian이면 O) |
| 변수 변환 | $p_{\mathbf y}(\mathbf y) = p_{\mathbf x}(g^{-1}(\mathbf y))\,\lvert\det \frac{\partial\mathbf x}{\partial\mathbf y}\rvert$ |
| 선형 변수 변환 | $p_{\mathbf y}(\mathbf y) = p_{\mathbf x}(A^{-1}\mathbf y)/\lvert\det A\rvert$ |
| Rotation | $R^{-1} = R^\top$, $\det R = \cos^2\theta + \sin^2\theta = 1$, $p_{\mathbf y}(\mathbf y) = p_{\mathbf x}(R^\top\mathbf y)$ |
| Determinant 성질 | $\det(ABC) = \det A\det B\det C$, $\det A^\top = \det A$, $\det A^{-1} = 1/\det A$ |

---

## 11. 용어 정리

| English | 한국어 | 한 줄 설명 |
|---|---|---|
| Covariance | 공분산 | 두 변수가 같이 움직이는 정도 (단위에 의존) |
| Random vector | 확률 벡터 | 여러 random variable을 묶은 column vector |
| Covariance matrix | 공분산 행렬 | 대각 = variance, 비대각 = covariance |
| Outer product | 외적(벡터곱 행렬) | $\mathbf{a}\mathbf{b}^\top$, 결과가 행렬 |
| Positive semi-definite | 양의 준정부호 | $\mathbf a^\top\Sigma\mathbf a \ge 0$ |
| Pearson correlation coefficient | 피어슨 상관계수 | covariance를 −1~1로 정규화 |
| Uncorrelated | 무상관 | covariance = 0 |
| Independent | 독립 | $p(x,y) = p(x)p(y)$ |
| Confounder | 교란 변수 | 두 변수에 동시에 영향 주는 숨은 변수 |
| Simpson's paradox | 심슨의 역설 | 그룹별 경향과 전체 경향이 반대로 나오는 현상 |
| Change of variables | 변수 변환 | 변환 후 density 구하는 공식 |
| Jacobian | 야코비안 | 편미분 행렬, det가 넓이 배율 |
| Determinant | 행렬식 | 선형 변환의 넓이(부피) 배율 |
| Rotation matrix | 회전 행렬 | $R^\top R = I$, $\det R = 1$ |
| Orthogonal matrix | 직교 행렬 | 역행렬 = 전치행렬 |

---

## 12. 연습문제

**Q1.** $X$, $Y$의 $\mathbb{E}[X] = 1$, $\mathbb{E}[Y] = 2$, $\mathbb{E}[XY] = 5$ 일 때 $\mathrm{Cov}[X, Y]$는?

<details><summary>정답</summary>

$5 - 1\cdot 2 = 3$
</details>

**Q2.** $\mathrm{Cov}[3X + 1,\ -2Y + 5]$ 를 $\mathrm{Cov}[X,Y]$로 표현하면?

<details><summary>정답</summary>

$3 \cdot (-2)\cdot\mathrm{Cov}[X,Y] = -6\,\mathrm{Cov}[X,Y]$
</details>

**Q3.** $\boldsymbol\Sigma = \begin{pmatrix} 4 & 0 \\ 0 & 9\end{pmatrix}$, $A = \begin{pmatrix}1 & 1\end{pmatrix}$ (즉 $Y = X_1 + X_2$) 일 때 $\mathrm{Var}[Y]$는?

<details><summary>정답</summary>

$A\Sigma A^\top = 4 + 9 = 13$
</details>

**Q4.** $\theta = 30°$ 인 rotation matrix의 determinant를 계산하라.

<details><summary>정답</summary>

$\cos^2 30° + \sin^2 30° = \frac{3}{4} + \frac{1}{4} = 1$ (θ와 관계없이 항상 1)
</details>

**Q5.** "두 변수의 correlation이 0이므로 두 변수는 독립이다"가 틀린 이유를 예를 들어 설명하라.

<details><summary>정답</summary>

correlation은 선형 관계만 측정함. $X\sim U(-1,1)$, $Y = X^2$ 이면 $\mathrm{Cov} = \mathbb{E}[X^3] - 0 = 0$ 이지만 $Y$는 $X$에 의해 완전히 결정되므로 독립이 아님.
</details>

---

## ✅ 학습 체크리스트

- [ ] Gaussian PDF 앞의 상수 $\frac{1}{\sqrt{2\pi\sigma^2}}$ 가 어디서 나오는지 설명할 수 있다 (숙제)
- [ ] Covariance 정의와 $\mathbb{E}[XY] - \mathbb{E}[X]\mathbb{E}[Y]$ 유도를 할 수 있다
- [ ] Covariance matrix에서 왜 $(\mathbf x-\boldsymbol\mu)(\mathbf x-\boldsymbol\mu)^\top$ 처럼 뒤에 transpose를 붙이는지 안다
- [ ] $\mathrm{Cov}[A\mathbf x + \mathbf b] = A\Sigma A^\top$ 를 단계별로 유도할 수 있다
- [ ] Pearson correlation의 정의, 범위, 0 / 0.8 / 1의 의미를 설명할 수 있다
- [ ] Uncorrelated와 independent의 차이를 반례로 설명할 수 있다
- [ ] Simpson's paradox가 왜 생기는지 설명할 수 있다
- [ ] 변수 변환 공식에서 Jacobian determinant가 왜 필요한지 안다
- [ ] Rotation matrix의 determinant가 1임을 두 가지 방법으로 보일 수 있다 ⭐
- [ ] $\det(ABC) = \det A\det B\det C$ 를 알고 있다