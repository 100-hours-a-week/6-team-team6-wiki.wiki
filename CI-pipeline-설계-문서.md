# Backend CI 파이프라인 설계 문서

|  |  |
| --- | --- |
| 팀 구성 | 총 5명 (Backend 1명, Frontend 1명, Cloud 2명, AI 1명) |
| 초기 타깃 | 카카오 본사 직장인 (시장규모 4,000명, 목표 가입자 1,000명) |
| 목표 지표 | MAU 500명, DAU 100, 동시접속 10명 |
| Repository | GitHub Private Repository |
| CI 목표 시간 | develop: 4분 이내, main: 8분 이내 |

## 1. CI 도입 필요성

### 1.1 현재 개발 환경의 문제점

- 코드 충돌: 여러 개발자가 동시에 작업 시 빈번한 병합 충돌 발생 (어디부터 문제였는지 찾기 어렵다)
- 빌드 환경 불일치: 로컬에서는 동작하지만 서버에서 실패하는 상황
- 수동 테스트 한계: 배포 전 수동 검증으로 인한 휴먼 에러 및 시간 소모
- 보안 취약점 노출: 의존성 라이브러리의 알려진 취약점을 체크하지 못해 보안적인 리스크 발생

### 1.2 CI 도입 기대 효과

- 코드 품질 향상: 자동화된 테스트로 버그 조기 발견
- 개발 생산성 증가: 빈번한 통합으로 충돌 범위 최소화
- 보안 강화: 의존성 보안 스캔을 통한 취약점 사전 차단

## 2. CI 도구 선택

### 2.1 CI 도구: GitHub Actions

선택 근거:

- 비용: Private Repository에서 월 2,000분 무료 제공
- 예상 사용량: develop 3.5분 + main 8분 기준, 월 약 880분 소요로 무료 범위 내 가능
- 관리 용이성: 별도 서버 없이 GitHub 네이티브 통합, 2명의 클라우드 엔지니어가 관리 가능
- 생태계: 풍부한 Marketplace Action으로 빠른 파이프라인 구성

### 2.2 Private Repository 선택 근거

- 코드 보안: 비즈니스 로직 및 서비스 구조 외부 노출 방지
- 비용 효율성: GitHub Actions 2,000분/월, SonarCloud 50,000 LoC, Dependabot 모두 무료 범위 내 사용 가능

## 3. 보안 및 품질 도구 선택

### 3.1 의존성 보안: GitHub Dependabot

선택 근거:

- Dependabot Alerts (취약점 알림), Dependabot Security Updates (자동 PR 생성) 을 무료로 사용할 수 있음
- CI 파이프라인과 병렬로 독립 실행되어 빌드 시간에 영향 없음
- GitHub Advisory Database 기반, Maven/Gradle 생태계 지원

### 3.2 정적 분석 및 코드 보안: 브랜치별 차등 적용

main 브랜치: SonarCloud

- 비용: Private Repository 50,000 LoC까지 무료
- 기능: 코드 스멜, 버그, 보안 취약점 탐지, 중복 코드 분석
- 소요 시간: 약 3-5분 추가
- 적용 이유: 운영 배포 전 심층 분석 필요, main 브랜치 배포 빈도가 낮아 시간 투자 가치 있음

develop 브랜치: Docker Build 기본 분석

- 도구: docker build --check 또는 BuildKit 기본 분석
- 소요 시간: 추가 시간 거의 없음 (빌드 과정에 포함)
- 적용 이유: 개발 속도 우선, 빠른 피드백 사이클 유지

GitHub Advanced Security 미사용 이유:

- CodeQL 분석 시 15-20분 소요 추가로 개발 생산성 저하
- Private Repository에서는 유료
- 스타트업 관점에서, 높은 수준의 보안성 자동화보다는 빠른 개발이 더 중요하다고 생각하였음

## 4. 테스트 전략

### 4.1 테스트 도구

