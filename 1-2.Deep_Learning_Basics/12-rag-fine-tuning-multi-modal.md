# 딥러닝기초 12주차: LLM 학습 방식(Encoder/Decoder/Enc-Dec), RAG·Fine-Tuning·Prompt Engineering, 멀티모달 LLM, LLM의 한계

> 강의자료: Lecture 11 Generative Models (Text) : LLM, 후반부(약 p.40~120)
> 강의일: 2026.12.17 (목)
> 11주차(LLM 개요, Decoder-Only/GPT 구조, 토큰·컨텍스트)와 이어지는 내용임. 겹치는 부분은 짧게만 정리함.

---

## 0. 큰 그림

LLM = **Next Token Prediction을 하는 생성 모델**임. 전체 흐름은 다음과 같음.

```
[Pre-Training]                [Fine-Tuning / Post-Training]        [Inference (Test-Time Compute)]
대량의 일반 텍스트로          Task specific Fine-Tuning             In-Context Learning
Self-Supervised 학습    →     Instruction Fine-Tuning        →     Prompt Engineering, CoT/Reasoning
(NWP / MLM / Span Corruption) RLHF, PEFT(LoRA)                     RAG, Agent AI
                              ── LLM parameter 변경 ──              ── LLM parameter 고정 ──
```

- **Pre-Training**: 인터넷 등에서 모은 엄청난 양의 일반 텍스트(unlabeled corpus)로 학습함. 결과물이 **Foundation Model(Base LLM)** 임.
- **Fine-Tuning / Post-Training**: 내 응용(domain)에 맞는 데이터로 weight를 다시 조정함.
- **Inference 단계 기법**: weight는 그대로 두고 입력(prompt)이나 외부 지식(RAG)을 잘 줘서 성능을 끌어올림.

---

## 1. LLM의 세 가지 Pre-Training 방식

언어를 "이해했다"는 것은 문장이 주어졌을 때 **다음 단어**나 **중간에 빠진 단어**를 예측할 수 있다는 뜻으로 봄. 어떤 방식으로 맞추게 하느냐에 따라 LLM이 세 종류로 나뉨.

| 구분 | Encoder-Only | Decoder-Only | Encoder-Decoder |
|---|---|---|---|
| 대표 모델 | BERT | GPT 계열 (GPT-1~4, Llama, Mistral, Falcon 등) | T5, BART |
| 방향성 | Bidirectional(양방향) | Unidirectional(왼→오) | Bidirectional |
| Pre-training 목표 | Masked Language Modeling(MLM) | Autoregressive(Causal) LM = Next Word Prediction | Span Corruption |
| Fine-tuning 방식 | Pre-trained BERT 위에 task-specific layer(head)를 붙임 | task별 prompt, few-shot/one-shot 등 | 다양한 NLP task에 유연하게 사용 |
| 잘하는 것 | 텍스트 **분석/이해** (생성은 못함) | 텍스트 **생성** | 이해 + 어느 정도 생성 |
| Use case | 감성 분석, 개체명 인식(NER), 단어/문장 분류 | 텍스트 생성·완성, 창작 | 번역, 요약, 질의응답 |
| 개발사 | Google | OpenAI | Google(T5), Facebook(BART) |

### 1.1 Decoder-Only LLM Pre-Training (복습)

- 문장을 tokenize해서 넣으면 **다음 단어(토큰)의 확률 분포**를 출력함 → **Next Word Prediction (Autoregressive)**.
- Autoregressive: 과거(이전 시점) 값을 이용해 미래 값을 예측하는 방식. 출력한 토큰을 다시 입력으로 넣어 다음 토큰을 만듦.
- 학습 데이터는 따로 라벨링할 필요 없음. 문장에서 뒤 단어를 가리고 맞추게 하면 정답이 자동으로 만들어짐 → **Self-Supervised Learning**.
- 구조: Transformer **Decoder 블록을 매우 많이 쌓고**, 마지막 출력 토큰 벡터 하나를 FC(Linear) layer + Softmax에 통과시켜 vocabulary 크기만큼의 확률을 냄. 예측 단어 ≠ 정답 단어면 loss를 backpropagation해서 weight를 고침.
- 다음 토큰을 고르는 방법(decoding):
  - ① **Greedy Search**: 매번 확률이 가장 높은 토큰 선택
  - ② **Beam Search**: 상위 k개 후보 문장을 동시에 유지하며 전체 확률이 높은 문장 선택
  - ③ **Stochastic Sampling**: 확률 분포에서 샘플링 → 같은 입력에도 매번 다른 문장 생성 가능
- GPT-1(OpenAI, 2018): Transformer decoder 12 layer, 768차원 state, 12 attention heads, FFN 3072차원. 약 7,000권의 책으로 Next Word Prediction으로 self-supervised pre-training한 뒤, NLP task별 학습 데이터로 fine-tuning해서 SOTA 달성.

