---
layout: post
title: "[Deep Learning] 딥러닝의 게임 체인저, Attention 메커니즘 개념 완벽 정리!"
date: 2026-12-14
categories: [Deep Learning, Natural Language Processing]
tags: [Attention, 딥러닝, 파이썬, 자연어처리, 머신러닝]
---

# [Deep Learning] 딥러닝의 게임 체인저, Attention 메커니즘 개념 완벽 정리!

안녕하세요, 개발자 여러분! 딥러닝 공부를 하다 보면 'Attention(어텐션)'이라는 단어를 정말 자주 마주치게 됩니다. 특히 자연어 처리(NLP) 분야에서는 혁명과도 같은 기술인데요. 

오늘은 딥러닝 초보자분들도 눈높이에 맞춰 **Attention 메커니즘이 무엇인지**, 왜 필요하며 어떻게 작동하는지 아주 친절하게 알아보겠습니다.

---

## 1. Attention 메커니즘이란? (인간의 시선처럼!)

우리가 긴 문장을 읽을 때, 전체 단어를 똑같은 집중도로 읽나요? 아닙니다. 핵심이 되는 단어에 더 집중(Attention)하고, 나머지 단어는 흐름으로 파악합니다.

초기의 인공신경망(특히 RNN이나 LSTM)은 문장을 읽을 때 문제가 하나 있었습니다. **"문장이 너무 길어지면 앞부분의 내용을 까먹는다"**는 것이었죠. 이를 해결하기 위해 나온 개념이 바로 **Attention 메커니즘**입니다.

Attention의 핵심 아이디어는 간단합니다. 
> *"결과를 예측할 때, 입력 문장의 모든 단어를 똑같이 보지 말고, **지금 예측하려는 단어와 가장 관련이 있는 입력 단어에 더 집중(Weight)하자!**"*

---

## 2. Seq2Seq와 Attention의 등장

기존의 번역 모델(Seq2Seq)은 입력 문장을 통째로 압축해서 하나의 커다란 벡터(Context Vector)로 만든 뒤, 그 벡터 하나만으로 번역을 시작했습니다. 

이 방식은 압축 과정에서 정보 손실이 발생할 수밖에 없었죠. 5단어든 50단어든 똑같은 크기의 벡터에 구겨 넣어야 했으니까요.

반면, **Attention**은 매 순간(단어를 하나씩 번역할 때마다) 입력 문장의 **모든 단어들을 다시 한번 참고**합니다. "이번 단어를 번역할 때는 입력 문장의 3번째 단어가 가장 중요하네?" 하고 가중치를 부여하는 것입니다.

---

## 3. Python으로 구현하는 아주 단순한 Attention 개념

수학 공식은 잠시 내려놓고, 코드로 Attention의 핵심 개념을 아주 단순하게 구현해 보겠습니다. 단어들의 유사도를 구하고, 그 유사도만큼 가중치를 곱해주는 원리입니다.

```python
import numpy as np

def softmax(x):
    """소프트맥스 함수: 점수들을 확률(합이 1인 값)로 변환합니다."""
    exp_x = np.exp(x - np.max(x))
    return exp_x / np.sum(exp_x)

def simple_attention(query, keys, values):
    """
    아주 단순화된 Attention 메커니즘 예제
    - query: 현재 내가 집중하고 있는 정보 (예: 디코더의 현재 상태)
    - keys: 비교 대상이 되는 입력 정보들 (예: 인코더의 모든 출력들)
    - values: 실제로 가져다 쓸 정보들 (보통 keys와 동일)
    """
    # 1. 스코어 계산: Query와 각 Key의 유사도를 구합니다 (내적 사용)
    scores = np.dot(keys, query)
    
    # 2. 가중치(Attention Weights) 계산: 소프트맥스를 통해 확률값으로 변환
    attention_weights = softmax(scores)
    
    # 3. 컨텍스트 벡터 계산: 가중치를 Values에 곱해 최종 정보 생성
    # 중요도가 높은 값은 더 강하게 반영됩니다.
    context_vector = np.sum(values * attention_weights[:, None], axis=0)
    
    return attention_weights, context_vector

# 예제 데이터 설정
# 입력 단어 3개의 벡터 (Keys & Values)
keys = np.array([
    [1.0, 0.0, 1.0],  # "나는"
    [0.0, 1.0, 1.0],  # "사과를"
    [1.0, 1.0, 0.0]   # "먹는다"
])
values = keys

# 현재 번역 중인 디코더의 상태 (Query)
query = np.array([0.5, 0.5, 1.0])

# Attention 실행
weights, context = simple_attention(query, keys, values)

print("--- Attention 결과 ---")
print(f"각 단어별 집중도(Weights): {weights}")
print(f"최종 생성된 Context Vector: {context}")
```

위 코드를 실행해보면, Query와 가장 유사한 Key에 더 높은 가중치(확률)가 부여되고, 그에 따라 Context Vector가 만들어지는 것을 볼 수 있습니다. 이것이 바로 Attention의 뼈대입니다!

---

## 4. 마무리하며

오늘 우리는 Attention 메커니즘의 기본 개념과 간단한 파이썬 코드를 살펴보았습니다. 

* **기존 방식:** 긴 문장을 하나의 고정된 벡터로 압축 (정보 손실 발생)
* **Attention 방식:** 매 순간 필요한 입력 단어에 집중하여 정보를 동적으로 가져옴

이 Attention 메커니즘은 오늘날 자연어 처리의 패러다임을 바꾼 **Transformer(트랜스포머)** 모델의 근간이 됩니다. (유명한 ChatGPT의 'GPT'도 이 트랜스포머 기반이죠!) 

오늘 배운 기본 개념을 탄탄히 다져두시면, 앞으로 트랜스포머나 대형 언어 모델(LLM)을 공부하실 때 훨씬 수월하실 겁니다. 질문이 있다면 언제든 댓글로 남겨주세요. 행복한 코딩 하세요!

---