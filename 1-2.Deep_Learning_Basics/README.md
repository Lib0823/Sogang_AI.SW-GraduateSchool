# Deep Learning Basics

<br/>

서강대학교 AI·SW 대학원 **딥러닝 기초(GITA385)** 강의 내용을 정리한 저장소입니다.
담당 교수는 낭종호(`jhnang@sogang.ac.kr`)이며, DNN의 기본 동작 원리에서 출발해
CNN, RNN/LSTM, Attention, Transformer, Self-supervised Learning, 생성 AI
(LLM · Stable Diffusion)까지의 구조와 학습 방법·응용을 다룹니다. 각 주차 노트는
`NN-주제.md` 형태의 단일 마크다운 파일로 정리합니다.

<br/>

> *이 저장소의 자료는 학습 및 개인 복습 목적으로 정리한 것이며, 실제 강의
> 내용과 표현상 차이가 있을 수 있습니다.*

<br/>

## 강의 개요

| 항목 | 내용 |
|------|------|
| 학수번호 | GITA385 |
| 학기 | 2026년 2학기 |
| 학점 | 2학점 |
| 시간 | 월 18:30~20:00 (AS1003) |
| 난이도 | 기초 |
| 수업형태 | 강의 100% (중간 전 대면 · 중간 후 ZOOM 실시간) |
| 평가 | 중간고사 40% · 기말고사 40% · 과제물 10% · 참여도 10% |

**선수 학습 권장**: 선형대수, 미적분, 확률·통계, Python 프로그래밍

**참고문헌**