### 1.2 Encoder-Only LLM Pre-Training (BERT)

**목적**: 텍스트를 생성하는 게 아니라 **입력 문장의 의미를 이해해서 의미 있는 벡터(embedding)로 바꾸는 것**임. 이 embedding에 문장의 의미와 문맥(context)이 담김.

**입력 구성**
- Token Embedding(단어 → 벡터) + **Positional Encoding**(단어가 몇 번째 위치인지) 을 합쳐서 입력함.
- Encoder 블록들을 거치면서 Self-Attention → Feed Forward 변환이 반복되고, 나온 출력 토큰 벡터로 원하는 task의 정답이 나왔는지 확인함. 틀리면 backpropagation으로 weight(및 head)를 업데이트함.

**Pre-Training: Masked Language Modeling (MLM, AutoEncoding)**
- 입력 문장의 토큰 일부를 무작위로 `[MASK]`로 가리고, 가려진 토큰을 맞춰서 원래 문장을 복원하도록 학습함 → **denoising objective** 라고도 함.
- 빈칸을 채울 때 **앞뒤(양쪽) 단어를 모두 참조**함 → **bidirectional representation**. 즉 앞에 나온 단어만 보는 Decoder-Only와 달리 토큰의 전체 문맥을 이해함.
  - Encoder-Only: 모든 토큰끼리 attention을 계산 (일반 Self-Attention)
  - Decoder-Only: 생성 모델이므로 아직 안 나온 뒤 토큰은 참조하지 않고 이미 나온 토큰끼리만 attention 계산 (**Masked Self-Attention**)

**BERT (Bidirectional Encoder Representations from Transformers, Google, 2018)**
- 대용량 unlabeled 데이터로 언어 모델을 사전학습하고, 그 위에 특정 작업(문서 분류, 질의응답, 번역 등)용 신경망을 추가하는 **전이 학습(transfer learning)** 방법임.
- 두 가지 pre-training task:
  - **Task #1 Masked LM**: 가려진 단어 예측
  - **Task #2 Next Sentence Prediction (NSP)**: 문장 A 다음에 문장 B가 실제로 이어지는 문장인지 판별
- 입력 맨 앞에 특수 토큰 **`[CLS]`(Classification)** 를 붙이고 문장 사이엔 `[SEP]`를 넣음.
  - 출력 `Tᵢ`: 각 토큰 i의 최종 hidden representation → MLM에 사용
  - 출력 `C`(`[CLS]` 위치): NSP에 사용. Self-Attention 덕분에 **모든 토큰의 정보를 담고 있음** → 768차원 벡터
  - 학습은 Masked word를 맞추면서 하지만, **실제로 쓰이는 건 `[CLS]` 벡터**임. 여기에 FC layer(head)를 하나 붙여 분류 등 다른 문제를 풂.
  - 단, `C`는 NSP로만 학습됐기 때문에 fine-tuning 없이는 의미 있는 문장 표현이 아님.
- BERT vocabulary 크기: 30,522 (참고로 GPT-2는 50,257)
- 용도: 문장 의미 파악 → 검색, 분류, 감성 분석, NER 등

### 1.3 Encoder-Decoder LLM Pre-Training (T5)

- **T5 (Text-to-Text Transfer Transformer, Google, 2020)**: 모든 task(번역, 요약, 분류 …)를 "텍스트 입력 → 텍스트 출력"으로 통일함.
- Pre-Training: **Span Corruption (Seq2Seq)**
  - 입력 문장에서 **연속된 토큰 구간(span)** 을 마스킹하고, 그 자리를 **Sentinel token**(예: `<X>`, `<Y>`)으로 바꿈. Sentinel token은 vocabulary에 추가된 특수 토큰이며 실제 단어에 대응하지 않음.
  - Encoder가 손상된 문장을 읽고, Decoder가 가려진 span을 **autoregressive하게 복원**함. 출력 형식은 "Sentinel token + 예측한 토큰들".
- **MLM vs Span Corruption 차이**
  - MLM(BERT): 개별 토큰 단위로 가리고, 각 `[MASK]` 위치의 토큰을 맞춤 (Encoder만 사용)
  - Span Corruption(T5): 여러 단어로 된 연속 구간을 하나의 sentinel로 대체하고, Decoder가 그 구간 전체를 생성 (Encoder + Decoder 사용)

---

## 2. 범용 LLM의 한계 → 응용에 맞추는 이유

- Foundation LLM은 특정 응용 데이터가 아니라 **인터넷상의 범용 데이터**로 학습했기 때문에, 응답도 내 응용의 전문 용어가 아니라 **일반적인 용어**로 나옴.
- LLM에 최신 정보를 넣으려면 W(weight)를 바꿔야 하는데, LLM은 학습에 시간·자원이 매우 많이 들어서 **매일 재학습할 수 없음**.
- 결국 LLM에는 **학습해서 릴리즈된 시점까지의 정보만** 들어 있음 → 최신 정보, 도메인 특화 정보를 반영하는 방법이 필요함.

