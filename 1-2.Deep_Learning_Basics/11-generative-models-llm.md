# 딥러닝 기초 11주차 — Generative Models (Text): LLM ①

> 강의일: 2026.12.17 (목) · 강의자료: Lecture 11 *Generative Models (Text): LLM* (p.1~49 범위)
> 범위: LLM 개요 · 언어 모델의 역사 · LLM의 기준과 분류 · LLM 구조(Decoder-Only / Encoder-Only / Encoder-Decoder) · GPT · Hallucination · 대화와 토큰 증가
> 12주차에서 이어지는 내용: Enhancing LLM Response (RAG, Fine-Tuning, Prompt Engineering), 응용 분야, Multi-Modal LLM

---

## 0. 전체 흐름 한눈에 보기

```
언어 모델의 발전
Rule-based → N-gram(통계) → RNN → RNN+Attention → Transformer(Attention only)
            → Encoder-Only(BERT) / Decoder-Only(GPT) / Encoder-Decoder(T5) → LLM

LLM 만들기 / 쓰기
① Pre-Training (Foundation 모델, Self-Supervised)  → 대기업이 함
② Adaptation / Customization                        → 우리가 하는 일
   - Weight 변경 O : Fine-Tuning
   - Weight 변경 X : Prompt Engineering, RAG
```

- 신경망 = **Data + Architecture + Training** 의 결합이고, 이 세 가지를 아주 크게 키운 것이 LLM이다.
- 핵심 한 줄: **LLM은 앞 토큰들이 주어졌을 때 다음 토큰의 확률을 계산하는 "자동 완성 기계"** 이다. 모든 기능(QA, 번역, 요약, 챗봇)은 이 다음 토큰 예측을 자기회귀(Auto-regressive)적으로 반복한 결과임.

---

## 1. LLM 소개

### 1.1 생성 모델의 위치

| 구분 | Classification DNN | Regression DNN | Generative DNN |
|---|---|---|---|
| 질문 | 이 이미지는 무엇인가? | 이 집의 가격은? | 새로운 고양이 이미지를 만들어라 |
| 학습 대상 | p(y\|x) : 클래스별 확률 | ŷ = f(x) : 연속값 | p(x) 또는 p(x\|c) : 데이터 분포 |
| 출력 | 범주(클래스) | 연속값 | 새로운 데이터 |
| 활용 | 이미지 분류, 스팸 판별 | 집값·온도·수요 예측 | 이미지·문장·음성 생성 |

- 생성 모델 중 **텍스트를 생성하는 모델이 Large Language Model(LLM)** 이다.
- 11~12주차는 LLM을 어떻게 학습시키고(Pre-training), 실제로 ChatGPT 같은 서비스가 어떻게 추론(Inference)하는지, 응용에 맞게 어떻게 바꾸는지(Adaptation)를 다룸.

### 1.2 Traditional ML vs Foundation Model

| Traditional ML | Foundation Model |
|---|---|
| **Task-Specific Training** | **Adaptable with little or no training** |
| 태스크마다 별도 모델을 학습 | 대규모 데이터로 하나의 거대 모델을 사전학습 |
| 태스크마다 사람이 라벨링한 데이터 다량 필요 | 라벨 없는 대규모 데이터(Self-Supervised) |
| 모델 = 태스크 1개 | Prompting / Fine-tuning으로 여러 태스크(QA, 번역, 분류, 코드 생성 등)에 적용 |

- **Foundation Model(Base Model)**: 대량의 텍스트로 사전학습만 시킨 모델. 언어 자체의 특성(문법, 문맥, 지식)만 갖고 있음.
- 이 Foundation 모델을 응용에 맞추는 방법: **Fine-Tuning, Prompt Engineering, RAG(Retrieval-Augmented Generation)** → 12주차.

### 1.3 Multi-Modal LLM

- 텍스트뿐 아니라 이미지, 음성, 정형 데이터, 3D 신호 등을 함께 학습한 Foundation Model.
- 기본 아이디어: **이미지의 특징 벡터와 그 이미지를 설명하는 텍스트(Caption)의 특징 벡터가 서로 비슷해지도록 학습**시키는 것(Contrastive Learning, CLIP 계열).
- Adaptation을 통해 Question Answering, Sentiment Analysis, Information Extraction, Image Captioning, Object Recognition, Instruction Following 등에 사용.

### 1.4 LLM 분류 기준

LLM은 다음 기준에 따라 여러 종류로 나눌 수 있음.

- **Parameter 개수** (Billion = 10억 개 단위)
- **Weights 공개 여부** (예: GPT-4는 비공개, LLaMA는 공개)
- **Fine-Tuning 가능 여부 / Fine-Tuning된 모델인지 여부** (예: Alpaca = LLaMA를 Fine-Tuning한 모델)
- 학습 데이터 공개 여부, 추론 능력 보유 여부 (→ 2장)

### 1.5 대규모 언어 모델(LLM)의 정의

- 텍스트를 **이해하고 생성**하는 데 사용되는 인공지능 프로그램.
- 방대한 데이터 세트를 학습하여 자연어의 복잡성을 이해하고 텍스트 생성, 질의응답, 번역 등 다양한 NLP 작업을 수행함.

### 1.6 언어 모델(Language Model)의 정의

- 주어진 단어 시퀀스 다음에 올 단어를 예측하거나, 문장의 구조와 의미를 이해하는 모델.
- **단어 시퀀스에 확률을 할당**하는 모델.
- 수식으로 표현하면, 앞 토큰 w₁, w₂, …, wₜ 가 주어졌을 때 다음 토큰의 조건부 확률 분포를 계산함.

$$P(w_{t+1} \mid w_1, w_2, \dots, w_t)$$

> 읽는 법: "w₁부터 wₜ까지 주어졌을 때 wₜ₊₁이 나올 확률"
> 예: "I am going to the" 다음에 "store", "park", "movies" 중 무엇이 적절한지 확률로 판단

