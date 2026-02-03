# Billage CI/CD 전략과 배포 아키텍처

## 들어가며

Billage는 Frontend(Next.js), Backend(Spring Boot), AI(FastAPI) 세 개의 서비스로 구성된 대여 플랫폼이다.
서비스를 운영하면서 가장 먼저 고민한 것은 **"코드가 머지되는 순간부터 사용자에게 도달하기까지, 어떻게 하면 안전하고 빠르게 전달할 수 있을까"** 였다.

이 문서는 브랜치 전략 → CI 파이프라인 → CD 파이프라인 → 최적화 전략 → CI/CD 관리 방향성 순으로 정리한다.

---

## 1. 브랜치 전략: Release 브랜치를 도입한 이유

### 처음에는 단순하게 시작했다

초기에는 일반적인 Git Flow를 따랐다:

```
feature → develop → main

```

feature에서 작업하고, develop에 머지하고, 검증이 끝나면 main으로 올린다.
단순하고 직관적인 흐름이었다.

### 그런데 문제가 생겼다

GitHub의 Branch Protection을 설정하자마자 막혔다.
**main 브랜치에 직접 push가 안 되는 것이다.**

```bash
$ git checkout main
$ git merge develop
$ git push origin main

# 에러 발생
remote: error: GH006: Protected branch update failed for refs/heads/main.
remote: error: Required status check "CI / Build & Test" is expected.
remote: error: At least 1 approving review is required.

```

Branch Protection은 main 브랜치를 보호하기 위한 좋은 장치다.
PR 없이는 머지할 수 없고, CI가 통과해야 하고, 최소 1명의 승인이 필요하다.
보안과 품질을 위해 당연히 켜야 하는 설정이다.

그런데 이 설정이 자동화된 배포와 충돌했다.
CD 파이프라인에서 develop → main 자동 머지를 어떻게 할 것인가?
Bot에 admin 권한을 줘서 Protection을 우회할 수 있지만, **그건 Protection을 설정한 의미가 없어진다.**

### 해결책: Release 브랜치를 중간에 끼워넣자

고민 끝에 도달한 답은 **"직접 push 대신 PR을 자동으로 만들면 되지 않나?"** 였다.

```
[기존]
feature → develop → main (직접 push) → 실패!

[개선]
feature → develop → release/v1.x.0 → main (PR) → 성공!

```

Release 브랜치는 develop과 main 사이의 **다리 역할**을 한다.
develop에 feature가 머지되면 release 브랜치가 자동으로 생성되고, 이 브랜치에서 main으로 PR이 열린다.

PR이 열리면 Branch Protection이 요구하는 모든 것이 자연스럽게 작동한다:

- PR이 생성되었으니 CI가 트리거된다
- CI가 통과하면 "Ready for review" 상태가 된다
- 리뷰어가 승인하면 머지할 수 있다


**Branch Protection을 우회하는 게 아니라, Protection의 프로세스를 자동화한 것이다.**

### 브랜치 흐름 다이어그램

<img width="951" height="427" alt="스크린샷 2026-01-29 오후 1 14 05" src="https://github.com/user-attachments/assets/d17a7135-6b4c-44cf-a0d3-6acfad2463ea" />


### 브랜치별 역할과 Protection 설정

| 브랜치 | 역할 | Protection |
| --- | --- | --- |
| `main` | 프로덕션 코드. 항상 배포 가능한 상태 | PR 필수 + 1명 승인 + CI 통과 |
| `develop` | 개발 통합 브랜치. 다음 릴리즈 준비 | PR 필수 + CI 통과 |
| `release/*` | main으로 가는 중간 다리 | 보호 없음 (자동화가 관리) |
| `feature/*` | 기능 개발 | 보호 없음 |

release 브랜치에 Protection을 걸지 않은 이유는, 이 브랜치가 CD 파이프라인에 의해 자동으로 생성되고 관리되기 때문이다.
사람이 직접 건드릴 일이 없다.

---

## 2. CI 파이프라인: 서비스별 특성에 맞춘 검증

### 공통 설계 원칙

세 서비스의 CI 파이프라인은 기술 스택이 다르지만, 공통된 설계 원칙을 따른다.