이를 해결하는 대표적인 세 가지 방법이 **Prompt Engineering, RAG, Fine-Tuning** 임 (Enhancing LLM Response).

---

## 3. Enhancing LLM Response: 세 가지 방법

| | Prompt Engineering | RAG | Fine-Tuning |
|---|---|---|---|
| 핵심 | 입력(prompt)을 잘 설계함 | 외부 지식을 검색해서 prompt에 붙임 | domain 데이터로 재학습 |
| Pre-trained LLM | **frozen** (weight 고정) | **frozen** | **weight 수정 또는 추가** |
| 바뀌는 것 | 지시·예시·출력 형식 | 제공하는 지식·문맥 | 모델 파라미터(학습된 행동) |
| 장점 | 가볍고 빠름, rapid prototyping에 적합, 기존 LLM 지식 활용 | 외부 데이터로 최신성 확보, 정보 출처 확인 쉬움 | 정밀도 높음, 특정 도메인 전문가 모델 가능 |
| 단점 | 복잡하고 domain-specific한 task엔 약함 | vector DB 유지·관리 필요, 데이터 품질에 의존 | 가장 복잡, 고품질 학습 데이터 필요, 인프라·연산 비용 큼 |
| 예 | 고객 문의 감성 분류를 JSON으로 출력하게 지시 | 최신 사내 규정 검색해서 답변 | 법률 분석, 금융 예측 등 niche 분야 |

- 오른쪽(Prompt → RAG → PEFT/Fine-Tuning)으로 갈수록 **Cost ~ Complexity ~ Quality** 가 함께 커지고 필요한 리소스도 많아짐.
- 2축으로 보면:
  - **External knowledge required**(외부 지식 필요도)가 높으면 → RAG
  - **Model adaptation required**(모델 자체 행동 변경 필요도)가 높으면 → Fine-Tuning
  - 둘 다 높으면 → Hybrid (RAG + Fine-Tuning)
  - 둘 다 낮으면 → Prompt Engineering
- 세 방법은 경쟁 관계가 아니라 **업무 요구에 따라 조합해서 쓰는 것**임.
- 최근에는 이런 adaptation 없이도 이미 범용으로 다 잘하는 general-purpose LLM 방향으로도 발전하는 중임.

---

## 4. RAG (Retrieval-Augmented Generation)

### 4.1 개념

- **최신 정보나 도메인 특화 정보를 DB(Vector DB)로 만들어 두고**, 사용자가 질문(prompt)하면 DB에서 관련 내용을 검색해서 **질문 + 검색 결과를 함께 prompt로 LLM에 주는** 커스터마이징 방법임.
- Pre-trained LLM은 **고정(frozen)** 하고 지식만 연결함 → 출력이 정확할 뿐 아니라 **최신(up-to-date)** 임.
- 비유: 언어 모델에게 **개인 사서(librarian)** 를 붙여서 실시간으로 가장 관련 있는 책을 찾아다 주는 것.
  - 예: 의료 분야에서 진료 중 최신 치료 가이드라인을 끌어와 정적인 학습 데이터와 변화하는 의학 연구 사이의 간극을 메움.
- 이 구조에서 **LLM은 사용자와 컴퓨터 사이의 인터페이스** 역할을 하고, 실제 도메인 특화 데이터는 Vector DB 쪽에 들어 있다고 볼 수 있음.
- **한계**: 외부 데이터에 의존하므로 **데이터 품질**이 성능을 결정함. 질 낮은 소스를 넣으면 잘못된 정보를 생성함. 즉 RAG 성능은 DB를 얼마나 잘 만들어 두었느냐에 달려 있음.

### 4.2 Basic RAG Pipeline

**① Data Indexing (사전 준비)**
1. **Data Loading**: 사용할 문서·정보를 모두 가져옴
2. **Data Splitting(Chunking)**: 큰 문서를 작은 조각으로 나눔 (예: 500자 이하 단위)
3. **Data Embedding**: embedding model로 각 조각을 벡터로 변환
4. **Data Storing**: 벡터를 **Vector DB**에 저장해서 검색 가능하게 함

**② Retrieval & Generation (질문 시)**
- a. **Retrieval**: 사용자 질문을 Indexing 때와 **같은 embedding model**로 query vector로 바꾸고, Vector DB의 모든 벡터와 비교해 **가장 유사한 것들**(relevant knowledge chunk)을 찾음
- b. **Generation**: LLM이 "사용자 질문 + 검색된 관련 정보"를 함께 받아 답변을 생성함

정리하면,
1. domain specific data로 Vector DB를 만들고,
2. 사용자 prompt로 Vector DB를 검색하고,
3. 검색 결과를 바탕으로 prompt를 자동으로 **확장/증강(Augmented)** 해서 LLM으로 전송함.

