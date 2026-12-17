# 딥러닝기초 8주차 — Convolutional Neural Network 기초와 CNN Architectures

> 강의일: 2026.10.26 (월) / 강의자료: Lecture 8 *Convolutional Neural Networks & Object Detection/Segmentation* 중 0~3장 (p.1~39)
> 범위: Computer Vision Tasks → Fully Connected Layer의 한계 → Convolution / Pooling / CNN 구조 → 대표 CNN Architectures (LeNet-5, AlexNet, VGG-16, ResNet, InternImage)
> Object Detection·Segmentation(4~7장)은 9주차에서 다룸

---

## 0. Computer Vision Tasks

CNN(Convolutional Neural Network)은 **이미지 데이터를 처리하기 위해 만들어진 특수 목적의 신경망**임. CNN으로 feature를 뽑은 뒤 뒷단(head)을 바꿔서 여러 비전 태스크를 푼다.

| Task | 입력 | Mapping | 출력 |
|---|---|---|---|
| Image Classification | Image | Image → Class Label | 이미지 전체에 대한 Class Label (또는 class별 Softmax 확률) |
| Semantic Segmentation | Image | Pixel → Class Label | **각 pixel**이 속한 Class Label |
| Object Detection | Image | Image → BB 위치 + Class Label | `[객체 label, (x, y, width, height)]*` — Bounding Box 집합 |
| Instance Segmentation | Image | Pixel → Object Instance Label | 각 pixel이 속한 객체 ID(+Class) |

그 밖의 태스크
- **Image Retrieval**: 질의 이미지 입력 → 유사도 순으로 정렬된 유사 이미지 집합 출력
- **Pose Estimation**: 사람 이미지 입력 → 관절(keypoint: 팔꿈치, 손목 등) 위치 출력
- **Face Recognition**: 이미지 입력 → FaceID 출력
- **Video (Event) Classification**: 비디오 입력 → 테니스/축구/요리 등 비디오 클래스 출력

### Image Classification의 기본 구조

```
Image ──► [Feature Extractor] ──► Feature Vector ──► [Classifier (Mapping Function)] ──► 미리 정해진 class 개수만큼의 출력
```

- 이미지는 컴퓨터 안에서 pixel마다 RGB 3개 값을 갖는 숫자 배열로 표현됨 (예: 32×32×3 = 3072개 값)
- **Feature Extractor**: convolution을 통해 이미지에서 feature를 끄집어냄
- **Classifier**: 뽑은 feature vector를 받아 각 class의 점수/확률을 출력 (보통 Fully Connected layer + Softmax)

---

## 1. Fully Connected Layer와 그 한계

### Fully Connected(FC) Layer란

- 어떤 layer의 **모든 뉴런이 다음 layer의 모든 뉴런과 연결**된 layer
- 32×32×3 이미지를 3072×1 벡터로 쭉 펼친(stretch) 뒤, 10×3072 weight 행렬 W를 곱해 10개의 출력 뉴런 값을 얻음 → Linear Classifier

$$y = Wx \quad (x: 3072\times1,\; W: 10\times3072,\; y: 10\times1)$$

- 출력 뉴런 하나의 값 = W의 한 행과 입력의 내적(3072차원 dot product)
- 이런 layer를 여러 개 쌓은 것이 Deep Neural Network(DNN)임

### FC Layer의 문제점

1. **파라미터 수가 폭발적으로 많아짐**: 이미지는 pixel 수가 많으므로 입력 뉴런이 많고, 모든 연결마다 weight가 필요 → 파라미터 개수가 엄청남
2. **Overfitting**: 파라미터가 많으면 학습 데이터에 과적합되기 쉬움 → 이미지 처리에서는 FC만으로 구성하는 경우가 거의 없음
3. **공간 정보 손실**: 모든 출력 뉴런이 모든 입력 뉴런에서 값을 받으므로 **어느 영역에서 입력이 온 것인지 알 수 없음** (이미지를 일렬로 펼치는 순간 상하좌우 이웃 관계가 사라짐)

→ 이를 해결하기 위해 **일부 영역만 연결하고, 같은 weight를 공유하는** Convolution Layer를 사용함

---

## 2. Convolutional Neural Network

### 2.1 Convolution(합성곱)이란

- Convolution(감다, 둘둘 말다) = **두 신호(함수)를 합성하는 연산**
- 수학적 정의: 함수 g를 함수 f 위로 이동(shift)시키면서 **두 함수가 겹치는 양(overlap)을 적분**한 것 → f\*g는 한 함수의 모양이 다른 함수에 의해 어떻게 변하는지를 나타냄