1. **Lint First, Build Later** — 코드 스타일 문제를 가장 먼저 잡아 빠르게 실패시킨다
2. **Artifact 기반 CD 연동** — CI에서 생성한 빌드 산출물을 CD가 그대로 사용한다
3. **실패 즉시 알림** — Discord Webhook으로 팀 전체에 실패를 공유한다
4. **paths 필터링** — 불필요한 CI 실행을 방지한다 (README 수정에 빌드가 돌지 않도록)

### 브랜치별 CI 차등 전략

모든 브랜치에 동일한 검증을 적용하는 것은 비효율적이다.
**develop 브랜치에는 빠른 피드백을, main 브랜치에는 철저한 검증을** 적용하는 차등 전략을 설계했다.

```
feature → develop (PR)
  └─ CI: Lint + Build + Unit Test        ← 빠른 피드백에 집중

release/* → main (PR)
  └─ CI: Lint + Build + Unit Test
       + Integration Test                 ← 운영 진입 전 추가 검증
       + Static Analysis (SonarCloud)     ← 코드 품질 게이트

```

BE의 경우 이 차등이 명확하다. develop 브랜치 PR에서는 빌드와 유닛 테스트까지만 수행하고, main 브랜치 PR(release → main)에서는 통합 테스트와 정적 분석까지 추가로 실행한다.

**왜 main PR에서만 통합 테스트를 돌리는가?**

통합 테스트는 실제 MySQL 컨테이너를 띄워서 실행하기 때문에 시간이 오래 걸린다.
개발 중에는 빠른 피드백이 중요하고, 운영 진입 직전에만 철저한 검증이 필요하다.
Release PR은 운영 배포 직전의 **마지막 관문**이므로, 여기서 통합 테스트를 돌리는 것이 적절하다.

### Frontend CI

```
TypeScript Check → Lint → Build (standalone) → Package → Upload Artifact

```

Next.js의 `output: 'standalone'` 설정이 이 파이프라인의 핵심이다.
일반적인 Next.js 빌드는 `node_modules` 전체를 배포해야 하지만, standalone 모드는 실행에 필요한 파일만 추출해준다. 이렇게 하면 배포 패키지 크기가 크게 줄어들고, 서버에서 `pnpm install --prod`로 최소한의 의존성만 설치하면 된다.

빌드 후에는 standalone 디렉토리에 `.next/static`과 `public` 폴더를 수동으로 복사하는 패키징 단계를 추가했다. standalone 출력에는 정적 파일이 포함되지 않기 때문이다. 이 부분을 놓치면 배포 후 CSS가 깨지거나 정적 자원이 404를 뱉는다.

### Backend CI

```
Checkstyle Lint → Build (-x test) → Unit Test → [main PR만] Integration Test + SonarCloud → Artifact

```

BE CI에서 가장 고민한 부분은 **빌드와 테스트의 분리**였다.
`./gradlew build`는 빌드와 테스트를 한 번에 수행하지만, 이를 의도적으로 분리했다(`build -x test` → `test`). 실패 시 "빌드 실패인지 테스트 실패인지"를 즉시 구분할 수 있어 디버깅 시간이 줄어든다.

### AI CI

```
Ruff Lint (import sort) → Ruff Format Check

```

AI 서비스는 아직 초기 단계로 health check 엔드포인트 수준이다.
하지만 CI는 처음부터 갖추었다. 코드가 적을 때 린트 규칙을 잡아두면, 코드가 늘어나도 일관된 스타일을 유지할 수 있기 때문이다.

---

## 3. CD 파이프라인: PR 자동 생성과 배포 전략

### 왜 Dev CD에서 Release PR까지 만드는가?

Dev CD의 역할이 단순히 "Dev 서버에 배포"하는 것에서 끝나지 않는다.
**Feature가 develop에 머지된 순간, 프로덕션으로 가는 길을 자동으로 열어주는 것**까지가 Dev CD의 역할이다.

```
[Dev CD가 하는 일]
1. Dev 서버 배포
2. Release 브랜치 생성 (release/v1.x.0)
3. Main PR 자동 생성 (release/v1.x.0 → main)

```

이 설계가 없었다면 개발자는 매번 다음을 수동으로 해야 한다:

- "어, develop에 머지됐네. 이제 release 브랜치 만들어야지"
- "release/v1.3.0 으로 만들면 되나? 지금 최신 버전이 뭐였더라?"
- "main으로 PR 올려야지. 제목은 뭘로 하지?"

이런 반복 작업을 자동화하면 개발자는 **코드 작성과 리뷰에만 집중**할 수 있다.

### 버전은 어떻게 계산하는가?

Release 브랜치 이름의 버전은 기존 Git 태그를 기반으로 자동 계산된다.

```bash
# 현재 최신 태그 확인
LATEST_TAG=$(git describe --tags --abbrev=0 2>/dev/null || echo "v0.0.0")
# 결과: v1.2.0

# Minor 버전 증가
MAJOR=$(echo $LATEST_TAG | cut -d'.' -f1 | tr -d 'v')  # 1
MINOR=$(echo $LATEST_TAG | cut -d'.' -f2)              # 2
NEW_VERSION="v${MAJOR}.$((MINOR + 1)).0"               # v1.3.0

```

태그가 없으면 v0.0.0에서 시작하여 v0.1.0이 된다.
태그가 v1.2.0이면 v1.3.0이 된다.

**왜 태그 기반인가?**

태그는 "프로덕션에 실제로 배포된 버전"을 의미한다.
Prod CD에서 배포가 성공하면 그 시점에 태그를 생성한다.
따라서 태그를 기준으로 다음 버전을 계산하면, **실제 배포 이력과 버전이 정확히 일치**한다.

### Release PR 자동 생성 흐름

Dev CD 안에서 배포가 끝난 뒤, 다음 단계가 자동으로 실행된다:

```yaml
# 1. 코드 체크아웃 (release 브랜치 생성을 위해 전체 히스토리 필요)
- name: Checkout
  uses: actions/checkout@v4
  with:
    fetch-depth: 0          # 태그 조회를 위해 전체 히스토리
    token: ${{ secrets.GITHUB_TOKEN }}

# 2. 버전 계산 (기존 태그 기반)
- name: Calculate Version
  id: version
  run: |
    LATEST_TAG=$(git describe --tags --abbrev=0 2>/dev/null || echo "v0.0.0")
    MAJOR=$(echo $LATEST_TAG | cut -d'.' -f1 | tr -d 'v')
    MINOR=$(echo $LATEST_TAG | cut -d'.' -f2)
    NEW_VERSION="v${MAJOR}.$((MINOR + 1)).0"
    echo "version=$NEW_VERSION" >> $GITHUB_OUTPUT

# 3. Release 브랜치 생성 + Push
- name: Create Release Branch
  run: |
    VERSION=${{ steps.version.outputs.version }}
    git checkout -b release/$VERSION
    git push origin release/$VERSION

# 4. Release → Main PR 자동 생성 (gh CLI 사용)
- name: Create PR to Main
  env:
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: |
    VERSION=${{ steps.version.outputs.version }}

    # 이미 동일한 PR이 있는지 확인
    EXISTING=$(gh pr list --base main --head release/$VERSION --json number --jq '.[0].number')

    if [ -z "$EXISTING" ]; then
      gh pr create \\
        --base main \\
        --head release/$VERSION \\
        --title "Release $VERSION" \\
        --body "## 자동 생성된 릴리즈 PR

    - **버전**: $VERSION
    - **트리거**: develop 브랜치 머지

    ### 체크리스트
    - [ ] CI 통과 확인
    - [ ] 코드 리뷰 완료" \\
        --label "release,automated"
    else
      echo "PR #$EXISTING already exists, skipping creation"
    fi

```

`gh pr list`로 기존 PR을 먼저 확인하는 이유는, develop에 여러 feature가 연속으로 머지되어도 **PR이 중복 생성되지 않도록** 하기 위해서다. 이미 열린 PR이 있으면 release 브랜치만 업데이트하고 PR 생성은 건너뛴다.

### 서비스별 파이프라인 다이어그램

**[FE 파이프라인 다이어그램]**
<img width="1200" height="400" alt="CICD_부분캡처" src="https://github.com/user-attachments/assets/e61cc49c-73f2-48c2-8572-9ebd85fcea7e" />


**[BE 파이프라인 다이어그램]**
<img width="1200" height="400" alt="Backend_CICD_ReleasePR_v3" src="https://github.com/user-attachments/assets/27050b9e-80cd-4cbb-8498-cd07f81562aa" />