| 일반 LLM | Retrieval Augmented LLM |
|---|---|
| 최근 정보 없음, 응용 분야 지식 없음 | 응용 분야 specific한 최신 지식/정보를 Vector DB에서 계속 update |

---

## 5. Fine-Tuning

### 5.1 개념

- LLM fine-tuning은 **supervised learning 과정**임. **labeled example로 된 (작은) 데이터셋**으로 LLM의 weight를 업데이트해서 특정 task 능력을 높임.
  - 참고: Pre-training은 **large unlabeled corpus**(사람이 라벨링하지 않고 자동으로 정답을 만드는 self-supervised)로 함. corpus = 모아 놓은 문서 집합.
- 범용 언어 모델을 **domain-specific expert**로 바꿔 줌. 예: 일반 LLM은 알레르기 관련 전문 의료 용어를 잘 모르지만, 알레르기 데이터로 fine-tuning(재학습)하면 답을 잘하게 됨.
- 주의점
  - 리소스가 많이 듦 (resource-intensive)
  - 데이터셋의 **품질과 다양성**이 성능에 직접 영향
  - 좁은 데이터셋에 지나치게 의존하면 **overfitting** → edge case에 대응 못하는 경직된 모델이 됨
- 방식: **Full Fine-Tuning**(모든 weight 업데이트) vs **PEFT**(일부 파라미터만 업데이트)

### 5.2 LLM 개발 단계 흐름

```
Pre-Training → (Supervised) Fine-Tuning / Instruction Tuning → Reward Modeling → Reinforcement Learning
                                                     └────────── RLHF ──────────┘
```

(전체 LLM 빌드 과정: 데이터 수집 → tokenization → positional encoding → 아키텍처 결정 → pre-training → instruction tuning → alignment → 비용 효율을 위한 모델 경량화. 개인이 할 수 있는 규모가 아니어서, 보통은 큰 회사의 foundation model을 가져와 adaptation/fine-tuning함.)

### 5.3 Fine-Tuning 방법 3가지

#### ① Instruction Fine-Tuning (학습 방법)

- 모델이 질의(지시)에 **어떻게 응답해야 하는지 보여주는 예시**로 학습시키는 방법임.
- "요약해 줘", "번역해 줘", "이게 좋아 나빠?" 같은 **명령어(instruction)와 그에 맞는 정답 예시**를 task별로 대량으로 만들어서 학습시킴.
  - 요약 능력을 높이려면 "Summarize the following text: …" + 요약 결과 쌍을, 번역이면 "Translate this text: …" + 번역 결과 쌍을 데이터로 만듦.
- 이런 **prompt–completion 쌍**으로 특정 task를 잘 수행하게 됨. task/prompt마다 학습 데이터가 다름.
- 학습 데이터 만들기: 사람이 직접 만든 데이터셋(manually created) 또는 LLM이 생성한 데이터셋(LLM generated)을 사용. 사람이 라벨링하는 데이터 라벨링 작업이 많이 필요함.

#### ② Alignment Tuning: RLHF (학습 방법)

- **RLHF (Reinforcement Learning from Human Feedback)**: 사람의 피드백으로 Pre-trained LM을 사람의 선호에 맞게 정렬(align)함.
- 시연 데이터로 fine-tuning한 모델을 **Reward Modeling(RM)** 과 **Reinforcement Learning(RL)** 으로 추가 학습함.
  - **RM (Reward Modeling)**: LLM이 생성한 여러 응답을 사람이 **HHH 기준**(Helpful, Honest, Harmless)으로 평가·순위를 매기고, 그 사람 선호 순위를 맞추도록 분류 모델(reward model)을 학습시킴. → "사람이 정답으로 표시한 것을 맞출 수 있도록 학습"
  - **RL (Reinforcement Learning)**: 학습된 reward model이 LLM 응답을 preferred / non-preferred로 평가하고, 이 보상을 이용해 **PPO (Proximal Policy Optimization)** 로 LLM을 업데이트함. 수렴할 때까지 반복. → "LLM이 정답을 생성할 수 있도록 학습"
- 강화학습(Reinforcement Learning)은 기계학습 방법의 한 종류로, 행동에 대한 보상(reward)을 최대화하도록 학습하는 방식임.

#### ③ Adapter Tuning: PEFT (Parameter-Efficient Fine-Tuning, 구현 방법)

- Full fine-tuning은 모든 weight를 업데이트하지만, **PEFT는 작은 파라미터 집합만 업데이트**함.
  - Transformer 블록 안에 학습 가능한 파라미터를 조금 추가하고, 나머지는 **freeze**함.
- 왜 필요한가: LLM 전체를 바꾸면 시간과 자원이 너무 많이 들고, 파라미터 수에 비해 fine-tuning 데이터가 작으면 **overfitting**이 생김.
  - Overfitting: 학습할 파라미터 수에 비해 데이터가 매우 적을 때, 전체 파라미터가 학습 데이터에만 맞춰져서 일반적인 입력에는 성능이 나빠지는 현상.
  - PEFT는 작은 데이터로 **작은 양의 W만** 학습시키므로 overfitting 없이 fine-tuning 가능함. 실제로 대부분 PEFT를 씀.