- 다음 단어를 실제로 고르는 방법(Decoding): ① Greedy Search ② Beam Search ③ Stochastic Sampling (→ 3.1절)

### 1.7 다음 단어 예측으로 풀 수 있는 문제 (Auto-Regression으로 해결)

1. **자동 완성 및 추천 시스템**: 검색어 예측 제안
2. **기계 번역**: "I love programming." → "나는 프로그래밍을 사랑해요."
3. **텍스트 요약**: 뉴스, 논문 요약
4. **대화형 AI (Question & Answering)**: 챗봇
5. **감정 분석**: 긍정/부정/중립 판별

- 핵심: 이 문제들이 전부 "앞부분이 주어지면 뒷부분을 이어서 생성"하는 형태로 바뀔 수 있음. 예를 들어 QA 시스템은 학습 데이터가 "질문 + 답"이 연속된 텍스트(단어 시퀀스)라서, 질문이 들어오면 그 다음 단어를 자기회귀적으로 계속 예측하면 답이 나옴.

---

## 2. 언어 모델의 역사

> **말뭉치(Corpus)**: 자연언어 연구를 위해 특정한 목적을 가지고 언어의 표본을 추출한 텍스트 집합

```
Rule-based LM (1950~1980)            ← 사람이 LM을 직접 디자인
───────────────────────────────────
Data-driven (말뭉치로부터 LM을 얻어냄, 기계 학습)
  N-gram LM (1980~)                   ← Statistics
  RNN 기반 LM (1980~2014)             ← Neural Network
  RNN + Attention LM (2015~)
  Attention Only LM = Transformer (2017~)
  Encoder-Only LM (BERT), Decoder-Only LM (GPT) (2018~)
  → Large Language Model (GPT, LLaMA, DeepSeek …)
```

### 2.1 규칙 기반(Rule-based) 언어 모델 (1950~1980)

- 사람이 언어학·심리학·인지과학 등 지식과 직관·경험에 근거해 언어 모델을 **직접 설계**함.
- 예: "I have to stop [smoking]" vs "I have to stop [to smoke]" → "I have to stop" 다음에 어떤 구성이 와야 하는지를 규칙으로 정의.
- 규칙 기술 도구: **정규 표현식(Regular Expression), 문맥 자유 문법(Context-Free Grammar, CFG)** 등. 동사/명사 등으로 파싱하는 방식.
- 장점: 특정 문맥에서는 매우 정확함.
- 한계: 대규모 데이터와 복잡한 언어 구조를 처리하기 어렵고, 모든 언어 패턴을 사람이 다 구현할 수 없어서 적용 범위가 매우 제한적임.

### 2.2 데이터 기반(Data-based) 언어 모델 (1980~)

데이터로부터 LM을 학습함(기계 학습, 통계). 사람이 만든 규칙이 아니라 데이터에서 통계를 끌어내 확률을 계산함.

#### N-gram 언어 모델 (1980~)

- 연속된 **n개 단어**만 고려해서 다음 단어의 출현 확률을 예측함. 즉 바로 앞의 몇 개 단어만 보고 판단.
  - **Unigram (n=1)**: 각 단어의 출현 빈도만 고려
  - **Bigram (n=2)**: 연속된 두 단어 빈도 ("I have", "have to" …)
  - **Trigram (n=3)**: 연속된 세 단어 빈도 ("I have to", "have to stop" …)
- 예시 (Bigram): 

$$P(\text{to} \mid \text{have}) = \frac{\text{count}(\text{have to})}{\text{count}(\text{have})}$$

  → 말뭉치에서 "have"가 100번, "have to"가 60번 나왔으면 "have" 다음에 "to"가 올 확률은 0.6.
- 장점: 단순하고 계산이 빠름, 실제 텍스트로 확률을 근사, 자동 완성·음성 인식·기계 번역 등에 응용
- 단점
  - **데이터 희소성**: n이 커질수록 가능한 n-gram 조합이 기하급수적으로 늘어나 충분한 데이터 확보가 어려움 (한 번도 안 나온 조합은 확률 0)
  - **문맥 한계**: n개 단어만 보므로 긴 문맥 반영 불가
  - **계산 복잡도 증가**: n이 커지면 실시간 처리 어려움

#### RNN 기반 언어 모델 (1980~2014)

- 단순 카운트를 넘어 **신경망으로 문맥 전체를 모델링**. "N개만 보지 말고 다 보고 예측하자"는 아이디어.
- RNN: 순서가 의미 있는 Sequential 데이터 처리용 구조. 이전 시점의 hidden state와 현재 입력을 결합해 처리하고, t 시점의 출력을 t+1 시점의 입력으로 사용함(Autoregressive).
- 장점: N-gram보다 긴 문맥을 반영할 수 있음.
- 단점
  - **장기 의존성 문제(Long-term dependency)**: 이전 정보와 현재 정보를 계속 누적 결합하다 보니 앞쪽에 입력된 정보가 희미해지거나 사라짐
  - **단방향 모델링 문제**: 과거 정보만으로 현재를 업데이트 → 양방향 문맥 반영에 한계
- 학습: 각 시점의 예측 단어와 정답 단어로 loss를 계산하고 backpropagation.

#### RNN + Attention 언어 모델 (2015~)

- RNN의 장기 의존성 문제를 해결하기 위해 등장 (Seq2Seq with RNN & Attention).
- 인코더-디코더 구조: 인코더는 입력 시퀀스를 처리해 hidden state들을 만들고, 디코더는 이 hidden state들과 Attention을 사용해 출력 시퀀스를 생성.
- Attention의 동작: **디코더의 현재 상태를 기준으로 인코더의 각 상태를 얼마나 참조할지 softmax로 결정하고, 그 비율로 인코더 상태들을 weighted-sum한 것을 context vector로 사용해 다음 단어를 출력**함.
- 장점: 모든 입력 시퀀스를 고려하므로 긴 문맥 처리 가능, 번역·요약·QA 등 시퀀스 생성에서 높은 성능, 입력 길이에 구애받지 않음.