**[AI 파이프라인 다이어그램]**
<img width="1200" height="400" alt="AI_CICD_ReleasePR_v3" src="https://github.com/user-attachments/assets/997a2967-9bf5-47c8-98ca-54d6c660bcf9" />


### Dev 환경 배포: 빠른 피드백을 위한 직접 교체

Dev 환경의 목적은 **개발자가 통합된 코드를 빠르게 확인**하는 것이다.
무중단 배포보다는 배포 속도를 우선했다.

세 서비스 모두 PM2로 프로세스를 관리한다. PM2를 선택한 이유는:

- Node.js(FE)뿐 아니라 Java, Python 프로세스도 관리 가능
- `pm2 save`로 서버 재부팅 후 자동 복구
- 로그 관리와 모니터링을 통합적으로 처리

### Prod 환경 배포: Blue-Green으로 무중단 배포

Prod 환경에서는 사용자 경험이 최우선이다.
**배포 중에도 서비스가 중단되지 않아야 한다**는 원칙 하에 Blue-Green 배포를 적용했다.

```
[Prod CD 트리거]
Release PR이 main에 머지되면 자동 실행

[Prod 배포 흐름]
1. CI Artifact 다운로드
2. AWS EC2 태그 기반 서버 탐색 (billage-prod-main-server)
3. SSH + SCP로 빌드 파일 전송
4. deploy.sh {service} 실행 (Blue-Green 전환)
5. health_check.sh {service} 실행
6. 실패 시 rollback.sh {service} 자동 실행
7. Git Tag 생성 (v1.x.0)

```

서버에 배치된 운영 스크립트 세 가지가 이 전략의 핵심이다:

| 스크립트 | 역할 |
| --- | --- |
| `deploy.sh` | Blue-Green 전환. 새 인스턴스 기동 후 트래픽 전환 |
| `health_check.sh` | 배포된 서비스의 정상 응답 확인 |
| `rollback.sh` | 실패 시 이전 버전으로 즉시 복구 |

### Git Tag 생성 시점

Prod 배포가 **성공한 후에만** 태그를 생성한다.

```yaml
- name: Create Git Tag
  if: success()  # 배포 성공 시에만
  env:
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: |
    VERSION=${{ steps.version.outputs.version }}
    git config user.name "github-actions[bot]"
    git config user.email "github-actions[bot]@users.noreply.github.com"

    git tag -a "$VERSION" -m "Release $VERSION"
    git push origin "$VERSION"

```

태그를 먼저 만들고 배포하는 게 아니라, **배포가 성공해야 태그가 생긴다.**
이렇게 하면 **태그 = 실제로 프로덕션에 배포된 버전**이라는 의미가 보장된다.
또한 이 태그가 다음 릴리즈의 버전 계산 기준이 된다.

---

## 4. 개발자 워크플로우: 자동화 전후 비교

### 자동화 이전

개발자가 feature를 완료하고 프로덕션까지 배포하려면:

1. feature 브랜치에서 작업 완료
2. develop으로 PR 생성
3. CI 통과 확인, 리뷰 받기
4. develop에 머지
5. **(수동)** develop에서 release 브랜치 생성
6. **(수동)** 버전 넘버 확인하고 브랜치 이름 결정
7. **(수동)** release에서 main으로 PR 생성
8. CI 통과 확인, 리뷰 받기
9. main에 머지

5, 6, 7번이 수동이었다. 매번 "지금 버전이 뭐지?", "release 브랜치 만들었나?" 같은 확인이 필요했다.

### 자동화 이후

1. feature 브랜치에서 작업 완료
2. develop으로 PR 생성
3. CI 통과 확인, 리뷰 받기
4. develop에 머지 → **Dev 배포 + Release PR 자동 생성**
5. Release PR에서 CI 통과 확인, 리뷰 받기
6. main에 머지 → **Prod 배포 + Tag 자동 생성**

**개발자가 하는 일은 PR을 만들고, 리뷰하고, 승인하는 것뿐이다.**
브랜치 생성, 버전 관리, 배포는 모두 파이프라인이 처리한다.

---

## 5. CI/CD 최적화 전략

### 이미 적용된 최적화