$$(f*g)(t) = \int f(\tau)\,g(t-\tau)\,d\tau$$

- 이미지(2D, 이산)에서는 적분 대신 합(Σ)을 씀. filter와 이미지 영역의 **원소별 곱의 합(elementwise multiplication and sum)**

$$f[x,y]*g[x,y] = \sum_{n_1}\sum_{n_2} f[n_1,n_2]\cdot g[x-n_1,\,y-n_2]$$

- 이미지 pixel 값은 좌표 (x, y)에 대한 함수 f, filter의 weight 값은 좌표에 대한 함수 g로 볼 수 있음
- 의미: **두 신호가 얼마나 겹쳤나 = 두 신호가 얼마나 비슷한가**
- 즉 convolution은 일종의 **검색(search)** 연산임 → filter와 **같은(비슷한) pattern이 입력의 어느 위치에 있는지**를 찾아냄

> 참고: 딥러닝 프레임워크의 "convolution"은 엄밀히는 filter를 뒤집지 않는 cross-correlation이지만, filter 값 자체를 학습하므로 차이가 없어 관례적으로 convolution이라 부름

### 2.2 1D 예시로 보는 convolution — 언제 큰 값이 나오나

입력 x1~x8, filter W1 = (W11, W12, W13, W14) 4개 weight:

```
f(x1,x2,x3,x4) = x1·W11 + x2·W12 + x3·W13 + x4·W14
f(x2,x3,x4,x5) = x2·W11 + x3·W12 + x4·W13 + x5·W14
...
f(x5,x6,x7,x8) = x5·W11 + x6·W12 + x7·W13 + x8·W14
```

- **같은 W1을 사용해서 입력 뉴런 값들을 한 칸씩 scan(sliding)** 함 → 출력 Y1 (5개 값)
- 입력 패턴이 weight 패턴과 비슷할 때(x1≈W11, x2≈W12, …) 내적 값이 가장 크게 나옴
- 결과적으로 Y1은 "W1 패턴이 입력의 어느 위치에 있는지"를 나타내는 지도(map)가 됨
- 다른 filter W2를 쓰면 다른 패턴을 찾는 Y2가 나옴 → **each filter creates a map of each place that feature occurs**
- FC와 달리 출력의 위치가 입력의 위치와 대응됨 → **Preserve the spatial structure**

### 2.3 2D 계산 예시 (Stride 1, Padding 0, Bias 0)

입력 5×5, filter 3×3:

```
입력(5×5)          filter(3×3)       출력 feature map(3×3)
1 1 1 0 0          1 0 1             4 3 4
0 1 1 1 0          0 1 0             2 4 3
0 0 1 1 1          1 0 1             2 3 4
0 0 1 1 0
0 1 1 0 0
```

- 좌상단 3×3 영역 `[1 1 1 / 0 1 1 / 0 0 1]` ⊙ filter → 1·1+1·0+1·1+0·0+1·1+1·0+0·1+0·0+1·1 = **4**
- 오른쪽으로 한 칸 이동해서 반복 → 3, 4 … 끝까지 가면 아래로 한 칸 이동
- 출력 크기 = (5 − 3)/1 + 1 = **3** → 3×3
- **핵심: 모든 위치에서 같은 filter를 사용 → 가중치 공유(parameter sharing)**

### 2.4 3D(채널이 있는) convolution

- 32×32×3 이미지에 5×5×3 filter를 적용 → filter의 depth는 **항상 입력의 depth(채널 수)와 같음**
- 한 위치에서의 출력 = 5×5×3 = **75차원 dot product + bias** → 숫자 1개 ($w^Tx + b$)
- 모든 위치를 sliding하면 28×28×1 **activation map** 하나가 나옴 (32 − 5 + 1 = 28)
- filter를 여러 개 쓰면 activation map이 filter 개수만큼 생기고, 이를 채널 방향으로 쌓은 것이 다음 layer의 입력(feature map)임
  - 예: filter 3개 → 3×3×3 출력, 5×5 filter 6개 → 28×28×6

### 2.5 CNN의 핵심 아이디어 — filter는 학습으로 결정됨