#### Attention-Only 언어 모델: Transformer (2017~)

- RNN 없이 **Attention만으로** Seq2Seq 문제를 해결 — "Attention is All You Need" (Google, 2017).
- 인코더-디코더 구조이며 각 단계에서 **Self-Attention**으로 입력 시퀀스의 모든 부분을 동시에 처리 → 긴 문맥 반영 + **병렬 처리**로 계산 효율 향상.

| | RNN Encoder | Transformer Encoder |
|---|---|---|
| 입력 처리 | Sequential Processing (한 단어씩 차례로) | Parallel Processing (동시 입력) |

- 디코더 쪽은 여전히 **Auto-regression**: 자신의 출력을 다시 입력으로 넣어 다음 단어를 생성 → "동시 입력, 순차 출력".
- 트랜스포머는 원래 인코더-디코더 Seq2Seq 용도로 만들었지만, **인코더만 또는 디코더만 떼어서도 쓸 수 있음** → 다음 단계로 이어짐.

#### Transformer Encoder-Only와 Decoder-Only 언어 모델 (2018~)

| | **BERT** (Encoder-Only) | **GPT** (Decoder-Only) |
|---|---|---|
| 풀네임 | Bidirectional Encoder Representations from Transformers | Generative Pre-trained Transformer |
| 사용 부분 | Transformer의 **인코더** | Transformer의 **디코더** |
| 문맥 방향 | **양방향** (앞뒤 모든 단어 참조) | **단방향** (Masked Self-Attention, 앞 단어만 참조) |
| 사전학습 | Masked Language Modeling(MLM) + Next Sentence Prediction(NSP) — 중간 단어 예측 | Next Word Prediction — 다음 단어 예측 |
| 용도 | 문장 의미 이해, 문장 Embedding 생성 | 단어(문장) 생성 |
| 한계 | 생성에는 사용 불가 | 단어 간 양방향 관계는 학습 불가 |

- 인코더와 디코더를 모두 쓰는 모델의 예: **BART, T5**.

---

## 3. LLM의 기준과 특징

"어느 정도 커야 LLM인가?" → 대략 **1억(10⁸) 개 이상의 parameter**. 하지만 크기 외에 다음 세 가지 기준으로 LLM을 설명함.

### 기준 1: 개인이 훈련 가능한가?

- 소비자용 GPU(RTX 3090, 4090 등)로는 GPT-2 정도까지는 개인이 노력하면 학습 가능.
- GPT-3는 학습에 약 **355 GPU-년**(약 460만 달러)이 필요.
- → **LLM ①: 개인이 감당할 수 없는 모델 사이즈**

### 기준 2: 개인이 접근 가능한 데이터인가?

| 모델 | 학습 데이터 | 공개 여부 |
|---|---|---|
| BERT | Wikipedia + BookCorpus | 공개 |
| GPT-1 | BooksCorpus | 공개 |
| GPT-2 | WebText (8백만 웹페이지, 약 40GB) | 공개 + 비공개 |
| GPT-3 | WebText2 (WebText 확장) | 비공개 |
| LLaMA | 공개 + 비공개 데이터셋 | 일부 비공개 |
| Gemini | Wikipedia, Common Crawl, Google Books 등 + 비공개 | 일부 비공개 |

- 최신 LLM들은 일부 공개 데이터를 쓰지만 전체 학습 데이터는 비공개 → 개인이 같은 환경에서 재훈련하기 어려움.
- → **LLM ②: (재현을 전제로) 개인이 접근할 수 없는 데이터로 학습**

### 기준 3: 추론 능력을 가지고 있는가?

- **Few-Shot Learning**: 모범 질문/답변 예제 몇 개를 보여주고 질의하면, 예제를 바탕으로 추론해서 가장 그럴듯한 결과를 만들어냄.
- 원래는 특정 도메인 QA나 요약을 하려면 Fine-Tuning을 해야 하는데, Fine-Tuning 없이도 원하는 답을 내보낸다면 추론 능력을 갖고 있다고 말할 수 있음.
- → **LLM ③: 추론 기능 보유**

### 3.1 Language Model vs Large Language Model (감성 분류 예)

**LLM 이전 AI** — 입력과 출력을 기존 '모델'의 형태에 맞춰야 함 (Task-Specific Fine-Tuning)

1. 감성 종류(긍정, 부정, 중립, 혼합) 정의
2. 감성 데이터를 충분히 모으고 태깅(라벨링)
3. NLP 모델 선정 (BERT, Electra 등)
4. 데이터로 Fine-Tuning
5. 모델에 데이터 입력
6. 출력 벡터를 해석해 클래스별 확률 계산, 최종 클래스 결정
7. 서비스 구축 (웹 서비스, API)

**LLM 기반 AI** — Prompt Engineering으로 처리

1. 감성 종류 정의
2. 사전 훈련된 LLM 선택 (예: GPT-3)
3. 프롬프트로 데이터 입력
   - 예: "다음의 문장을 {긍정, 부정, 중립, 객관} 이라는 4개의 카테고리로 감성 분류해 줘. 문장=`정말 다시 보고 싶은 영화입니다.`"
4. 모델이 결과를 **텍스트로 직접 출력** (벡터 해석 불필요)
5. 서비스 구축

→ 라벨링·Fine-Tuning·출력 해석 단계가 사라짐.

### 3.2 ML Model vs LLM 발전 흐름

| 시기 | 모델 | 특징 |
|---|---|---|
| 1990s | Statistical LM (n-gram) | Specific task helper |
| 2013 | Neural LM (word2vec, NPLM) | Task-agnostic feature learner |
| 2018 | Pre-trained LM (ELMo, BERT, GPT-1/2) | Transferable NLP task solver — **Fine-Tuning (for NLP tasks)** |
| 2020 | LLM (GPT-3/4, ChatGPT, Claude) | General-purpose task solver — **No Fine-Tuning (for various real-world tasks)**, Prompt 기반 |