- Instruction tuning/RLHF가 "무엇을 학습하나(학습 방법)"라면, PEFT는 "어떻게 효율적으로 바꾸나(구현 방법)"임.

### 5.4 LoRA (Low-Rank Adaptation of LLM, Microsoft, 2021)

- 기존 모델 weight는 그대로 두고(frozen), **적은 수의 새 weight를 삽입해서 그것만 학습**하는 방식. 대표적인 PEFT 기법임.
- 학습 중 weight 변화량 **ΔW를 두 개의 작은 행렬 곱(low-rank)으로 근사**함.

$$
W' = W_0 + \Delta W = W_0 + BA,\qquad B \in \mathbb{R}^{d\times r},\; A \in \mathbb{R}^{r\times k},\; r \ll \min(d,k)
$$

- 읽는 법: 원래 weight `W₀`(d×k)는 고정하고, 변화량 `ΔW`를 (d×r) 행렬 B와 (r×k) 행렬 A의 곱으로 표현함. 학습하는 건 A와 B뿐임.
- 근거: 과하게 파라미터화된(over-parametrized) 모델은 실제로는 **낮은 intrinsic dimension**에 놓여 있음 → adaptation 중의 weight 변화도 **낮은 intrinsic rank**를 가짐.
- 학습 파라미터 수 비교 (숫자 예시)
  - GPT-3 175B에서 d = k = 12,288 인 행렬 하나를 full로 학습: 12,288 × 12,288 ≈ **1억 5,100만 개**
  - LoRA r = 2: r(d + k) = 2 × (12,288 + 12,288) = **49,152개** → 약 3,000배 감소
  - 논문에서는 full rank d가 12,288이어도 **r = 1~2 정도로 충분**하다고 보임 → 저장·연산 모두 효율적.
- 효과: GPT-3 full fine-tuning 대비 **학습 파라미터 약 1/10,000, GPU 메모리 사용량 약 1/3**.

**참고: Rank / Low-Rank Matrix**
- **Rank(A)** = A에서 선형독립인 row(또는 column)의 최대 개수 = 행렬에 담긴 "서로 겹치지 않는 독립적인 정보 축"의 개수.
  - 같은 내용이 반복된 열(다른 열의 배수 등)은 독립적인 정보가 아니므로 rank에 포함되지 않음.
- **Low-rank matrix**: 행렬 크기에 비해 rank가 작은 행렬 → 정보가 중복돼 있어 압축 가능함.
  - 예: 100×100 행렬이 실제로는 독립 벡터 5개로 구성되면 rank = 5인 low-rank 행렬임.
- **Low-Rank Decomposition**: (d×k) 행렬을 (d×r)·(r×k) 두 행렬 곱으로 분해. 작은 예시:

$$
\begin{bmatrix}1&2\\2&4\\3&6\end{bmatrix}=\begin{bmatrix}1\\2\\3\end{bmatrix}\begin{bmatrix}1&2\end{bmatrix}
$$
  - 3×2 = 6개 값을 3 + 2 = 5개로 표현 (rank 1). 행렬이 클수록 절약 효과가 커짐.

---

## 6. Prompt Engineering

### 6.1 개념

- **Prompt**: 생성형 AI 모델에 콘텐츠 생성을 시작하라고 주는 입력/초기 텍스트.
- **Prompt Engineering**: 원하는 출력을 얻도록 효과적인 prompt를 설계·작성하는 것 → "**AI 모델에 입력을 잘 주자**".
- GPT-3 같은 대규모 LLM이 나온 이후, 특정 task에 LLM을 쓰는 가장 간단하고 대중적인 방법이 됨. 모델 weight는 바꾸지 않음(frozen).

### 6.2 주요 기법

| 기법 | 설명 |
|---|---|
| ① Zero-Shot Prompting | 예시·사전 문맥 없이 task만 제시. 학습 데이터로부터의 **일반화 능력**을 시험함 |
| ② One-Shot Prompting | 예시 1개를 주고 비슷한 형식으로 답하게 함 |
| ③ Few-Shot Prompting | 예시 몇 개를 줘서 task의 패턴/규칙을 이해시킴 |
| ④ Negative Prompting | 출력에 **원하지 않는 요소·스타일**을 명시해서 피하게 함 |
| ⑤ Iterative Prompting | 첫 응답을 여러 번에 걸쳐 다듬고 확장하게 함 (점진적 피드백) |
| ⑥ Chain-of-Thought (CoT) | 복잡한 문제를 사람처럼 **단계별 추론**으로 쪼개서 풀게 함 |
| ⑦ Prompt-Chaining | 하나의 복잡한 prompt를 서로 연결된 단순한 하위 prompt들로 나누고, 앞 prompt의 출력을 다음 prompt의 입력으로 사용 |

