# 인공지능확률통계 14주차 — Markov Chain

> 2026.12.01 강의 (수업 녹음 없음 — 교재 기준으로 정리)
> 참고 교재: Pishro-Nik, *Introduction to Probability, Statistics and Random Processes* Ch.11.2 (Discrete-Time Markov Chains), Murphy PML1 3.6 (Markov chain을 그래프 모델로 보기) 및 Murphy의 Markov model 강의자료 (language model, 전이행렬 MLE)
> 13주차의 Bayesian network(DAG), 비행기 추적(state space model) 내용과 이어짐

---

## 📌 손으로 풀 수 있어야 하는 계산 모아보기

| 계산 | 위치 |
|---|---|
| 상태 전이 다이어그램 ↔ 전이행렬 변환 | 2장 |
| $n$-step 전이확률 ($P^n$), 시점 $n$의 분포 $\pi^{(n)} = \pi^{(0)}P^n$ | 3장 |
| Stationary distribution 구하기 ($\pi = \pi P$, $\sum\pi_i = 1$) | 5장 |
| 상태 분류 (irreducible, recurrent/transient, periodic) | 4장 |
| Absorption probability, mean hitting time (first-step analysis) | 6장 |
| 데이터로 전이행렬 추정 (MLE = 세기) | 7장 |

---

## 0. 전체 흐름

```
 확률과정 (Random process): 시간에 따라 변하는 확률변수들의 나열 X0, X1, X2, ...
        │
        ▼
 Markov property: "현재를 알면 과거는 필요 없다"
        │
        ▼
 전이행렬 P  ── 한 스텝 이동 규칙
        │
        ├─▶ n-step: P^n  (Chapman-Kolmogorov)
        ├─▶ 상태 분류: 서로 오갈 수 있나? 다시 돌아오나? 주기가 있나?
        ├─▶ 오래 돌리면? → Stationary / Limiting distribution (π = πP)
        ├─▶ 언제 / 어디서 멈추나? → Absorption, hitting time
        └─▶ 데이터에서 P 추정 → MLE (세서 나누기), language model, PageRank
```

---

## 1. Markov Chain이란

### 1.1 왜 필요한가

- 지금까지는 주로 **iid**(서로 독립이고 같은 분포) 확률변수를 다룸. 독립이면 "기억이 없어서" 분석이 쉬움
- 하지만 주가, 날씨, 문장 속 단어, 비행기 위치처럼 **현재 값이 과거 값에 의존**하는 현상이 많음
- 모든 과거에 의존하게 하면 너무 복잡함 → **바로 직전 값에만 의존**한다고 가정하는 게 Markov chain

### 1.2 정의

확률변수들의 나열 $X_0, X_1, X_2, \dots$ (확률과정, random process)이 아래를 만족하면 **Markov chain**이다.

$$
P(X_{m+1} = j \mid X_m = i,\ X_{m-1} = i_{m-1},\ \dots,\ X_0 = i_0) = P(X_{m+1} = j \mid X_m = i)
$$

- 읽는 법: "다음 상태의 확률은 **현재 상태만** 보면 정해지고, 그 전의 이력은 영향이 없음"
- 다르게 말하면: **현재 상태가 주어지면 과거와 미래는 조건부 독립**임 (Markov property)
- **State space** $S$: $X_n$이 가질 수 있는 값들의 집합 (예: $\{\text{맑음}, \text{비}\}$, $\{0, 1, 2, \dots\}$)
  - $S$가 유한하면 **finite Markov chain**
- **Transition probability** (전이확률):

$$
p_{ij} = P(X_{m+1} = j \mid X_m = i)
$$

- **Time-homogeneous** (시간 동질): $p_{ij}$가 시점 $m$에 따라 바뀌지 않음. 이 노트에서는 항상 이 가정을 씀

### 1.3 그래프 모델로 보기 (13주차와 연결)

```
 X0 ──▶ X1 ──▶ X2 ──▶ X3 ──▶ ...
```

- 각 노드는 바로 앞 노드만 부모로 가지는 DAG임
- 13주차 공식 $p(x_1, \dots, x_N) = \prod p(x_i \mid \text{pa}(x_i))$를 적용하면

$$
p(x_0, x_1, \dots, x_T) = p(x_0)\prod_{t=1}^{T} p(x_t \mid x_{t-1})
$$

