# 4단계: Docker 컨테이너화 배포

---

## 1. Docker 도입 결정 및 범위

### 1.1 왜 Docker를 도입하는가?

3단계까지 구축한 CI/CD 파이프라인은 jar 파일을 직접 실행하여 테스트하고, 배포하는 상황이다. 이 방식에는 아래와 같은 문제가 있다.

| 문제 유형 | 상세 설명 | 발생 상황 |
| --- | --- | --- |
| **환경 불일치** | CI 서버와 운영 서버의 JDK 버전, 시스템 설정 차이로 인한 오류 | 배포 후 런타임 에러 |
| **의존성 관리** | 서버마다 JDK, 시스템 라이브러리를 개별 설치/관리 필요 | 서버 증설 시 |
| **서버 환경 구축** | 신규 서버에 JDK 설치, 환경변수 설정, 디렉토리 생성 등 수작업 | 설치 시간 추가 소요 |
| **스케일아웃** | 새 서버마다 동일한 환경을 수작업으로 재구성
- AMI로 일정 부분 대체 가능하나, ami 빌드 시간과 버전 관리의 어려움이 있다. | 환경 불일치 위험 |
| **롤백** | 이전 JAR로 교체해도 환경 설정 문제라면 해결 불가 | 장애 복구 지연 |

### Docker 도입 시

| 문제 | Docker의 해결 방식 |
| --- | --- |
| **환경 불일치** | JDK, 라이브러리, 설정을 전부 포함한 이미지를 배포하여 환경 100% 일치 |
| **의존성 관리** | 모든 의존성이 이미지 내부에 패키징되어 서버에 별도 설치 불필요 |
| **서버 환경 구축** | docker pull, docker run 두 명령으로 즉시 실행 가능 |
| **스케일아웃** | 동일 이미지를 여러 서버에서 실행하여 완벽한 환경 복제 |
| **롤백** | 이전 버전 이미지를 실행하면 환경 포함 즉시 복구 |

### 1.2 컨테이너화 대상 결정 (single instance)

| **구성 요소** | **장점 (Pros)** | **단점 및 주의사항 (Cons)** |
| --- | --- | --- |
| **Nginx** | 1. `nginx.conf` 파일 하나만 있으면 어느 서버든 즉시 동일한 라우팅 규칙 적용 가능.

2. 최신 Nginx/보안 패치 적용 용이.

3. 네트워크 통합: Docker Network를 통해 내부 컨테이너 이름을 호스트명으로 바로 사용 가능 (`proxy_pass http://backend:8080`). | 1. SSL 인증서(Let's Encrypt) 자동 갱신 시 볼륨 마운트나 별도 컨테이너 설계가 필요하여 초기 설정이 번거로움. |
| **Next.js** | 1. CSS/Asset 깨짐 문제 차단.( 환경 설정 충돌로 인한 문제)

2. 무거운 `node_modules` 다운받을 필요없이, 필요한 핵심만 받으면 돼서 빠름. | 1. `node_modules`  docker ignore 안하면 이미지 크기 엄청 커짐

2. Next.js는 빌드 타임에 환경변수가 구워지는 특성이 있어, 런타임(Docker 실행 시점)에 값을 바꾸려면 별도 설정(`publicRuntimeConfig 옵션`등)을 사용 필요 |
| **Spring Boot**
(JDK 17) | 1. install jdk…`JAVA_HOME..`   설정 등 필요없음

2. 리소스 격리: `cpus`, `memory` 옵션으로 특정 서비스가 서버 자원을 독점하는 것을 방지할 수 있음.

3. Graceful Shutdown: Docker Stop 시그널을 받아 안전하게 종료되도록 설정하기 용이함. | 1. 컨테이너 메모리 제한을 JVM이 인식 못할 수 있음. `-XX:MaxRAMPercentage` 옵션을 안 주면 OOM Killer에 의해 프로세스가 자주 죽음. |
| **FastAPI**
(Python) | 1. `venv` 없이도 시스템 파이썬과 충돌 방지. 특히 `numpy`, `pandas` 같은 C 기반 라이브러리 호환성 문제 해결.] | 1. PyTorch, TensorFlow 등 라이브러리는 용량이 커서, 기본 이미지가 2~3GB를 넘어가 빌드/배포 시간이 오래 걸림.
2. C 컴파일이 필요한 라이브러리 설치 시 빌드 시간이 매우 길어짐 (캐시 활용 필수). |
| **MySQL 8.0** | 1. 즉시 구축 및 삭제: `docker run` 한 줄로 설치 끝. 테스트 후 삭제 시 잔여 파일 없이 깔끔함.

2. 설정 파일 코드화: `my.cnf`를 소스 코드와 함께 관리하여, 개발/운영 환경의 DB 파라미터(Timezone, Character Set) 불일치 사고 방지.