- Zero/One/Few-shot처럼 **prompt 안의 예시만으로 weight 변경 없이 task를 학습하는 것**을 **In-Context Learning** 이라고 함.
- 아무 예시(지식)도 주지 않은 Zero-shot prompt에 대해 답을 잘 낸다면, 모델이 **추론 능력**을 갖고 있다고 볼 수 있음.
- 모델 크기와 few-shot 효과(GPT-3 실험): 모델이 작을 땐 예제를 많이 넣어도 성능 변화가 거의 없지만, 모델이 커질수록 예제 효과가 커짐. GPT-3(175B)에서 예제 10개 정도를 주면 약 60% 정확도를 보임.

### 6.3 Chain-of-Thought (CoT) Prompting (Google, NeurIPS 2022)

- 예시를 **'문제 – 답'** 대신 **'문제 – 풀이 – 답'** 형태로 구성함. 즉 예제에 답만 쓰는 게 아니라 **그 답이 나온 이유(추론 과정)를 설명하고 답을 씀**.
- 예:
  - 일반 Few-shot: "Q: 로저는 테니스공 5개가 있고, 3개짜리 캔 2개를 샀다. 몇 개인가? A: 11개"
  - CoT: "A: 처음 5개, 3개짜리 2캔이면 6개, 5 + 6 = 11. 답은 11개"
- 이렇게 prompt를 줬더니 LLM의 정답률(특히 산술·추론 문제)이 크게 높아짐 (하이퍼클로바 실험에서도 확인).
- 교수 설명: CoT는 Instruction fine-tuning(문제-풀이-답 예시로 학습)을 **weight 변경 없이 사용자가 prompt로 직접(online) 하는 것**과 비슷하다고 볼 수 있음.

---

## 7. 세 방법 최종 비교 (Context Optimization vs LLM Optimization)

- **Context Optimization**(모델에게 무엇을 알려줄 것인가): Prompt Engineering → RAG 쪽
- **LLM Optimization**(모델이 어떻게 행동해야 하는가): Fine-Tuning 쪽
- 보통 Prompt Engineering에서 시작 → (Few-shot, CoT) → 지식이 부족하면 RAG(Simple RAG → Chain of Verification을 결합한 Complex RAG) → 형식·행동을 바꿔야 하면 Fine-Tuning → 필요하면 모두 결합(All of the above).
- 비용/복잡도 낮은 순: 기존 LLM 사용 < Prompt Engineering < RAG < Fine-Tuning < Full Fine-Tuning < Training from scratch (아래로 갈수록 성능·적응성은 높아지지만 비용·구현 복잡도도 큼)

---

## 8. Multi-Modal LLM (MM-LLM)

### 8.1 개념

- 텍스트뿐만 아니라 **이미지·음성·영상**을 함께 입력받고, 텍스트·이미지·소리 등으로 출력할 수 있는 LLM. 즉 입력과 출력이 **여러 modality**를 가짐.
- 필요성: 사진·도표·문서·음성·영상처럼 글로만 설명하기 어려운 정보를 연결해서 질문에 답하거나 작업을 수행하기 위함.
- 대표 모델: GPT, Gemini, Claude 등 최근 LLM은 텍스트 외에 멀티모달 데이터도 함께 처리하도록 학습돼 있음.

### 8.2 구조

LLM은 원래 **텍스트(토큰 임베딩)로 학습된 모델**이므로, 다른 modality 데이터는 **텍스트 word embedding과 같은 공간의 토큰 형태로 바꿔서** 넣어야 함.

```
Modality Module   : Image Encoder / Audio Encoder / Video Encoder  (각 미디어 인코더는 보통 frozen)
        ↓
Alignment Module  : 연결 모듈(Projector/Adapter) → LLM Embedding 공간에 정렬
        ↓
Cognitive Module  : Image tokens + Audio tokens + Video tokens + Instruction(text) → LLM → Response
```

- 이미지·음성·영상을 **adapter**를 통해 블록 단위로 잘라 토큰으로 만들고 embedding해서 LLM에 넣음.
- 이미지 인코더(CNN/ViT 등)가 만든 **latent vector**와, 그 이미지를 설명하는 텍스트(예: "산이 보이는 풍경 사진")의 **embedding vector가 비슷해지도록** 연결 모듈을 학습시킴 → 같은 의미의 그림과 텍스트가 같은 벡터가 되도록 **정렬(Alignment)**. 이것을 **Representation Learning**으로 학습시켰다고 함.
- 텍스트 쪽 학습은 앞에서 본 LLM과 같고, **가장 큰 차이(키 포인트)는 이미지 인코더 벡터와 단어 embedding을 정렬(alignment/adaptation)시키는 것**임.

### 8.3 학습 방법 (예: Vision Encoder + 연결 모듈 + LLM, LLaVA 방식)