| 테스트 유형 | 도구 | 적용 브랜치 |
| --- | --- | --- |
| 단위 테스트 | JUnit 5 | main, develop 모두 |
| 통합 테스트 | SpringBootTest + Testcontainers | main만 (핵심 비즈니스 로직) |

### 4.2 Testcontainers 도입 이유

- 환경 일관성: H2 대신 실제 MySQL 컨테이너 사용으로 운영 환경과 동일한 테스트
- 추가 소요 시간: H2 대비 약 30-60초 추가
- 트레이드오프 판단: 환경 불일치로 인한 운영 오류 대응 비용이 30-60초 추가 시간보다 큼. 감수할 수 있는 수준으로 판단
- 적용 범위: 핵심 비즈니스 로직에 한정
- [h2에서 지원하는 mysql](https://www.h2database.com/html/features.html#compatibility)

### 4.3 JaCoCo 미사용 이유

- 커버리지 측정 및 검증은 개발자가 로컬에서 직접 수행
- CI에서 명시적인 커버리지 불합격 기준을 두지 않음
- 스타트업 초기 단계에서 개발 속도 우선, 커버리지 강제보다 실질적인 테스트 품질에 집중
- 현재 각 파트별 개발자가 한명이므로, 강제하는 것이 의미가 없다고 판단하였음
- CI 파이프라인 단순화로 빌드 시간 단축

## 5. CI 파이프라인 설계

### 5.1 브랜치별 파이프라인 구성

main 브랜치 (목표: 8분 이내)
```
[Checkout] → [Build] → [Unit Test] → [Integration Test] → [SonarCloud] → [Artifact]
```

| 단계 | 도구/작업 | 소요 시간 | 누적 |
| --- | --- | --- | --- |
| Checkout | actions/checkout@v4 | ~10초 | 10초 |
| Build | Gradle Build + 캐싱 | 1-2분 | 2분 |
| Unit Test | JUnit 5 | 1분 | 3분 |
| Integration Test | SpringBootTest + Testcontainers | 1-2분 | 5분 |
| SonarCloud | 정적 분석 + 보안 스캔 | 2-3분 | 8분 |
| 합계 |  |  | 약 8분 |

develop 브랜치 (목표: 4분 이내)
```
[Checkout] → [Build] → [Unit Test] → [Docker Build]
```

| 단계 | 도구/작업 | 소요 시간 | 누적 |
| --- | --- | --- | --- |
| Checkout | actions/checkout@v4 | ~10초 | 10초 |
| Build | Gradle Build + 캐싱 | 1-2분 | 2분 |
| Unit Test | JUnit 5 | 1분 | 3분 |
| Docker Build | BuildKit 기본 분석 포함, 앞서 build된 jar파일 사용하도록 | 30초 | 3분 30초 |
| 합계 |  |  | 약 3분 30초 |

### 5.2 병렬 실행 도구

GitHub Dependabot은 CI 파이프라인과 독립적으로 실행되어 빌드 시간에 영향을 주지 않는다.

- Dependabot Alerts: 취약점 탐지 시 즉시 알림
- Dependabot Security Updates: 취약점 수정 PR 자동 생성

## 6. 알림 설정

### 6.1 Discord 알림

- 채널: Discord Webhook 연동
- 알림 조건: 빌드 실패, 테스트 실패
- 알림 내용: 실패 단계, 커밋 정보, 담당자, 로그 링크

## 7. 비용 요약

| 도구 | 비용 | 조건 |
| --- | --- | --- |
| GitHub Actions | 무료 | 2,000분/월 이내 |
| SonarCloud | 무료 | 50,000 LoC 이내 |
| GitHub Dependabot | 무료 | 무제한 |
| 월간 총 비용 | $0 |  |

### 7.1 GitHub Actions 사용량 예측

- develop 빌드: 3.5분 x 8회/일 = 28분/일
- main 빌드: 8분 x 2회/일 = 16분/일
- 일간 합계: 약 44분/일
- 월간 합계: 약 880분/월 (주 5일 기준)
    - 결론: 무료 제공량 2,000분 대비 약 44% 사용

### Dockerfile
```dockerfile
FROM eclipse-temurin:17-jdk-jammy

WORKDIR /app

COPY build/libs/*.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### CI.yml
```yaml
# Backend CI Pipeline for millions project
# Private Repository 기준, 브랜치별 차등 파이프라인

name: Backend CI

on:
  push:
    branches: [main, develop]
    paths-ignore: # 영향없는 파일 제외
      - '**.md'
      - '.gitignore'
      - 'docs/**'
  pull_request:
    branches: [main, develop]
    paths-ignore:
      - '**.md'
      - '.gitignore'
      - 'docs/**'

env:
  JAVA_VERSION: '21'

jobs:
  # ===========================================
  # 공통: Build & Unit Test (main, develop 모두)
  # 예상 소요: ~3분
  # ===========================================
  build-and-test:
    name: Build & Unit Test
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup JDK ${{ env.JAVA_VERSION }}
        uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: 'temurin'

      - name: Cache Gradle
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
          restore-keys: ${{ runner.os }}-gradle-

      - name: Build
        run: ./gradlew build -x test --no-daemon

      - name: Unit Test
        run: ./gradlew test --no-daemon

      - name: Upload Test Results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-results
          path: build/reports/tests/
          retention-days: 7

  # ===========================================
  # main 브랜치 전용: Integration Test
  # 예상 소요: ~2분
  # ===========================================
  integration-test:
    name: Integration Test (Testcontainers)
    runs-on: ubuntu-latest
    needs: build-and-test
    if: github.ref == 'refs/heads/main' || (github.event_name == 'pull_request' && github.base_ref == 'main')
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup JDK ${{ env.JAVA_VERSION }}
        uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: 'temurin'

      - name: Cache Gradle
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
          restore-keys: ${{ runner.os }}-gradle-

      - name: Run Integration Tests
        run: ./gradlew integrationTest --no-daemon

      - name: Upload Integration Test Results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: integration-test-results
          path: build/reports/tests/integrationTest/
          retention-days: 7

  # ===========================================
  # main 브랜치 전용: SonarCloud 분석
  # 예상 소요: ~3분
  # ===========================================
  sonarcloud:
    name: SonarCloud Analysis
    runs-on: ubuntu-latest
    needs: build-and-test
    if: github.ref == 'refs/heads/main' || (github.event_name == 'pull_request' && github.base_ref == 'main')
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Setup JDK ${{ env.JAVA_VERSION }}
        uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: 'temurin'

      - name: Cache Gradle
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
          restore-keys: ${{ runner.os }}-gradle-

      - name: Cache SonarCloud
        uses: actions/cache@v4
        with:
          path: ~/.sonar/cache
          key: ${{ runner.os }}-sonar
          restore-keys: ${{ runner.os }}-sonar

      - name: SonarCloud Scan
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: |
          ./gradlew sonar \
            -Dsonar.projectKey=${{ github.repository_owner }}_millions \
            -Dsonar.organization=${{ github.repository_owner }} \
            -Dsonar.host.url=https://sonarcloud.io \
            --no-daemon

  # ===========================================
  # develop 브랜치 전용: Docker Build
  # 예상 소요: ~2분
  # ===========================================
  docker-build:
    name: Docker Build
    runs-on: ubuntu-latest
    needs: build-and-test
    if: github.ref == 'refs/heads/develop' || (github.event_name == 'pull_request' && github.base_ref == 'develop')
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build Docker Image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: false
          tags: millions-backend:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # ===========================================
  # 실패 알림: Discord
  # ===========================================
  notify-failure:
    name: Discord Notification
    runs-on: ubuntu-latest
    needs: [build-and-test, integration-test, sonarcloud, docker-build]
    if: failure()
    
    steps:
      - name: Send Discord Notification
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: failure
          title: "CI 빌드 실패"
          description: |
            **Repository:** ${{ github.repository }}
            **Branch:** ${{ github.ref_name }}
            **Commit:** ${{ github.sha }}
            **Author:** ${{ github.actor }}
          color: 0xff0000
```