- 즉 Markov chain은 **초기 분포 $p(x_0)$** + **전이확률 $p(x_t \mid x_{t-1})$** 두 가지만 있으면 전체 joint가 정해짐
- 13주차 비행기 예제는 상태가 연속값(가우시안)인 Markov chain에 관측을 붙인 것이고, 이번 주는 상태가 **이산**(discrete)인 경우를 다룸

---

## 2. 전이행렬과 상태 전이 다이어그램

### 2.1 전이행렬 (Transition matrix)

상태가 $r$개면 전이확률을 $r \times r$ 행렬로 모은다.

$$
P = \begin{pmatrix}
p_{11} & p_{12} & \cdots & p_{1r} \\
p_{21} & p_{22} & \cdots & p_{2r} \\
\vdots & & \ddots & \vdots \\
p_{r1} & p_{r2} & \cdots & p_{rr}
\end{pmatrix}
$$

- **행 = 현재 상태 $i$**, **열 = 다음 상태 $j$**
- 모든 원소 $p_{ij} \ge 0$
- **각 행의 합 = 1**: 현재 $i$에 있으면 다음에는 반드시 어딘가로 가야 하므로 $\sum_j p_{ij} = 1$
  - 이런 행렬을 **stochastic matrix**라고 부름
  - 열의 합은 1일 필요 없음 (자주 틀리는 부분)

### 2.2 상태 전이 다이어그램 (State transition diagram)

- 노드 = 상태, 화살표 = 전이, 화살표 위 숫자 = 전이확률
- 확률이 0인 전이는 화살표를 그리지 않음
- 한 노드에서 **나가는 화살표의 확률 합 = 1** (행의 합 = 1과 같은 말)

### 2.3 예제: 날씨 모델 (2-state)

상태 1 = 맑음(S), 상태 2 = 비(R)

- 오늘 맑으면 내일 맑을 확률 0.9, 비 올 확률 0.1
- 오늘 비 오면 내일 맑을 확률 0.5, 비 올 확률 0.5

```
          0.1
   ┌────────────────┐
   │                ▼
 ( S ) 0.9        ( R ) 0.5
   ▲                │
   └────────────────┘
          0.5
 (S, R 각각 자기 자신으로 돌아오는 화살표 0.9, 0.5)
```

$$
P = \begin{pmatrix} 0.9 & 0.1 \\ 0.5 & 0.5 \end{pmatrix}
\quad
\begin{matrix} \leftarrow \text{오늘 S} \\ \leftarrow \text{오늘 R} \end{matrix}
$$

각 행의 합: $0.9 + 0.1 = 1$, $0.5 + 0.5 = 1$ ✓

### 2.4 일반적인 2-state chain

$$
P = \begin{pmatrix} 1 - \alpha & \alpha \\ \beta & 1 - \beta \end{pmatrix}
$$

($\alpha$ = 1 → 2로 갈 확률, $\beta$ = 2 → 1로 갈 확률). 위 날씨 예제는 $\alpha = 0.1$, $\beta = 0.5$임. 5장에서 이 형태의 stationary distribution 공식을 구함.

---

## 3. $n$-step 전이확률과 시점별 분포

### 3.1 $n$-step 전이확률

$$
p_{ij}^{(n)} = P(X_{m+n} = j \mid X_m = i)
$$

"지금 $i$에 있을 때 $n$ 스텝 후에 $j$에 있을 확률"

**2-step 직접 계산** — 중간에 어느 상태 $k$를 거쳐 가는지 모든 경우를 더한다 (law of total probability + Markov property).

$$
p_{ij}^{(2)} = \sum_{k} P(X_1 = k \mid X_0 = i)\,P(X_2 = j \mid X_1 = k) = \sum_k p_{ik}\,p_{kj}
$$

이건 행렬곱 $P \times P$의 $(i, j)$ 원소와 정확히 같다. 따라서

$$
P^{(2)} = P^2, \qquad P^{(n)} = P^n
$$

### 3.2 Chapman-Kolmogorov 방정식

$$
p_{ij}^{(m+n)} = \sum_k p_{ik}^{(m)}\,p_{kj}^{(n)} \qquad\Longleftrightarrow\qquad P^{(m+n)} = P^{(m)}P^{(n)}
$$