| 단계 | 데이터 | 학습 대상 | 목표 |
|---|---|---|---|
| 1단계 표현 정렬 (Alignment) | 이미지–설명(caption) 쌍 | Vision Encoder 고정, **연결 모듈만 학습**, LLM 고정 | 시각 특징을 LLM이 쓸 수 있는 표현으로 연결 |
| 2단계 멀티모달 지시 학습 (SFT) | 이미지 + 질문 + 정답 응답 (멀티모달 instruction 데이터) | Vision Encoder 고정, **연결 모듈 + LLM(전체 또는 LoRA) 학습** | 이미지를 근거로 질문에 맞게 답하도록 학습 |
| 3단계 선호·안전성 조정 (선택) | 선호 응답 vs 비선호 응답 (사람/평가 모델 피드백) | DPO·강화학습 등으로 정책 모델 조정 | 유용성·근거 충실성·안전성 개선 |

- 핵심 학습 신호: 이미지·질문 + 이전 정답 토큰 → 다음 정답 토큰 예측 → 정답 응답의 손실(loss)로 weight 갱신.
- 일반적인 SFT에서는 입력 토큰이 아니라 **답변 토큰에만 loss를 계산**함.
- 3단계는 모든 멀티모달 LLM이 수행하는 것은 아님.

---

## 9. LLM 대표 모델과 생태계

- **Pretrained LLM 분류**: General-Purpose(GPT 등), Coding(Codex, AlphaCode, StarCoder, CodeT5+), Scientific Knowledge(Galactica), Dialog(LaMDA), Finance(BloombergGPT)
- **Fine-Tuned LLM 분류**: Instruction-Tuning with Manually Created Datasets / with LLM Generated Datasets / Aligning with Human Preferences(RLHF 등)
- LLM은 파라미터 수, fine-tuning 가능 여부, **weight 공개 여부(Open model vs Closed model)**, fine-tuning된 모델인지 여부, 추론 능력 여부 등으로 분류할 수 있음.
  - **Open model**: weight가 공개돼 있어서 직접 fine-tuning 가능.
- 생태계 계층
  - **모델 레벨**: LLM 자체(Closed/Open 모델)
  - **인프라 레벨**: 모델을 학습·fine-tuning·배포·서빙하는 인프라
  - **애플리케이션 레벨**: LLM을 활용한 다양한 서비스
- 최근 흐름: 멀티모달 LLM → 추론(Reasoning) 모델 → 스스로 일을 수행하는 (Multi-)Agent.
- 모델 평가: 과거엔 MMLU(57개 분야 객관식 지식·이해 평가) 하나의 점수로 비교했지만, 최근엔 **추론·코딩·에이전트 등 능력별 벤치마크**로 나눠 평가함. 모델의 우열은 한 점수로 결정되지 않고, 같은 조건의 평가와 실제 사용 과제로 판단해야 함.

---

## 10. LLM은 "문명 모델"

- LLM은 결국 고도화된 **"자동 완성 기계"** 임. 다만 모델 규모 + 데이터 + 학습 연산이 커지면 추론, 문맥 이해, 다국어 처리, 창의적 텍스트 생성 등 다양한 능력이 나타남.
- **데이터의 scalability**: 인터넷은 고대부터 현대까지 인류가 쌓아 온 지식·경험을 망라한 **인류 문명의 아카이브**임. LLM은 이 기록의 패턴을 학습해서 설명·추론·시나리오를 생성하는 "문명 모델"이라 할 수 있음.
- 텍스트뿐 아니라 이미지 등 인류가 생성한 모든 데이터를 학습한다면 미래 예측까지도 시도할 수 있다는 관점임. 단, 그럴듯한 결과 ≠ 검증된 사실이므로 인간의 판단·검증이 필요함.
- 모델 크기는 계속 커지고 있지만(MoE 등으로 전체 파라미터 대비 토큰당 활성 파라미터를 줄이는 방식 포함), 증가를 좌우하는 조건은 데이터·연산·메모리·통신·전력·비용임.

---

## 11. LLM의 5가지 한계와 보완 방법

기본 동작: 문맥·프롬프트 → 생성형 LLM → **다음 토큰의 확률 분포** → 토큰 선택 → 응답.
즉 **다음 토큰 예측**에 기반하므로, 자연스러운 문장이 **사실성을 보장하지는 않음**.

