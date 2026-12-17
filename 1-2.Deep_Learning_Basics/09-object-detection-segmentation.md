# 딥러닝기초 9주차 — CNN 복습 · 변형 합성곱 · Object Detection · Segmentation · Pose Estimation

> 강의자료: Lecture 8 *Convolutional Neural Networks & Object Detection/Segmentation* (후반부, p.32~79)
> 강의일: 2026.11.02 (월)
> 8주차와 같은 강의자료의 뒷부분임. CNN 기초는 8주차 노트에서 다뤘으므로 여기서는 짧게 복습만 함

---

## 0. 이번 주 흐름 한눈에 보기

| 구분 | 입력 → 출력 | 대표 모델 |
|---|---|---|
| Image Classification | 이미지 → 이미지 전체의 class label | AlexNet, VGG, ResNet, InternImage |
| Object Detection | 이미지 → [객체 label, (x, y, w, h)] × 객체 수 | R-CNN, Fast R-CNN, Faster R-CNN, YOLO, DETR |
| Semantic Segmentation | 이미지 → **모든 pixel**의 class label (같은 class의 개체는 구별 안 함) | FCN, U-Net |
| Instance Segmentation | 이미지 → pixel label + **개체 구별** | Mask R-CNN |
| Pose Estimation | 사람 이미지 → 관절(keypoint) 좌표 | OpenPose, MediaPipe |

핵심 구조는 모두 같음: **CNN Backbone(특징 추출) + 목적에 맞는 Head**. Backbone 뒤에 무엇을 붙이느냐에 따라 분류·검출·분할·포즈 추정이 됨.

---

## 1. CNN 복습 (8주차 요약)

### 1.1 Fully Connected vs Convolution

- **Fully Connected Layer**: 아래 layer의 모든 뉴런이 위 layer의 모든 뉴런과 연결됨
  - 32×32×3 이미지(3072차원)를 10개 class로 분류하면 W는 10×3072개
  - 어느 영역에서 입력이 왔는지 알 수 없음(공간 구조 손실), 파라미터 수가 매우 많아 overfitting이 쉬움
- **Convolution Layer**: 아래 layer의 **일부(국소 영역) 뉴런만** 연결해 activation을 계산함
  - 예: 4개 입력 뉴런 × 4개 weight를 곱해 합(Σ)한 값이 출력 뉴런 하나의 activation
  - 같은 filter(=kernel, W 묶음)를 위치를 옮겨가며(sliding) 재사용 → **weight sharing**, translation invariant
  - **filter 1개당 feature map 1장**이 만들어지고, 이 feature map들을 쌓은 것을 입력으로 다시 convolution을 함

### 1.2 Pooling

- Convolution만 반복하지 않고 중간중간 **pooling**을 넣음
- 목적: feature map의 가로·세로 크기를 줄여 **뒤쪽 파라미터(W) 수를 줄이고 overfitting을 방지**
- Max pooling(대표값) / Average pooling(평균값). stride를 크게 해서 줄이는 방법도 있음
- Pooling은 **채널 수(depth)는 그대로**, 해상도(resolution)만 바꿈

### 1.3 학습 방식과 동작 메커니즘

- 데이터 중심(data-oriented) 계산: 사람이 규칙(rule)을 정하는 게 아니라 **데이터로부터 규칙을 끌어내는 것**이 기계학습의 기본 아이디어임
- **filter 값(W)은 사람이 정하지 않음** → 초기에 랜덤으로 설정하고 backpropagation으로 loss가 줄어드는 방향으로 업데이트됨
  - filter의 **모양(크기, 예: 3×3)은 고정**이고, 그 안의 **값(W)이 학습으로 바뀜**
  - 학습 데이터가 바뀌면 W도 그 데이터에 의존해서(dependent) 다르게 만들어짐
- 업데이트 단위: 샘플 1장마다 backprop할 수도 있지만, 보통 **mini-batch(예: 32장)** 의 loss를 한꺼번에 구해 한 번 backprop함
- 학습된 filter를 시각화하면
  - **하위 layer**: edge, 색, 단순한 패턴을 찾도록 학습됨
  - **상위 layer**: 눈·얼굴·바퀴처럼 **의미적인(semantic) 특징**을 찾도록 학습됨
  - 즉 "윤곽 → 부분 → 의미" 순으로 특징이 계층적으로 추출됨
