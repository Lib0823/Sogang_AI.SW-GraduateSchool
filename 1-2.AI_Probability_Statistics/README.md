# AI Probability and Statistics

<br/>

서강대학교 AI·SW 대학원 **인공지능확률통계(GITA389)** 강의 내용을 정리한 저장소입니다.
담당 교수는 서용덕(`yndk@sogang.ac.kr`)이며, 머신러닝과 데이터 분석에서 쓰이는
확률통계 이론을 확률공간·확률분포 모델에서 시작해 베이즈 추론과 파라미터 추정,
확률과정(Random/Markov Process)까지 다룹니다. 각 주차 노트는 `NN-주제.md` 형태의
단일 마크다운 파일로 정리합니다.

<br/>

> *이 저장소의 자료는 학습 및 개인 복습 목적으로 정리한 것이며, 실제 강의
> 내용과 표현상 차이가 있을 수 있습니다.*

<br/>

## 강의 개요

| 항목 | 내용 |
|------|------|
| 학수번호 | GITA389 |
| 학기 | 2026년 2학기 |
| 학점 | 2학점 |
| 시간 | 화 18:30~20:00 |
| 난이도 | 기초 |
| 수업형태 | 강의 70% · 발표 30% (중간고사 이후 Zoom) |
| 평가 | 중간시험 + 기말시험 + 과제 |

**교과목표**

- 머신러닝·데이터 분석에 필요한 기본적인 확률통계 개념 학습
- 확률분포 모델과 각 모델의 파라미터 추정 방법 학습
- 확률론적 모델링·분석의 기반이 되는 베이즈 추론 학습

**참고문헌** (주교재 없이 아래 교재에서 선택 발췌)

