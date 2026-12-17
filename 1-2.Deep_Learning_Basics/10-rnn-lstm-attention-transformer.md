# 딥러닝기초 10주차: RNN · LSTM · Attention · Transformer

> 강의자료: Lecture 10 *Recurrent Neural Network & LSTM, Attention & Transformer*
> 강의일: 2026.11.09 (월)

## 0. 이번 주 흐름 한눈에 보기

| 순서 | 주제 | 핵심 한 줄 |
|---|---|---|
| 1 | Word Embedding | 단어를 의미가 담긴 벡터로 바꿔야 NN에 넣을 수 있음 |
| 2 | RNN | 자기 자신으로 되돌아오는 연결로 sequence를 누적 처리 |
| 3 | RNN의 문제 | 긴 sequence에서 앞쪽 정보가 희미해짐 (Long-Term Dependency) |
| 4 | LSTM / GRU | gate로 정보 유지·삭제를 조절해서 장기 의존성 완화 |
| 5 | Seq2Seq | Encoder가 입력을 context vector로 압축 → Decoder가 autoregressive하게 출력 |
| 6 | Attention | 하나의 context vector 대신, 매 디코딩 step마다 인코더 상태 전체를 가중합해서 참조 |
| 7 | Transformer | RNN 없이 Attention만으로 Encoder-Decoder 구성 (2017, Google) |
| 8 | ViT | Transformer를 이미지에 적용 (2020, Google) |

- CNN이 이미지(픽셀 RGB 값)를 처리하기 위한 네트워크였다면, 이번 주는 **순서(sequence)가 중요한 데이터**(텍스트, 음성, 시계열)를 처리하는 네트워크를 다룸
- 이미지에서는 뉴런 입력이 픽셀 RGB 값이었다면, 텍스트에서는 **단어를 나타내는 벡터들의 sequence**가 입력이 됨

---

## 1. 단어 표현 (Word Embedding)

**임베딩(embedding)**: 특정 데이터 유형(단어, 문장 등)의 **벡터 표현**. 복잡한 구조를 숫자 벡터로 바꿔서 기계가 데이터를 이해·처리할 수 있게 만드는 역할임.

### 1.1 One-hot Encoding

- 단어 집합(vocabulary) 크기를 벡터 차원으로 하고, 표현하려는 단어의 인덱스만 1, 나머지는 0으로 둔 벡터
- 예: vocabulary = {I, am, student} → I = [1,0,0], am = [0,1,0], student = [0,0,1]
- 단점
  - **차원의 저주**: vocabulary 크기(서로 다른 총 단어 수)만큼의 차원이 필요 → 단어가 5만 개면 5만 차원
  - **유사성 표현 불가**: 모든 one-hot 벡터는 서로 직교(내적 = 0)라서 "dog"와 "puppy"가 "dog"와 "tree"보다 가깝다는 걸 표현할 수 없음
- 대안: 단어의 의미를 다차원 공간에 분산시켜 표현하는 **분산 표현(distributed representation)**
  - 분산 표현으로 단어 간 의미적 유사성을 벡터화하는 작업 = **워드 임베딩(word embedding)**
  - 그 결과 벡터 = **임베딩 벡터(embedding vector)**

### 1.2 Word2Vec

- 각 단어를 특정 차원(보통 8~1024차원)의 실수 벡터로 표현하는 방법
- **핵심 가정: 비슷한 문맥(context)에 등장하는 단어는 비슷한 의미를 가진다** (분포 가설)
  - 같은 문장에서 가까이 나타나는 단어들은 의미가 유사할 것이라고 보고, 유사도가 크도록 벡터를 학습
  - 단어 벡터는 랜덤하게 정하는 게 아니라 **NN 학습으로 결정**됨 (주변 단어 예측 같은 과제로 학습)
- 결과: 의미가 비슷한 단어는 좌표 공간에서 가까운 점으로 mapping됨
  - "dog" ↔ "puppy": 가까움 / "dog" ↔ "tree": 멂
  - 거리 계산(Euclidean, Cosine) 가능 → 가까우면 유사한 단어
- 분산 표현을 쓰는 이유
  1. 단어들 사이의 distance 계산 가능
  2. one-hot vector의 차원의 저주 방지
- 예시: 영화 "암살"·"베테랑" 리뷰 문장 38,879건을 Word2Vec으로 학습해서 2차원으로 투영하면 배우 이름(황정민, 오달수 등)처럼 비슷한 의미의 단어들이 비슷한 위치에 모임
- 실제 사용 방식: 대량의 텍스트로 임베딩을 **미리 학습해서 사전(dictionary)처럼 만들어 두고**, 문장이 들어오면 각 단어를 해당 임베딩 벡터로 바꿔서 NN의 입력으로 줌

### 1.3 LLM의 토큰 임베딩 크기 (참고)