### 3.3 LLM의 구분: Base · Instruction · Chat

| | ① Foundation / Base LLM | ② Instruction-tuned LLM | ③ Chat-tuned LLM |
|---|---|---|---|
| 학습 내용 | 대량 텍스트의 패턴을 사전학습 | 사용자 지시를 수행하도록 추가 학습 | 역할과 여러 차례 대화 맥락을 활용 |
| 학습 데이터 예 | 문서·책·웹·코드 ("대한민국의 수도는 서울이다.") | 지시–입력–모범 답변 쌍 (SFT, 지도 미세조정) | user/assistant 역할이 표시된 다중 턴 대화 |
| 사용 예 | 문장 이어 쓰기 ("대한민국의 수도는" → "서울이다.") | 요약, 번역, 질의응답, 출력 형식 준수 | 후속 질문 ("거기까지 지하철로 가려면?" → '거기'=경복궁을 문맥에서 파악) |
| 능력 | 기본 언어 능력·지식·이어 쓰기 (지시 수행은 보장 안 됨) | 지시 수행 | 대화 일관성, 역할 구분 |

- 대표 흐름: **Base 사전학습 → 지시·대화 데이터로 추가 학습**
- **공통 원리는 모두 다음 토큰 예측**이고, 차이는 학습 데이터와 추가 학습 목표뿐임.
- Base 모델은 **Next Word Prediction**으로, 정답을 데이터에서 자동으로 만드는 **Self-Supervised Learning** 방식으로 학습함.

---

## 4. LLM 구조 및 학습

### 4.1 LLM 학습의 큰 그림

```
Pre-Training : Large data → Base Model          (예제 Task: Next word prediction)
Fine-Tuning  : Small data + Base Model → Fine-tuned Model
```

- 예: "Paris is the city" → Tokenizer로 토큰 ID([1652, 5, 42, 171]) 변환 → LLM → logits → softmax → 다음 단어 확률(of 0.337, that 0.153, where 0.094 …).

**LLM 구축 단계** (개인이 할 수 있는 규모가 아님)

1. Data Cleaning (데이터 수집·필터링·중복 제거)
2. Tokenization
3. Positional Encoding
4. LLM Architecture 결정 (Encoder-Only / Decoder-Only / Encoder-Decoder)
5. Model Pre-training
6. Fine-tuning & Instruction Tuning
7. Alignment (RLHF 등, 사람 선호에 맞추기)
8. Decoding Strategies
9. Cost-Effective Training/Inference, Adaptation & Compression (모델 경량화)

→ 현실적으로는 **큰 회사가 만든 Foundation 모델을 가져와 Adaptation 또는 Fine-Tuning** 해서 쓰는 것이 일반적임.

**Word Embedding (word2vec)**: 학습 전에 미리 생성해 둔 테이블. 토큰(Token String) → Token ID → Embedding 벡터로 매핑됨. 비슷한 문맥에 나오는 단어는 비슷한 벡터를 갖도록 만들어져 있음.

### 4.2 LLM 사전학습 방법 3가지

| | Decoder-Only (GPT) | Encoder-Only (BERT) | Encoder-Decoder (T5) |
|---|---|---|---|
| 사전학습 | Next Word Prediction | Masked Language Modeling | Span Corruption |
| 예 | "I want to build a repair" → 다음 "tool" 예측 | "I \<mask\> to build a \<mask\>" → 마스크 복원 | 입력 일부 span 가림 → 디코더가 복원 |
| 결과물 | 다음 단어 생성 | 문장 Embedding 생성 | Text-to-Text 변환 |

### 4.3 LLM Training / Adaptation Process

```
① LLM 학습 (Pre-Training)
   - Encoder-Only (BERT): Masked Language Modeling → 문장 Embedding 생성
   - Decoder-Only (GPT) : Next Word Prediction     → 다음 단어 생성

② Adaptation / Customization (Enhancing LLM Response)
   - Weight 변경 O : Fine-Tuning
   - Weight 변경 X : Prompt Engineering, RAG (Foundation 모델은 frozen, 프롬프트를 잘 만들어 응용에 맞춤)
```

---

### 4.4 생성형 LLM(Decoder 기반)이 문제를 해결하는 방법

#### (1) Transformer-Decoder의 학습

1. 디코더 입력 데이터 준비: `<s>, A, B, C` (`<s>` = 문장 시작)
2. 디코더 출력 정답 준비: `A, B, C, (</s>)`
3. Transformer로 feed-forward
4. timestep별로 예측 결과와 정답 비교
   - `<s>`가 들어간 timestep에서는 A가 생성되어야 함
   - `A`가 들어간 timestep에서는 B가 생성되어야 함
   - 각 timestep의 손실을 계산·누적해 Transformer를 학습

→ 내부적으로 총 4번의 확률 모델링이 일어남 (**Autoregressive Language Modeling**). 정답은 문장 자체를 한 칸 밀어서 자동으로 만들어지므로 **Self-Supervised Learning**임.

#### (2) Transformer-Decoder의 생성

- 생성형 언어 모델은 **앞의 내용을 바탕으로 뒤의 내용을 "그럴듯하게(Likelihood)" 완성**하는 데 최적화됨 (Sentence / Paragraph / Document Completion).
- LLM = 훈련된 데이터에 맞춰 문서의 전반부가 주어졌을 때 후반부를 그럴듯하게 완성해 주는 엔진.
- LLM = 아주 많은 텍스트로 학습되어 세상에 있을 법한 텍스트를 생성하는 **"자동 완성 기계"**.

#### (3) LLM의 핵심: Likelihood (그럴듯함) — 학습 데이터 = 입출력을 묶은 하나의 문서