- 의미: "$m+n$ 스텝 이동 = $m$ 스텝 가서 어떤 $k$에 도착한 뒤, 거기서 $n$ 스텝 더 가기"
- 결국 여러 스텝 이동은 **전이행렬을 거듭제곱**하면 됨

### 3.3 시점 $n$의 분포

시점 $n$에서 각 상태에 있을 확률을 **행벡터**로 쓴다.

$$
\pi^{(n)} = \big(P(X_n = 1),\ P(X_n = 2),\ \dots,\ P(X_n = r)\big)
$$

그러면

$$
\pi^{(n+1)} = \pi^{(n)}P, \qquad \pi^{(n)} = \pi^{(0)}P^n
$$

- 유도: $P(X_{n+1} = j) = \sum_i P(X_n = i)\,p_{ij}$ → 행벡터 × 행렬
- 주의: **행벡터를 왼쪽에** 곱함 ($\pi P$, $P\pi$ 아님). 행이 "현재 상태"이기 때문

### 3.4 숫자 예시 (날씨 모델)

**$P^2$ 계산**

$$
P^2 = \begin{pmatrix} 0.9 & 0.1 \\ 0.5 & 0.5 \end{pmatrix}\begin{pmatrix} 0.9 & 0.1 \\ 0.5 & 0.5 \end{pmatrix}
= \begin{pmatrix} 0.81 + 0.05 & 0.09 + 0.05 \\ 0.45 + 0.25 & 0.05 + 0.25 \end{pmatrix}
= \begin{pmatrix} 0.86 & 0.14 \\ 0.70 & 0.30 \end{pmatrix}
$$

해석: 오늘 비가 오면 모레 맑을 확률은 $p_{21}^{(2)} = 0.70$

검산 (경로로 세기): R → S → S ($0.5 \times 0.9 = 0.45$) + R → R → S ($0.5 \times 0.5 = 0.25$) = 0.70 ✓

**분포의 변화** — 오늘 비가 확실히 온다: $\pi^{(0)} = (0, 1)$

| 시점 | $\pi^{(n)}$ = (맑음, 비) |
|---|---|
| 0 | (0, 1) |
| 1 | $(0, 1)P = (0.5, 0.5)$ |
| 2 | $(0.5, 0.5)P = (0.7, 0.3)$ |
| … | … |
| 20 | ≈ (0.8333, 0.1667) |

→ 시작 상태와 상관없이 $(5/6, 1/6)$으로 수렴함. 이게 5장의 stationary distribution임. ($P^{20}$을 계산하면 두 행이 모두 $(0.8333, 0.1667)$로 같아짐 = 시작 상태를 "잊어버림")

---

## 4. 상태 분류 (Classification of states)

긴 시간 동안의 동작(5장)이 잘 정의되는지 판단하려면 상태들의 성질을 먼저 알아야 함.

### 4.1 Accessible / Communicate

- **$j$ is accessible from $i$** ($i \to j$): $i$에서 출발해 몇 스텝 후에 $j$에 도착할 확률이 0보다 큼 ($p_{ij}^{(n)} > 0$인 $n$이 존재)
  - 다이어그램에서 $i$에서 $j$로 가는 화살표 경로가 있으면 됨
- **$i$ and $j$ communicate** ($i \leftrightarrow j$): 서로 오갈 수 있음 ($i \to j$이고 $j \to i$)
- 서로 communicate하는 상태들끼리 묶은 그룹을 **communicating class**라고 함

### 4.2 Irreducible

- 모든 상태가 하나의 class에 속함 = **어느 상태에서든 다른 모든 상태로 갈 수 있음**
- 날씨 예제: S ↔ R 이므로 irreducible

### 4.3 Recurrent / Transient

- **Recurrent** (재귀): $i$에서 출발하면 **언젠가 반드시**(확률 1) $i$로 돌아옴
- **Transient** (일시적): 돌아오지 못할 확률이 0보다 큼 → 결국 언젠가 떠나서 다시는 안 돌아옴
- **Absorbing state** (흡수 상태): $p_{ii} = 1$, 한번 들어가면 못 나옴 (recurrent의 특수한 경우)
- 같은 class 안의 상태들은 recurrent/transient 성질을 공유함
- **유한** Markov chain이 irreducible이면 모든 상태가 recurrent임