| 모델 | 토큰 임베딩 차원 (d) | Dictionary 크기 (V) | 비고 |
|---|---|---|---|
| GPT-2 | 768 / 1,024 / 1,280 / 1,600 | 50,257 | 모델 크기에 따라 증가 |
| GPT-3 | 12,288 (175B 모델) | 50,257 | r50k_base 토크나이저 |
| GPT-4 | 비공개 | 약 10만 | cl100k_base |
| GPT-5 | 비공개 | 약 20만 | o200k_base |

- V = 50,257이면 다음 토큰 예측 시 출력층 뉴런이 50,257개 → 그중 하나를 고르는 분류 문제가 됨

### 1.4 (연결) Self-Supervised Learning

- LLM(트랜스포머) 학습: 엄청난 양의 문장을 가져와서 **다음 단어가 뭔지 예측**하게 함
- 정답(다음 단어)은 원래 문장에 이미 있으므로 사람이 라벨링할 필요가 없음 → 데이터에서 정답을 자동으로 만들어 학습 = **Self-Supervised Learning**
- 자세한 내용은 다음 주(LLM)에서 다룸

---

## 2. Recurrent Neural Network (RNN)

### 2.1 입력·출력 형태에 따른 분류

| 유형 | 입력 | 출력 | 예 |
|---|---|---|---|
| One to One | 고정 크기 벡터 (이미지) | 고정 크기 벡터 (class score) | 일반 NN (Vanilla) |
| One to Many | 고정 크기 벡터 (이미지) | 가변 길이 단어 sequence | Image Captioning |
| Many to One | 단어 sequence (가변 길이) | 고정 크기 벡터 (감성 점수) | Sentiment Classification |
| Many to Many | 단어 sequence | 단어 sequence | 기계 번역 |
| Many to Many (동기) | 이미지 sequence | 프레임별 activity sequence | 프레임 단위 Video Classification |

### 2.2 구조

- 일반 Deep Feedforward NN: dense layer를 많이 쌓아서 한 방향으로 계산
- RNN: **자기 자신으로 다시 입력이 들어오는(recurrent) 연결**을 가짐 → 보려는 time step만큼 hidden state를 누적해서 계산
  - 일반 NN은 뉴런이 값을 다음 레이어로 넘기기만 하지만, RNN 뉴런은 입력이 들어올 때마다 **자기 이전 값(h)을 같이 써서** 값을 계속 갱신함
  - hidden state h에 과거 정보가 계속 누적됨 → 이를 **메모리 셀(memory cell)** 이라고도 부름

**수식 (Vanilla RNN)**

$$h_t = f_W(h_{t-1}, x_t)$$
$$h_t = \tanh(W_{hh}h_{t-1} + W_{xh}x_t)$$
$$y_t = W_{hy}h_t$$

- $x_t$: t 시점 입력 / $h_{t-1}$: 직전 hidden state / $h_t$: 현재 hidden state / $y_t$: 출력
- $W_{xh}$: 입력→hidden, $W_{hh}$: hidden→hidden(순환), $W_{hy}$: hidden→출력
- $f_W$를 NN으로 구현한 것이고, hidden 뉴런들은 서로 **fully connected** 되어 있음
- **모든 time step에서 같은 W를 재사용(weight sharing)** → sequence 길이가 길어져도 파라미터 수는 그대로
- 시간 축으로 펼치면(unfold) 같은 W를 쓰는 아주 깊은 네트워크처럼 보임 → 학습은 BPTT(Backpropagation Through Time)

> 파라미터 수 예: 입력 차원 D, hidden 차원 H이면 hidden 한 뉴런에 연결된 weight는 D(입력) + H(이전 hidden)개 (+bias). 전체로는 $W_{xh}$: H×D, $W_{hh}$: H×H.

### 2.3 예제: Character-level Language Model

- vocabulary = {h, e, l, o}, 학습 문자열 "hello"
- 각 문자를 one-hot(4차원)으로 넣고, 매 step마다 **다음 문자**를 예측 (h→e, e→l, l→l, l→o)
- 출력층은 softmax로 4개 문자 각각의 확률을 냄 → 정답과의 loss로 학습
- 알파벳이 랜덤하게 나오는 게 아니라 순서(패턴)가 있으므로 그 순서를 학습하는 것임

**학습 단계: Teacher Forcing**
- "h"를 넣었는데 모델이 "o"를 출력했더라도, 다음 step 입력으로는 모델 출력이 아닌 **정답(target)인 "e"** 를 넣어서 학습
- 이전 step의 모델 출력 대신 ground truth를 입력으로 쓰는 RNN 학습 전략 → 학습 초기 오류가 누적되는 걸 막고 학습이 빨라짐

**추론(생성) 단계: Autoregression**
- 출력된 문자를 **다시 다음 step 입력으로** 넣어서 다음 문자를 생성하는 걸 반복
- softmax 출력 확률로 **sampling**하므로 같은 입력이어도 다른 결과가 나올 수 있음