- 일반적인 CNN 구성: layer가 깊어질수록 **resolution(가로·세로)은 줄고 filter 수(채널)는 늘어남**

---

## 2. CNN Architectures (Image Classification)

ILSVRC(ImageNet 1000-class 분류 대회) top-5 error 변화: 2010·2011(shallow) 28.2 → 25.8 → **AlexNet('12, 8 layers) 16.4** → '13 11.7 → VGG('14, 19 layers) 7.3 / GoogLeNet('14, 22 layers) 6.7 → **ResNet('15, 152 layers) 3.57**. 사람의 오차는 약 5% 수준으로, ResNet부터 사람보다 낮아짐.

| 모델 | 연도 | 핵심 |
|---|---|---|
| **LeNet-5** | 1998, LeCun | 손글씨 숫자 인식. Conv(5×5, 6개) → subsampling → Conv(5×5, 16개) → subsampling → FC(120, 84) → 10 출력. 합성곱+크기 축소 반복이라는 CNN 기본 구조 |
| **AlexNet** | 2012, Krizhevsky | ImageNet에서 딥러닝 가능성 입증. Conv 5층 + FC 3층 = 8층. Conv1 11×11(96개) → MaxPool → Conv2 5×5(256) → … → FC 4096 → 4096 → 1000 Softmax. ReLU, Dropout, GPU 학습, 데이터 증강 |
| **VGG-16** | 2014 | **작은 3×3 filter를 깊게 쌓음**. 3×3 두 번 = 5×5 수용영역, 세 번 = 7×7 수용영역이면서 파라미터는 적고 비선형성은 더 많음 (예: 3×3 conv 3번 27C² < 7×7 한 번 49C²) |
| **ResNet** | 2015, He | **잔차 연결(skip/shortcut connection)**: 출력 = F(x) + x. 입력을 그대로 위 layer로 건너뛰어 더함 → gradient가 아래 layer까지 줄어들지 않고 전달되어 **152층처럼 매우 깊어도 학습이 잘 됨** |
| **InternImage** | CVPR 2023 | **변형 합성곱(Deformable Convolution, DCNv3)** 기반 대규모 CNN. ImageNet-1K Top-1 90.1% (InternImage-G, 약 30억 파라미터, 대규모 사전학습 후 미세조정) |

- AlexNet 구조 요점: 같은 conv layer 안에서 filter 수만큼 feature map의 depth가 결정되고(예: filter 6개 → depth 6), pooling은 resolution만 바꿈. 마지막에 FC를 거쳐 1000개 출력 뉴런에서 softmax 확률을 계산
- 정확도 vs 연산량 그래프(p.39): VGG는 연산량·파라미터가 매우 크고, ResNet·Inception·Xception 계열은 적은 연산으로 높은 정확도, MobileNet·ShuffleNet·SqueezeNet은 경량 모델

### 2.1 변형 합성곱 (Deformable Convolution) — InternImage

- **일반 합성곱**: 물체 모양과 관계없이 **고정된 3×3 격자 위치**에서 9개 값을 샘플링함. filter가 이동해도 샘플링 격자 모양은 항상 같음
- **변형 합성곱(DCN)**: 9개 샘플링 위치를 **고정하지 않고, 원래 위치에서 얼마나 떨어진 곳을 볼지(offset, Δx·Δy)를 학습**함
  - offset 값도 backpropagation으로 함께 학습됨 → "어떤 위치의 뉴런들로 convolution해야 결과가 잘 나오는지"까지 학습
  - DCNv3는 입력 특징으로 **위치 offset과 가중치(modulation)를 함께 예측**하고, 조정된 위치의 특징을 가중합해 집계함
  - offset은 실수 좌표가 될 수 있으므로 bilinear interpolation으로 값을 구함
- 장점: 물체 모양·문맥에 맞게 넓고 유연한 수용영역(receptive field)을 가짐 → 특징을 더 잘 끄집어냄
- 핵심: **같은 격자만 보는 대신, 물체와 문맥에 맞춰 정보를 모으는 위치를 학습**함

---

## 3. Object Detection (객체 검출)

### 3.1 기본 개념

- 입력: 이미지 / 출력: 각 객체의 **bounding box (x, y, w, h)** + **class(및 신뢰도 점수)**
- box 위치 값과 class 확률이 곧 신경망의 **출력 뉴런 값**임
- 일반적인 흐름
  1. **CNN Backbone**: ImageNet 등으로 **pre-training된 feature extractor**로 feature map 추출
  2. **Detection Head**: feature 뒤에 붙이는 출력부. ① class·점수 예측(classification) ② box 위치 예측(regression)
  3. 겹친 중복 box는 **NMS(Non-Maximum Suppression)** 로 정리
- 객체가 1개면 head 하나(x, y, w, h + class 확률)로 충분하지만, 객체가 여러 개면 개수만큼 출력이 필요함 → 객체 수가 이미지마다 다르기 때문에 R-CNN·YOLO 같은 구조가 필요해짐

### 3.2 학습 데이터와 Loss

- 학습 데이터 = 이미지 + **정답 주석(annotation)**: class와 정답 box (xmin, ymin, xmax, ymax)
- 사람이 친 정답 box와 네트워크가 출력한 box의 오차가 작아지는 방향으로 backpropagation
  - **분류 손실**: 예측 class가 정답과 일치하는가 (cross-entropy 등)
  - **위치 손실**: 예측 box가 정답 box와 얼마나 가까운가 (regression loss)
  - 전체 loss = 분류 손실 + 위치 손실

### 3.3 IoU와 성능 평가 (mAP)

$$\text{IoU} = \frac{\text{교집합 넓이}}{\text{합집합 넓이}}$$

- 예: 정답 넓이 24, 예측 넓이 24, 교집합 16 → IoU = 16 / (24 + 24 − 16) = 16/32 = **0.5**
- IoU = 1이면 완전 일치, 0이면 겹침 없음
- 판정 기준: class가 맞고 **IoU ≥ 0.5**(또는 더 엄격하게 0.7)이면 정답(TP) 후보
- 전체 성능은 **AP / mAP**로 평가 (class별 AP의 평균 = mAP)
  - **COCO AP**: IoU 0.50~0.95를 0.05 간격으로 바꿔가며 구한 AP의 평균 (mAP@50-95)
  - AP50 = IoU 0.5 기준, AP75 = IoU 0.75 기준

### 3.4 R-CNN 계열 (Two-stage detector)

공통점: **영역 후보(region proposal)를 먼저 만들고 → 각 후보를 분류 + box 보정**하는 두 단계 방식

#### ① R-CNN (2014)
1. **Selective Search**(딥러닝과 무관한 pixel 도메인의 전통적 방법)로 물체가 있을 만한 영역 후보 약 **2,000개** 생성
2. 각 후보 영역을 원본에서 **잘라내고(crop) 고정 크기로 변환(warp)**
3. 후보마다 **CNN을 따로 실행**해 feature vector 추출 (2,000번 CNN 실행)
4. **class별 SVM**으로 분류 + box regression으로 위치 보정
- 한계: 겹치는 영역도 반복 계산해서 매우 느림, CNN·SVM·회귀기를 단계별로 따로 학습, 특징 저장에 디스크 공간 필요

#### ② Fast R-CNN (2015)
- **전체 이미지에 CNN을 한 번만** 돌려 공유 feature map을 만들고, Selective Search로 얻은 후보 영역을 **feature map 위에서 잘라냄(RoI Pooling)**
  - R-CNN: 이미지를 먼저 자르고 CNN → Fast R-CNN: CNN을 먼저 돌리고 결과에서 자름
- **RoI Pooling**: 크기가 제각각인 후보 영역을 고정 크기(예: 7×7×C) 특징으로 변환 → FC → **Softmax(다중 class 분류) + box 회귀**
- 분류·회귀를 함께 학습
- 남은 병목: 후보 생성은 여전히 외부 알고리즘(Selective Search)

#### ③ Faster R-CNN (2015)
- 후보 생성까지 신경망으로 → **RPN(Region Proposal Network)**
- RPN 동작
  - feature map의 각 위치에서 3×3 sliding conv 적용
  - 한 위치마다 다양한 크기·비율의 기준 상자 **Anchor**를 둠
  - 두 가지 출력: **물체성 점수(objectness**, class와 무관하게 물체인지 여부) + **Anchor 위치 보정(Δx, Δy, Δw, Δh)**
  - 상위 후보 선택·NMS → RoI
- 이후 RoI Pooling → 검출 head(class 분류(배경 포함) + box 회귀)
- RPN과 검출 head가 **같은 backbone feature map을 공유**하고 함께 학습됨
- 한계: 여전히 두 단계 처리 + NMS 비용 → 한 단계 방식보다 느릴 수 있음
- CNN 기반 two-stage 검출기의 대표 구조로, 정확도가 높음

#### 비교 표

| 항목 | R-CNN (2014) | Fast R-CNN (2015) | Faster R-CNN (2015) |
|---|---|---|---|
| 후보 영역 생성 | Selective Search | Selective Search | **학습 가능한 RPN** |
| CNN 특징 계산 | 후보마다 CNN 반복 | 전체 이미지 특징 공유 | RPN·검출 head가 특징 공유 |
| 후보별 특징 | 원본 후보를 자르고 크기 변환 | 공유 feature map에서 RoI Pooling | 공유 feature map에서 RoI Pooling |
| 분류 | class별 SVM | Softmax | Softmax |
| 주요 병목 | 후보별 CNN 반복·특징 저장 | 외부 Selective Search | 후보 처리·두 단계 검출 |

> 발전 흐름: R-CNN →(CNN 특징 공유)→ Fast R-CNN →(Selective Search → RPN)→ Faster R-CNN
> "Fast는 특징 계산을 공유하고, Faster는 후보 생성까지 신경망으로 바꿈"

### 3.5 YOLO (You Only Look Once) — One-stage detector

- 영역 후보 단계 없이 **전체 이미지의 특징으로부터 곧바로 box와 class를 출력**함
- R-CNN 계열은 2단계(two-stage), YOLO는 **1단계(one-stage)** → 한꺼번에 처리하므로 빠름, 실시간 검출 가능
- 구조: 입력 → **Backbone**(특징 추출) → **Neck**(다중 스케일 특징 결합, 작은 물체~큰 물체 대응) → **Detection Head**(위치·종류 예측) → 결과 선택·중복 처리(NMS 사용 여부는 버전마다 다름)
- 출력 방식: feature map을 S×S 격자로 보고, **각 위치에서 여러 물체에 대한 예측을 동시에 수행**
  - box: (c_x, c_y, w, h) — 중심 좌표와 너비·높이
  - class 점수: 사람·개·자동차 …
- 왜 빠른가: 별도 영역 후보 단계가 없음, 전체 이미지 특징을 공유, 여러 위치 예측을 병렬 계산
- 학습: 예측 box·class와 정답 비교 → **분류 손실 + box 회귀 손실** 최소화
- 현재 **가장 많이 쓰이는 객체 검출기**. YOLOv7, YOLOv12(attention 중심), YOLO26(Ultralytics) 등으로 계속 발전 중
- 성능 그래프(p.50): x축 latency(ms/img), y축 COCO mAP50-95 → **왼쪽 위일수록 빠르고 정확**함. YOLO26이 같은 속도에서 이전 버전보다 높은 mAP

### 3.6 Transformer 기반 검출 — DETR

- feature 추출을 CNN 대신(또는 CNN 뒤에) **Transformer**로 하는 연구도 최근 많음
- **DETR(DEtection TRansformer)**: 이미지 → CNN으로 feature 추출 → **Transformer encoder-decoder** → 각 출력이 (class, bounding box)를 직접 출력
- anchor·NMS 같은 수작업 설계 없이 집합(set) 예측으로 검출함

---

## 4. Semantic Segmentation (의미 분할)

### 4.1 정의

- 이미지의 **모든 pixel에 class label**을 붙이는 문제
- **같은 class의 개체(instance)는 구별하지 않음** (소가 2마리여도 둘 다 그냥 "소")
- 출력 형태: 입력 3×H×W → 출력 **C×H×W** (C = class 수, 예: 1000). 각 pixel에서 C개 점수 중 가장 큰 class를 그 pixel의 label로 정함

### 4.2 방법들

| 방법 | 내용 | 문제점 |
|---|---|---|
| ① **Sliding Window** | 각 pixel을 중심으로 patch를 만들고 patch마다 CNN 분류 | 640×480 이미지면 CNN을 30만 번 이상 실행, 겹치는 patch에서 중복 convolution |
| ② **Fully Convolutional – Full Resolution** | FC layer 없이 conv만 쌓으면서 **feature map resolution을 계속 유지**, 마지막 layer를 C×H×W로 만듦 | 원본 해상도에서 계속 conv → 계산량이 매우 큼 |
| ③ **Down-sampling 후 Up-sampling** | conv·pooling으로 해상도를 줄였다가(encoder) 다시 키움(decoder) | up-sampling 방법이 고정 함수면 이미지 특성 반영 못 함 |

- ②번 관련 기출
  - Q. 각 layer에서 resolution을 유지하는 방법은? → **3×3 filter + padding** (stride 1)
  - Q. 학습 이미지 하나의 loss는? → **모든 pixel에 대해 loss(cross-entropy, MSE 등)를 구한 뒤 합(sum)** 함 → 일반 backpropagation 사용 가능

### 4.3 Up-sampling (Un-pooling) 방법

- **고정 함수(rule-based)** 방법
  - Nearest Neighbor: 값을 주변 칸에 그대로 복사
  - **Bed of Nails**: 한 칸(예: 왼쪽 위)에만 값을 넣고 나머지는 0
  - **Max Un-pooling**: down-sampling 때 max pooling에서 **최댓값이 있던 위치를 기억**했다가 그 위치에 값을 되돌려 넣음 (down/up이 짝(pair)을 이루는 대칭 구조 → 공간 정보를 보존)
- **학습 가능한 방법 — Transposed Convolution**
  - 위 방법들은 모두 고정 함수 → "**어떻게 un-pooling할지도 학습하자**"
  - up-sampling용 weight를 학습 이미지로부터 backpropagation으로 정함 → 이미지 특성에 맞는 up-sampling을 학습

### 4.4 Transposed Convolution

- 일반 convolution: **9개(3×3) 값으로 1개**를 만듦 → 해상도 감소
- Transposed convolution: **1개 값으로 9개(3×3)** 를 만듦 → 역방향으로 동작, 해상도 증가 (예: 5×5 → 7×7)
- 동작: 입력의 각 원소에 filter 값을 곱한 결과를 출력의 3×3 영역에 복사하고, **여러 개가 겹치는 위치는 합**함
  - 1차원 예: 입력 [a, b], filter [x, y, z], stride 2 → 출력 [ax, ay, az+bx, by, bz]
- 다른 이름: Deconvolution(정확한 역연산이 아니라 부적절한 이름), Upconvolution, Fractionally strided convolution, Backward strided convolution
- **U-Net**: encoder(down-sampling) – decoder(up-sampling, transposed conv) 대칭 구조. 같은 해상도의 encoder feature를 decoder로 이어붙여(skip connection) 공간 정보를 보존함

### 4.5 예시와 데이터셋

- 학습 데이터: **MS-COCO** (Microsoft Common Objects in Context)
- 응용 예: 자율주행 도로 장면 분할, 포장도로 **균열(crack) segmentation** (10,000×3,400 grey-scale 도로 이미지 → 균열 pixel 검출)

---

## 5. Instance Segmentation (개체 분할)

### 5.1 정의

- **어떤 pixel이 어떤 개체(instance)에 속하는지**까지 구분 (pixel-level accuracy)
- 개 2마리 + 고양이 1마리면 → "개1, 개2, 고양이"로 따로 분할
- 비교
  - Semantic segmentation: pixel마다 class, 개체 구분 X
  - Classification + Localization: 단일 객체
  - Object detection: 여러 객체, box만
  - **Instance segmentation: 여러 객체, 개체별 mask**

### 5.2 Mask R-CNN

- **객체 검출 후, 검출된 영역(region)별로 semantic segmentation을 돌리는 방식**
- 구조: Faster R-CNN + **mask branch**
  - CNN backbone → RPN → **RoI Align** → ① class 분류 + box 회귀 (C개 class, box 4×C) ② mask 예측 (예: 256×14×14 → conv → **C×14×14**, class별 mask)
- **RoI Align**
  - 기존 **RoI Pooling의 문제**: 좌표를 정수로 반올림(quantization)함
    - 예: 이미지 800 → feature map 25 (1/32). box 665 → 665/32 = 20.78 → **20**으로 버림, 다시 20/7 = 2.86 → **2**로 버림 → 위치 정보 손실
    - 분류에는 큰 문제가 없지만 pixel 단위 mask에는 오차가 큼
  - RoI Align: **반올림하지 않고** 실수 좌표 그대로 두고, 각 cell 안의 sampling point 값을 **bilinear interpolation**으로 계산 → 모든 target cell이 같은 크기 유지, 공간 위치 보존
  - 성능: AP 23.6 → 30.9 (+7.3), AP75 21.6 → 32.1 (+10.5) — 엄격한 IoU 기준일수록 개선 폭이 큼
- 결과: 이미지 안 객체를 **분류하면서 동시에 분할**함

---

## 6. Pose Estimation (자세 추정)

- 출력이 **고정된 개수의 위치(fixed number of positions)** 인 문제
  - 예: 14개 관절(joint, keypoint) – 머리, 어깨, 팔꿈치, 손목, 무릎, 발목 등
- 방법: CNN으로 feature vector(예: 4096차원) 추출 → 각 관절마다 (x, y) 좌표 출력 → 정답 좌표와 **L2 loss** → 모든 관절의 loss를 더해 전체 loss로 학습
- 여러 사람이 있는 경우: **사람 객체를 먼저 검출 → 잘라낸 영역에 pose estimation 적용** (검출 + 포즈 추정 결합)
- **OpenPose** (CMU, 2017): 실시간으로 여러 사람의 몸·손·얼굴·발 keypoint를 검출하는 오픈소스 라이브러리. pre-train된 모델 제공 (25개 body keypoint 모델 등)
- **MediaPipe** (Google): 얼굴 검출, Face Mesh, 손, Pose, Holistic, 객체 검출 등을 실시간 처리하는 오픈소스 ML 솔루션
- 응용 예: 동작 분류, 3D 아바타 생성, 청각장애인 수어 영상의 **비식별화**(얼굴 landmark + pose estimation으로 얼굴은 가리고 동작은 유지)
- 얼굴 표정·손가락 관절 등 사람에 특화된 네트워크들도 결국 **"conv로 특징 추출 + 목적별 head"** 라는 같은 구조임

---

## 7. 참고: 여러 종류의 Convolution

### 7.1 General Convolution의 하이퍼파라미터

- **Kernel size**: 보는 범위(receptive field). 2D에서는 보통 3×3
- **Stride**: kernel 이동 간격. 2로 하면 max pooling처럼 down-sampling 효과
- **Padding**: 가장자리 처리. (half) padding을 주면 출력 크기 = 입력 크기 유지
- 출력 크기 공식: **(N − F + 2P) / S + 1** (N 입력 크기, F filter 크기, P padding, S stride)
- **파라미터 수 = I × K × O** (I 입력 채널, K kernel 원소 수, O 출력 채널) + bias O개
  - feature map 해상도와는 **무관**함

### 7.2 Dilated (Atrous) Convolution

- kernel 원소 사이에 간격(dilation rate)을 둠
- dilation rate 2인 3×3 kernel = **5×5와 같은 시야**, 파라미터는 9개 그대로
- 같은 계산량으로 넓은 시야 → 실시간 segmentation에서 많이 씀

### 7.3 Transposed Convolution

- 4.4 참고. "upsampling은 역방향 strided convolution", factor f로 up-sampling = 입력 stride를 1/f로 하는 convolution
- filter를 bilinear 등으로 고정하지 않고 **학습**할 수 있어 end-to-end 학습 가능

### 7.4 Separable Convolution (Depthwise Separable)

- 목적: 계산량과 파라미터 수 감소 (Xception: 고속화, **MobileNet: 정확도를 유지하며 경량화**)
- 기호: K = kernel 크기, N = 입력 채널, M = 출력 채널, F = 출력 feature map 크기

| 종류 | 하는 일 | 계산량 | 파라미터 수 |
|---|---|---|---|
| 일반 Convolution | 공간 + 채널 방향 동시에 | K²·N·F²·M | K²·N·M |
| Depth-wise Conv | 채널마다 따로 공간 방향 conv | K²·F²·N | K²·N |
| Point-wise Conv (1×1) | 공간 방향 없이 채널 방향만 | N·F²·M | N·M |

- Separable = depth-wise + point-wise로 **분해(factorize)** 해서 따로 계산 후 합침
- 계산량: F²·N·K²·M → F²·N·M + F²·N·K² → K=3이고 M이 크면 약 **1/9**로 감소
  - 비율 = 1/M + 1/K² ≈ 1/9

---

## 8. 기출 문제 풀이 (p.79)

> 입력 229×229×3. Conv1은 11×11×3 filter 96개 (stride 1, no padding), POOL1은 3×3 max pooling. 각 layer의 feature map shape와 학습할 parameter 개수는?

| Layer | Shape | Parameter 개수 |
|---|---|---|
| Conv1 | **219×219×96** | **(11×11×3)×96 = 34,848** (bias 포함 시 +96 = 34,944) |
| POOL1 | **73×73×96** | **0** |

- Conv1 크기: (229 − 11 + 0)/1 + 1 = **219**, 채널 수 = filter 수 = 96
- POOL1: 3×3 pooling을 겹치지 않게(stride 3) 적용 → 219/3 = **73**, 채널은 그대로 96
- Pooling은 최댓값만 고르는 고정 연산이므로 **학습 파라미터가 없음**

---

## 9. 자가 점검 체크리스트

- [ ] Fully connected와 convolution layer의 연결 방식 차이, convolution의 장점(weight sharing, 공간 구조 보존)을 설명할 수 있는가?
- [ ] Pooling을 하는 이유와 pooling이 채널 수/해상도에 미치는 영향을 말할 수 있는가?
- [ ] filter의 "모양"과 "값" 중 학습되는 것은 무엇인지, 초기값은 어떻게 정하는지 아는가?
- [ ] 하위 layer와 상위 layer의 filter가 각각 어떤 특징을 찾는지 말할 수 있는가?
- [ ] VGG가 3×3 filter를 쌓는 이유, ResNet 잔차 연결(F(x)+x)이 깊은 학습을 가능하게 하는 이유를 아는가?
- [ ] 일반 합성곱과 변형 합성곱(deformable conv)의 차이, offset이 어떻게 정해지는지 설명할 수 있는가?
- [ ] Object detection의 출력, Backbone과 Head의 역할, 분류 손실과 위치 손실을 구분할 수 있는가?
- [ ] IoU를 계산할 수 있는가? (정답 24, 예측 24, 교집합 16 → 0.5) COCO AP의 정의를 아는가?
- [ ] R-CNN → Fast R-CNN → Faster R-CNN에서 각각 무엇이 개선됐는지(CNN 공유, RoI Pooling, RPN) 표로 정리할 수 있는가?
- [ ] RPN의 anchor, objectness 점수, 위치 보정값의 의미를 아는가?
- [ ] Two-stage(R-CNN 계열)와 One-stage(YOLO)의 차이와 YOLO가 빠른 이유를 말할 수 있는가?
- [ ] DETR의 기본 구조(CNN + Transformer encoder-decoder)를 아는가?
- [ ] Semantic segmentation과 instance segmentation의 차이를 예시로 설명할 수 있는가?
- [ ] Semantic segmentation의 세 가지 방법과 각각의 문제점, full resolution 유지 방법(3×3 + padding)과 loss 계산법(모든 pixel loss 합)을 아는가?
- [ ] Bed of nails, max un-pooling, transposed convolution의 차이와, transposed conv가 "1개로 9개를 만드는" 동작을 설명할 수 있는가?
- [ ] Mask R-CNN 구조와 RoI Pooling의 quantization 문제를 RoI Align이 어떻게 해결하는지 아는가?
- [ ] Pose estimation의 출력 형태와 loss(L2), 다인 포즈 추정 시 검출과의 결합 방법을 아는가?
- [ ] Conv 출력 크기 공식과 파라미터 수(I×K×O)를 이용해 기출 문제(219×219×96, 34,848 / 73×73×96, 0)를 직접 풀 수 있는가?
- [ ] Dilated conv, depthwise separable conv의 목적과 계산량 감소(약 1/9)를 설명할 수 있는가?