- *Mathematics for Machine Learning* — Deisenroth, Faisal, Ong ([link](https://mml-book.github.io))
- *Probabilistic Machine Learning: An Introduction* — Kevin P. Murphy ([link](https://probml.github.io/pml-book/book1.html))
- *Think Bayes 2* — Allen Downey ([link](https://allendowney.github.io/ThinkBayes2))
- *Introduction to Probability, Statistics and Random Processes* — H. Pishro-Nik ([link](https://www.probabilitycourse.com))

<br/>

## 목록

링크가 걸린 항목은 정리가 끝난 주차입니다. 실제 진행 순서는 강의계획서와 달라,
Sum/Product rule과 베이즈 정리(계획서상 4주차)를 1~3주차에 걸쳐 먼저 다루었고,
3주차부터는 *Think Bayes 2*의 Bayes Table과 분포(PMF) 중심으로 진행했습니다.
중간시험 이후 9주차부터는 Murphy의 *Probabilistic Machine Learning: An Introduction*
(PML1) Chapter 2를 교재로 진행했고, 11주차 확률변수 변환은 Pishro-Nik의
*Introduction to Probability, Statistics and Random Processes* Ch.4–6을 참고했습니다.
12주차부터는 다시 PML1으로 돌아가 Ch.3.1(공분산·상관), Ch.2.8(변수 변환), Ch.3.2–3.3(다변량 가우시안,
Linear Gaussian System), Ch.3.6(Bayesian Network)을 다루었고, 15주차에는 Ch.4.2(MLE)까지 진행했습니다.
14주차 Markov Chain은 수업 녹음 없이 Pishro-Nik Ch.11.2를 기준으로 정리했습니다.

| 주차 | 주제 | 정리 |
|------|------|------|
| 01 | [확률 분포 및 확률공간의 개념, 이산 확률, 조건부 확률](./01-fundamentals-of-probability-and-bayes.md) | 완료 |
| 02 | [Sum rule, product rule, Bayes' theorem, Graphical Model](./02-sum-product-bayes.md) *(계획서: Discrete probability models)* | 완료 |
| 03 | [Bayes' Theorem, Bayes Table, Distributions (Think Bayes Ch.2–3)](./03-bayes-theorem-and-distribution.md) *(계획서: Continuous probability models)* | 완료 |
| 04 | [PMF, Bayesian Update, Binomial Distribution (Think Bayes Ch.3–4)](./04-bayes-update.md) *(계획서: Sum rule, product rule, and Bayes' theorem)* | 완료 |
| 05 | [Binomial, MLE, Beta Prior, Posterior, 예측](./05-binomial-mle-beta.md) *(계획서: Summary statistics & Independence)* | 완료 |
| 06 | [Likelihood, MLE, MAP, Estimating Counts, Credible Interval, Odds (Think Bayes Ch.5–6)](./06-mle-map-estimating-counts.md) *(계획서: Gaussian distribution model)* | 완료 |
| 07 | Joint Gaussian distribution model | 예정 |
| 08 | 《중간 시험》 | — |
| 09 | [확률변수, 평균·분산, 베이즈 룰, Bernoulli/Binomial (PML1 2.1–2.4)](./09-random-variables-and-moments.md) *(계획서: Transformation of random variables)* | 완료 |
| 10 | [Odds, Categorical/Softmax, Gaussian, 여러 분포, 확률변수 변환 (PML1 2.4.3–2.8)](./10-odds-softmax-gaussian-transform.md) *(계획서: Bayesian Statistics)* | 완료 |
| 11 | [Transformation of Random Variables — 선형 변환, Convolution, Jacobian, 다변량 가우시안](./11-transformation-of-random-variables.md) *(계획서: MLE, MAP, NLL, KL Divergence, Entropy, Cross Entropy)* | 완료 |
| 12 | [Covariance, Correlation, 랜덤 벡터의 선형 변환, Rotation matrix (PML1 3.1, 2.8)](./12-covariance-correlation.md) *(계획서: Parameter estimation)* | 완료 |
| 13 | [MVN, Mahalanobis distance, 확률변수 변환, Marginal/Conditional, Bayesian Network (PML1 2.8, 3.1–3.3, 3.6)](./13-mvn-bayesian-network.md) *(계획서: Parameter estimation II)* | 완료 |
| 14 | [Markov Chain — 전이행렬, n-step, 상태 분류, Stationary distribution, First-step analysis, 전이행렬 MLE](./14-markov-chain.md) *(계획서: Random Process)* | 완료 (교재 기준) |
| 15 | [MVN Marginal/Conditional, Linear Gaussian System, MLE (PML1 3.2–3.3, 4.2)](./15-multivariate-linear-mle.md) *(계획서: Markov Process)* | 완료 |
| 16 | 《기말 시험》 | — |

<br/>

### 복습 · 시험 대비

| 구분 | 문서 | 비고 |
|------|------|------|
| 시험 대비 | [중간시험 2시간 압축판](./midterm-2h-crash-course.md) | 2023·2025 기출 교차 분석. 유형별 7개 섹션, 기출 21문항 해설 |
| 시험 대비 | [중간시험 완성 가이드](./midterm-study-guide.md) | 심화판. 블록 0~10 단일 파일, 기출·연습 24문항 + 접이식 해설 |
| 시험 대비 | [기말시험 2시간 학습 자료 (PDF)](./final-2h-study-guide.pdf) | A4 치트시트 활용 연습. 필수 90분(문제 찾기, Gaussian·Bernoulli MLE, 상관계수·Odds·Gini/Entropy) + 선택(증명·Markov, 실전 리허설 5문항), 정답 포함 |
| 시험 대비 | [기말시험 A4 치트시트 (PDF)](./final-a4-cheat-sheet.pdf) | 앞뒤 2페이지, 빈칸 채우기 답안지 형식(계산기 없음). 문제 찾기 표 + 핵심 8개(Gaussian·Bernoulli MLE, 기댓값·불편추정량, Markov·MCMC, 공분산·상관계수, Odds ratio, Entropy·Gini, 분포 표)의 옮겨 쓸 답안과 숫자 칸 |