- 어떤 특징(경계, 방향, 질감, 붉은 영역 등)을 찾을지 **사람이 filter를 정해주지 않음**
- filter(kernel)의 **weight W 값이 backpropagation에 의해 학습으로 결정됨** → loss를 줄이는 방향으로 filter가 업데이트됨
- 즉 "filter가 바뀐다"기보다 **filter를 이루는 W 값이 바뀌는 것**이고, 학습해야 할 대상은 이 W임
- filter를 하나만 쓰지 않고 **여러 개**를 쓰면 W 값이 서로 다르므로 서로 다른 특징을 찾는 activation map들이 생김
- 이렇게 만든 feature map 위에 다시 convolution을 하면서 layer를 쌓아감
- 학습이 끝난 1층 filter를 시각화하면 경계·방향·색 영역 등에 반응하는 패턴이 보임 (예: 5×5 filter 32개 중 붉은 영역을 찾는 filter)

> **핵심**: 사람이 특징을 직접 정하지 않고, 데이터로부터 유용한 filter를 학습함

### 2.6 실제 뇌(시각 피질)와의 비교

| 뇌의 특징 | CNN에 적용 |
|---|---|
| ① 각 뉴런은 특정 시각 패턴에 반응하며, 뉴런마다 반응하는 패턴이 다름 | **filter를 여러 개** 사용 |
| ② 인접한 뉴런은 입력의 인접한 영역을 담당함 (locality, Topographical mapping) | filter의 **sliding window** 방식 |
| ③ 뉴런들은 계층 구조를 가짐 (low layer: 간단한 패턴 → high layer: 복잡한 패턴) | CNN의 **계층적(layer) 구조** |

- Simple cell(빛의 방향에 반응) → Complex cell(방향+움직임) → Hypercomplex cell(끝점이 있는 움직임) 순으로 복잡해짐

### 2.7 Conv Layer 하이퍼파라미터와 출력 크기 공식

Conv layer 입력: $W_1 \times H_1 \times D_1$

하이퍼파라미터 4개
- filter 개수 **K**
- filter 크기(spatial extent) **F**
- **Stride S** (filter를 몇 칸씩 이동하는지)
- **Zero padding P** (가장자리에 0을 몇 줄 덧대는지)

출력: $W_2 \times H_2 \times D_2$

$$W_2 = \frac{W_1 - F + 2P}{S} + 1,\qquad H_2 = \frac{H_1 - F + 2P}{S} + 1,\qquad D_2 = K$$

파라미터 수 (parameter sharing 적용)
- filter 1개당 weight: $F \cdot F \cdot D_1$ 개 + bias 1개
- 전체: $(F\cdot F\cdot D_1)\cdot K$ weights + $K$ biases

**예제** — 입력 32×32×3, 5×5 filter 10개, stride 1, pad 2
- 출력 크기: (32 + 2·2 − 5)/1 + 1 = **32** → **32×32×10**
- 파라미터 수: filter당 5·5·3 + 1 = 76 → 76 × 10 = **760**

### 2.8 1×1 Convolution

- 56×56×64 입력에 1×1 conv filter 32개 → 56×56×32
- 각 filter는 1×1×64 크기 → 한 위치에서 **64차원 dot product**를 수행
- 공간 크기는 유지하고 **채널 수만 바꿔줌**(채널 압축/확장) → 계산량·파라미터 감소에 활용 (ResNet bottleneck 등)

### 2.9 Receptive Field와 Parameter Sharing

- **Brain/neuron view**: conv layer의 출력 하나 = local connectivity를 갖는 뉴런 하나 (입력 일부 영역과의 dot product)
- 28×28 activation map = 28×28개 뉴런의 출력 시트
  1. 각 뉴런은 입력의 **작은 영역에만 연결**됨 → 이 영역이 **receptive field** ("5×5 filter" = "뉴런마다 5×5 receptive field")
  2. 같은 activation map의 뉴런들은 **모두 같은 파라미터를 공유**함
- 5×5 filter 5개를 쓰면 conv layer는 28×28×5의 3D 격자 뉴런으로 구성됨
  - **depth slice**: 같은 filter를 쓰는 한 장(28×28)
  - **depth column**: 같은 입력 영역을 보는 서로 다른 filter의 뉴런 5개
- **Backpropagation**: depth slice당 **하나의 weight set만 업데이트**함 (공유하므로)
- **Sliding의 의미: Translation invariant** — 같은 filter로 모든 위치를 훑으므로 패턴이 이미지 어디에 있든 찾아낼 수 있음
- layer를 쌓을수록 뒤쪽 뉴런은 입력의 더 넓은 범위(larger receptive field)의 정보를 받음

### 2.10 Pooling Layer

- representation(feature map)을 **작고 다루기 쉽게** 만듦, 각 activation map에 **독립적으로** 적용 (채널 수는 그대로)
  - 예: 224×224×64 → pool → 112×112×64 (downsampling)