**학습 결과 예** (Karpathy, *The Unreasonable Effectiveness of RNNs*)
- 셰익스피어 소네트 154편 → 셰익스피어풍 텍스트 생성
- 논문(LaTeX) → 그럴듯한 수식·논문 형식 생성
- Linux Kernel 소스 → 문법이 그럴듯한 C 코드 생성
- 음악(Bach 스타일 화성, DeepBach)도 같은 방식으로 생성 가능

### 2.4 Regression vs Autoregression

- **Regression(회귀)**: 입력 변수로 연속적인 출력값을 예측
- **Autoregression(자기회귀)**: **자기 자신의 과거 값들**을 이용해서 다음 값을 만들어냄
  - 출력을 내보낸 뒤 그 출력을 다시 입력으로 넣어 다음 출력을 만들고, 또 넣고… 반복
  - RNN 생성, Seq2Seq 디코더, GPT 모두 이 방식으로 sequence를 생성함

### 2.5 Deep RNN

- hidden layer를 여러 층 쌓은 RNN (예: 3 hidden layers). 아래층의 $h_t$가 위층의 입력이 됨

### 2.6 RNN의 문제점: Long-Term Dependency (장기 의존성)

- $h_t$는 $h_{t-1}$을 입력으로 받으므로 이론적으로는 **이전 모든 time step 입력의 함수**임
- 하지만 실제로는 sequence가 길어질수록 앞쪽 time step(t=0, 1…)의 영향이 사라짐 = **장기 의존성 문제**
  - 원인 1 (순전파): 입력이 RNN cell을 거칠 때마다 tanh 등 연산으로 변환되면서 일부 정보가 매 step 사라짐
  - 원인 2 (역전파, BPTT): 같은 W와 활성화 함수 미분값이 계속 곱해지면서 gradient가 **소실(vanishing)** 되거나 **폭주(exploding)** 함
    - 예: 0.5를 10번 곱하면 0.5¹⁰ ≈ 0.001 → 앞쪽 step까지 학습 신호가 거의 안 감
- 예시
  - 짧은 의존성: "나는 프랑스에서 자랐다. 그래서 나는 [프랑스어]를 한다." → 쉬움
  - 긴 의존성: "나는 프랑스에서 자랐다. [중간에 긴 이야기…] 그래서 나는 [프랑스어]를 한다." → 단서가 너무 멀어서 어려움
- 해결 방향: **LSTM, GRU** (gate 구조), 그리고 이후 **Attention**

---

## 3. LSTM / GRU

### 3.1 LSTM (Long Short-Term Memory)

- 아이디어: **cell 구조를 바꿔서** 정보를 얼마나 유지·삭제·추가할지를 **gate**로 조절
- hidden state $h_t$ 외에 장기 기억용 **cell state $c_t$** 를 따로 둠

**4개의 gate** (값은 sigmoid로 0~1, 1이면 통과, 0이면 차단)

| Gate | 이름 | 역할 |
|---|---|---|
| f | Forget gate | 이전 cell 정보를 얼마나 **지울지** |
| i | Input gate | 새 정보를 cell에 얼마나 **쓸지** |
| g | Gate gate (candidate) | cell에 쓸 **후보 값** (tanh, -1~1) |
| o | Output gate | cell 정보를 얼마나 **밖(h)으로 내보낼지** |

**수식**

$$\begin{pmatrix} i \\ f \\ o \\ g \end{pmatrix} = \begin{pmatrix} \sigma \\ \sigma \\ \sigma \\ \tanh \end{pmatrix} W \begin{pmatrix} h_{t-1} \\ x_t \end{pmatrix}$$

$$c_t = f \odot c_{t-1} + i \odot g$$
$$h_t = o \odot \tanh(c_t)$$

- $\odot$: element-wise 곱
- W 크기: 4h × 2h (hidden 크기 h, 입력도 h라고 할 때 [h_{t-1}; x_t]가 2h, 출력이 gate 4개분 4h)
- **왜 장기 의존성이 완화되나?**
  - $c_{t-1} \to c_t$ 경로는 **행렬 곱 없이 f와의 element-wise 곱과 덧셈만** 있음
  - 그래서 역전파 시 $c_t$에서 $c_{t-1}$로 가는 gradient가 W에 반복해서 곱해지지 않음 → gradient가 잘 안 사라지는 "고속도로" 역할
  - forget gate가 1에 가까우면 정보가 오래 유지됨

### 3.2 GRU (Gated Recurrent Unit)

- LSTM을 단순화한 구조. cell state 없이 **hidden state $h_t$ 하나만** 사용, gate는 2개

| Gate | 역할 |
|---|---|
| r (Reset gate) | 과거 정보를 얼마나 잊고 새 후보를 만들지 |
| z (Update gate) | 이전 상태와 새 후보를 어떤 비율로 섞을지 |