3. 버전 업그레이드: 바이너리 패치 없이 이미지 태그 변경만으로 마이너 업데이트 가능.
 | 1. 볼륨 마운트 설정을 안하면 컨테이너 삭제 시 데이터가 즉시 날아간다.

2. native에 비해서 disk 쓰기 시, docker engin 단계를 더 거치기때문에, 레이턴시가 조금 더 발생 가능하다.

3. 타 컨테이너가 커져서 docker 까지 죽일 수 있다.
https://gislite.com/post/1fa06/ |

### 최종 선택 : 전부 docker 로 관리하기.

대체로 docker의 문제점은 통신 간의 약간의 레이턴시, systemctl로 설정해도 동일하게 발생 가능한 문제이거나, 이미지를 잘못 빌드 시 발생할 수 있는 문제였다.

이에 docker build 시, 보안성과 이미지 효율성 등을 고려하여 문제를 해결할 수 있을 것으로 보인다.

database의 경우 이야기가 많았기 때문에 조사해보았으나, volume 사용 시 큰 문제가 없으며(약간의 레이턴시를 문제로 짚었으나, 우리 서비스에서는 큰 문제로 생각하지 않는, 문제로 짚은 것들은 대체로 분산 노드 환경에서의 문제를 짚은 케이스였다. 

---

## 2. 컨테이너 배포 전략 설계

### 2.1 Dockerfile 설계

### Backend Dockerfile (Spring Boot)

```docker
# ===== Stage 1: Build =====
FROM gradle:8.5-jdk17 AS builder
WORKDIR /app

# 명령어 순서 최적화
COPY build.gradle settings.gradle ./
COPY gradle ./gradle
RUN gradle dependencies --no-daemon

# → 자주 변경되는 소스 코드는 가장 마지막에 복사
COPY src ./src
RUN gradle bootJar --no-daemon -x test

# ===== Stage 2: Runtime =====
# 최소한의 기본 이미지 사용
FROM eclipse-temurin:21-jdk-alpine
WORKDIR /app

# 보안을 위해 별도 사용자 생성 및 전환
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# 멀티-스테이지 빌드 (실행 파일만 복사)
COPY --from=builder /app/build/libs/*.jar app.jar

# 소유권 변경 및 사용자 전환
RUN chown appuser:appgroup app.jar
USER appuser

EXPOSE 8080

# ENTRYPOINT/CMD **분리**
ENTRYPOINT ["java"]
CMD ["-jar", "app.jar"]

```

### 시도한 최적화 전략

| Best Practice | 적용 내용 | 효과 |
| --- | --- | --- |
| 명령어 순서 최적화 | 의존성 파일 먼저 복사 → 소스 코드 마지막 복사 | 소스 변경 시 의존성 레이어 캐시 재사용 |
| 멀티-스테이지 빌드 | Build(JDK) → Runtime(JRE) 분리 | 이미지 크기 절감 |
| 최소 기본 이미지 | `eclipse-temurin:17-jre-alpine` 사용 | Alpine 기반으로 불필요 패키지 제거 |
| 별도 유저 생성, 실행 | `appuser` 생성 및 `USER appuser` 전환 | 명시하지 않으면 root user로 설정되므로, 해당 컨테이너가 호스트 os의 root 권한을 가질 수 있다. volume mount 혹은 특정 경우에 위험해질 수 있으므로, 방지하기 위해서 별도의 유저 (권한이 없는)을 생성하여 지정한다. |
| ENTRYPOINT/CMD 분리 | ENTRYPOINT=java, CMD=옵션 | 실행 파일 고정, 옵션은 유연하게 변경 가능 (새로 빌드하지 않고 옵션을 바꿔넣을 수 있음, 실행 파일은 고정할 수 있음) |

### base image 비교

| 구분 | 일반 (eclipse-temurin:21-jdk) | Alpine (eclipse-temurin:21-jdk-alpine) | Distroless (gcr.io/distroless/java21) |
| --- | --- | --- | --- |
| **베이스** | Debian/Ubuntu | Alpine Linux (musl libc) | Google Distroless |
| **이미지 크기** | 약 400~450MB | 약 200~250MB | 약 200~230MB |
| **쉘 포함** | O (bash, sh) | O (sh) | X |
| **패키지 매니저** | apt | apk | X |
| **C 라이브러리** | glibc | musl libc | glibc |
| **CVE 노출면** | 높음 (패키지 많음) | 중간 | 최소 |
| **디버깅 용이성** | 높음 | 높음 | 낮음 (shell 없음) |
| **native 라이브러리 호환성** | 좋음 | 주의 필요 (musl) | 좋음 |

### alpine 단점들

JIT 컴파일 성능

- musl libc 환경에서 JVM의 JIT 컴파일러 성능이 glibc 대비 미세하게 떨어진다는 조사가 있다.

스레드 스택 사이즈 기본값

- musl의 기본 스레드 스택 사이즈가 glibc보다 작음 (128KB vs 8MB). 대부분 문제 없는데, 깊은 재귀나 스택 많이 쓰는 라이브러리에서 StackOverflow 날 수 있음. JVM 옵션으로 조정 가능함.

일부 APM/모니터링 에이전트 호환

- Datadog, NewRelic 같은 APM 에이전트 중 일부가 glibc 전제로 만들어져서 Alpine에서 제대로 동작 안 하는 경우 있다.

JNI 직접 호출하는 라이브러리

- Netty 등 jni를 직접 호출하는 라이브러리의 경우 문제 발생이 가능하다.

### 최종 선택 : alpine

보안성으로는 Distroless가 주어지는 권한이 제일 적기때문에 안전하다고 보였다. 하지만 빠른 개발 단계에서는 아직 오류가 많이 일어날 수 있으므로, 컨테이너 안에 들어가서 확인해야할 상황이 생길 수 있다고 생각되었다.

알파인의 단점들은 대체로 런타임에 운영중에 갑자기 발생하는 문제보다는, 테스트 과정에서 확인할 수 있는 문제였다. base image 교체는 어렵지 않으므로 인지하고 있다가 문제가 발생한다면 옮겨도 된다고 생각한다.

고로 우선은 알파인 버전을 사용하고, 호환성 문제가 발생하거나 websocket 연결과정 및 실제로 container로 진입하는 상황이 없다면 distroless 로 변경하도록 하겠다.

### Frontend Dockerfile (Next.js)

```docker
# ===== Stage 1: Build =====
FROM node:20-alpine AS builder
WORKDIR /app

# 의존성 파일 먼저 복사 (캐시 활용)
COPY package.json package-lock.json ./
RUN npm ci

# 소스 코드 복사 및 빌드
COPY . .
RUN npm run build

# ===== Stage 2: Runtime =====
FROM node:20-alpine
WORKDIR /app

# 보안을 위해 별도 사용자 생성 및 전환
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# 빌드 결과물만 복사
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

RUN chown -R appuser:appgroup /app
USER appuser

EXPOSE 3000

CMD ["node", "server.js"]

```

### 시도한 최적화 전략

- 멀티-스테이지 빌드로 node_modules 제외, standalone 빌드 결과만 복사
- npm ci로 package-lock.json 기반 정확한 의존성 설치
- Non-root 사용자로 실행

### AI Dockerfile (FastAPI)

```docker
# ===== Stage 1: Build =====
FROM python:3.11-slim AS builder
WORKDIR /app

# 시스템 패키지 설치 (빌드 의존성)
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# 의존성 파일 먼저 복사
COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

# ===== Stage 2: Runtime =====
FROM python:3.11-slim
WORKDIR /app

# Non-root 사용자 설정
RUN useradd -m -s /bin/bash appuser

# 빌드 스테이지에서 설치된 패키지 복사
COPY --from=builder /root/.local /home/appuser/.local

# 소스 코드 복사
COPY . .

RUN chown -R appuser:appuser /app
USER appuser

# PATH에 사용자 패키지 경로 추가
ENV PATH=/home/appuser/.local/bin:$PATH
ENV PYTHONUNBUFFERED=1

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]

```

시도한 최적화 전략

- 멀티-스테이지 빌드로 빌드 도구(build-essential) 런타임에서 제외
- requirements.txt 먼저 복사하여 캐시 활용
- -no-cache-dir로 pip 캐시 제거하여 이미지 크기 최소화

### 2.2 .dockerignore 설정

```
# 불필요한 파일 제외

# Git
.git
.gitignore

# Gradle
.gradle
build/

# IDE
.idea
*.iml
.vscode

# OS
.DS_Store
Thumbs.db

# 민감 정보 제외
.env
```

- 빌드할 파일 크기 줄이기 → 빌드 속도 향상, 업,다운로드 속도 향상
- `.git`, `.env` 등 민감 정보 이미지 포함 방지
- 불필요한 파일로 인한 캐시 무효화 방지

### 2.3 주요 Registry 비교

| 항목 | AWS ECR | Docker Hub | GitHub Container Registry (GHCR) | Harbor (Self-hosted) |
| --- | --- | --- | --- | --- |
| **유형** | 클라우드 (AWS 전용) | 클라우드 (범용) | 클라우드 (GitHub 연동) | 자체 호스팅 |
| **Private Repo** | 무제한 | Free: 1개 / Pro: 2개 | 무제한 | 무제한 |
| **Public Repo** | 지원 | 무제한 (Free) | 무제한 | 지원 |
| **Storage 비용** | $0.10/GB/월
(public private 공통) | Free: 2GB 포함
pro : $11/월 (2 repo)
team $16/월 (repo 무제한) | 현재 무료 (변경 예정) | 자체 인프라 비용 |
| **Data Transfer**  | 동일 리전 무료 | 플랜에 포함 | $무료 | 자체 네트워크 비용 |
| **Pull Rate Limit** | 없음 | Free: 100회/시간, 미인증: 10회/시간 | 없음 | 없음 |
| **취약점 스캔** | 기본 제공 (Amazon Inspector) | 유료 플랜 **(Docker Scout)** | 미지원 (필요 시 dependaBot등과 연동) | Trivy/Clair 통합
(보안, 업데이트 관리 사용자 책임) |

### 최종 선택 : ECR

보안성이 취약한 싱글 인스턴스 아키텍처의 경우 빠른 출시를 위하여 public subnet을 사용하였지만, 이후의 아키텍처는 private subnet을 사용하는 방식으로 바꿀 것이다.

private subnet의 경우, natGateway를 통해서 서빙한다면, nat비용 0.059 + GB당 요금이 0.059가 추가 부과된다. 이미지의 크기가 작지 않기때문에, ecr과 vpc endpoint (0.01/시간 + 0.01/GB) * 2endpoint 로, nat 대비 33% 수준으로 저렴하다.

<img width="2324" height="364" alt="image" src="https://github.com/user-attachments/assets/f212eb42-140f-4440-a16f-e9d740a1fefd" />

### 2.4 public or private registry

현재 우리는 코드의 노출과, 보안을 위하여 github private repo를 사용한 상황이다. github은 private을 사용하고, 이미지는 public으로 둔다면 깃허브를 프라이빗으로 한 효용이 상당량 떨어질 것이다. 또한 프라이빗을 선택했을 때의 가격 차이가 그렇게 크지 않으므로 private를 선택하겠다.

### 3.1 태그 네이밍 컨벤션

| 태그 형식 | 용도 | 예시 |
| --- | --- | --- |
| `latest` | develop 브랜치 최신 빌드 | `villij-api:latest` |
| `{semver}` | 릴리즈 버전 (main 배포용) | `villij-api:1.2.3` |
| `{semver}-{git-sha}` | 정확한 코드 추적용 | `villij-api:1.2.3-abc1234` |

### 3.2 브랜치별 태그 전략

| 브랜치 | 태그 조합 | 설명 |
| --- | --- | --- |
| develop | `latest` + `{git-sha}` | 빠른 배포, 필요 시 특정 커밋 롤백 |
| main | `{semver}` + `{semver}-{git-sha}` + `latest` | 버전 명확화, 롤백 용이 |

---

### 3.3 Semver 전략

feat: 새 기능 추가     → minor 증가 (1.2.0 → 1.3.0)
fix: 버그 수정         → patch 증가 (1.2.0 → 1.2.1)
버전 변화      → major 증가 (1.2.0 → 2.0.0)

---

### Docker 적용 후 아키텍처 (싱글 인스턴스)

<img width="1502" height="954" alt="image" src="https://github.com/user-attachments/assets/26eb67f4-cd04-4843-addb-b13da825b52c" />

### 4.1 환경별 컨테이너 구성 비교

현재 단일 EC2 인스턴스에서 모든 서비스를 운영하므로, 개발/운영 환경 모두 Docker Compose를 사용한다.

### 4.2 docker-compose.yml

```yaml

services:
  # ===== Reverse Proxy =====
  nginx:
    image: nginx:1.25-alpine
    container_name: villij-nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
    depends_on:
      - frontend
      - api
      - ai
    networks:
      - proxy-tier  # Nginx는 앱들과만 통신
    restart: unless-stopped

  # ===== Frontend (Next.js) =====
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: villij-frontend
    environment:
      - NODE_ENV=production
    networks:
      - proxy-tier  # DB 접근 불가
    restart: unless-stopped

  # ===== Backend API (Spring Boot) =====
  api:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: villij-api
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      # 호스트명을 서비스 이름(db)으로 사용
      - SPRING_DATASOURCE_URL=jdbc:mysql://db:3306/villij
      - SPRING_DATASOURCE_USERNAME=villij
      - SPRING_DATASOURCE_PASSWORD=${DB_PASSWORD}
    depends_on:
      db:
        condition: service_healthy
    networks:
      - proxy-tier  # Nginx와 통신
      - data-tier   # DB와 통신 (유일하게 양쪽 연결)
    restart: unless-stopped

  # ===== AI API (FastAPI) =====
  ai:
    build:
      context: ./ai
      dockerfile: Dockerfile
    container_name: villij-ai
    environment:
      - PYTHONUNBUFFERED=1
    networks:
      - proxy-tier  # DB 접근 불가
    restart: unless-stopped

  # ===== Database (MySQL) =====
  db:
    image: mysql:8.0
    container_name: villij-db
    environment:
      - MYSQL_ROOT_PASSWORD=${DB_ROOT_PASSWORD}
      - MYSQL_DATABASE=villij
      - MYSQL_USER=villij
      - MYSQL_PASSWORD=${DB_PASSWORD}
    volumes:
      - mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - data-tier   # 오직 Backend API와만 통신 가능
    restart: unless-stopped

# ===== Network Definition =====
networks:
  proxy-tier:
    driver: bridge
    driver_opts:
      com.docker.network.bridge.name: br-proxy
  data-tier:
    driver: bridge
    internal: true  # 외부 인터넷 차단 (내부 통신 전용)
    driver_opts:
      com.docker.network.bridge.name: br-data

volumes:
  mysql-data:
```

네트워크 설정

| **네트워크 이름** | **드라이버** | **용도 및 접근 제어** |
| --- | --- | --- |
| **proxy-tier** | bridge | Nginx와 애플리케이션(Front, API, AI) 간의 통신 담당. DB 접근 불가. |
| **data-tier** | bridge | Backend API와 DB 간의 통신 전용. 외부 및 타 컨테이너 접근 불가. |

### 4.3 Nginx 설정 (nginx/conf.d/default.conf)

```
upstream frontend {
    server frontend:3000;
}

upstream api {
    server api:8080;
}

upstream ai {
    server ai:8000;
}

server {
    listen 80;
    server_name localhost;

    # Frontend (Next.js)
    location / {
        proxy_pass http://frontend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    # Backend API (Spring Boot)
    location /api/ {
        proxy_pass http://api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # AI API (FastAPI)
    location /ai/ {
        proxy_pass http://ai/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}

```

---

## 5. 호스트 자원 할당 계획

### 5.1 컨테이너별 리소스 제한

| 컨테이너 | CPU | Memory | 근거 |
| --- | --- | --- | --- |
| nginx | 0.25 core | 128MB | 정적 프록시 역할 |
| frontend (Next.js) | 0.5 core | 512MB | SSR 렌더링 |
| api (Spring Boot) | 1 core | 1GB | JVM 힙 + 여유 |
| ai (FastAPI) | 0.5 core | 512MB | 데이터 임베딩 및 모델호출 |
| db (MySQL) | 1 core | 1GB | 데이터베이스 쿼리 처리 |
|  |  |  |  |

### 5.2 리소스 제한 적용 (docker-compose.yml)

```yaml
services:
  api:
    # ... 기존 설정
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M

```

### 5.3 헬스체크 설정

각 서비스별 헬스체크를 설정하여 컨테이너 상태를 모니터링한다.

```yaml
services:
  api:
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      start_period: 60s
      retries: 3

  frontend:
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:3000"]
      interval: 30s
      timeout: 10s
      retries: 3

  ai:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

```

---

## 6. 결론

### 빌리지 서비스에 Docker가 필요한 이유

기존 CI/CD 파이프라인은 빌드와 배포를 자동화했지만, JAR/빌드 결과물만 배포하는 방식은 서버 환경에 대한 의존성을 해결하지 못했다. 빌리지 서비스는 Nginx, Next.js, Spring Boot, FastAPI, MySQL 등 다양한 런타임 환경이 필요한데, 각각을 서버에 개별 설치하고 관리하는 것은 환경 불일치와 운영 부담을 야기한다.

Docker를 도입하면 각 서비스의 런타임 환경을 이미지로 패키징하고, Docker Compose로 전체 스택을 단일 명령으로 관리할 수 있다. 신규 서버 구축 시에도 docker-compose up 명령 하나로 동일한 환경을 즉시 재현할 수 있다.

### 핵심 도입 효과

| 영역 | 효과 |
| --- | --- |
| 환경 일관성 | Nginx, Next.js, Spring Boot, FastAPI, MySQL 전체 스택의 환경 일치 |
| 통합 관리 | docker-compose.yml 하나로 5개 서비스 통합 관리 |
| 스케일아웃 | 신규 서버 구축 30분에서 5분으로 단축 |
| 롤백 | 이전 이미지 실행으로 30초 내 복구 |
| 네트워크 | 컨테이너 간 내부 통신으로 보안 강화 (외부 노출 최소화) |

현재 팀 구성(BE 1명, FE 1명, Cloud 2명, AI 1명)에서 Docker 도입은 다양한 기술 스택을 효율적으로 관리하고, 기존 CI/CD의 한계를 보완하는 선택이다.

 

---

## 7. 중간 규모 아키텍처 설계 (Mid-Scale Architecture)

MVP 검증 후 서비스가 성장하면서 **단일 인스턴스의 한계**를 넘어서는 시점이 옵니다. 쿠버네티스(5-6단계) 도입 전, Docker + ALB 기반의 중간 규모 아키텍처를 설계합니다.

<img width="972" height="728" alt="image" src="https://github.com/user-attachments/assets/f00a4299-2f17-4f7b-8d62-9dbad6330d83" />

### 8.0 성장 시나리오 산정

#### 벤치마크: 당근마켓 성장 추이 (2015-2021)

당근마켓은 2015년 7월 **판교 직장인만**을 타깃으로 중고거래 서비스를 출시했습니다. 빌리지의 물품 대여 서비스와 유사한 패턴(지역 기반, 신뢰 커뮤니티)을 보여 벤치마크로 삼았습니다.

| 연도 | 당근마켓 MAU | 성장 단계 | 주요 이벤트 |
| --- | --- | --- | --- |
| 2015.07 | - | 출시 | 판교 직장인 타깃 MVP 출시 |
| 2016 | ~3만명 | 초기 성장 | 수도권 확장 시작 |
| 2017 | **~30만명** | 급성장 | 전국 확장, Series A |
| 2018 | ~100만명 | 대중화 | 전국 서비스 오픈 |
| 2019 | ~500만명 | 성숙기 | Series C 투자 |
| 2020 | ~1,000만명 | 폭발적 성장 | 코로나 특수, Series D |
| 2021 | **~1,800만명** | 국민 서비스 | 월간 거래액 1조원 돌파 |

**핵심**: 당근마켓은 출시 후 **2년만에 MAU 30만명**을 달성했습니다. 판교 직장인 → 수도권 → 전국으로 단계적 확장 전략을 사용했습니다.

#### 빌리지 성장 시나리오 (당근마켓 성장 추이 동일 적용)

빌리지도 당근마켓과 동일하게 **판교 직장인 → 수도권 → 전국** 확장 전략을 따릅니다. 당근마켓의 실제 성장 추이를 그대로 적용하여 인프라 확장 시점을 계획하겠습니다.

| 시점 | **빌리지 MAU** | 타깃 시장 | 인프라 단계 |
| --- | --- | --- | --- |
| 출시 | **500명** | 카카오 재직자 (~4,000명) | **1-3단계 (MVP)** |
| **+2년** | 30만명 | **30만명** | 전국 확장 |
| +3년 | **100만명** | 전국 서비스 대중화 | 수도권 확장, 전국 확장 시작 |

#### 트래픽 산정: MAU 30만명 기준

| 지표 | 산정 근거 | **예상 값** |
| --- | --- | --- |
| **MAU** | 당근마켓 +2년 기준 (2017년) | **300,000명** |
| **DAU** | MAU의 20% (필요 시 사용하는 서비스 특성) | **60,000명** |
| **피크 동시접속** | DAU의 30% (점심/퇴근 시간대 집중) | **18,000명** |
| **스파이크** | 피크의 2배 (이벤트, 바이럴 시) | **~36,000명** |

#### 단계별 트래픽 요약

| 지표 | MVP (1-3단계) | **4단계 (Docker)** | 5단계 (Kubeadm) | 6단계 (EKS) |
| --- | --- | --- | --- | --- |
| **MAU** | 500명 | **30만명** | **100만명** | **300만명** |
| **DAU** | 100명 | **6만명** | **20만명** | **60만명** |
| **피크 동접** | ~50명 | **~18,000명** | **~60,000명** | **~180,000명** |
| **스파이크** | ~50명 | **~36,000명** | **~120,000명** | **~360,000명** |

### 8.1 기존 방식의 문제점

#### 단일 인스턴스 부하 테스트 결과

기존 t4g.medium (2vCPU, 4GB) 단일 인스턴스에서 FE/BE/AI/DB를 모두 운영할 때:

| 동시접속 | 응답시간 (p95) |
| --- | --- |
| ~200명 | < 200ms |
| ~300명 | < 500ms |
| ~400명 | > 1,000ms |
| 500명+ | Timeout |

**결론**: 동접 600~1,200명 시나리오에서 **단일 인스턴스로는 감당 불가**

#### 기존 아키텍처의 한계

| 문제 | 설명 | 영향 |
| --- | --- | --- |
| **SPOF (단일 장애점)** | 인스턴스 1대 장애 시 전체 서비스 중단 | 가용성 저하 |
| **수직 확장 한계** | 고정 지출 비용 증가, 장애 발생 시 다른 전체 시스템에 영향이 감. | 비용 대비 효율 저하 |
| **리소스 경합** | BE/AI가 동시에 CPU 사용 시 서로 영향 | 응답시간 불안정 |
| **배포 중 다운타임** | 단일 인스턴스에서 배포 시 서비스 중단 | 사용자 경험 저하 |
| **Public Subnet 노출** | 모든 서버가 Public IP로 외부 노출 | 보안 취약 |

### 9.0 아키텍처 다이어그램

<img width="2816" height="1536" alt="image" src="https://github.com/user-attachments/assets/6a64887c-020d-4432-a77a-4f191b3902d5" />

#### 비용 산정

| 항목 | 스펙 | 수량 | 단가 | 월 비용 |
| --- | --- | --- | --- | --- |
| **EC2 - Backend** | t4g.small | 2~6대 (평균 3대) | $15/대 | $45 |
| **EC2 - Frontend** | t4g.small | 2~4대 (평균 2대) | $15/대 | $30 |
| **EC2 - AI** | t4g.small | 1~2대 (평균 1대) | $15/대 | $15 |
| **EC2 - NAT Instance** | t4g.nano | 1대 | $3/대 | $3 |
| **ALB** | - | 1개 | $16 + 트래픽 | $25 |
| **RDS MySQL** | db.t4g.large | 1대 | $48/대 | $48 |
| **EBS** | gp3 | 100GB | $0.08/GB | $8 |
| **데이터 전송** | - | ~500GB | $0.09/GB | $45 |
| **RunPod (AI)** | GPU | 사용량 | - | $100 |
| **합계** |  |  |  | **~$304/월 (~44만원)** |

### 9.2 요청량 산정 및 성능 목표

#### 피크 시간대 요청량 계산

**동시접속 18,000명 기준**

- 평균 체류 시간: 5분
- 분당 요청 수: 3회 (페이지 이동, API 호출)
- **초당 요청(RPS): 18,000 × 3 / 60 = 900 RPS**

**스파이크 시 (동시접속 36,000명)**

- **초당 요청(RPS): 36,000 × 3 / 60 = 1,800 RPS**

#### 성능 목표

| 항목 | 목표 | 근거 |
| --- | --- | --- |
| **응답시간 (p95)** | < 500ms | 사용자 체감 성능 |
| **가용성** | 99.5% | 월 ~3.6시간 다운타임 허용 |
| **피크 RPS** | 900 | 동접 18,000명 기준 |
| **스파이크 RPS** | 1,800 | 동접 36,000명 기준 |

---

### 9.3 컴포넌트별 용량 산정

#### 전체 요약

| 컴포넌트 | 인스턴스 타입 | 인스턴스 수 | 처리 가능 RPS/QPS | 비고 |
| --- | --- | --- | --- | --- |
| **Backend** | t4g.small | 2~6대 | ~300 RPS/대 | Auto Scaling |
| **Frontend** | t4g.small | 2~3대 | ~200 RPS/대 | SSR + 캐시 |
| **AI** | t4g.small | 1~2대 | ~0.6 RPS | RunPod 외부 호출 |
| **RDS** | db.t4g.medium | 1대 | ~800 QPS | Single AZ |

#### Backend (Spring Boot) 용량 산정

- 상세 계산 과정
    
    **단일 인스턴스 처리량 측정 (t4g.small: 2vCPU, 2GB)**
    
    - 평균 응답시간: 50ms
    - 동시 처리 스레드: 200개 (Tomcat 기본)
    - 이론적 RPS: 200 / 0.05 = 4,000 RPS
    - **실제 RPS (DB I/O 포함): ~300 RPS**
    
    **필요 인스턴스 수 계산**
    
    - 피크 (900 RPS): 900 / 300 = **3대**
    - 스파이크 (1,800 RPS): 1,800 / 300 = **6대**
    
    | 시나리오 | 필요 RPS | 인스턴스 수 | 스펙 |
    | --- | --- | --- | --- |
    | 평상시 | 300 | 2대 (여유 확보) | t4g.small |
    | 피크 | 900 | 3대 | t4g.small |
    | 스파이크 | 1,800 | 6대 | t4g.**small** |

**결론**: Backend는 **t4g.small × 2~6대** (Auto Scaling)

#### Frontend (Next.js SSR) 용량 산정

- 상세 계산 과정
    
    **SSR 서버 처리량 (t4g.small: 2vCPU, 2GB)**
    
    - SSR 렌더링 시간: ~30ms
    - 동시 처리: 100개
    - **실제 RPS: ~200 RPS** (정적 캐시 활용 시)
    
    **필요 인스턴스 수 계산**
    
    - 프론트엔드 요청 비율: 전체의 40%
    - 피크 FE RPS: 900 × 0.4 = 360 RPS
    - **필요 인스턴스: 360 / 200 = 2대**

**결론**: Frontend는 **t4g.small × 2~3대**

#### AI Server (FastAPI) 용량 산정

- 상세 계산 과정
    
    **AI 요청 발생 시점 분석**
    
    - 물품 등록 시 이미지 분석 (DAU의 5%가 등록)
    - 상세 페이지 추천 (DAU의 30%가 조회)
    - 피드 개인화 (DAU의 50%가 조회)
    
    **일일 AI 요청량 계산**
    
    - 이미지 분석: 60,000 × 5% = 3,000건/일
    - 추천 요청: 60,000 × 30% × 3회 = 54,000건/일
    - **총 요청량: ~60,000건/일 → 피크 시 ~2,000건/시간 → ~0.6 RPS**
    
    **AI 서버 처리량 (RunPod 호출 포함)**
    
    - 평균 응답시간: 500ms (외부 API 호출)
    - t4g.small 1대: ~50 RPS 처리 가능

**결론**: AI는 **t4g.small × 1대** (스파이크 시 2대)

#### RDS MySQL 용량 산정

- 상세 계산 과정
    
    **데이터베이스 부하 분석**
    
    - Backend RPS 900 중 DB 접근 비율: 70%
    - **DB QPS: 900 × 0.7 = 630 QPS**
    - 읽기/쓰기 비율: 8:2
        - 읽기: 504 QPS
        - 쓰기: 126 QPS
    
    **Connection Pool 설정**
    
    - Backend 인스턴스당: 50 connections
    - 최대 인스턴스 6대: 300 connections
    - **여유 포함: 500 connections 필요**
    
    **RDS 인스턴스 비교**
    
    | 인스턴스 | vCPU | RAM | 처리량 | 연결 수 | 월 비용 |
    | --- | --- | --- | --- | --- | --- |
    | db.t4g.micro | 2 | 1GB | ~200 QPS | 85 | ~$12 |
    | db.t4g.small | 2 | 2GB | ~400 QPS | 125 | ~$24 |
    | **db.t4g.medium** | 2 | 4GB | **~800 QPS** | 250 | **~$48** |
    | db.t4g.large | 2 | 8GB | ~1,500 QPS | 500 | ~$96 |

**결론**: **db.t4g.large** (800 QPS, 250 connections)

- 피크 630 QPS 처리 가능
- Connection Pool 250개로 인스턴스 5대까지 커버
- 스파이크 시 db.t4g.large로 스케일업 필요
    
    ---
    

### 9.4 설계 이유

#### ① Single AZ 선택 이유

**Multi-AZ vs Single AZ 비용 비교**

| 구성 | EC2 비용 | RDS 비용 | 네트워크 | 월 총비용 |
| --- | --- | --- | --- | --- |
| **Single AZ** | $150 | $48 | $0 | **~$198** |
| Multi-AZ | $150 | $96 | $50 (AZ간 전송) | ~$296 |

**Single AZ 선택 이유**

1. **비용 효율성**: Multi-AZ 대비 **33% 비용 절감** (월 $98 절약)
2. **허용 가능한 리스크**:
    - AWS AZ 장애 빈도: 연 1~2회, 평균 복구 시간 30분
    - 99.5% 가용성 = 월 3.6시간 다운타임 허용
3. **스타트업 우선순위**: 현 단계에서 비용 절감 > 고가용성
4. **확장 계획**: MAU 100만 또는 B2B SLA 요구 시 Multi-AZ 도입

#### ② NAT Instance 선택

**NAT Gateway vs NAT Instance 비용 비교**

| 옵션 | 고정 비용 | 데이터 전송 | 월 예상 비용 | 가용성 |
| --- | --- | --- | --- | --- |
| NAT Gateway | $32/월 | $0.045/GB | **~$50/월** | 99.99% |
| **NAT Instance (t4g.nano)** | $3/월 | $0.01/GB | **~$5/월** | 99.5% |
| NAT 미사용 | $0 | $0 | $0 | - |

**Private Subnet 아웃바운드 요구사항**

- AI Server → RunPod API 호출 (필수)
    - 이미지 분석 요청
    - 추천 모델 호출
    - 월 예상 트래픽: ~10GB

**NAT Instance 선택 근거**

1. **비용**: NAT Gateway 대비 **90% 비용 절감** 
2. **가용성 트레이드오프**:
    - NAT Instance 장애 시 AI/푸시 기능만 영향
    - 핵심 기능은 영향 없음
3. **대안**: 장애 시 수동으로 새 NAT Instance 생성 

#### ③ RDS Single AZ + 자동 백업 전략

**RDS Multi-AZ vs Single AZ**

| 항목 | Single AZ | Multi-AZ |
| --- | --- | --- |
| **월 비용** | ~$48 | ~$96 |
| **장애 시 복구** | 수동 (~10분) | 자동 (~2분) |
| **유지보수 다운타임** | 있음 (수 분) | 없음 |
| **데이터 손실** | 최소 (PITR) | 없음 |

**RDS Single AZ 선택 근거**

1. **비용**: Multi-AZ 대비 **50% 절감** (월 $48 절약)
2. **데이터 손실 최소화**:
    - 자동 백업: 매일 1회 + 5분 간격 트랜잭션 로그
    - Point-in-Time Recovery로 최대 5분 전까지 복구 가능
3. **장애 대응 계획**:
    - RDS 장애 시 스냅샷에서 새 인스턴스 생성 (~10분)
    - 새벽 유지보수 윈도우 설정으로 다운타임 영향 최소화
4. **허용 가능한 리스크**: 월 1회 미만 장애, 10분 복구 시간 허용

### **백업 설정**

**자동 백업**

- 보관 기간: 7일
- 백업 윈도우: 03:00~04:00 KST (새벽)
- 트랜잭션 로그: 5분마다 S3 업로드

**수동 스냅샷**

- 주요 배포 전 수동 스냅샷 생성
- 월 1회 장기 보관용 스냅샷