- **Why Pooling?** → feature map 크기를 줄여서 이후 **파라미터 개수를 줄임 (Overfitting 방지)**, 계산량 감소
- **Max Pooling**(대표값) vs **Average Pooling**(평균값)
- **Pooling vs Larger Stride**: stride를 크게 해서 convolution하는 것으로도 크기를 줄일 수 있음 (pooling 대신 stride를 키우는 구조도 많음)

**Max Pooling 예** (2×2 filter, stride 2)

```
1 1 | 2 4
5 6 | 7 8        →     6 8
----+----              3 4
3 2 | 1 0
1 2 | 3 4
```

각 2×2 영역에서 최댓값만 남김.

### 2.11 일반적인 CNN 구조

```
[Convolution + ReLU (+ Pooling)] × N  →  Flatten  →  Fully Connected  →  Softmax
 └──────── Feature Extraction ────────┘                └──── Classification ────┘
```

- 예: CIFAR-10 3072차원(32×32×3) 이미지 → Conv+ReLU+Pooling(Feature Extractor) → **1024차원** feature → FC(Classifier) → **10차원** class softmax score
- 고차원 이미지를 저차원 feature로 바꾼 뒤 분류함 → **Manifold Hypothesis**(고차원 데이터는 실제로 저차원 manifold 위에 놓여 있다는 가설)에 근거해, 저차원 표현으로 바꿔놓고 문제를 푸는 것임

**MNIST 예시 구조 (강의에서 설명한 흐름)**

| 단계 | 연산 | 출력 크기 |
|---|---|---|
| 입력 | — | 28×28×1 |
| Conv_1 | 5×5 kernel, n1개, valid padding | 24×24×n1 |
| Max-Pooling | 2×2 | 12×12×n1 |
| Conv_2 | 5×5 kernel, **n2개** | 8×8×n2 |
| Max-Pooling | 2×2 | 4×4×n2 |
| Flatten → FC_3 | ReLU (with dropout) | n3 units |
| FC_4 | — | 10 (0~9) |

- 12×12에서 8×8로 넘어갈 때 filter를 n2개 썼으므로 채널이 n2가 됨
- pooling은 채널 수는 그대로, 가로·세로만 줄임
- 4×4×n2를 일렬로 펼쳐 FC에 연결하고 최종적으로 10개 뉴런에서 가장 큰 값을 답으로 고름

**layer가 깊어질수록**: 해상도(가로·세로)는 줄어들고 **filter(채널) 개수는 많아지는** 형태로 대부분의 CNN이 구성됨

### 2.12 CNN의 특징과 한계

- **지역성(locality)**: 각 뉴런이 입력의 일부 영역에만 연결돼 있으므로, "어떤 위치에 어떤 패턴이 와야 사람/개다"라는 식으로 학습됨
- **학습 데이터에 의존**: 학습 데이터에 서 있는 사람만 있었다면, 누워 있는 사람은 사람으로 인식하지 못함 → 학습 데이터에 없는 형태(회전 등)에는 약함
- **CNN 구조별 차이**: 어떤 방식의 convolution을 몇 번 써서 feature를 뽑을지는 네트워크마다 다르며, 어느 방식이 항상 최선이라는 정답은 없음

### 2.13 Transfer Learning(Pre-train → Freeze → Head 교체)

- Feature extractor(CNN backbone)의 weight는 **ImageNet(1000개 클래스 분류 문제)** 으로 먼저 학습시킴
- 학습된 feature extractor는 **freeze(고정)** 하고, 뒷부분 **head(classifier 등)만 바꿔서** 여러 용도(분류, 검출, 세그멘테이션 등)로 재사용함
- 이미지 데이터를 처리하는 가장 일반적인 방법임
- 최근에는 convolution 대신 **Transformer의 attention**을 써서 feature를 뽑는 방법(Vision Transformer 계열)도 있음. 하지만 이미지 처리에서는 여전히 CNN 기반 feature extraction이 많이 쓰임

### 2.14 모든 신경망은 같은 메커니즘이다

- CNN이든, FC든, Transformer든 **뉴런의 activation 값을 무엇으로 계산하느냐**(fully connected / convolution / attention)만 다를 뿐, 동작 메커니즘은 같음
  1. 입력 → layer를 거치며 뉴런 값 계산 (forward)
  2. 출력과 정답의 loss 계산
  3. **backpropagation**으로 loss를 줄이도록 weight 업데이트
- 예: 언어 모델도 "앞 단어들이 주어졌을 때 다음 단어 예측" 문제를 풀며, vocabulary가 3만 개면 출력 뉴런 3만 개 중 하나를 고르는 분류 문제임 — 이미지 분류에서 10개 클래스 중 하나를 고르는 것과 같은 구조