### 4.4 Periodic / Aperiodic

- 상태 $i$의 **period** $d(i)$: $i$로 돌아올 수 있는 스텝 수들의 최대공약수(gcd)

$$
d(i) = \gcd\{\, n \ge 1 : p_{ii}^{(n)} > 0 \,\}
$$

- $d(i) = 1$이면 **aperiodic**, $d(i) > 1$이면 **periodic**
- 자기 자신으로 가는 화살표($p_{ii} > 0$)가 하나라도 있으면 1스텝에 돌아올 수 있으므로 바로 aperiodic
- 예: $P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ — 1 → 2 → 1 → 2 … 항상 2스텝마다만 돌아옴 → period 2

### 4.5 예제로 분류해 보기

상태 0, 1, 2, 3 (도박사 파산 문제, 6장에서 다시 사용)

```
         0.5        0.5        0.5
  (0) ◀────── (1) ──────▶ (2) ──────▶ (3)
  ↺ 1          ◀──────────            ↺ 1
                   0.5
  (1에서: 0으로 0.5, 2로 0.5 / 2에서: 1로 0.5, 3으로 0.5)
```

- 0, 3: absorbing ($p_{00} = p_{33} = 1$) → recurrent
- 1, 2: 서로 오가지만, 0이나 3에 빠지면 다시는 못 돌아옴 → transient
- class: $\{0\}$, $\{3\}$, $\{1, 2\}$ → irreducible 아님

---

## 5. Stationary distribution과 Limiting distribution

### 5.1 Stationary distribution (정상 분포)

$$
\boxed{\ \pi = \pi P, \qquad \sum_i \pi_i = 1, \qquad \pi_i \ge 0\ }
$$

- 의미: 분포가 $\pi$인 상태에서 한 스텝 이동해도 분포가 **그대로** $\pi$임 → "한번 들어가면 계속 머무르는 분포"
- 선형대수 관점: $\pi^\top$는 $P^\top$의 **고유값 1에 대한 고유벡터** (13주차 eigen decomposition과 연결). stochastic matrix는 항상 고유값 1을 가짐
- 주의: $\pi = \pi P$만 쓰면 식이 하나 남음(서로 독립이 아님). **반드시 $\sum \pi_i = 1$을 같이 써야** 답이 하나로 정해짐

### 5.2 구하는 순서 (시험용)

1. $\pi = \pi P$를 성분별 방정식으로 풀어 쓴다
2. 그중 하나는 버리고 (중복됨), 대신 $\sum_i \pi_i = 1$을 추가한다
3. 연립방정식을 푼다
4. 검산: $\pi P$를 계산해서 $\pi$가 그대로 나오는지 확인

### 5.3 예제 ① 날씨 모델

$(\pi_1, \pi_2)\begin{pmatrix} 0.9 & 0.1 \\ 0.5 & 0.5 \end{pmatrix} = (\pi_1, \pi_2)$

- 첫 성분: $0.9\pi_1 + 0.5\pi_2 = \pi_1 \Rightarrow 0.1\pi_1 = 0.5\pi_2 \Rightarrow \pi_1 = 5\pi_2$
- 합 조건: $\pi_1 + \pi_2 = 1 \Rightarrow 6\pi_2 = 1$

$$
\pi = \left(\frac{5}{6},\ \frac{1}{6}\right) \approx (0.833,\ 0.167)
$$

→ 3.4에서 $P^{20}$으로 본 값과 일치. 장기적으로 전체 날의 약 83%가 맑음

**일반 2-state 공식**: $P = \begin{pmatrix} 1-\alpha & \alpha \\ \beta & 1-\beta \end{pmatrix}$이면

$$
\alpha\pi_1 = \beta\pi_2 \ \Rightarrow\ \pi = \left(\frac{\beta}{\alpha + \beta},\ \frac{\alpha}{\alpha + \beta}\right)
$$

($\alpha\pi_1 = \beta\pi_2$: "1에서 2로 넘어가는 확률 흐름 = 2에서 1로 넘어가는 흐름"으로 기억하면 쉬움)

### 5.4 예제 ② 3-state

