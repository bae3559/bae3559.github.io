---
layout: post
title: "GitHub Actions CI/CD 입문: 초보자를 위한 자동화 배포 가이드"
date: 2026-12-12
categories: [개발, DevOps]
tags: [GitHubActions, CICD, 자동화, 파이썬]
---

# GitHub Actions CI/CD 입문: 초보자를 위한 자동화 배포 가이드

안녕하세요, 개발자 여러분! 🚀
프로젝트를 개발하다 보면 코드를 수정할 때마다 테스트를 돌리고, 서버에 직접 접속해서 배포하는 과정이 꽤나 번거롭고 반복적이라는 것을 느끼게 됩니다. "이 과정을 알아서 해주는 요정이 있으면 얼마나 좋을까?" 하고 생각해보셨나요?

그 요정이 바로 오늘 소개해드릴 **GitHub Actions**입니다! 오늘은 CI/CD의 기본 개념부터 간단한 파이프라인을 구축하는 방법까지 아주 쉽게 알아보겠습니다.

---

## 1. CI/CD가 도대체 무엇인가요?

본격적으로 들어가기 전에 용어부터 정리해 봅시다. 초보자분들을 위해 아주 쉽게 풀어볼게요.

* **CI (Continuous Integration, 지속적 통합):** 개발자들이 코드를 작성하고 수정할 때마다 자동으로 빌드하고 테스트하는 과정입니다. "내 코드가 다른 사람의 코드와 잘 합쳐지는지, 에러는 없는지" 매번 검사해 줍니다.
* **CD (Continuous Deployment / Delivery, 지속적 배포/전달):** 테스트를 통과한 코드를 자동으로 사용자나 실제 서버에 배포하는 과정입니다. 이제 수동으로 FTP를 쓰거나 서버에 SSH로 접속해 `git pull`을 할 필요가 없어집니다!

즉, **CI/CD**란 코드를 작성하고 저장소에 올리기만 하면, 테스트부터 배포까지의 모든 과정을 **자동화**하는 마법 같은 시스템입니다.

---

## 2. GitHub Actions란?

**GitHub Actions**는 GitHub가 제공하는 강력한 CI/CD 도구입니다. 별도의 복잡한 서버 구축 없이, 우리가 코드를 저장하는 그 GitHub 안에서 바로 자동화 파이프라인을 돌릴 수 있습니다. 

GitHub 저장소에 특정 이벤트(예: `git push`나 Pull Request 생성 등)가 발생하면, 우리가 미리 설정해 둔 스크립트(Workflow)가 실행되는 방식입니다.

---

## 3. 실습: 파이프라인 만들어보기 (Python 기준)

그럼 간단한 Python 프로젝트를 가정하고, 코드가 푸시될 때마다 자동으로 테스트를 실행하는 GitHub Actions 워크플로우를 만들어 보겠습니다.

### 단계 1: 프로젝트 구조 만들기
프로젝트 루트 디렉토리에 `.github/workflows` 폴더를 만들고, 그 안에 `ci.yml` 파일을 생성합니다.

```text
my-project/
├── .github/
│   └── workflows/
│       └── ci.yml
├── main.py
└── test.py
```

### 단계 2: 간단한 파이프라인 작성하기
`ci.yml` 파일을 열고 아래와 같이 작성해 줍니다. 이 코드는 코드가 푸시되면 Python 환경을 구축하고 테스트를 실행하는 역할을 합니다.

```yaml
name: Python CI

# 어떤 이벤트가 발생했을 때 이 워크플로우를 실행할 것인가?
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

# 실제로 실행될 작업(Job)들
jobs:
  build:
    runs-on: ubuntu-latest # 어떤 운영체제 환경에서 실행할 것인가?

    steps:
    # 1. 내 저장소의 코드를 가상 서버로 가져오기
    - name: Checkout code
      uses: actions/checkout@v3

    # 2. Python 환경 설정
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.10'

    # 3. 필요한 라이브러리 설치
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install pytest

    # 4. 테스트 실행 (예: pytest)
    - name: Run tests
      run: |
        pytest
```

---

## 4. 코드가 어떻게 실행되나요?

위 코드를 작성해서 GitHub 저장소에 `push`하는 순간, GitHub 웹사이트의 **Actions** 탭으로 이동해 보세요. 

우리가 작성한 `Python CI` 워크플로우가 실시간으로 실행되는 모습을 볼 수 있습니다. 
1. Ubuntu 가상 환경이 켜지고,
2. 코드가 다운로드되며,
3. 파이썬이 설치되고,
4. `pytest` 명령어가 실행되어 테스트 결과(성공/실패)를 알려줍니다.

만약 테스트가 실패한다면? GitHub은 이메일 등으로 알림을 보내주어 잘못된 코드가 배포되는 것을 막아줍니다.

---

## 5. 마치며

오늘은 GitHub Actions를 이용해 CI/CD의 기본 개념을 익히고, 간단한 자동화 워크플로우를 작성해 보았습니다. 

처음에는 설정 파일(YAML) 작성하는 것이 낯설고 어렵게 느껴질 수 있지만, 한번 익혀두면 반복적인 작업에서 해방되어 개발에만 온전히 집중할 수 있는 강력한 무기가 됩니다. 여러분의 프로젝트에도 오늘 바로 적용해 보세요! 

감사합니다. 다음 포스팅에서 더 유익한 내용으로 만나요! 👋