### 2.15 [연습문제] CIFAR-10 ConvNetJS 예제 (슬라이드 p.30~31)

구조: Pooling layer 출력 (16×16×16) → Conv layer (5×5×16 filter **20개**, stride 1) → Conv 출력 (16×16×20)
- conv layer 파라미터: 20 × 5 × 5 × 16 + 20(bias) = **8,020**
- (가) filter weight 이미지, (나) activation 이미지, (다) activation gradient 이미지, (라) weight gradient 이미지

| 문제 | 풀이 |
|---|---|
| (a) (가), (나) 이미지 해상도 | (가) **5×5** (filter 크기), (나) **16×16** (activation map 크기) |
| (b) (가)와 같은 filter 이미지 개수 — (A) pool 16×16×16, conv 16×16×5 | **16 (filter depth) × 5 (filter 개수)** = 80개 |
| (b) (B) pool 16×16×5, conv 16×16×20 | **5 (filter depth) × 20 (filter 개수)** = 100개 |
| (c) weight gradient 이미지가 검정/흰색인 이유 | **검정**: 해당 filter로 계산된 activation이 전체 loss에 영향을 주지 않아 gradient가 0 / **흰색**: activation이 loss에 큰 영향을 주어 gradient가 큼 |
| (d) 한 번 forward할 때 multiplication 횟수 | (총 뉴런 수) × (뉴런 1개당 곱셈 수) = (16×16×20) × (5×5×16) = **2,048,000** |
| (e) 학습 후 저장할 정보와 byte 수 (구조 정보 제외, float 4byte) | 학습 결과는 **filter의 weight**임 → (filter size)×(filter 개수)×4 = (5×5×16)×20×4 = **32,000 byte** (bias는 제외한 계산) |
| (f) 하드웨어로 구현할 때 필요한 연결선(connection) 수 | 뉴런마다 5×5×16개 connection → (16×16×20)×(5×5×16) = **2,048,000** |

- (b)의 핵심: filter 1개는 입력 채널 수(depth)만큼의 2D 슬라이스로 이루어짐 → 이미지 수 = 입력 depth × filter 개수
- (d)와 (f)의 차이: 저장할 weight는 공유되므로 32,000 byte(8,000개)밖에 안 되지만, 실제 연결선(곱셈)은 위치마다 따로 존재하므로 2,048,000개임 → **parameter sharing의 효과**

---

## 3. CNN Architectures (for Image Classification)

LeNet-5 → AlexNet → VGG-16 → ResNet: **기본 구조(conv → pooling → FC)는 같고**, 구조와 학습 방법을 발전시켜 더 깊고 표현력 높은 신경망으로 발전함

### 3.1 ILSVRC(ImageNet 대회) Top-5 Error 변화

| 연도 | 모델 | Layer 수 | Error(%) |
|---|---|---|---|
| 2010 | (shallow) | — | 28.2 |
| 2011 | (shallow) | — | 25.8 |
| 2012 | **AlexNet** | 8 | 16.4 |
| 2013 | ZFNet | 8 | 11.7 |
| 2014 | **VGG** | 19 | 7.3 |
| 2014 | **GoogLeNet** | 22 | 6.7 |
| 2015 | **ResNet** | 152 | 3.57 |

- AlexNet(2012)부터 딥러닝 기반 CNN이 대회를 휩쓸고, layer가 깊어질수록 error가 급격히 감소함
- ImageNet 1000개 클래스 중 정답 맞히기에서 사람의 정확도는 약 95% 수준(error 약 5%)으로 알려져 있고, ResNet이 이를 넘어섬

### 3.2 대표 CNN 모델 비교

| | LeNet-5 (1998) | AlexNet (2012) | VGG-16 (2014) | ResNet (2015) |
|---|---|---|---|---|
| 대표 과제 | 손글씨 숫자 인식 | 대규모 자연 이미지 분류 | 이미지 분류·특징 추출 | 이미지 분류·다양한 비전 과제 |
| 구조 | 합성곱 3층 + 완전연결 1층 + 출력층 | 합성곱 5층 + 완전연결 3층 | 합성곱 13층 + 완전연결 3층 | 18·34·50·101·152층 등 |
| 핵심 아이디어 | 국소 연결·가중치 공유 | ReLU·GPU·Dropout | 작은 3×3 필터를 반복 | 잔차 학습·지름길 연결 |
| 주요 기여 | 특징 추출과 인식을 함께 학습 | 대규모 CNN 학습의 효과 입증 | 단순한 구조로 깊이의 효과 입증 | 매우 깊은 신경망의 최적화에 도움 |
| 한계 | 복잡한 자연 이미지에는 표현력 제한 | 큰 완전연결층의 메모리 부담 | 매개변수와 계산량이 큼 | 깊은 변형일수록 계산·메모리 부담 |