$$
P = \begin{pmatrix} 0.7 & 0.2 & 0.1 \\ 0.2 & 0.6 & 0.2 \\ 0.4 & 0.1 & 0.5 \end{pmatrix}
$$

열 방향으로 방정식을 세움 ($\pi_j = \sum_i \pi_i p_{ij}$):

- $\pi_1 = 0.7\pi_1 + 0.2\pi_2 + 0.4\pi_3$
- $\pi_2 = 0.2\pi_1 + 0.6\pi_2 + 0.1\pi_3$
- $\pi_1 + \pi_2 + \pi_3 = 1$ (세 번째 방정식 대신)

풀면

$$
\pi = \left(\frac{18}{37},\ \frac{11}{37},\ \frac{8}{37}\right) \approx (0.486,\ 0.297,\ 0.216)
$$

검산: $\pi_1$ 식에 대입 → $0.7 \cdot 18 + 0.2 \cdot 11 + 0.4 \cdot 8 = 12.6 + 2.2 + 3.2 = 18$ ✓ (분모 37 생략)

### 5.5 Limiting distribution (극한 분포)

$$
\pi_j = \lim_{n \to \infty} P(X_n = j \mid X_0 = i) \quad (\text{시작 상태 } i\text{와 무관})
$$

- 의미: 아주 오래 돌린 뒤 각 상태에 있을 확률. 초기 상태를 잊어버림
- $P^n$의 모든 행이 $\pi$로 같아지는 것과 같은 말

**Stationary와 limiting의 관계 — 핵심 정리**

> 유한 Markov chain이 **irreducible**이고 **aperiodic**이면
> - stationary distribution이 **유일하게** 존재하고
> - limiting distribution이 존재하며 그 둘이 같음
> - 그리고 $\pi_j = \frac{1}{\mathbb{E}[\text{j에서 출발해 j로 돌아오는 시간}]}$ (평균 귀환 시간의 역수)

조건이 깨지는 예:

| 상황 | 예 | 결과 |
|---|---|---|
| periodic | $P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ | stationary $(0.5, 0.5)$는 있지만, $X_0 = 1$이면 분포가 $(1,0), (0,1), (1,0), \dots$로 진동 → **극한 없음** |
| irreducible 아님 | 4.5의 흡수 상태 예제 | 어느 흡수 상태에 빠지냐에 따라 결과가 시작점에 의존 → 시작 상태와 무관한 극한 없음, stationary도 여러 개 |

날씨 예제 확인: irreducible(S ↔ R) + aperiodic(자기 자신 화살표 있음) → 극한 = stationary = $(5/6, 1/6)$ ✓ ($\mathbb{E}[\text{맑은 날로 돌아오는 시간}] = 6/5 = 1.2$일)

---

## 6. Absorption probability와 Mean hitting time

### 6.1 First-step analysis (첫 스텝 분석)

"첫 스텝에 어디로 가는지로 경우를 나누고, 각 경우는 거기서 새로 시작하는 문제로 본다." Markov property 덕분에 다음 상태에서 출발하는 문제는 원래 문제와 같은 구조가 됨.

### 6.2 예제: 도박사 파산 (4.5의 chain)

돈이 0원이 되면 파산(흡수), 3원이 되면 목표 달성(흡수). 매번 1원을 걸고 확률 0.5로 1원 따거나 잃음.

**① Absorption probability** — $a_i$ = 상태 $i$에서 출발해 **3에 먼저 도달할 확률**

- 경계 조건: $a_0 = 0$, $a_3 = 1$
- 첫 스텝 분석:

$$
a_1 = 0.5\,a_0 + 0.5\,a_2 = 0.5\,a_2, \qquad a_2 = 0.5\,a_1 + 0.5\,a_3 = 0.5\,a_1 + 0.5
$$

- 대입: $a_1 = 0.5(0.5a_1 + 0.5) = 0.25a_1 + 0.25 \Rightarrow 0.75a_1 = 0.25$

$$
a_1 = \frac{1}{3}, \qquad a_2 = \frac{2}{3}
$$

**② Mean hitting time** — $t_i$ = 상태 $i$에서 출발해 **0 또는 3에 도달할 때까지 평균 스텝 수**

- 경계 조건: $t_0 = t_3 = 0$ (이미 도착)
- 첫 스텝 분석 (첫 스텝 1번은 무조건 쓰므로 +1):

