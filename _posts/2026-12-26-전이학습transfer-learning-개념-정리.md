---
layout: post
title: "딥러닝의 치트키, 전이학습(Transfer Learning) 개념과 파이썬 코드 예제"
date: 2026-12-26
categories: [머신러닝, 딥러닝, 파이썬]
tags: [전이학습, TransferLearning, 텐서플로우, 딥러닝입문, 파이썬기초]
---

# 딥러닝의 치트키, 전이학습(Transfer Learning) 개념과 파이썬 코드 예제

안녕하세요, 개발자 여러분! AI와 머신러닝 공부를 하다 보면 **'전이학습(Transfer Learning)'**이라는 단어를 정말 자주 마주치게 됩니다. 

"이미 다른 사람이(또는 거대 기업이) 잘 만들어 둔 똑똑한 모델의 두뇌를 살짝 빌려와서, 내 입맛에 맞게 재활용한다!" 이것이 바로 전이학습의 핵심인데요. 오늘은 초보자분들도 눈높이에 맞춰 전이학습이 무엇인지, 왜 필요한지, 그리고 코드로 어떻게 구현하는지 친절하게 알아보겠습니다.

---

## 1. 전이학습이란 무엇인가요?

전이학습(Transfer Learning)을 한 문장으로 정의하면 다음과 같습니다.

> **"학습된(Pre-trained) 모델의 지식을 새로운 작업에 재사용하는 머신러닝 기법"**

우리가 자전거를 탈 줄 알면, 오토바이나 스쿠터를 탈 때 훨씬 쉽게 배우는 것과 비슷한 원리입니다. 이미 수백만 장의 사진을 보며 '선(Line)', '원(Circle)', '질감' 같은 시각적 특징을 완벽하게 이해한 모델이 있다면, 이 모델에게 개와 고양이를 구별하는 법을 가르치는 것은 아주 쉽겠죠?

### 왜 전이학습을 써야 할까요?
1. **데이터 부족 해결:** 처음부터 딥러닝 모델을 학습시키려면 수만 장, 수백만 장의 데이터가 필요합니다. 하지만 전이학습을 쓰면 수백 장의 적은 데이터로도 훌륭한 성능을 낼 수 있습니다.
2. **시간과 비용 절약:** 구글, 메타 같은 빅테크 기업이 수천 대의 GPU로 몇 주 동안 학습시킨 모델(Pre-trained Model)을 공짜로(또는 아주 적은 비용으로) 가져다 쓸 수 있습니다. 학습 시간을 며칠에서 몇 분으로 단축해 줍니다.

---

## 2. 전이학습의 핵심 동작 방식

딥러닝 모델(예: 이미지 분류 모델)은 보통 여러 층(Layer)으로 쌓여 있습니다.

* **앞쪽 층 (Lower Layers):** 이미지의 선, 모서리, 색상 등 기초적인 특징을 추출합니다. (어떤 이미지를 분석하든 공통으로 쓰이는 지식)
* **뒤쪽 층 (Upper Layers):** 추출된 특징을 조합해서 '이것은 강아지다', '이것은 자동차다' 같은 고수준의 판단을 내립니다. (특정 문제에 특화된 지식)

따라서 전이학습을 할 때는 **앞쪽 층은 얼려두고(Freeze - 가중치를 고정함), 내가 풀고자 하는 문제에 맞게 맨 마지막 층(Classifier)만 살짝 교체해서 내 데이터로 추가 학습(Fine-tuning)**을 진행합니다.

---

## 3. 파이썬으로 구현해보기 (TensorFlow / Keras)

말로만 들으면 감이 잘 안 오시죠? 파이썬의 대표적인 딥러닝 라이브러리인 Keras를 사용해서 가장 인기 있는 사전학습 모델 중 하나인 **MobileNetV2**를 이용한 전이학습 코드를 작성해 보겠습니다.

이 코드는 미리 학습된 MobileNetV2 모델을 불러와서, 우리가 가진 새로운 데이터(예: 고양이와 강아지 구분)에 맞게 마지막 분류기를 바꾸는 예제입니다.

```python
import tensorflow as tf
from tensorflow.keras.applications import MobileNetV2
from tensorflow.keras import layers, models

# 1. 사전학습된 MobileNetV2 모델 불러오기
# (ImageNet 데이터셋으로 학습되었으며, 분류기 부분인 include_top=False 로 제외합니다)
base_model = MobileNetV2(
    input_shape=(128, 128, 3), 
    include_top=False, 
    weights='imagenet'
)

# 2. 기존 모델의 가중치(weight)를 동결(Freeze)시킵니다.
# 이렇게 하면 이미 학습된 똑똑한 특징 추출기 부분이 학습 도중 망가지지 않습니다.
base_model.trainable = False

# 3. 새로운 작업에 맞는 맞춤형 분류기(Classifier) 레이어 추가하기
model = models.Sequential([
    base_model,                     # 똑똑한 눈 (기존 모델)
    layers.GlobalAveragePooling2D(), # 특징을 1차원 벡터로 압축
    layers.Dropout(0.2),            # 과적합(Overfitting) 방지용 드롭아웃
    layers.Dense(1, activation='sigmoid') # 고양이(0) vs 강아지(1) 이진 분류
])

# 4. 모델 컴파일하기
model.compile(
    optimizer='adam',
    loss='binary_crossentropy',
    metrics=['accuracy']
)

# 5. 모델 구조 확인하기
model.summary()

# (참고) 이후 model.fit(train_dataset, epochs=10) 코드를 통해
# 우리만의 데이터셋으로 파인튜닝(Fine-tuning)을 진행하면 됩니다!
```

---

## 4. 마무리하며

전이학습은 현대 머신러닝 개발에서 빼놓을 수 없는 핵심 기술입니다. 처음부터 무언가를 만들려고 고생하기보다, 이미 세상에 나와 있는 훌륭한 오픈소스 모델들을 전이학습을 통해 내 프로젝트에 녹여내는 능력이 훨씬 중요해졌습니다.

오늘 배운 개념을 바탕으로, 여러분만의 멋진 AI 프로젝트에 전이학습을 적용해 보세요! 질문이 있으시다면 언제든 댓글로 남겨주세요. 감사합니다.

---