- Stanford CS231n (2017 Spring) *Convolutional Neural Networks for Visual Recognition*
  — 기본 교재 ([link](http://cs231n.stanford.edu/2017/))
- 강의 자료: cyber.sogang.ac.kr

<br/>

## 목록

링크가 걸린 항목은 정리가 끝난 주차입니다. 실제 진행은 강의계획서의 주차 구분과 조금씩
어긋나서, 2주차 후반부에 3주차 주제(Loss Function & Optimization)의 도입부를,
3주차 후반부에 4주차 주제(Backpropagation)의 도입부를 먼저 다뤘습니다. 4주차에는
Lecture 4 전체와 5주차 주제인 Lecture 5(Training Neural Networks, Part 1) 전체를
이어서 다뤘기 때문에 두 주차 내용이 한 노트에 정리되어 있습니다. 6주차도 마찬가지로
Lecture 6(Training Neural Networks, Part 2) 후반부와 7주차 주제인 Lecture 7
(Self-supervised Learning) 전체를 함께 다뤘습니다.

8주차 이후에는 강의자료 하나를 두 노트에 나눠 정리한 경우가 있습니다. Lecture 8
(CNN & Object Detection/Segmentation)은 08·09 노트, Lecture 11(LLM)은 11·12 노트,
Lecture 12(VAE, GAN, Diffusion)는 13·14 노트에 있습니다. 8주차는 강의계획서상 중간 시험
주차이지만, 이 목록에서는 Lecture 8 전반부 노트가 08번을 씁니다.

| 주차 | 주제 | 정리 |
|------|------|------|
| 01 | [인공 지능과 기계 학습 소개](./01-ai-and-machine-learning.md) | 완료 |
| 02 | [Image Classification Pipeline](./02-image-classification.md) | 완료 (K-NN, Linear Classifier, 중간고사 기출 포함) |
| 03 | [Loss Function and Optimization](./03-loss-function-and-optimization.md) | 완료 (SVM/Softmax Loss, Regularization, Gradient Descent, Backpropagation 도입부 포함) |
| 04 | [Backpropagation and Neural Networks](./04-backpropagation-and-training.md) | 완료 (Computational Graph, 2-layer NN 구현, Activation Function, Weight Initialization, Batch Normalization, Hyperparameter 탐색 포함) |
| 05 | Training Neural Network 1 | [04 노트](./04-backpropagation-and-training.md) Part B에 포함 |
| 06 | [Fancier Optimization, Regularization, Transfer Learning](./06-optimization-and-self-supervised-learning.md) | 완료 (SGD의 문제점, Momentum/Nesterov/AdaGrad/RMSProp/Adam, Dropout, Data Augmentation, Transfer Learning 포함) |
| 07 | Self-Supervised Learning (자기 지도 학습) | [06 노트](./06-optimization-and-self-supervised-learning.md) 후반부에 포함 (Pretext Task, Contrastive Learning, NLP SSL) |
| 08 | [CNN 기초와 CNN Architectures](./08-convolutional-neural-network.md) *(계획서: 《중간 시험》)* | 완료 (FC Layer의 한계, Convolution/Pooling, 출력 크기·파라미터 수 공식, Receptive Field, LeNet-5/AlexNet/VGG-16/ResNet/InternImage 포함) |
| 09 | [Object Detection, Segmentation, Pose Estimation](./09-object-detection-segmentation.md) *(계획서: CNN 개념 및 구조)* | 완료 (CNN 복습, Deformable Convolution, IoU/mAP, R-CNN 계열, YOLO, DETR, Semantic/Instance Segmentation, Mask R-CNN, 기출 문제 풀이 포함) |
| 10 | [RNN & LSTM, Attention & Transformer](./10-rnn-lstm-attention-transformer.md) | 완료 (Word Embedding, Long-Term Dependency, LSTM/GRU, Seq2Seq, Self-/Cross-Attention, Multi-Head Attention, Positional Encoding, ViT 포함) |
| 11 | [Text 생성 AI (Large Language Model) - 1](./11-generative-models-llm.md) | 완료 (언어 모델의 역사, LLM의 기준과 분류, Decoder-Only/Encoder-Only/Encoder-Decoder 구조, GPT, Hallucination, 대화와 토큰 증가 포함) |
| 12 | [Text 생성 AI (Large Language Model) - 2](./12-rag-fine-tuning-multi-modal.md) | 완료 (Pre-Training 방식 3가지, RAG, Fine-Tuning과 LoRA, Prompt Engineering과 CoT, Multi-Modal LLM, LLM의 한계 포함) |
| 13 | [Image 생성 AI (GAN/Diffusion 기반 모델) - 1](./13-manifold-explicit-density-gan.md) | 완료 (Manifold Hypothesis, PixelRNN/PixelCNN, AutoEncoder, VAE와 Reparameterization Trick, GAN 포함) |
| 14 | [Image 생성 AI (GAN/Diffusion 기반 모델) - 2](./14-vae-gan-diffusion.md) | 완료 (Conditional GAN, pix2pix, Cycle GAN, StyleGAN, Generative Model Trilemma, Diffusion/DDPM, Stable Diffusion, CLIP 포함) |
| 15 | [Deep Neural Network 경량화](./15-deep-neural-network-compression.md) | 완료 (Pruning, Sparse Representation, Quantization/Binarization, Knowledge Distillation, NAS 포함) |
| 16 | 《기말 시험》 | — |

<br/>

### 복습 · 시험 대비

| 구분 | 문서 | 비고 |
|------|------|------|
| 시험 대비 | [중간시험 완성 가이드](./midterm-study-guide.md) | 배운 범위(1~7주차)만. 블록 1~9 약 4시간. 기출(배운 범위) + 6~7주차 예상 문제, 접이식 모범 답안 |
| 시험 대비 | [중간시험 A4 정리지](./midterm-cheat-sheet.md) | 시험장 지참용 손글씨 2면 분량. 공식·숫자·서술형 답안 뼈대 |
| 시험 대비 | [기말시험 완성 가이드 (PDF)](./final-study-guide.pdf) | 기말 범위(8~15주차). 블록 0~10 약 6시간. 기말 기출 5회분 + 다른 학기 중간에 나온 CNN·Pose 문항 + 예상 문제, 모범 답안 |
| 시험 대비 | [기말시험 A4 정리지 (PDF)](./final-cheat-sheet.pdf) | 시험장 지참용 손글씨 1면 분량. 기말 출제 빈도순 15문항, 문항별 답안 키워드와 기출 숫자만. 2쪽은 자리가 남을 때 쓰는 추가 3문항 |