$$
t_1 = 1 + 0.5\,t_0 + 0.5\,t_2 = 1 + 0.5\,t_2, \qquad t_2 = 1 + 0.5\,t_1 + 0.5\,t_3 = 1 + 0.5\,t_1
$$

- 대입: $t_1 = 1 + 0.5(1 + 0.5t_1) = 1.5 + 0.25t_1 \Rightarrow t_1 = 2$, 대칭이므로 $t_2 = 2$

---

## 7. 머신러닝 관점: 데이터로 전이행렬 추정하기 (MLE)

### 7.1 Likelihood

관측된 상태 열 $x_0, x_1, \dots, x_T$의 확률 (1.3의 분해 사용):

$$
p(x_{0:T} \mid \pi, P) = \pi_{x_0}\prod_{t=1}^{T} p_{x_{t-1}x_t} = \pi_{x_0}\prod_{j}\prod_{k} p_{jk}^{N_{jk}}
$$

- $N_{jk}$ = 데이터에서 $j \to k$ 전이가 나온 횟수
- 같은 전이끼리 모으면 거듭제곱이 됨 (Bernoulli/Categorical MLE와 같은 구조)

### 7.2 MLE 결과

각 행마다 "합이 1"이라는 제약 하에서 log-likelihood $\sum_{j,k}N_{jk}\log p_{jk}$를 최대화하면 (Categorical 분포의 MLE를 행마다 하는 것과 같음)

$$
\boxed{\ \hat{p}_{jk} = \frac{N_{jk}}{\sum_{k'} N_{jk'}} = \frac{j \to k \text{ 전이 횟수}}{j \text{에서 출발한 전이 전체 횟수}}\ }
$$

→ 결국 **세서 나누기**임

### 7.3 숫자 예시

관측: `S S R S S S R R S S` (10일, 전이 9개)

| 전이 | 횟수 |
|---|---|
| S → S | 4 |
| S → R | 2 |
| R → S | 2 |
| R → R | 1 |

$$
\hat{P} = \begin{pmatrix} 4/6 & 2/6 \\ 2/3 & 1/3 \end{pmatrix} \approx \begin{pmatrix} 0.667 & 0.333 \\ 0.667 & 0.333 \end{pmatrix}
$$

- S 행: S에서 출발한 전이 6개 중 S로 4개, R로 2개
- R 행: R에서 출발한 전이 3개 중 S로 2개, R로 1개

### 7.4 Zero-count 문제와 pseudocount

- 데이터에서 한 번도 안 나온 전이는 MLE가 $\hat{p}_{jk} = 0$ → 그 전이가 들어간 새 시퀀스의 확률이 0, log를 씌우면 $-\infty$
- 해결: 모든 횟수에 작은 수를 더함 (**add-one / Laplace smoothing**, pseudocount)
  - 이는 각 행에 **Dirichlet prior**를 두고 MAP/posterior mean을 구하는 것과 같음 (Beta-Binomial의 다변량 버전, 5주차와 연결)

### 7.5 응용

- **Language model (n-gram)**: 상태 = 단어. bigram 모델 $p(w_t \mid w_{t-1})$은 단어 위의 Markov chain이고, 전이확률은 말뭉치에서 단어 쌍을 세서 구함 (7.2). 문장을 생성하려면 전이행렬에서 다음 단어를 샘플링하면 됨
- **PageRank**: 상태 = 웹페이지, 링크를 따라 무작위로 이동하는 Markov chain의 **stationary distribution**이 페이지의 중요도. 갇히는 페이지를 막기 위해 일정 확률로 아무 페이지로 점프하게 해서 irreducible + aperiodic을 보장함 → 5.5 정리에 의해 유일한 $\pi$ 존재. 계산은 $\pi^{(n+1)} = \pi^{(n)}P$를 반복 (power method)
- **Hidden Markov Model (HMM)**: 상태는 숨어 있고 관측만 보이는 Markov chain. 13주차의 비행기 추적 그래프와 같은 모양이며, 상태가 이산이면 HMM, 연속·가우시안이면 Kalman filter
- **MCMC**: 원하는 분포를 stationary distribution으로 갖는 Markov chain을 만들어 오래 돌린 뒤 샘플을 얻는 방법 (베이즈 posterior 계산에 사용)