**① Question & Answering**

- Q/A를 Q와 A가 있는 하나의 문서로 가정: **Document D = [Q;A]**
- LLM이 10억 개의 D로 학습 → Q/A용 문서를 완성하는 능력을 갖게 됨
- 사용: **LLM(Dₚ = Q) → Dₙ, Dₙ = A** (Dₚ: 문서 앞부분, Dₙ: 생성되는 뒷부분)
- 학습 시 생성한 Dₙ과 실제 A를 비교해 loss 계산 → backpropagation

**② Translation**

- Context(C), Source(S), Target(T)를 하나의 문서로 가정: **Document D = [C;S;T]**
  - C: "다음의 내용을 영어에서 한국어로 번역해줘."
  - S: "The weather is beautiful today."
  - T: "오늘 날씨가 아름답습니다."
- 사용: **LLM(Dₚ = C;S) → Dₙ, Dₙ = T**
- 핵심 관점: **번역기를 만든 것이 아니라, 번역 문서의 일부를 찢어서 입력으로 넣고 그 찢어진 부분을 자동 완성 기계가 채워준 것**임.

---

### 4.5 Decoder-Only LLM Pre-Training (GPT 계열)

#### Next Word Prediction (Autoregressive)

```
Token IDs → LLM → Logits(Score, 50,257개) → Softmax → Prob(50,257개) → 다음 토큰 선택
```

- 예: 입력 "<s> Q: 한국에 대해 설명해줘. A:"를 토큰 ID로 변환해 LLM에 입력.
- 출력 크기(어휘 수)가 **50,257**이면, 최대 50,257개의 Token ID를 다룰 수 있는 LLM이라는 뜻. 즉 **다음에 나올 수 있는 토큰 후보가 50,257개**이고, 각 후보마다 점수(logit)가 하나씩 나옴.
- Softmax로 logit을 모두 더하면 1이 되는 확률로 변환:

$$P_i = \frac{\exp(z_i)}{\sum_{j} \exp(z_j)}$$

> 읽는 법: i번째 토큰의 확률 = (i번째 점수의 지수) / (모든 점수 지수의 합)
> 예: 점수가 [2, 1, 0]이면 exp = [7.39, 2.72, 1] → 합 11.11 → 확률 [0.67, 0.24, 0.09]

- 가장 큰 확률 값의 Index(0, 1, …, 50,256)가 입력 문장 다음에 나타날 확률이 가장 높은 Token ID임 (슬라이드 예: 확률 0.10인 위치가 가장 크므로 그 위치의 Token ID가 다음 토큰으로 선택됨).

#### 다음 토큰 선택 방법 (Decoding)

| 방법 | 설명 |
|---|---|
| ① Greedy Search | 매 스텝 가장 확률 높은 토큰 하나만 선택 (항상 같은 문장) |
| ② Beam Search | 상위 k개 후보 문장을 동시에 유지하면서 전체 확률이 높은 문장 선택 |
| ③ Stochastic Sampling | 확률 분포에 따라 무작위로 샘플링 → **매번 다른 문장 생성 가능** |

#### Autoregressive 생성 과정

```
Time 1: LLM("Deep")                              = Learning
Time 2: LLM("Deep Learning")                     = is
Time 3: LLM("Deep Learning is")                  = very
Time 4: LLM("Deep Learning is very")             = powerful
Time 5: LLM("Deep Learning is very powerful")    = <EOS>
```

- **AutoRegressive**: 과거 데이터(이전 시점 값)를 이용해 미래 값을 예측하는 모델 또는 방식. 출력을 다시 입력에 붙여서 다음 토큰을 생성.
- **Causal Language Modeling(CLM)**: "The teacher teaches the student." 같은 원문에서 앞부분만 보고 다음 토큰을 예측하도록 학습 (Unidirectional context). 학습 데이터에서 정답이 자동 생성 → **Self-Supervised Learning**.

#### Masked Self-Attention (Decoder-Only의 핵심)

- 디코더는 생성 모델이므로 **아직 나오지 않은 뒤쪽 단어(정답)를 참조하면 안 됨**.
- 그래서 **이미 나온 앞쪽 토큰들끼리만 Attention을 계산**하도록 뒤쪽을 가림(mask) → Masked(Causal) Self-Attention, 단방향.
- 반면 Encoder-Only는 마스크된 빈칸을 채울 때 양쪽 단어를 모두 참조하므로 모든 토큰 간 Attention을 계산(양방향).

#### Attention의 메모리 부담

- Attention을 하려면 단어들 사이의 연관관계(score)를 전부 계산해야 함.
- 입력 토큰이 1,000개면 **1,000 × 1,000 score 행렬**을 만들어 계산해야 함 → 토큰 수의 제곱에 비례하는 계산·메모리 필요. 그래서 LLM에는 대용량 메모리(HBM 등)가 많이 필요함.

#### 학습 과정

- 예측 단어와 정답 단어를 비교해 loss를 계산하고 backpropagation으로 가중치 업데이트.
- 수백만 번 반복.

---

### 4.6 GPT (Generative Pre-trained Transformer, OpenAI)

- **Generative**: 한 토큰이 들어오면 다음에 올 적절한 토큰을 생성. 예: "오늘" → "날씨가"
- **Pre-trained**: 대규모 텍스트로 사전학습
- **Transformer**: Transformer의 **디코더** 블록을 여러 층 쌓은 구조

#### GPT-1 (OpenAI, 2018) — "Improving Language Understanding by Generative Pre-Training"

- Transformer decoder **12층**
- 각 layer는 **768차원** state (word embedding 차원)
- **12개 attention head**
- **3,072차원** position-wise feed-forward network
- 학습 방식
  1. **Self-Supervised Pre-training**: 7,000권의 책(BooksCorpus)으로 Next Word Prediction
  2. **Supervised Fine-Tuning**: 다양한 NLP Task별 학습 데이터로 Fine-Tuning → 당시 SOTA 달성
