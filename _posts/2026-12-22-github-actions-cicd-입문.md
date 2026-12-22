---
layout: post
title: "GitHub Actions CI/CD 입문: 초보자를 위한 자동화 배포 가이드"
date: 2026-12-22
categories: [개발, DevOps, GitHub Actions]
tags: [CI/CD, 자동화, GitHub, 파이썬, 개발초보]
---

# GitHub Actions CI/CD 입문: 초보자를 위한 자동화 배포 가이드

안녕하세요, 개발 블로그의 [작가]입니다! 개발을 하다 보면 코드를 수정할 때마다 테스트하고, 서버에 접속해서 배포하는 과정이 꽤나 번거롭고 반복적이라는 것을 느끼게 됩니다. "이런 반복 작업을 컴퓨터가 대신해 주면 얼마나 좋을까?"라는 고민에서 출발한 것이 바로 **CI/CD**입니다.

오늘은 GitHub에서 제공하는 강력한 자동화 도구인 **GitHub Actions**를 이용해 CI/CD 파이프라인을 구축하는 방법을 아주 쉽게 알아보겠습니다.

---

## 1. CI/CD란 무엇인가요?

본격적으로 코드를 작성하기 전에, 용어부터 간단히 짚고 넘어갈까요?

*   **CI (Continuous Integration, 지속적 통합):** 개발자들이 코드를 작성하고 중앙 저장소(예: GitHub)에 병합할 때마다 자동으로 빌드하고 테스트를 수행하여 코드의 오류를 빠르게 발견하는 과정입니다.
*   **CD (Continuous Deployment/Delivery, 지속적 배포/전달):** 테스트를 통과한 코드를 자동으로 실제 서버나 서비스에 배포하여 사용자에게 빠르게 전달하는 과정입니다.

결과적으로 CI/CD를 도입하면 **"코드만 올리면 테스트와 배포는 알아서 끝나는"** 아름다운 개발 환경을 만들 수 있습니다.

---

## 2. GitHub Actions 핵심 개념 이해하기

GitHub Actions를 사용하기 위해 꼭 알아야 할 용어들이 있습니다.

1.  **Workflow (워크플로우):** 자동화된 전체 프로세스를 의미합니다. 하나 이상의 작업(Job)으로 구성되며, YAML 파일로 작성됩니다.
2.  **Event (이벤트):** 워크플로우를 실행시키는 트리거입니다. (예: `push`, `pull_request` 등)
3.  **Job (잡):** 여러 개의 Step으로 구성된 작업 단위입니다. 기본적으로 병렬로 실행됩니다.
4.  **Step (스텝):** Job 안에서 순차적으로 실행되는 개별 명령어나 액션입니다.

---

## 3. 간단한 파이프라인 구축하기 (코드 예제)

그럼, 파이썬(Python) 프로젝트를 기준으로 코드가 푸시될 때마다 테스트를 실행하는 간단한 워크플로우를 만들어 보겠습니다.

GitHub 저장소의 루트 디렉토리에 `.github/workflows/ci.yml` 파일을 만들고 아래 코드를 작성해보세요.

```python
# .github/workflows/ci.yml 파일 예시
name: Python CI/CD Example

# 1. 어떤 이벤트가 발생했을 때 워크플로우를 실행할까요?
on:
  push:
    branches: [ main ]  # main 브랜치에 푸시될 때
  pull_request:
    branches: [ main ]  # main 브랜치로 PR이 열릴 때

# 2. 실제로 실행할 작업들을 정의합니다.
jobs:
  build-and-test:
    runs-on: ubuntu-latest  # 최신 우분투 환경에서 실행

    steps:
    # 스텝 1: 내 GitHub 저장소의 코드를 가상 환경으로 불러오기
    - name: Checkout repository
      uses: actions/checkout@v3

    # 스텝 2: 파이썬 환경 설정하기
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.9'

    # 스텝 3: 필요한 라이브러리(의존성) 설치하기
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install pytest

    # 스텝 4: 테스트 코드 실행하기
    - name: Run tests with pytest
      run: |
        pytest
```

이 코드를 저장하고 GitHub에 푸시하는 순간, 저장소의 **[Actions]** 탭에서 로봇이 알아서 코드를 검사하고 테스트하는 모습을 확인할 수 있습니다! 테스트가 실패하면 빨간불이 켜지고, 성공하면 초록불이 켜져 코드의 안정성을 눈으로 쉽게 확인할 수 있습니다.

---

## 4. 마치며

오늘은 GitHub Actions를 활용해 CI/CD의 기본 개념을 익히고, 파이썬 테스트 자동화 파이프라인을 직접 만들어 보았습니다. 처음에는 설정 파일(YAML)이 낯설게 느껴질 수 있지만, 한번 구축해두면 앞으로의 개발 생산성이 엄청나게 향상되는 것을 경험하실 수 있습니다.

다음에는 이 코드를 AWS나 릴리즈 서버에 자동으로 배포(CD)하는 방법까지 확장해서 다뤄보겠습니다. 궁금한 점이 있다면 언제든 댓글로 남겨주세요! 감사합니다.