---

## 8. 용어 정리

| 영어 | 뜻 |
|---|---|
| Random (stochastic) process | 시간에 따라 나열된 확률변수들 |
| Markov property | 현재가 주어지면 과거와 미래가 조건부 독립 |
| State space | 상태가 가질 수 있는 값들의 집합 |
| Transition probability / matrix | 전이확률 $p_{ij}$ / 전이행렬 $P$ |
| Stochastic matrix | 원소 ≥ 0, 각 행의 합이 1인 행렬 |
| Time-homogeneous | 전이확률이 시간에 따라 변하지 않음 |
| State transition diagram | 상태를 노드, 전이를 화살표로 그린 그림 |
| $n$-step transition probability | $n$ 스텝 후 전이확률, $P^n$ |
| Chapman-Kolmogorov equation | $P^{(m+n)} = P^{(m)}P^{(n)}$ |
| Accessible / Communicate | 갈 수 있음 / 서로 오갈 수 있음 |
| Irreducible | 모든 상태가 서로 오갈 수 있음 |
| Recurrent / Transient | 반드시 돌아옴 / 못 돌아올 수 있음 |
| Absorbing state | 들어가면 못 나오는 상태 ($p_{ii} = 1$) |
| Period / Aperiodic | 돌아오는 스텝 수의 최대공약수 / 그 값이 1 |
| Stationary distribution | $\pi = \pi P$를 만족하는 분포 |
| Limiting distribution | $n \to \infty$일 때 $X_n$의 분포 |
| Absorption probability | 특정 흡수 상태에 빠질 확률 |
| Mean hitting time | 목표 상태에 처음 도달하기까지 평균 스텝 수 |
| First-step analysis | 첫 스텝으로 경우를 나눠 방정식을 세우는 방법 |
| Pseudocount / Laplace smoothing | 횟수에 작은 값을 더해 0 확률 방지 |

---

## 9. 셀프 체크리스트

- [ ] Markov property를 식으로 쓰고 말로 설명할 수 있다
- [ ] Markov chain의 joint distribution을 그래프 모델 분해로 쓸 수 있다
- [ ] 다이어그램을 보고 전이행렬을 쓰고, 그 반대도 할 수 있다
- [ ] 전이행렬은 **행**의 합이 1이라는 것과 그 이유를 말할 수 있다
- [ ] $p_{ij}^{(2)} = \sum_k p_{ik}p_{kj}$가 행렬곱과 같다는 것을 보일 수 있다
- [ ] 날씨 예제에서 $P^2$를 계산하고 $p_{21}^{(2)} = 0.7$을 경로로 검산할 수 있다
- [ ] $\pi^{(n)} = \pi^{(0)}P^n$에서 행벡터를 왼쪽에 곱하는 이유를 말할 수 있다
- [ ] irreducible, recurrent/transient, absorbing, periodic을 다이어그램으로 판별할 수 있다
- [ ] $\pi = \pi P$와 $\sum\pi_i = 1$로 stationary distribution을 구할 수 있다 (2-state, 3-state)
- [ ] 2-state 일반 공식 $\left(\frac{\beta}{\alpha+\beta}, \frac{\alpha}{\alpha+\beta}\right)$을 유도할 수 있다
- [ ] stationary = limiting이 되는 조건(유한 + irreducible + aperiodic)과 반례를 말할 수 있다
- [ ] First-step analysis로 absorption probability($a_1 = 1/3$)와 mean hitting time($t_1 = 2$)을 구할 수 있다
- [ ] 관측 시퀀스에서 전이행렬 MLE를 세서 구할 수 있다
- [ ] Zero-count 문제와 pseudocount 해결법을 설명할 수 있다
- [ ] PageRank가 stationary distribution이라는 것을 설명할 수 있다

---

## 10. 다음 할 일

- 교재 직접 읽기: probabilitycourse.com Ch.11.2 (11.2.1~11.2.7), 예제 문제 풀어 보기
- 13주차 Bayesian network / state space model과 연결해서 복습
- 수업에서 다룬 범위나 강조한 내용을 동기에게 확인 — 범위가 다르면 노트 수정
- 15주차 노트(MVN conditional, MLE)와 함께 기말 대비