- Task별 Fine-Tuning 시 입력을 **하나의 토큰 시퀀스**로 만들어 넣음 (Start / Text / Delim / Extract 같은 특수 토큰으로 구분, 마지막에 Linear layer 붙임)
  - Classification: `Start, Text, Extract` → Transformer → Linear
  - Entailment: `Start, Premise, Delim, Hypothesis, Extract`
  - Similarity: 두 문장을 순서 바꿔 두 번 넣고 결과를 더함
  - Multiple Choice: `Context + Answer k` 각각 넣고 Linear 후 비교

**NLP Tasks 예시**

| 과제 | 벤치마크 | 예 |
|---|---|---|
| 감정 분석 | SST, IMDb, NSMC | "신만이 이 영화를 용서할 수 있다" → 부정 |
| 유사도 예측 | STS, MRPC, QQP, PAWS-X | 두 문장이 유사/비유사 |
| 자연어 추론 | SNLI, MNLI, XNLI, aNLI | 전제-가설 → 참/거짓/모름 |
| 언어적 용인 가능성 | CoLA | "그는 한 번도 프랑스에 갔다" → 불가능 |
| 기계 독해 | SQuAD, RACE, MS MARCO, KorQuAD | 지문 + 질문 → 답 |
| 의도 분류 | ATIS, SNIPS, AskUbuntu | "주변 맛집 알려줘" → 장소 검색 |

#### GPT 모델 크기 비교

| | GPT-1 | GPT-2 | GPT-3 | GPT-3.5 | GPT-4 |
|---|---|---|---|---|---|
| 파라미터 개수 | 1억 1,700만 | 15억 | 1,750억 | ? | 1조 8천억(추정) |
| 디코더 층 수 | 12 | 48 | 96 | ? | ? |
| 처리 가능한 토큰 수(문맥 길이) | 512 | 1,024 | 2,048 | ? | 128,000 |
| 은닉층 크기 | 768 | 1,600 | 12,288 | ? | ? |

- 표의 GPT-2 값(15억, 48층, 1,600)은 가장 큰 GPT-2(XL) 기준임. 아래 구조 그림의 GPT-2 Small은 12층, 768차원임.
- 디코더 층 수 = Self-Attention + Feed-Forward 블록을 몇 개 쌓았는가.
- 처리 가능한 토큰 수 = 한 번에 입력으로 넣을 수 있는 최대 문맥 길이(Context window).
- GPT-3: 96개 decoder layer, 각 layer마다 약 18억 개 파라미터, 3,000억 토큰으로 학습. 문장 하나에서 window를 밀어가며 많은 학습 예제를 만들어냄.

#### GPT 구조: 입력 임베딩에서 다음 토큰 예측까지 (GPT-2 Small 예시)

세 가지 크기는 서로 다른 개념임.

- **d_model = 768**: 토큰 벡터의 차원
- **L = 1,024**: 최대 문맥 길이
- **V = 50,257**: 토큰 사전(어휘) 크기

```
"The cat" → Tokenizer → [The][cat] → ID₁, ID₂
   ↓ 토큰 임베딩 조회  E : V × d = 50,257 × 768 (학습된 가중치)
   + 위치 임베딩       P : L × d = 1,024 × 768 (학습된 가중치)
   ↓
입력 표현 X : T × 768   (T = 현재 토큰 수, 예: 2)
   ↓
Decoder-only GPT (Transformer Block × 12)
   각 블록: LayerNorm → Causal Self-Attention → 잔차 덧셈 → LayerNorm → FFN → 잔차 덧셈
   (각 위치는 자신과 이전 토큰만 참고)
   ↓ 최종 LayerNorm
문맥 표현 H : T × 768   (입력과 행 개수 동일)
   ↓ 마지막 위치 벡터 h_T (768차원) 만 사용
LM Head : h_T · Eᵀ → logits 50,257개 → Softmax → 확률 (sat 0.60, is 0.25 …)
   ↓ 디코딩으로 다음 토큰 선택: "sat"
"The cat sat" → 문맥에 추가하고 반복
```

- 요약: **입력 T×d → 문맥 표현 T×d → 마지막 벡터 d → 어휘 점수 V → 다음 토큰**
- 들어간 토큰 개수만큼 벡터(문맥 표현)가 나오고, 그중 **마지막 하나만 골라** 출력층(Fully Connected, LM Head)에 연결해 다음 토큰을 예측함.
- GPT-2는 입력 임베딩 E와 출력 투영 Eᵀ의 가중치를 공유함.
- 문맥 길이 L에는 **프롬프트 + 지금까지 생성한 토큰이 함께** 들어감.

---

### 4.7 Encoder-Only LLM Pre-Training (BERT 계열)

#### Encoder-Only Language Model

- 텍스트를 **생성하기보다는 이해하고 표현**하는 데 초점을 둔 Transformer 모델.
- 입력 텍스트를 의미 있는 **벡터 표현(Embedding)** 으로 변환하는 것이 주목적. 이 Embedding이 입력 텍스트의 의미와 문맥을 담음.
- 사용 방법: 문장을 벡터로 만든 뒤, 그 벡터에 원하는 용도에 맞는 **Fully Connected layer를 붙여** 출력 뉴런 수를 정하고 분류·검색·이해 등 여러 용도로 사용함.

#### Masked Language Modeling (AutoEncoding)

- 입력 시퀀스의 토큰 일부를 무작위로 마스킹하고, 마스크된 토큰을 예측해 원래 문장을 복원하도록 학습 → **Denoising objective**라고도 함.
- 마스크를 채울 때 앞뒤 단어를 모두 참조 → 토큰의 앞 단어만이 아니라 **전체 문맥(양방향)** 을 이해하는 표현을 학습.

#### BERT (Bidirectional Encoder Representations from Transformers, Google, 2018)

