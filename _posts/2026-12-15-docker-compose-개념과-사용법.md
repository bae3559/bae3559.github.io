---
layout: post
title: "Docker Compose 개념과 사용법: 여러 개의 컨테이너를 한 번에 관리하기"
date: 2026-12-15
categories: [Docker, DevOps, Backend]
tags: [도커, 도커컴포즈, DockerCompose, 컨테이너, 백엔드개발]
---

# Docker Compose 개념과 사용법: 여러 개의 컨테이너를 한 번에 관리하기

안녕하세요, 개발자 여러분! 지난 시간에 도커(Docker)의 기본 개념과 컨테이너를 다루는 방법에 대해 알아보았습니다. 하나의 애플리케이션을 실행할 때는 도커 명령어 하나면 충분했죠. 

하지만 실제 개발 현장에서는 어떨까요? 웹 서버 하나만 띄우는 경우는 드뭅니다. 보통은 웹 서버, 데이터베이스(MySQL, PostgreSQL 등), 캐시 서버(Redis) 등 여러 개의 컨테이너가 유기적으로 함께 작동해야 합니다. 

이때, 컨테이너마다 일일이 `docker run` 명령어를 치는 것은 너무 번거롭고 실수하기 쉽습니다. 이 문제를 해결해 주는 마법 같은 도구가 바로 **Docker Compose(도커 컴포즈)**입니다. 오늘 초보자의 눈높이에 맞춰 완벽하게 정리해 드리겠습니다!

---

## 1. Docker Compose란 무엇인가요?

**Docker Compose**는 다중 컨테이너 Docker 애플리케이션을 정의하고 실행하기 위한 도구입니다. 

쉽게 비유하자면, `Dockerfile`이 **"요리 재료를 손질하는 레시피"**라면, `Docker Compose`는 **"레스토랑 전체의 주방 운영 매뉴얼"**이라고 할 수 있습니다. 

여러 개의 컨테이너 설정(네트워크, 볼륨, 환경 변수 등)을 YAML 파일 하나에 작성해 두고, 명령어 단 한 번으로 이 모든 컨테이너를 동시에 생성하고 실행할 수 있습니다.

---

## 2. 왜 Docker Compose를 써야 할까요?

1. **간편한 관리**: 명령어 하나(`docker compose up`)로 모든 컨테이너를 켜고 끌 수 있습니다.
2. **버전 관리**: 설정 내용을 YAML 파일로 저장하기 때문에 Git 등으로 소스코드와 함께 버전 관리가 가능합니다.
3. **재현성**: 나와 동료가 똑같은 환경에서 개발할 수 있습니다. "내 컴퓨터에선 되는데?"라는 핑계는 이제 그만!

---

## 3. 간단한 실습: Python Flask와 Redis 연동하기

백문이 불여일견! Python으로 만든 간단한 웹 서버와 방문자 수를 카운트하는 Redis 컨테이너를 Docker Compose로 띄워보겠습니다.

### 단계 1: 프로젝트 폴더 구조 만들기
적당한 곳에 폴더를 만들고 아래와 같이 파일을 준비합니다.

```text
my-project/
├── app.py
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```

### 단계 2: 코드 작성하기

먼저 Python Flask 앱 코드인 `app.py`를 작성합니다. (요청이 올 때마다 Redis의 방문자 카운트를 1씩 올립니다.)

```python
from flask import Flask
import redis
import os

app = Flask(__name__)
# Redis 컨테이너와 연결 (호스트 이름을 'redis'로 지정합니다)
cache = redis.Redis(host='redis', port=6379)

def get_hit_count():
    retries = 5
    while True:
        try:
            return cache.incr('hits')
        except redis.exceptions.ConnectionError as exc:
            if retries == 0:
                raise exc
            retries -= 1
            time.sleep(0.5)

@app.route('/')
d
    count = get_hit_count()
    return f'안녕하세요! 이 페이지는 {count}번 방문되었습니다.\n'

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

다음은 필요한 라이브러리 목록인 `requirements.txt`입니다.

```text
flask
redis
```

도커 이미지 빌드를 위한 `Dockerfile`도 작성합니다.

```text
FROM python:3.9-slim
WORKDIR /code
COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

### 단계 3: Docker Compose 파일 작성하기 (`docker-compose.yml`)

이제 오늘의 주인공인 `docker-compose.yml` 파일을 작성합니다. YAML 파일 형식에 맞춰 들여쓰기에 주의해주세요!

```yaml
version: '3.8'

services:
  # 첫 번째 서비스: 웹 서버 (Python Flask)
  web:
    build: .
    ports:
      - "5000:5000"
    volumes:
      - .:/code
    depends_on:
      - redis

  # 두 번째 서비스: 데이터베이스 (Redis)
  redis:
    image: "redis:alpine"
```

* **services**: 함께 실행할 컨테이너들을 정의합니다.
* **build**: 현재 디렉토리(`\.`)의 Dockerfile을 이용해 이미지를 빌드합니다.
* **ports**: 호스트 머신과 컨테이너의 포트를 연결합니다 (`호스트포트:컨테이너포트`).
* **depends_on**: 서비스 간의 실행 순서를 조절합니다. `web` 컨테이너는 `redis`가 실행된 후 실행됩니다.

---

## 4. Docker Compose 명령어 모음

이제 터미널을 열고 `docker-compose.yml` 파일이 있는 디렉토리로 이동한 뒤, 아래 명령어를 입력해 보세요.

* **컨테이너 실행 (백그라운드)**
  ```bash
  docker compose up -d
  ```
  *(이미지가 없다면 자동으로 빌드하고, 컨테이너를 생성하여 백그라운드에서 실행합니다.)*

* **실행 중인 컨테이너 확인**
  ```bash
  docker compose ps
  ```

* **로그 확인**
  ```bash
  docker compose logs -f
  ```

* **컨테이너 중지 및 삭제**
  ```bash
  docker compose down
  ```

브라우저를 열고 `http://localhost:5000`에 접속해 보면, 새로고침할 때마다 숫자가 올라가는 것을 확인할 수 있습니다!

---

## 5. 마무리

오늘은 여러 개의 컨테이너를 효율적으로 관리할 수 있는 Docker Compose의 개념과 간단한 사용법을 알아보았습니다. 

Docker Compose를 사용하면 복잡한 마이크로서비스 아키텍처 환경에서도 개발 환경을 단 몇 초 만에 구축할 수 있습니다. 오늘 배운 내용을 바탕으로 여러분의 프로젝트에도 Docker Compose를 도입해 보세요. 개발 생산성이 훨씬 올라갈 것입니다.

다음에도 더 유익하고 알찬 개발 이야기로 찾아오겠습니다. Happy Coding!

---