$$\tilde{h}_t = \tanh(W_h x_t + W_h' (r_t \odot h_{t-1}) + b)$$
$$h_t = (1 - z_t) \odot h_{t-1} + z_t \odot \tilde{h}_t$$

- 파라미터가 LSTM보다 적어서 빠르고, 성능은 비슷한 경우가 많음

| 비교 | LSTM | GRU |
|---|---|---|
| 상태 | $c_t$, $h_t$ | $h_t$ |
| gate 수 | 3 (+후보 g) | 2 |
| 특징 | 별도의 cell 경로로 장기 정보 보존 | 하나의 상태에서 과거 유지·새 정보 반영 비율을 조절 |

- 핵심: LSTM·GRU 모두 gate로 정보 흐름을 조절해서 **필요한 단서는 오래 유지하고 불필요한 정보는 줄임** → RNN의 장기 의존성 문제 완화

---

## 4. Sequence-to-Sequence (Seq2Seq)

### 4.1 개념

- **입력 sequence를 받아 다른 도메인의 sequence를 출력**하는 모델
- 입력과 출력의 **길이가 달라도 됨** (예: 3개 입력 → 4개 출력)
- 응용
  - 기계 번역: 입력 문장 → 번역 문장 (한국어 → 영어)
  - 챗봇: 질문 → 대답
  - 문서 요약(Text Summarization): 긴 문장 → 짧은 요약
  - STT(Speech to Text): 음성 프레임 → 문자

### 4.2 Encoder-Decoder 구조 (LSTM 기반, NIPS 2014)

1. **Encoder**: 입력 sequence를 순서대로 읽으면서 RNN/LSTM이 recurrent하게 돌아감 → **마지막 hidden state를 context vector c**로 사용 (입력 전체를 하나의 고정 길이 벡터로 압축)
2. **Decoder**: context vector를 초기 상태로 받아 `<BOS>`(시작 토큰)부터 시작해 **autoregressive하게** 한 단어씩 출력, `<EOS>`(끝 토큰)가 나오면 종료

예: "나는 학생이다" → Encoder → c → Decoder: `<BOS>` → I → am → a → student → `<EOS>`

- Encoder와 Decoder의 weight는 하나의 task(예: 독일어→영어 번역)로 함께(jointly) 학습됨
- 학습 시에는 Teacher Forcing(정답 토큰을 디코더 입력으로), 추론 시에는 이전에 생성한 토큰을 입력으로 사용

### 4.3 한계: 정보 병목 (Bottleneck)

- 긴 입력 sequence 전체를 **하나의 고정 길이 context vector에 압축** → 정보 손실
  - 특히 **처음에 입력된(앞쪽) 정보**가 계속 덮어써지면서 희미해짐 (예: 단어 100개가 들어오면 앞쪽 단어 정보는 거의 남지 않음)
- Decoder는 매 step (이전 step 출력 + context vector)로 출력하는데, **항상 같은 context vector**를 씀
- 아이디어: **매 디코딩 step마다 다른(학습에 의해 유용하다고 판단되는) context vector를 만들어 참조하자** → Attention (2015)

> 발전 흐름: RNN(1986) → LSTM(1997) → Seq2Seq(NIPS 2014, 고정 context vector) → Attention(ICLR 2015) → Transformer(NIPS 2017) → GPT-1(2018), BERT(NAACL 2019) → GPT-3(2020)
> Seq2Seq 모델이 Generative Model(LLM)로 발전함

---

## 5. Attention

### 5.1 기본 아이디어

- **출력되는 어떤 단어는 입력된 특정 단어와 밀접한 관계가 있다**
  - 예: "I am a student → 나는 학생이다"에서 "학생"을 출력할 때는 "student"를 가장 많이 봐야 함
- 기본 Seq2Seq: 모든 입력 정보가 equally 들어 있는 마지막 context 하나만 이용
- Seq2Seq + Attention: 디코더가 어떤 단어를 출력할 때 **관련 있는 단어를 인코딩할 때의 인코더 상태가 더 많이 반영된 새로운 context**를 매 step 만들어서 이용
- 정리: **디코더의 매 time step마다 인코더의 전체 입력(모든 hidden state)을 다시 참고**하되, 모두 동일하게 보지 않고 **지금 시점에 관련 있는 단어에 더 집중**함. 어디에 집중할지는 **학습**으로 결정됨
- Attention은 encoder와 decoder 사이의 인터페이스로, 디코더에게 **인코더의 모든 hidden state 정보**를 제공함

### 5.2 동작 순서 (time step t)

1. **Score 계산**: 현재 디코더 상태 $s_{t-1}$과 인코더 각 hidden state $h_1 … h_N$을 비교해서 관련도(alignment score) 계산
   $$e_{ti} = \text{score}(s_{t-1}, h_i)$$
2. **Softmax**: score를 확률(가중치, 합 = 1)로 변환
   $$\alpha_{ti} = \text{softmax}_i(e_{ti})$$
3. **가중합(Weighted Sum)**: 인코더 상태에 가중치를 곱해 더함 → 이번 step 전용 context vector
   $$c_t = \sum_i \alpha_{ti} h_i$$
4. **Decoding**: $c_t$와 디코더 상태(이전 출력 포함)로 다음 단어 예측
5. 다음 step에서 디코더 상태가 바뀌면 1~4를 다시 수행 → **출력 단어마다 attention 가중치와 context vector가 달라짐**

**숫자 예시** ("학생"을 생성하는 순간)

| 인코더 상태 | I ($h_1$) | am ($h_2$) | a ($h_3$) | student ($h_4$) |
|---|---|---|---|---|
| attention 가중치 α | 0.05 | 0.10 | 0.05 | **0.80** |

$$c = 0.05h_1 + 0.10h_2 + 0.05h_3 + 0.80h_4$$

→ "student" 정보가 80% 반영된 context로 "학생"을 출력함. Attention은 한 단어만 고르는 게 아니라 **여러 입력을 서로 다른 비율로 참조**하는 것임.

### 5.3 Attention Map

- 영어→불어 번역 결과에서 각 출력 단어가 어떤 입력 단어에 attention했는지 가중치를 행렬로 그린 것
- 이 대응 관계는 사람이 정답으로 알려주는(supervised) 게 아니라 **학습(learning)** 됨
  - 어떻게? 학습 데이터에 있는 **입력과 출력 사이의 mapping 관계**를 이용 → 번역 loss를 줄이는 방향으로 score를 내는 파라미터가 학습됨
- 즉 **score 값을 만들어내는 방법 자체를 학습**으로 알게 하는 것이 기본 생각임

### 5.4 Alignment Score 구하는 방법

| 방법 | 계산 |
|---|---|
| Additive / Concat (Bahdanau) | $v^T \tanh(W[s; h])$ – 작은 NN으로 계산 |
| Dot product | $s^T h$ |
| Scaled dot product | $\dfrac{s^T h}{\sqrt{d}}$ (Transformer에서 사용) |
| General (Luong) | $s^T W h$ – 인코더 상태를 learnable parameter W로 변환한 뒤 디코더 상태와 dot-product |
| Location-based | 디코더 상태만으로 가중치 계산 |
| Cosine similarity | 두 벡터의 cosine 유사도 |

### 5.5 Attention에서 학습되는 것

- 학습 파라미터: 입력 임베딩, Encoder weight, $W_Q$, $W_K$, $W_V$, 출력 투영 $W_O$ 등
- 학습 파라미터가 **아닌** 것: 0.05·0.10·0.80 같은 **attention 가중치 자체** → 입력마다 매번 계산되는 값임
- 학습: 번역 정답과 비교한 loss를 역전파해서 모델 가중치 업데이트 / 추론: 가중치는 고정, attention 비율은 입력·문맥마다 다시 계산

### 5.6 Attention의 효과

- 입력의 여러 위치 정보를 보존 (하나의 벡터로 압축하지 않음)
- 먼 입력 상태에도 직접 접근하는 경로 제공 → 장기 의존성 완화
- 입력과 출력의 대응 관계(정렬, alignment)를 학습
- Encoder-Decoder Attention(Cross-Attention)의 개념 → Self-Attention으로 확장됨

---

## 6. Transformer (2017, Google, "Attention Is All You Need")

### 6.1 개념

- **RNN(순환) 없이 Attention만으로** Encoder-Decoder를 구성한 모델
- 구조: **Encoder + Decoder + (Multi-Head) (Self / Cross) Attention**
- RNN처럼 토큰을 하나씩 순서대로 처리하지 않고, **모든 토큰을 동시에(병렬로)** 처리 → 학습이 빠르고 긴 거리 관계도 바로 계산
- 이름 그대로 입력 sequence를 다른 표현(sequence)으로 **변환(transform)** 시키는 모델이며, 출력 sequence는 Decoder가 **autoregressive**하게 생성

### 6.2 전체 구조

```
[입력: I am a student]
   → Token Embedding + Positional Encoding
   → Encoder × N  ( Multi-Head Self-Attention → Add & Norm → Position-wise FFN → Add & Norm )
   → 인코더 출력 H (각 위치의 문맥 표현)  ──(K, V로 전달)──┐
                                                         ↓
[이전 출력: <BOS> 나는 ...]                              ↓
   → Token Embedding + Positional Encoding               ↓
   → Decoder × N  ( Masked Multi-Head Self-Attention → Add & Norm
                    → Encoder-Decoder (Cross) Attention → Add & Norm
                    → Position-wise FFN → Add & Norm )
   → Linear → Softmax → 다음 토큰 확률
```

- **Add & Norm** = 잔차 연결(Residual connection, 이전 입력을 더함) + Layer Normalization
- **Position-wise FFN**: 각 토큰 위치마다 같은 FC 네트워크 적용, $\text{FFN}(x) = \text{ReLU}(xW_1 + b_1)W_2 + b_2$
- 원 논문 기준 N = 6, $d_{model}$ = 512
- 인코더는 attention한 결과를 또 attention하는 블록을 N번 반복해서 만든 문맥 표현을 디코더에 넘겨줌
- 디코더도 블록을 N번 반복한 뒤 Linear + Softmax로 각 단어의 확률값을 냄

### 6.3 Encoder

- 입력의 각 토큰을 **문맥이 반영된 벡터**로 변환 (같은 크기의 데이터로 transform: X → Z)
- Self-Attention: 같은 입력 X에서 Q, K, V를 만들어 입력 토큰끼리의 관계를 계산 → 모든 위치를 동시에 참고 (마스크 없음)
- 인코더 출력 H는 디코더 Cross-Attention의 **K, V**로 사용됨
- 핵심: 토큰을 순환 처리하지 않고 Attention으로 입력 위치 간 관계를 계산

### 6.4 Decoder

1. **Masked Self-Attention**: 지금까지 생성된 토큰끼리만 attention. **미래 토큰은 보지 않도록 마스킹**(score에 -∞ 더해서 softmax 후 0)
   - 생성 모델이라 아직 생성되지 않은 뒤쪽 단어(정답)를 참조하면 안 되기 때문
2. **Cross-Attention (Encoder-Decoder Attention)**: Q = 디코더 상태, K·V = 인코더 출력 H → 영어 입력에서 필요한 정보를 가져옴
3. FFN → Linear + Softmax → 다음 토큰 확률

- 학습: 정답 문장을 한 칸 밀어서 입력(`<BOS> 나는 학생 이다`)하고 각 위치의 다음 토큰(`나는 학생 이다 <EOS>`)을 동시에 예측 (Teacher Forcing + 마스크 덕분에 병렬 학습 가능)
- 추론: 생성한 토큰을 하나씩 추가하며 반복 (autoregressive)

### 6.5 수행 예제: I am a student → 나는 학생이다

1. 영어 문장을 Encoder × N으로 인코딩 → $H_1 … H_4$ (한 번만 계산해서 매 step 재사용)
2. Step 1: 디코더 입력 `<BOS>` → "나는"
3. Step 2: `<BOS> 나는` → "학생"
4. Step 3: `<BOS> 나는 학생` → "이다"
5. Step 4: `<BOS> 나는 학생 이다` → `<EOS>` (종료)
- 매 step마다 Cross-Attention이 인코더의 K, V를 참조함 (예: "학생" 생성 시 "student"에 높은 가중치)

### 6.6 Self-Attention vs Cross-Attention

| | Self-Attention | Cross-Attention (Encoder-Decoder Attention) |
|---|---|---|
| 의미 | 같은 sequence 내부의 관계 계산 | 서로 다른 두 sequence의 관계 계산 |
| Q | 자기 자신(X) | 디코더 상태 |
| K, V | 자기 자신(X) | 인코더 출력 |
| 사용 위치 | 인코더 Self-Attn, 디코더 Masked Self-Attn | 디코더 중간 층 |

- 계산 원리는 같음: $\text{Attention}(Q,K,V) = \text{softmax}\left(\dfrac{QK^T}{\sqrt{d_k}}\right)V$
- 차이는 **Q·K·V가 어디서 오느냐**뿐임

### 6.7 Seq2Seq 방식 3가지 비교

| 방식 | 디코더가 참조하는 정보 | 처리 방식 |
|---|---|---|
| ① RNN Encoder-Decoder | 마지막 hidden state 하나 (고정 context) | 순차 |
| ② RNN Encoder-Decoder + Attention | 매 step 인코더 hidden state 전체의 가중합 | 순차 |
| ③ Transformer | Self-Attention + Cross-Attention | 병렬 (생성은 autoregressive) |

- 예: 입력 "How are you doing?" → 출력 "I am good"을 Self-Attention + Cross-Attention으로 next word prediction

### 6.8 Transformer에서 실제로 학습되는 것

- 토큰 임베딩 테이블, $W_Q, W_K, W_V, W_O$, FFN의 $W_1, b_1, W_2, b_2$, LayerNorm의 γ·β, 출력 Linear $W_{vocab}$, $b$
- 학습 **안 되는** 것: 내적·스케일링·가중합, softmax·마스크 규칙, 잔차 덧셈, (원 논문의 sinusoidal) 위치 인코딩
- 즉, **학습되는 것은 변환 가중치**이고 H·Q·K·V·A는 그 가중치로 계산된 값임
- 학습 과정: 정답 문장 입력(Teacher Forcing) → 예측 → 정답과 비교(Cross-Entropy loss) → 역전파 + Optimizer로 가중치 업데이트

### 6.9 (참고) 다른 Transformer 계열

- 원 Transformer는 Encoder-Decoder 구조
- GPT: **Decoder-only** 구조를 쌓아 next word prediction으로 학습
- BERT: **Encoder-only** 구조
- 모든 구조가 결국 "뉴런 값을 Convolution으로 구하느냐, FC로 구하느냐, Attention으로 구하느냐"만 다르고 학습 메커니즘(loss → 역전파)은 같음

---

## 7. Attention 세부 계산 (참고자료 정리)

### 7.1 Convolution vs Attention vs Fully-Connected

- Fully-Connected: 모든 입력을 고정 weight로 연결
- Convolution: **지역적(local)** 영역만 고정 weight(필터)로 연결
- Attention: 모든 입력을 연결하되 **weight(attention score)가 입력에 따라 매번 계산**됨 (동적 가중치)

### 7.2 General Attention → Q, K, V

- 입력 벡터를 그대로 쓰지 말고 **MLP(선형 변환)로 변형해서 쓰자**
  - 표현력(expressivity) 증가
  - context vector의 모양(차원)을 바꿀 수 있음
- 입력 X를 세 가지 역할로 변환
  - **Query** $Q = XW_Q$: 무엇을 찾을지 (질문)
  - **Key** $K = XW_K$: 어떤 정보와 관련 있는지 (검색용 이름표)
  - **Value** $V = XW_V$: 실제로 모아 올 정보
- 각 query가 모든 key와 독립적으로 계산되므로 **동시 처리(병렬) 가능**

### 7.3 Attention 계산 순서 (Scaled Dot-Product Attention)

1. Q, K, V 벡터 얻기: $Q = XW_Q$, $K = XW_K$, $V = XW_V$
2. Score 계산: $QK^T$ (각 단어 query와 모든 단어 key의 내적)
3. Scaling: $\sqrt{d_k}$로 나눔
4. Softmax → attention 가중치 (attention map)
5. 가중치로 V를 가중합 → Attention Value
6. 위 과정을 **행렬 연산으로 한꺼번에(일괄) 처리**

$$\text{Attention}(Q,K,V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$

- 보통 Q, K, V 차원은 입력 토큰 임베딩보다 **낮은 차원**으로 변형함 (예: 512 → 64)
- 입력 단어가 n개면 n×n attention 행렬을 계산해야 함 → 문장이 길수록 메모리가 많이 필요 (n²에 비례)

**왜 $\sqrt{d_k}$로 나누나? (Scaled dot-product)**
- 차원 $d_k$가 크면 내적값의 분산이 커짐 (각 성분이 평균 0, 분산 1이면 내적 분산 ≈ $d_k$)
- 값이 너무 크면 softmax가 한쪽으로 쏠려서(거의 one-hot) gradient가 매우 작아짐
- $\sqrt{d_k}$로 나눠서 분산을 1 근처로 맞춰 학습을 안정화

### 7.4 (Masked) Self-Attention

- Self-Attention: 한 문장 안에서 각 단어가 다른 모든 단어와의 관계를 계산 → 같은 크기의 데이터로 변환 (X → Z)
  - 예: "The animal didn't cross the street because **it** was too tired"에서 "it"이 "animal"에 높은 attention
- Masked Self-Attention: 디코더에서 현재 위치보다 **뒤(미래) 토큰의 score를 가림** → 이미 나온 토큰끼리만 attention

### 7.5 Multi-Head Attention

- attention을 **여러 개(head) 병렬로 수행**해서 다른 시각으로 정보를 수집
  - 어떤 head는 문법 관계, 어떤 head는 의미 관계 등 서로 다른 관계에 집중 가능
- 예: $d_{model}$ = 512, head 수 = 8 → 각 head의 Q, K, V = 512 / 8 = **64차원**
- 각 head 결과를 **Concat**한 뒤 $W_O$로 선형 변환해서 최종 출력
- head를 나눠도 전체 계산량은 single-head(512차원)와 비슷함

### 7.6 Positional Encoding

- Attention은 가중합이라 **입력 순서를 바꿔도 같은 context vector**가 나옴 (순서 정보가 없음)
- 그런데 같은 단어라도 문장 내 위치에 따라 의미가 다르므로, 위치마다 입력 인코딩이 달라야 함
- → **단어의 위치 정보(d차원 벡터)를 word embedding에 더해서(sum) 입력** = Positional Encoding
- 원 논문은 sin/cos 함수 사용:
  $$PE_{(pos, 2i)} = \sin\left(\frac{pos}{10000^{2i/d}}\right), \quad PE_{(pos, 2i+1)} = \cos\left(\frac{pos}{10000^{2i/d}}\right)$$
  - 예: 최대 길이 50인 문장의 각 위치를 128차원으로 표현하면 50×128 행렬이 됨
- **RNN에는 Positional Encoding이 필요 없는 이유**: 토큰을 순서대로 하나씩 처리하는 구조 자체에 순서 정보가 담겨 있기 때문
- concat이 아니라 sum하는 이유: 차원이 늘지 않아 계산량이 그대로이고, 고차원 공간에서는 더해도 단어 정보와 위치 정보가 충분히 구분되어 학습됨

---

## 8. Vision Transformer (ViT, 2020, Google)

- Transformer Encoder를 **이미지 분류**에 적용
- 방법
  1. 이미지(예: 224×224×3)를 16×16 **patch**로 자름 → 14×14 = 196개 (작은 예에서는 7×7 = 49개)
  2. 각 patch를 펼치면 16×16×3 = **768차원 벡터** → 선형 변환(patch embedding)
  3. 맨 앞에 학습 가능한 **Class Token**을 추가 + Positional Embedding
  4. Transformer Encoder 통과 → Class Token 출력에 MLP Head를 붙여 분류
- **왜 patch가 49개인데 입력은 50개?** → Class Token을 하나 추가해서 다른 patch들의 정보를 attention으로 모으고, 나중에 다른 task로 fine-tuning할 때 MLP의 입력으로 사용하기 때문
- 특징
  - Transformer는 CNN에 비해 **Inductive Bias(지역성, 이동 불변성 같은 사전 가정)가 부족** → **많은 학습 데이터 필요**
  - **Scalability**: CNN 계열은 데이터가 많아져도 성능이 saturation되지만, ViT는 학습 데이터가 많을수록 성능이 계속 향상됨

---

## 9. 핵심 요약

1. 텍스트는 Word Embedding(Word2Vec 등)으로 **의미가 담긴 벡터 sequence**로 바꿔 입력함. 가정: 비슷한 문맥의 단어는 비슷한 의미
2. RNN은 같은 W를 반복 사용하며 $h_t = \tanh(W_{hh}h_{t-1} + W_{xh}x_t)$로 과거 정보를 누적함
3. RNN은 sequence가 길면 앞쪽 정보가 사라지는 **Long-Term Dependency** 문제(기울기 소실)가 있음 → LSTM/GRU의 gate로 완화
4. Seq2Seq는 Encoder가 입력을 **하나의 context vector**로 압축하고 Decoder가 autoregressive하게 출력 → 긴 입력에서 **정보 병목**
5. Attention은 디코딩 step마다 **score → softmax → 가중합**으로 새 context vector를 만들어 관련 입력에 집중함. 무엇에 집중할지는 학습됨
6. Transformer는 RNN 없이 Self/Cross/Masked Attention + FFN + Add&Norm을 N번 쌓은 구조로, 병렬 처리가 가능하고 디코더는 autoregressive하게 생성함
7. $\text{Attention}(Q,K,V) = \text{softmax}(QK^T/\sqrt{d_k})V$, Multi-Head로 여러 관점, Positional Encoding으로 순서 정보 추가

---

## 10. 자가 점검 체크리스트

- [ ] one-hot encoding의 단점 두 가지와 분산 표현을 쓰는 이유를 말할 수 있다
- [ ] Word2Vec의 핵심 가정을 말할 수 있다
- [ ] RNN의 입출력 유형(One to Many, Many to One, Many to Many)과 예시를 연결할 수 있다
- [ ] $h_t = \tanh(W_{hh}h_{t-1} + W_{xh}x_t)$의 각 기호 의미와 weight sharing을 설명할 수 있다
- [ ] Teacher Forcing과 Autoregression(추론)의 차이를 설명할 수 있다
- [ ] Long-Term Dependency 문제의 원인과 해결 방법을 말할 수 있다
- [ ] LSTM의 4개 gate(f, i, g, o) 역할과 $c_t$, $h_t$ 수식을 쓸 수 있다
- [ ] LSTM이 gradient 소실을 완화하는 이유(cell state 경로)를 설명할 수 있다
- [ ] LSTM과 GRU의 차이를 비교할 수 있다
- [ ] Seq2Seq의 Encoder/Decoder 역할과 context vector의 한계를 설명할 수 있다
- [ ] Attention의 계산 순서(score → softmax → 가중합 → context)를 숫자 예시로 설명할 수 있다
- [ ] attention 가중치는 학습 파라미터가 아니라 매번 계산되는 값임을 설명할 수 있다
- [ ] Self-Attention과 Cross-Attention에서 Q, K, V가 각각 어디서 오는지 말할 수 있다
- [ ] Decoder에서 Masked Self-Attention이 필요한 이유를 설명할 수 있다
- [ ] Transformer 인코더/디코더 블록 구성(Attention, Add & Norm, FFN)을 그릴 수 있다
- [ ] $\sqrt{d_k}$로 나누는 이유를 설명할 수 있다
- [ ] Multi-Head Attention에서 512차원, 8 head일 때 head당 차원을 계산할 수 있다
- [ ] Positional Encoding이 필요한 이유와 RNN에는 필요 없는 이유를 말할 수 있다
- [ ] ViT의 patch(768차원), Class Token(50번째 입력)의 의미와 Inductive Bias 부족의 영향을 설명할 수 있다