- 대용량의 라벨 없는(unlabeled) 데이터로 언어 모델을 사전학습한 뒤, 특정 작업(문서 분류, 질의응답, 번역 등)을 위한 신경망을 추가하는 **전이 학습(Transfer Learning)** 방법.
- 사전학습 Task
  - **Task #1 Masked LM**: 가려진 단어 예측 (최종 hidden Tᵢ 사용)
  - **Task #2 Next Sentence Prediction(NSP)**: 문장 B가 문장 A 다음 문장인지 예측 (C 벡터 사용)
- **[CLS] 토큰**(Classification): 입력 맨 앞에 붙는 특수 토큰. Self-Attention으로 **모든 토큰의 정보를 보유**하게 되며, 그 출력 벡터 C(768차원)를 분류 등 다른 종류의 문제를 푸는 데 사용함.
  - 학습은 마스크 단어 맞추기로 하지만, 실제 활용은 [CLS] 벡터를 주로 씀.
  - 단, C는 NSP만으로 학습되었기 때문에 Fine-Tuning 없이는 의미 있는 문장 표현이 아님.
- BERT의 어휘(Vocabulary) 크기는 **30,522**.

---

### 4.8 Encoder-Decoder LLM Pre-Training (T5)

- **Span Corruption (Seq2Seq)**: 입력 문장에서 **연속된 토큰 구간(span)** 을 마스킹하고 이를 복원하도록 학습하는 사전학습 방식.
  - 마스킹된 구간은 고유한 **Sentinel token**(예: x)으로 대체됨. Sentinel token은 어휘에 추가된 특수 토큰으로, 실제 단어에는 대응하지 않음.
  - 디코더는 마스크된 토큰 시퀀스를 **auto-regressive하게 복원**. 출력은 Sentinel token 다음에 예측 토큰들이 오는 형태.
- **T5 (Text-to-Text Transfer Transformer, Google, 2020)**: 번역, 요약, 분류 등 모든 문제를 "텍스트 입력 → 텍스트 출력"으로 통일해서 처리.

| | Masked Language Model (BERT) | Span Corruption (T5) |
|---|---|---|
| 마스킹 단위 | 개별 토큰 | 연속된 토큰 구간(여러 단어) |
| 복원 주체 | 인코더 출력에서 바로 예측 | 디코더가 auto-regressive하게 생성 |

---

## 5. LLM의 한계와 실제 동작

### 5.1 Hallucination (환각)

- LLM의 학습은 **학습 데이터와 가장 비슷한 것을 만들어내도록** 하는 것임.
- 특정 답이 높은 확률로 나오는 이유는 학습 데이터에 그런 패턴이 많았기 때문이지, 사실이어서가 아님.
- LLM은 무조건 **확률 값으로 다음 토큰을 예측**하는 방식으로 동작하므로, 사실이 아니지만 그럴듯한 내용을 생성하는 **Hallucination이 생길 수밖에 없음**.

### 5.2 ChatGPT의 대화 기억과 토큰 증가

#### ① 대화는 어디에 저장되고 어떻게 전달되는가

```
사용자 → (현재 질문) → ChatGPT 서비스(문맥 구성) ⇄ 서비스 측 저장소(대화 기록, 메모리: 선호·배경 정보)
                         ↓ 지시문 + 과거 문맥 + 현재 질문
                        LLM → 새 답변
```

- LLM은 **사용자별 기억을 가중치에 매번 학습하는 것이 아님**.
- LLM은 질문이 들어오면 그걸 바탕으로 다음 단어를 예측하는 기계일 뿐이므로, **대화 히스토리를 매 요청마다 입력으로 다시 넣어줘야** 이전 대화를 "기억"하는 것처럼 동작함.
- 대화 기록은 서비스 측 저장소(또는 프롬프트)에 저장되고, 서비스가 필요한 내용을 골라 문맥을 구성함. **저장된 전체 기록 ≠ 이번 모델 입력**.

#### ② 전체 대화를 매번 넣으면 입력 토큰이 증가한다

질문 100토큰, 답변 200토큰이라고 가정 (지시문 등 제외):

| 요청 | 입력 구성 | 입력 토큰 |
|---|---|---|
| 1번째 | Q1 | 100 |
| 2번째 | Q1 + A1 + Q2 | 400 |
| 3번째 | Q1 + A1 + Q2 + A2 + Q3 | 700 |
| 4번째 | Q1 + A1 + Q2 + A2 + Q3 + A3 + Q4 | 1,000 |

$$I_n = 100 + 300(n-1)$$

> 읽는 법: n번째 요청의 입력 토큰 = 이번 질문 100 + 이전 (질문+답변) 300씩 (n−1)번
> 예: n = 4 → 100 + 300×3 = 1,000

- **이전 출력(답변)도 다음 요청에서는 입력 토큰**이 됨.
- 전체 기록을 유지하면 요청당 입력은 **O(n)**, 누적 입력은 **O(n²)** 으로 증가 → 대화가 길어질수록 비용·계산량 급증. 그래서 토큰을 길게 받는 것이 무조건 좋은 것이 아님.

#### ③ 긴 대화의 입력과 계산 부담을 줄이는 방법

| 방법 | 내용 | 효과 / 한계 |
|---|---|---|
| 요약·압축 | 오래된 대화를 핵심 문맥으로 요약 | 입력 토큰 감소 |
| 선택·최근 문맥 | 관련 기록과 최근 대화 중심으로 넣음 | 입력 토큰 감소, 세부 정보 손실 가능 |
| 프롬프트 캐싱 | 동일한 입력 앞부분의 계산 결과 재사용 | 계산 시간·비용 절감, 문맥 길이 자체는 줄지 않음 |

### 5.3 대화가 문맥 한도를 넘으면?

