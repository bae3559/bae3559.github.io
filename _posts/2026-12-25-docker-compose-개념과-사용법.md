---
layout: post
title: "Docker Compose 개념과 친절한 사용법: 여러 개의 컨테이너를 한 번에 관리하기"
date: 2026-12-25
categories: [Docker, DevOps, Backend]
tags: [Docker, DockerCompose, 도커, 도커컴포즈, 개발환경]
---

# Docker Compose 개념과 친절한 사용법: 여러 개의 컨테이너를 한 번에 관리하기

안녕하세요, 개발 블로그에 오신 것을 환영합니다! 지난 시간에는 도커(Docker)의 기초 개념과 단일 컨테이너를 실행하는 방법에 대해 알아보았는데요. 

실제 웹 서비스 개발을 하다 보면 웹 서버, 데이터베이스, 캐시 서버 등 여러 개의 컨테이너를 동시에 띄워야 하는 상황이 생깁니다. 이때마다 각각의 컨테이너를 하나씩 `docker run` 명령어로 실행하는 것은 매우 번거롭고 실수하기 쉽죠. 

그래서 오늘은 이러한 고민을 해결해 주는 **Docker Compose(도커 컴포즈)**의 개념과 사용법을 초보자의 눈높이에 맞춰 아주 쉽게 알아보겠습니다!

---

## 1. Docker Compose란 무엇인가요?

**Docker Compose**는 여러 개의 도커 컨테이너를 하나의 파일로 정의하고, 단 한 번의 명령어로 동시에 생성하고 실행할 수 있게 해주는 도구입니다.

쉽게 비유하자면, 단일 도커가 '레고 블록 하나'라면, 도커 컴포즈는 **'설명서를 보고 여러 레고 블록을 조립해 완성품을 만드는 과정'**이라고 할 수 있습니다. 

### 왜 Docker Compose를 써야 할까요?
1. **간편한 설정**: 복잡한 `docker run` 명령어들을 하나의 설정 파일(`yaml`)에 정리할 수 있습니다.
2. **동시 제어**: 명령어 한 줄(`docker compose up`)로 모든 컨테이너를 켜고, 끌 수 있습니다.
3. **네트워크 자동화**: 컴포즈로 실행된 컨테이너들은 자동으로 같은 네트워크에 속하게 되어 서로 통신하기가 매우 편리해집니다.

---

## 2. Docker Compose 사용해보기 (실습 예제)

간단하게 파이썬(Python) 플라스크(Flask) 웹 서버와 레디스(Redis) 캐시 서버를 동시에 띄우는 프로젝트를 만들어 보겠습니다.

### Step 1: 프로젝트 폴더 및 파일 준비하기
적당한 위치에 새 폴더를 만들고, 그 안에 아래의 파일들을 생성해 주세요.

- `app.py` (파이썬 애플리케이션 코드)
- `requirements.txt` (파이썬 라이브러리 목록)
- `Dockerfile` (도커 이미지 빌드 파일)
- `docker-compose.yml` (도커 컴포즈 설정 파일)

### Step 2: 코드 작성하기

먼저 간단한 파이썬 플라스크 코드를 작성합니다. `app.py` 파일을 열고 아래 코드를 입력해 주세요.

```python
from flask import Flask
import redis

app = Flask(__name__)
# 'redis'는 나중에 도커 컴포즈에서 설정할 서비스 이름입니다.
cache = redis.Redis(host='redis', port=6379)

@app.route('/')
def hello():
    # 방문 횟수를 카운트해서 보여주는 예제
    count = cache.incr('hits')
    return f'안녕하세요! 이 페이지에 총 {count}번 방문하셨습니다.'

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

다음으로 필요한 라이브러리를 적어둘 `requirements.txt` 파일을 만듭니다.

```python
flask
redis
```

도커 이미지를 만들기 위한 `Dockerfile`도 작성합니다.

```python
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

### Step 3: 대망의 `docker-compose.yml` 작성하기

이제 가장 중요한 도커 컴포즈 설정 파일을 작성할 차례입니다. 프로젝트 루트 디렉토리에 `docker-compose.yml` 파일을 만들고 아래 내용을 작성해 주세요.

```yaml
version: '3.8'

services:
  # 웹 애플리케이션 서비스 정의
  web:
    build: .
    ports:
      - "5000:5000"
    volumes:
      - .:/app
    depends_on:
      - redis

  # 레디스 데이터베이스 서비스 정의
  redis:
    image: "redis:alpine"
```

* **`services`**: 함께 실행할 컨테이너들을 정의하는 곳입니다. 여기서는 `web`과 `redis` 두 개를 정의했습니다.
* **`build: .`**: 현재 폴더에 있는 `Dockerfile`을 이용해 이미지를 빌드합니다.
* **`ports`**: 호스트 컴퓨터와 컨테이너 간의 포트를 연결합니다. (내 컴퓨터 5000번 포트 -> 컨테이너 5000번 포트)
* **`depends_on`**: 서비스 간의 실행 순서를 조절합니다. `web` 서비스는 `redis`가 먼저 실행된 후에 켜지게 됩니다.

---

## 3. Docker Compose 기본 명령어

설정이 끝났다면 터미널을 열고 프로젝트 폴더로 이동한 뒤, 아래 명령어를 입력해 보세요.

### 1) 컨테이너 실행하기 (백그라운드 모드)
```bash
docker compose up -d
```
이 명령어 하나로 이미지가 빌드되고, 웹 서버와 레디스 컨테이너가 동시에 백그라운드에서 실행됩니다. 이제 브라우저에 `http://localhost:5000`을 접속해 보면 정상적으로 작동하는 것을 확인할 수 있습니다!

### 2) 실행 중인 컨테이너 목록 확인하기
```bash
docker compose ps
```

### 3) 로그 확인하기
```bash
docker compose logs -f
```

### 4) 컨테이너 중지 및 삭제하기
```bash
docker compose down
```
작업이 끝나고 컨테이너를 깔끔하게 정리하고 싶을 때 사용합니다. 생성된 네트워크와 컨테이너가 안전하게 정돈됩니다.

---

## 마무리하며

오늘은 여러 개의 도커 컨테이너를 관리하는 필수 도구인 **Docker Compose**의 개념과 사용법을 알아보았습니다. 설정 파일(`docker-compose.yml`) 하나로 복잡한 개발 환경을 뚝딱 구축할 수 있다는 점이 정말 매력적이지 않나요?

처음에는 YAML 파일 문법이나 설정값들이 낯설 수 있지만, 몇 번 직접 작성해 보면 금방 익숙해지실 겁니다. 여러분의 로컬 개발 환경 구축에 이 글이 큰 도움이 되었기를 바랍니다. 

다음에도 더 유익하고 알찬 개발 이야기로 찾아오겠습니다. Happy Coding!