### 3.3 LeNet-5 — CNN의 기본 구조 (LeCun 등, 1998)

- 이름은 제안자 **Yann LeCun**의 "Le"를 따서 LeNet이라 붙임
- 손글씨 숫자 인식을 위한 초기 CNN

| 층 | 연산 | 출력 |
|---|---|---|
| 입력 | 흑백 이미지 | 32×32×1 |
| C1 | 합성곱 5×5, 6개 | 28×28×6 |
| S2 | 서브샘플링(pooling) 2×2 | 14×14×6 |
| C3 | 합성곱 5×5, 16개 | 10×10×16 |
| S4 | 서브샘플링 2×2 | 5×5×16 |
| C5 | 합성곱 5×5, 120개 | 1×1×120 |
| F6 | 완전연결 | 84 뉴런 |
| 출력 | — | 10 (숫자 0~9) |

- **왜 등장했나**: 이미지 픽셀을 단순 나열(FC)하면 공간 구조를 놓침. 숫자의 위치·모양 변화에 대응할 특징이 필요
- **동작**: 합성곱(국소적 획·윤곽 추출) → 서브샘플링(공간 크기 축소) → 완전연결(추출된 특징으로 분류). 획(국소 패턴) → 획의 조합(중간 특징) → 숫자 인식
- **핵심 기여**: 국소 연결과 가중치 공유, 특징 추출부터 인식까지 함께 학습
- 원형 LeNet-5의 서브샘플링은 학습 가능한 평균 기반 방식이고, 출력층은 RBF 방식이며 C3는 입력 채널 일부만 연결하는 등 현대 CNN과 세부 방식이 다름

> **핵심**: 합성곱과 크기 축소를 반복하여 이미지 인식에 필요한 특징을 학습함

### 3.4 AlexNet — 대규모 이미지 인식의 전환점 (Krizhevsky 등, 2012)

- ImageNet 대회에서 딥러닝의 가능성을 입증. LeNet보다 convolution을 훨씬 더 많이(깊게) 함

| 층 | 구성 |
|---|---|
| Conv1 | 11×11, 96 → Max Pool |
| Conv2 | 5×5, 256 → Max Pool |
| Conv3 | 3×3, 384 |
| Conv4 | 3×3, 384 |
| Conv5 | 3×3, 256 → Max Pool |
| FC | 4096 → 4096 → 1000 → Softmax(1000개 클래스) |

- **합성곱 5층 + 완전연결 3층 = 학습 가능한 8층**
- **왜 필요했나**: 복잡한 자연 이미지와 대규모 데이터, 작은 모델·수작업 특징의 한계
- **무엇이 달라졌나**
  - **ReLU**: 비선형 활성화, sigmoid/tanh보다 학습이 빠름 (vanishing gradient 완화)
  - **GPU**: 대규모 병렬 학습
  - **Dropout**: FC층의 과적합 완화
  - **데이터 증강**: 학습 이미지 다양화
- **한계**: 큰 완전연결층으로 인한 매개변수·메모리 부담
- 원 논문에는 LRN, GPU 2대로 나눈 그룹 연결 등도 있었음

> **핵심**: 데이터, GPU, ReLU와 학습 기법을 결합하여 CNN 성능을 크게 높임

### 3.5 VGG-16 — 작은 필터를 깊게 쌓기 (Simonyan·Zisserman, 2014)

입력 224×224×3

| 블록 | 구성 | 출력 |
|---|---|---|
| 1 | [3×3 Conv, 64] ×2 → Max Pool | 112×112×64 |
| 2 | [3×3 Conv, 128] ×2 → Max Pool | 56×56×128 |
| 3 | [3×3 Conv, 256] ×3 → Max Pool | 28×28×256 |
| 4 | [3×3 Conv, 512] ×3 → Max Pool | 14×14×512 |
| 5 | [3×3 Conv, 512] ×3 → Max Pool | 7×7×512 |
| 분류 | FC 4096 → FC 4096 → FC 1000 → Softmax | |