- 문제: 한 번에 읽을 수 있는 토큰 수는 유한함 (예: GPT-2 문맥 한도 1,024토큰).
- **입력 문맥 + 생성할 답변 ≤ 모델이 지원하는 문맥 한도** → 답변을 위한 공간도 남겨야 함.
- 전체 기록은 외부에 저장하고, 현재 필요한 내용을 골라 LLM에 입력함.

| 방법 | 내용 | 장점 | 한계 |
|---|---|---|---|
| ① 최근 대화 유지 (Sliding Window) | 최근 몇 개 대화만 선택, 오래된 메시지는 제외 | 간단 | 오래된 정보 누락 |
| ② 과거 대화 요약 (Summarization) | 요약 + 최근 대화 + 현재 질문 | 흐름 유지 | 세부 내용 손실 |
| ③ 필요한 기록 검색 (Retrieval / RAG) | 전체 대화·문서 저장소에서 현재 질문과 관련된 기록만 검색 | 과거 정보 재활용 | 검색 누락 가능 |

- 실제로는 조합해서 사용. Prompt Stack 구성 예: **시스템 지시 → 관련 기억·검색 결과·요약 → 최근 대화 → 현재 질문** → LLM이 제한된 문맥으로 추론 → 답변.
- 긴 문맥 모델을 써도 입력 한도와 처리 비용은 고려해야 함.
- **핵심: 대화 기록의 저장과 LLM이 지금 읽는 문맥은 다르다.** 기본 추론에서 모델 가중치는 그대로이며, 요약·검색이 원문 전체의 완전한 기억을 보장하지 않음.

---

## 6. 핵심 정리

1. 언어 모델 = 단어 시퀀스에 확률을 할당하는 모델, P(wₜ₊₁ | w₁…wₜ) 계산.
2. 역사: Rule-based → N-gram → RNN → RNN+Attention → Transformer → BERT/GPT → LLM.
3. RNN의 한계(장기 의존성, 단방향) → Attention → Transformer(병렬 처리, Self-Attention).
4. LLM 기준: ① 개인이 훈련 불가한 크기 ② 개인이 접근 불가한 데이터 ③ 추론 능력(Few-shot).
5. Base / Instruction-tuned / Chat-tuned LLM 모두 공통 원리는 다음 토큰 예측.
6. 사전학습: Decoder-Only = Next Word Prediction(Masked Self-Attention, 단방향), Encoder-Only = MLM(양방향, 문장 Embedding), Encoder-Decoder = Span Corruption(T5).
7. LLM = 문서의 앞부분(Dₚ)을 주면 뒷부분(Dₙ)을 그럴듯하게 완성하는 자동 완성 기계. QA는 D=[Q;A], 번역은 D=[C;S;T].
8. 출력 크기 50,257 = 다음 토큰 후보 수. Logit → Softmax → Greedy / Beam / Sampling.
9. GPT-1/2/3: 층 12/48/96, 문맥 512/1,024/2,048, 은닉 768/1,600/12,288, 파라미터 1.17억/15억/1,750억.
10. Hallucination은 확률 기반 예측 구조상 피할 수 없음.
11. LLM은 대화를 기억하지 않음 → 매번 히스토리를 입력으로 넣음 → 입력 토큰 O(n), 누적 O(n²) 증가 → 요약·최근 문맥·검색(RAG)·캐싱으로 대응.

---

## 7. 자가 점검 체크리스트

- [ ] 언어 모델의 정의를 조건부 확률 수식으로 쓸 수 있는가?
- [ ] Rule-based, N-gram, RNN, RNN+Attention, Transformer의 차이와 각각의 한계를 설명할 수 있는가?
- [ ] N-gram의 세 가지 단점(데이터 희소성, 문맥 한계, 계산 복잡도)을 말할 수 있는가?
- [ ] RNN의 장기 의존성 문제와 Attention이 이를 해결하는 방식(softmax 가중합 → context vector)을 설명할 수 있는가?
- [ ] RNN Encoder(Sequential)와 Transformer Encoder(Parallel)의 차이를 말할 수 있는가?
- [ ] LLM의 세 가지 기준(모델 크기, 데이터 접근성, 추론 능력)을 말할 수 있는가?
- [ ] LLM 이전 AI와 LLM 기반 AI의 감성 분류 과정 차이를 설명할 수 있는가?
- [ ] Base / Instruction-tuned / Chat-tuned LLM의 차이와 공통 원리를 말할 수 있는가?
- [ ] BERT와 GPT의 구조·사전학습 방법·방향성·용도 차이를 표로 정리할 수 있는가?
- [ ] Masked Self-Attention이 왜 디코더에서 필요한지 설명할 수 있는가?
- [ ] Decoder 학습에서 `<s>, A, B, C` 입력과 `A, B, C` 정답이 어떻게 대응되는지 설명할 수 있는가?
- [ ] QA를 D=[Q;A], 번역을 D=[C;S;T]로 보는 관점을 설명할 수 있는가?
- [ ] 출력 크기 50,257의 의미와 Logit → Softmax → 토큰 선택 과정을 설명할 수 있는가?
- [ ] Greedy Search, Beam Search, Stochastic Sampling의 차이를 말할 수 있는가?
- [ ] GPT 구조에서 d_model, L, V가 각각 무엇인지 구분할 수 있는가?
- [ ] GPT-1/2/3의 층 수와 문맥 길이를 기억하는가?
- [ ] BERT의 [CLS] 토큰 역할과 MLM / NSP를 설명할 수 있는가?
- [ ] Span Corruption과 Masked LM의 차이를 말할 수 있는가?
- [ ] Hallucination이 왜 생기는지 설명할 수 있는가?
- [ ] 대화가 길어질수록 입력 토큰이 늘어나는 이유와 Iₙ = 100 + 300(n−1) 예시를 계산할 수 있는가?
- [ ] 문맥 한도를 넘는 대화를 처리하는 세 가지 방법(Sliding Window, Summarization, Retrieval)의 장단점을 말할 수 있는가?