### 5-1. 빌드 캐싱

각 서비스에서 패키지 매니저의 캐시를 적극 활용하고 있다.

- **FE:** pnpm의 store 캐시 (`actions/setup-node`의 `cache: 'pnpm'`)
- **BE:** Gradle 캐시 (`actions/setup-java`의 `cache: 'gradle'`)
- **AI:** 별도 캐시 미적용 (의존성이 적어 pip install이 빠름)

### 5-2. paths 필터를 통한 불필요한 실행 방지

```yaml
# FE - 문서 변경 시 CI 스킵
paths-ignore:
  - '**.md'
  - '.gitignore'
  - 'docs/**'

# BE - 소스코드/빌드 파일 변경 시에만 CI 실행
paths:
  - 'ktb-billage-*/src/**'
  - '**/build.gradle*'
  - 'settings.gradle'

```

FE는 "이것만 빼겠다"(`paths-ignore`), BE는 "이것만 돌리겠다"(`paths`) 방식이다.

### 5-3. Job 간 의존성 설계로 Early Fail

```
[BE CI Job 의존성]
build-and-test ──┬──▶ integration-test (main PR만)
                 └──▶ sonarcloud (main PR만)
                 └──▶ notify-failure (항상, 실패 시)

```

가장 빠르게 실패할 수 있는 검증(lint)을 먼저 배치하고, 비용이 큰 검증(통합 테스트)은 기본 검증 통과 후에만 실행한다.

### 5-4. Artifact 기반 CI/CD 분리

CI에서 빌드한 결과물을 Artifact로 저장하고, CD에서 이를 다운로드하여 배포한다.
CD에서 다시 빌드하지 않으므로:

- **재빌드 시간 절약** — CD 파이프라인이 빌드 없이 배포만 수행
- **빌드 일관성 보장** — CI에서 검증된 바로 그 바이너리가 배포됨

### 향후 적용 가능한 최적화

### 5-5. Docker 컨테이너화

현재는 세 서비스 모두 EC2에 직접 배포하고 PM2로 관리하고 있다.
서비스가 성장하면 Docker 컨테이너화를 고려할 수 있다.

```
[현재]
CI → Artifact (JAR/standalone) → SCP → PM2

[Docker 전환 시]
CI → Docker Build → ECR Push → EC2 Pull → Docker Compose / ECS

```

### 5-6. FE Prod Health Check 및 Rollback 활성화

현재 FE Prod CD에서 health check와 rollback 스크립트가 주석 처리되어 있다.
BE/AI와 동일한 수준의 안전 장치를 FE에도 적용해야 한다.

### 5-7. AI CI에 테스트 단계 추가

AI 서비스가 본격적으로 로직을 갖추면 CI에 테스트를 추가해야 한다.

---

## 6. CI/CD 관리 방향성: 모듈화와 버저닝

### 왜 CI/CD 자체를 관리해야 하는가

CI/CD 워크플로우도 코드다. 그리고 코드는 변한다.

현재 Billage의 CI/CD YAML 파일은 각 서비스 레포(`6-team-team6-fe`, `6-team-team6-be`, `6-team-team6-ai`)의 `.github/workflows/` 디렉토리에 분산되어 있다. 서비스가 3개일 때는 관리 가능하지만, 다음과 같은 상황이 반복되기 시작하면 문제가 된다:

- "SSH 배포 스텝을 수정해야 하는데, FE/BE/AI 세 곳 다 고쳐야 해"
- "Discord 알림 포맷을 바꿨는데, AI 레포에만 적용하는 걸 깜빡했어"
- "지금 돌고 있는 CI가 언제 버전인지 모르겠어. 저번에 바꾼 건가?"

이 문제들의 본질은 **CI/CD가 서비스 코드에 묻혀서 독립적으로 관리되지 않는다**는 것이다.

### 모듈화: CI/CD 전용 레포지토리 분리

해결 방향은 CI/CD 워크플로우를 **별도 레포지토리로 분리하여 모듈화**하는 것이다.