- **합성곱 13층 + 완전연결 3층 = 16층** (풀링·활성화 등은 층 수에서 제외)
- **설계 원칙**: 3×3 합성곱을 반복, 2×2 최대 풀링으로 크기 축소, 깊어질수록 채널 수 증가(64→128→256→512)
- **왜 작은 필터를 쌓나?**
  - 3×3 conv 두 번 = **5×5와 같은 receptive field**(유효 수용 영역)
  - 중간에 ReLU가 하나 더 들어가 **비선형성 증가**
  - 같은 채널 C 기준 파라미터: 3×3 두 번 = 2×(9C²) = **18C²** < 5×5 한 번 = **25C²** → 더 적은 파라미터
- **기여**: 단순한 구조로 깊이의 효과 입증, 사전 학습된 VGG-16은 다양한 과제의 특징 추출기로 널리 쓰임
- **한계**: 매개변수·계산량이 큼. 특히 FC층(4096, 4096)이 메모리 부담의 대부분을 차지

> **핵심**: 작은 3×3 필터를 반복하여 더 넓은 영역의 복잡한 특징을 학습함

### 3.6 ResNet — 잔차 연결로 깊은 CNN 학습 (He 등, 2015)

**왜 필요했나**
- 단순히 층만 늘린 깊은 신경망은 학습이 어려움 → 깊이가 깊어지면 오히려 성능이 떨어지는 문제(degradation), 오차 신호(gradient)가 앞쪽 층까지 잘 전달되지 않음

**아이디어: Skip(Shortcut) Connection**
- convolution을 layer 순서대로만 통과시키지 말고, 입력을 **건너뛰어(점프해서) 상위 layer의 출력에 더해주자**

```
x ──► [3×3 Conv → BN → ReLU → 3×3 Conv → BN] ── F(x) ──(+)──► ReLU ──► y
│                                                        ▲
└──────────────────── 지름길(Shortcut): x ─────────────────┘

y = ReLU(F(x) + x)
```

**잔차 학습(Residual Learning)**
- 목표 변환 H(x)를 직접 학습하는 대신, 입력 대비 **변화량(잔차)** F(x)를 학습함

$$F(x) = H(x) - x \quad\Longrightarrow\quad H(x) = F(x) + x$$

- 최적 변환이 항등(identity)에 가깝다면 F(x)를 0에 가깝게만 학습하면 되므로 쉬움
- 덧셈 경로를 통해 gradient가 앞쪽 층까지 직접 전달됨 → 매우 깊은 네트워크도 학습 가능
- 차원이 다르면 shortcut에서 1×1 합성곱 등으로 크기를 맞춤

**ResNet-18 구조**: 7×7 합성곱 + 최대 풀링 → 스테이지 1~4 (채널 64 → 128 → 256 → 512, 각 스테이지마다 잔차 블록 2개) → 전역 평균 풀링(Global Avg Pool) → FC 분류기
- 괄호 안 숫자는 출력 채널 수

**대표 변형**
- ResNet-18·34: 기본 블록 (2층 3×3 합성곱)
- ResNet-50·101·152: **병목(Bottleneck) 블록** — 1×1 합성곱(채널 축소) → 3×3 합성곱 → 1×1 합성곱(채널 복원) → 계산량 절감

> **핵심**: 입력을 보존하는 경로와 잔차 학습을 통해 훨씬 깊은 신경망의 학습을 도움

### 3.7 InternImage — 변형 합성곱(Deformable Convolution)으로 구현한 고성능 CNN (CVPR 2023)

- 최근(2023)에도 CNN 기반으로 이미지 분류·feature 추출 모델이 나오고 있음
- 아이디어: convolution할 때 **filter를 고정된 격자 모양으로 쓰지 말고, 위치를 변화시키면서** 하자
- **일반 합성곱**: 고정된 격자(예: 3×3)에서만 샘플링 → 물체 모양과 경계에 따라 적응하기 어려움
- **변형 합성곱(DCNv3)**: 입력 특징으로부터 샘플링 **위치 오프셋(offset)과 가중치를 예측** → 물체의 모양·크기·자세에 맞춰 필요한 위치를 골라서 봄 → 넓은 범위(장거리 정보)를 효율적으로 반영
- 구조: 합성곱 Stem → Stage 1~4 (DCNv3 기반 블록 반복, 공간 크기 감소·채널 수 증가) → 분류/검출·분할 head
- 성능: ImageNet-1K Top-1 **90.1%** (InternImage-G, 약 30억 매개변수, 대규모 데이터로 사전학습)

> **핵심**: 같은 격자만 보는 대신, 물체와 문맥에 맞춰 정보를 모으는 위치를 학습함

### 3.8 정확도 vs 연산량 비교 (슬라이드 p.39)

x축: 연산량(G-Ops), y축: ImageNet Top-1 정확도, 원 크기: 파라미터 수