| 한계 | 내용 | 보완 |
|---|---|---|
| ① 대화 간 기억 없음 (**Stateless**) | 독립적인 호출 사이에 이전 대화를 자동 보존하지 않음. 모든 입력이 매번 새로운 입력임. 현재 입력 문맥에 포함된 내용만 활용 가능 | 대화 기록·요약·외부 메모리를 입력에 추가 |
| ② 확률적 생성 (**Probabilistic**) | sampling을 쓰면 같은 입력에도 결과가 달라짐. temperature·top-p 등 decoding 설정의 영향을 받음 | 낮은 temperature, 구조화 출력, 결과 검증 |
| ③ 최신·외부 정보의 한계 | 학습된 지식은 자동으로 갱신되지 않음. 모델 단독으로는 실시간 데이터(오늘 날짜, 최신 뉴스, 사내 자료)에 접근 못함 | 현재 시각 제공, 검색, **RAG**, 도구/API 연결 |
| ④ 연산·메모리·비용 부담 | 대형 모델은 학습·추론에 많은 자원이 필요함. 큰 모델·긴 문맥·많은 요청 → 자원·지연 증가 | 소형 모델, 양자화, 캐싱, 효율적 서빙 |
| ⑤ 환각 (**Hallucination**) | 존재하지 않는 사실·인용·출처를 생성할 수 있음. 토큰 예측 목표만으로는 사실성을 보장할 수 없음 | 근거 검색, 출처 대조, 도구 검증, 사람 검토 |

- ① 관련: 대화가 이어지는 것처럼 보이는 이유는 매 질문마다 **이전 대화 히스토리를 입력에 같이 넣어 주기** 때문임. 그래서 대화가 길어질수록 히스토리(입력 토큰)가 많이 들어가고 비용이 커짐.
- ⑤ 관련: LLM은 학습 데이터를 바탕으로 확률적으로 다음 토큰을 예측하는 것이 기본 동작 메커니즘이므로, 학습되지 않은 내용을 그럴듯하게 만들어내는 hallucination이 생길 수밖에 없음. 검색·RAG를 써도 환각이 완전히 사라지지는 않음.
- 핵심: **LLM + 문맥 관리 + 외부 지식·도구 + 검증**으로 신뢰성을 높임.

---

## 12. 자가 점검 체크리스트

- [ ] Encoder-Only, Decoder-Only, Encoder-Decoder LLM의 pre-training 목표(MLM / Next Word Prediction / Span Corruption)와 대표 모델을 말할 수 있는가?
- [ ] Decoder-Only가 Masked Self-Attention을 쓰고 Encoder-Only가 양방향 attention을 쓰는 이유를 설명할 수 있는가?
- [ ] BERT의 두 pre-training task(MLM, NSP)와 `[CLS]` 토큰의 역할을 설명할 수 있는가?
- [ ] MLM과 Span Corruption의 차이(개별 토큰 vs 연속 구간, sentinel token)를 설명할 수 있는가?
- [ ] Greedy Search, Beam Search, Stochastic Sampling의 차이를 아는가?
- [ ] 범용 LLM을 그대로 쓰기 어려운 이유(일반 용어, 학습 시점 이후 정보 없음, 재학습 비용)를 말할 수 있는가?
- [ ] Prompt Engineering, RAG, Fine-Tuning 각각에서 LLM weight가 frozen인지 변경되는지 구분할 수 있는가?
- [ ] 외부 지식 필요도 / 모델 적응 필요도 2축으로 세 방법을 고르는 기준을 설명할 수 있는가?
- [ ] RAG pipeline의 Data Indexing 4단계(Loading, Splitting, Embedding, Storing)와 Retrieval & Generation 과정을 순서대로 말할 수 있는가?
- [ ] RAG의 가장 큰 약점(데이터 품질 의존)을 알고 있는가?
- [ ] Fine-tuning이 supervised learning인 이유와, pre-training(self-supervised, unlabeled corpus)과의 차이를 설명할 수 있는가?
- [ ] Instruction Fine-Tuning의 학습 데이터(instruction–completion 쌍) 형태를 예로 들 수 있는가?
- [ ] RLHF의 두 단계(Reward Modeling, RL with PPO)와 HHH 기준을 설명할 수 있는가?
- [ ] PEFT가 overfitting과 비용 문제를 어떻게 줄이는지 설명할 수 있는가?
- [ ] LoRA 식 `W' = W₀ + BA`에서 학습되는 행렬과 고정되는 행렬을 구분하고, 학습 파라미터 수 `r(d+k)`를 계산할 수 있는가?
- [ ] Rank와 Low-rank matrix의 의미를 설명할 수 있는가?
- [ ] Zero/One/Few-shot, In-Context Learning, Negative/Iterative Prompting, Prompt-Chaining을 구분할 수 있는가?
- [ ] CoT prompting이 일반 few-shot과 어떻게 다른지('문제-풀이-답') 예를 들어 설명할 수 있는가?
- [ ] 멀티모달 LLM의 3계층 구조(Modality / Alignment / Cognitive Module)와 alignment의 의미를 설명할 수 있는가?
- [ ] LLaVA 방식 멀티모달 학습의 3단계에서 각각 무엇을 학습하고 무엇을 고정하는지 말할 수 있는가?
- [ ] LLM의 5가지 한계(Stateless, Probabilistic, 최신 정보, 비용, Hallucination)와 각각의 보완 방법을 말할 수 있는가?