```
[현재 구조]
6-team-team6-fe/.github/workflows/fe-ci.yml
6-team-team6-fe/.github/workflows/fe-dev-cd.yml
6-team-team6-fe/.github/workflows/prod-cd.yml
6-team-team6-be/.github/workflows/ci.yml
6-team-team6-be/.github/workflows/cd.yml
6-team-team6-ai/.github/workflows/ci.yml
6-team-team6-ai/.github/workflows/cd.yml
6-team-team6-ai/.github/workflows/dev-cd.yml

[모듈화 후 구조]
6-team-team6-cicd/                    ← CI/CD 전용 레포
├── actions/
│   ├── setup-ssh/action.yml          ← SSH 설정 공통 모듈
│   ├── deploy-ec2/action.yml         ← EC2 배포 공통 모듈
│   ├── create-release-pr/action.yml  ← Release PR 생성 모듈
│   ├── create-git-tag/action.yml     ← Git Tag 생성 모듈
│   └── notify-discord/action.yml     ← Discord 알림 모듈
└── workflows/
    ├── fe-ci.yml
    ├── fe-cd.yml
    ├── be-ci.yml
    ├── be-cd.yml
    ├── ai-ci.yml
    └── ai-cd.yml

```

GitHub Actions의 **Reusable Workflows**와 **Composite Actions**를 활용하면, 각 서비스 레포에서는 한 줄로 호출할 수 있다:

```yaml
# 서비스 레포의 워크플로우 (간소화)
jobs:
  deploy:
    uses: 100-hours-a-week/6-team-team6-cicd/.github/workflows/fe-cd.yml@v2
    secrets: inherit

```

SSH 배포 로직, Discord 알림 포맷, Release PR 생성 흐름이 모두 한 곳에서 관리되므로, **수정 시 한 번만 고치면 모든 서비스에 반영**된다.

### CI/CD 버저닝: 왜, 어떻게

모듈화만으로는 부족하다. CI/CD가 변경될 때 **어떤 버전이 어느 서비스에 적용되어 있는지** 추적할 수 있어야 한다.

인프라 아키텍처가 v1(EC2 + PM2) → v2(Docker + ECS) → v3(Kubernetes)로 진화하면, CI/CD 파이프라인도 함께 변해야 한다. 이때 "지금 돌고 있는 CI/CD가 어떤 아키텍처 버전에 맞는 건지" 알 수 있어야 한다.

### 버저닝 방법 비교

CI/CD 버저닝에는 크게 세 가지 방법이 있다:

| 방법 | 방식 | 장점 | 단점 |
| --- | --- | --- | --- |
| **태그 버저닝** | `v1.0.0`, `v1.1.0` 태그를 생성하여 참조 | SemVer로 세밀한 변경 추적 가능 | 아키텍처 단위의 큰 변화를 표현하기 어려움. 태그가 많아지면 관리 부담 |
| **커밋 버저닝** | 커밋 SHA(`@a1b2c3d`)로 참조 | 정확한 시점 고정 가능 | 어떤 변경인지 의미를 알 수 없음. 가독성이 나쁨 |
| **브랜치 버저닝** | `v1`, `v2`, `v3` 브랜치로 참조 | 아키텍처 버전과 1:1 매핑. 직관적 | 브랜치 내 세부 변경 추적이 어려움 |

### 우리의 선택: 브랜치 버저닝

Billage의 CI/CD는 **브랜치 버저닝**을 택한다.

이유는 명확하다. CI/CD 파이프라인이 변경되는 가장 큰 이유가 **인프라 아키텍처의 변경**이기 때문이다.

```
v1 브랜치: EC2 + PM2 직접 배포
  └─ SSH + SCP로 파일 전송, PM2로 프로세스 관리
  └─ Blue-Green은 서버 스크립트(deploy.sh)로 구현

v2 브랜치: Docker + ECR + ECS
  └─ Docker 이미지 빌드, ECR 푸시, ECS 서비스 업데이트
  └─ Blue-Green은 ECS 배포 전략으로 구현

v3 브랜치: Kubernetes + ArgoCD
  └─ Helm Chart 렌더링, ArgoCD sync
  └─ Blue-Green은 Argo Rollouts로 구현

```

각 서비스 레포에서 CI/CD를 호출할 때는 브랜치 버전만 명시하면 된다:

```yaml
# 현재: v1 아키텍처 (EC2 + PM2)
uses: 100-hours-a-week/6-team-team6-cicd/.github/workflows/fe-cd.yml@v1

# 아키텍처 전환 시: v2로 변경만 하면 됨
uses: 100-hours-a-week/6-team-team6-cicd/.github/workflows/fe-cd.yml@v2

```

**태그 버저닝을 택하지 않은 이유:**

CI/CD는 애플리케이션 코드와 성격이 다르다. `v1.3.2`에서 `v1.3.3`으로 올리는 세밀한 패치보다, "EC2에서 Docker로 전환"같은 **아키텍처 단위의 큰 변화**가 핵심이다. `v1.3.2`와 `v1.4.0`의 차이보다 `v1`과 `v2`의 차이가 훨씬 크고 의미가 있다.

**커밋 버저닝을 택하지 않은 이유:**

`@a1b2c3d`를 보고 "이게 EC2 배포인지 Docker 배포인지" 알 수 없다. 워크플로우 파일에 SHA가 적혀 있으면 가독성도 떨어진다. CI/CD의 버전은 개발자가 보고 즉시 "아, 지금 v1 아키텍처구나"를 알 수 있어야 한다.

### 브랜치 내 세부 변경은 어떻게 관리하는가

브랜치 버저닝의 약점은 브랜치 내 세부 변경을 추적하기 어렵다는 것이다.
이는 [**CHANGELOG.md**](http://changelog.md/)와 **커밋 컨벤션**으로 보완한다.

```markdown
# CHANGELOG.md (cicd 레포)

## v1 (EC2 + PM2)

### 2025-07-15
- FE Prod CD: health check + rollback 활성화

### 2025-07-10
- 공통: Discord 알림에 배포 소요 시간 추가

### 2025-07-01
- 초기 CI/CD 파이프라인 구성

```

아키텍처 수준의 변경은 브랜치로, 브랜치 안의 점진적 개선은 CHANGELOG로 관리한다.
이 두 가지를 조합하면, "지금 어떤 아키텍처의 CI/CD가 돌고 있고, 마지막으로 뭘 바꿨는지"를 모두 파악할 수 있다.

---

## 7. 정리: 전체 파이프라인 흐름

```
Developer
    │
    ▼
feature branch ──PR──▶ develop ────────────────────────────────────┐
                          │                                        │
                          │ (머지 시)                               │
                          ▼                                        │
                    ┌─ Dev CD ─────────────────────┐               │
                    │ 1. Dev 서버 배포              │               │
                    │ 2. Release 브랜치 생성        │               │
                    │ 3. Main PR 자동 생성          │               │
                    └──────────────┬───────────────┘               │
                                   │                               │
                                   ▼                               │
                    release/v1.x.0 ──PR──▶ main                    │
                          │                  │                     │
                          │                  │ (머지 시)            │
                          ▼                  ▼                     │
                    ┌─ CI (main PR) ──┐ ┌─ Prod CD ──────────────┐ │
                    │ Lint            │ │ 1. Blue-Green 배포      │ │
                    │ Build           │ │ 2. Health Check         │ │
                    │ Unit Test       │ │ 3. (실패 시) Rollback   │ │
                    │ Integration Test│ │ 4. Git Tag 생성         │ │
                    │ SonarCloud      │ │ 5. Discord 알림         │ │
                    └─────────────────┘ └─────────────────────────┘ │
                                                                    │
                    ◀───────────────────────────────────────────────┘
                    (다음 버전 계산의 기준이 됨)

```

이 파이프라인은 **"Branch Protection을 우회하지 않으면서도 자동화하자"** 는 원칙으로 설계되었다.

Release 브랜치와 PR 자동 생성은 처음에는 "굳이 이렇게까지?"라는 생각이 들 수 있다.
하지만 실제로 운영해보면, 개발자가 "브랜치 만들기 → 버전 확인 → PR 올리기"를 반복하지 않아도 되는 것이 얼마나 큰 차이인지 느끼게 된다.

그리고 CI/CD 자체도 관리 대상이다.
서비스 코드가 버전 관리되듯, CI/CD 파이프라인도 모듈화하고 버저닝하여 **아키텍처가 진화해도 파이프라인이 따라갈 수 있는 구조**를 만들어야 한다.

**자동화의 가치는 한 번의 시간 절약이 아니라, 매번 반복되는 작업에서 해방되는 것이다.**