- **AlexNet**: 연산량 적지만 정확도 약 55%로 낮고, 파라미터는 큼(약 60M)
- **VGG-16/19**: 정확도 약 71%, 연산량(약 30~40 G-Ops)과 파라미터(약 140M 이상)가 가장 큼 → 비효율적
- **ResNet-50/101/152**: 정확도 약 76~78%, VGG보다 적은 연산·파라미터로 더 높은 정확도
- **Inception-v4, Xception**: 약 79~80%로 최상위
- **MobileNet, ShuffleNet, SqueezeNet**: 파라미터·연산량이 매우 작은 경량 모델 (모바일·임베디드용)
- → 깊이만 늘리는 것이 아니라 **구조를 효율적으로 설계**하는 방향으로 발전함

---

## 핵심 정리

1. **FC layer의 한계**: 파라미터 폭발 → overfitting, 공간 정보 손실
2. **Convolution** = 두 신호가 얼마나 겹치는지(비슷한지) 계산 → filter와 비슷한 패턴이 어디 있는지 찾는 search 연산
3. **CNN의 핵심**: filter weight를 사람이 정하지 않고 **backpropagation으로 학습**
4. **Local connectivity + Parameter sharing** → 파라미터 감소, translation invariant
5. **출력 크기** = (W − F + 2P)/S + 1, 출력 depth = filter 개수 K, 파라미터 = (F·F·D₁ + 1)·K
6. **Pooling**: 크기를 줄여 파라미터·계산량 감소, overfitting 방지 (Max/Average)
7. **일반 구조**: [Conv + ReLU + Pool] 반복(Feature Extractor) → Flatten → FC + Softmax(Classifier). 깊어질수록 해상도↓ 채널↑
8. **Transfer learning**: ImageNet으로 학습한 backbone을 freeze하고 head만 바꿔 여러 태스크에 사용
9. **아키텍처 발전**: LeNet-5(기본 구조) → AlexNet(ReLU·GPU·Dropout, 8층) → VGG(3×3 반복, 16층) → ResNet(잔차 연결, 152층) → InternImage(변형 합성곱)

---

## 자가 점검 체크리스트

- [ ] FC layer를 이미지에 그대로 쓰면 생기는 문제 3가지를 말할 수 있다
- [ ] convolution이 "패턴 검색" 연산인 이유를 1D 예시(내적)로 설명할 수 있다
- [ ] 5×5 입력과 3×3 filter의 convolution을 손으로 계산할 수 있다 (stride 1, pad 0)
- [ ] filter의 depth가 입력 채널 수와 같아야 하는 이유를 안다
- [ ] filter 값이 사람이 아니라 backpropagation으로 결정된다는 것을 설명할 수 있다
- [ ] 출력 크기 공식 (W − F + 2P)/S + 1 과 파라미터 수 공식을 써서 "32×32×3, 5×5 filter 10개, stride 1, pad 2" → 32×32×10, 760개를 계산할 수 있다
- [ ] 1×1 convolution의 역할(채널 수 변경)을 안다
- [ ] receptive field, depth slice, depth column, parameter sharing, translation invariance를 설명할 수 있다
- [ ] Pooling을 쓰는 이유와 Max/Average pooling 차이, 2×2 stride 2 max pooling 계산을 할 수 있다
- [ ] 뇌의 시각 피질 특징 3가지와 CNN 대응 관계를 말할 수 있다
- [ ] MNIST 예시에서 28×28 → 24×24×n1 → 12×12×n1 → 8×8×n2 → 4×4×n2 → FC → 10 흐름을 설명할 수 있다
- [ ] CIFAR-10 연습문제에서 multiplication 횟수(2,048,000)와 weight 저장 byte(32,000)를 계산할 수 있다
- [ ] Transfer learning(pre-train, freeze, head 교체)의 흐름을 안다
- [ ] CNN이 학습 데이터에 없는 형태(누워 있는 사람)를 못 알아보는 이유를 안다
- [ ] LeNet-5 / AlexNet / VGG-16 / ResNet의 핵심 아이디어와 층 수를 비교할 수 있다
- [ ] VGG에서 3×3을 두 번 쓰는 것이 5×5 한 번보다 유리한 이유(receptive field 같음, 파라미터 18C² vs 25C², 비선형성 증가)를 안다
- [ ] ResNet의 F(x) = H(x) − x, y = ReLU(F(x) + x)와 skip connection이 깊은 네트워크 학습을 돕는 이유를 안다
- [ ] 변형 합성곱(Deformable Conv)이 일반 합성곱과 무엇이 다른지 안다
