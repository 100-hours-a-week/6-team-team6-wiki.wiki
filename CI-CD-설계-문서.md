<h1>Billage CI/CD 전략과 배포 아키텍처</h1>
<h2>들어가며</h2>
<p>Billage는 Frontend(Next.js), Backend(Spring Boot), AI(FastAPI) 세 개의 서비스로 구성된 대여 플랫폼이다.
서비스를 운영하면서 가장 먼저 고민한 것은 <strong>&quot;코드가 머지되는 순간부터 사용자에게 도달하기까지, 어떻게 하면 안전하고 빠르게 전달할 수 있을까&quot;</strong> 였다.</p>
<p>이 문서는 브랜치 전략 → CI 파이프라인 → CD 파이프라인 → 최적화 전략 순으로 정리한다.</p>
<hr>
<h2>1. 브랜치 전략</h2>
<p><img src="attachment:5ff3116c-31bd-400b-9baf-095047ed18de:%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-28_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_11.37.48.png" alt="스크린샷 2026-01-28 오전 11.37.48.png"></p>
<h3>브랜치별 CI 차등 전략</h3>
<p>모든 브랜치에 동일한 검증을 적용하는 것은 비효율적이다.
<strong>develop/dev 브랜치에는 빠른 피드백을, main 브랜치에는 철저한 검증을</strong> 적용하는 차등 전략을 설계했다.</p>
<pre><code>feature → develop/dev (PR)
  └─ CI: Lint + Build + Unit Test        ← 빠른 피드백에 집중

develop/dev → main (PR)
  └─ CI: Lint + Build + Unit Test
       + Integration Test                 ← 운영 진입 전 추가 검증
       + Static Analysis (SonarCloud)     ← 코드 품질 게이트

</code></pre>
<p>BE의 경우 이 차등이 명확하다. <code>dev</code> 브랜치 push에서는 빌드와 유닛 테스트까지만 수행하고, <code>main</code> 브랜치에서는 통합 테스트와 정적 분석까지 추가로 실행한다. 개발 단계에서는 속도를, 운영 진입 시에는 안정성을 우선한 선택이다.</p>
<hr>
<h2>2. CI 파이프라인: 서비스별 특성에 맞춘 검증</h2>
<h3>공통 설계 원칙</h3>
<p>세 서비스의 CI 파이프라인은 기술 스택이 다르지만, 공통된 설계 원칙을 따른다.</p>
<ol>
<li><strong>Lint First, Build Later</strong> — 코드 스타일 문제를 가장 먼저 잡아 빠르게 실패시킨다</li>
<li><strong>Artifact 기반 CD 연동</strong> — CI에서 생성한 빌드 산출물을 CD가 그대로 사용한다</li>
<li><strong>실패 즉시 알림</strong> — Discord Webhook으로 팀 전체에 실패를 공유한다</li>
<li><strong>paths 필터링</strong> — 불필요한 CI 실행을 방지한다 (README 수정에 빌드가 돌지 않도록)</li>
</ol>
<h3>Frontend CI</h3>
<pre><code>TypeScript Check → Lint → Build (standalone) → Package → Upload Artifact

</code></pre>
<p>Next.js의 <code>output: 'standalone'</code> 설정이 이 파이프라인의 핵심이다.
일반적인 Next.js 빌드는 <code>node_modules</code> 전체를 배포해야 하지만, standalone 모드는 실행에 필요한 파일만 추출해준다. 이렇게 하면 배포 패키지 크기가 크게 줄어들고, 서버에서 <code>pnpm install --prod</code>로 최소한의 의존성만 설치하면 된다.</p>
<p>빌드 후에는 standalone 디렉토리에 <code>.next/static</code>과 <code>public</code> 폴더를 수동으로 복사하는 패키징 단계를 추가했다. standalone 출력에는 정적 파일이 포함되지 않기 때문이다. 이 부분을 놓치면 배포 후 CSS가 깨지거나 정적 자원이 404를 뱉는다.</p>
<h3>Backend CI</h3>
<pre><code>Checkstyle Lint → Build (-x test) → Unit Test → [main only] Integration Test → Artifact (app.jar)

</code></pre>
<p>BE CI에서 가장 고민한 부분은 <strong>빌드와 테스트의 분리</strong>였다.
<code>./gradlew build</code>는 빌드와 테스트를 한 번에 수행하지만, 이를 의도적으로 분리했다(<code>build -x test</code> → <code>test</code>). 실패 시 &quot;빌드 실패인지 테스트 실패인지&quot;를 즉시 구분할 수 있어 디버깅 시간이 줄어든다.</p>
<p>MySQL 8.0 서비스 컨테이너를 GitHub Actions 레벨에서 제공하여, 테스트 환경이 로컬과 CI에서 동일하게 동작하도록 했다. 향후에는 유닛 테스트에서 DB 의존성을 제거하여 테스트 속도를 더 높일 계획이다.</p>
<p>Gradle 멀티 모듈(api, user, auth, post, chat, group, global, security, infra) 구조 덕분에 각 도메인의 빌드 캐시가 독립적으로 관리되어, 변경된 모듈만 재빌드되는 이점도 있다.</p>
<h3>AI CI</h3>
<pre><code>Ruff Lint (import sort) → Ruff Format Check

</code></pre>
<p>AI 서비스는 아직 초기 단계로 health check 엔드포인트 수준이다.
하지만 CI는 처음부터 갖추었다. 코드가 적을 때 린트 규칙을 잡아두면, 코드가 늘어나도 일관된 스타일을 유지할 수 있기 때문이다.
Ruff를 선택한 이유는 Python 린터 중 가장 빠르고, import 정렬과 포맷팅을 하나의 도구로 처리할 수 있어서다.</p>
<hr>
<h2>3. CD 파이프라인: 환경별 배포 전략</h2>
<h3>CI → CD 연결 방식</h3>
<p>세 서비스 모두 GitHub Actions의 <code>workflow_run</code> 이벤트를 활용하여 CI와 CD를 연결한다.</p>
<pre><code>CI 워크플로우 (성공) ──workflow_run──▶ CD 워크플로우 (실행)

</code></pre>
<p>이 방식을 선택한 이유는 <strong>CI와 CD의 관심사를 분리</strong>하기 위해서다.
CI는 &quot;이 코드가 배포 가능한가?&quot;를, CD는 &quot;이 빌드를 어디에 어떻게 올릴 것인가?&quot;만 판단한다.
CI에서 생성한 Artifact를 CD에서 다운로드하여 사용하므로, CD에서 다시 빌드할 필요가 없다.</p>
<blockquote>
<p>AI의 Dev CD는 예외적으로 push 이벤트에 직접 트리거된다.
빌드 과정 없이 소스 코드를 직접 전송하는 방식이라 별도 CI Artifact가 필요 없기 때문이다.</p>
</blockquote>
<h3>Dev 환경 배포: 빠른 피드백을 위한 직접 교체</h3>
<p>Dev 환경의 목적은 <strong>개발자가 통합된 코드를 빠르게 확인</strong>하는 것이다.
무중단 배포보다는 배포 속도를 우선했다.</p>
<pre><code>[공통 흐름]
CI Artifact 다운로드 → SSH 접속 → 기존 프로세스 중지 → 파일 교체 → PM2 재시작

[FE]  tar 압축 → SCP 전송 → 해제 → pnpm install --prod → PM2 restart
[BE]  app.jar SCP 전송 → PM2 stop → JAR 교체 → PM2 start (ecosystem.config.js)
[AI]  소스파일 SCP 전송 → venv 생성 → pip install → PM2 restart

</code></pre>
<p>세 서비스 모두 PM2로 프로세스를 관리한다. PM2를 선택한 이유는:</p>
<ul>
<li>Node.js(FE)뿐 아니라 Java, Python 프로세스도 관리 가능</li>
<li><code>pm2 save</code>로 서버 재부팅 후 자동 복구</li>
<li>로그 관리와 모니터링을 통합적으로 처리</li>
</ul>
<p>Dev 환경의 서버 접근 방식에는 의도적인 차이를 두었다.
FE와 AI는 <code>DEV_EC2_HOST</code> 시크릿으로 직접 접속하고, BE는 AWS API로 EC2 태그(<code>billage-dev-main-server</code>)를 조회하여 IP를 동적으로 가져온다. BE가 동적 탐색을 사용하는 이유는 Prod 환경과 동일한 패턴을 Dev에서부터 검증하기 위해서다.</p>
<h3>Prod 환경 배포: Blue-Green으로 무중단 배포</h3>
<p>Prod 환경에서는 사용자 경험이 최우선이다.
<strong>배포 중에도 서비스가 중단되지 않아야 한다</strong>는 원칙 하에 Blue-Green 배포를 적용했다.</p>
<pre><code>[Prod 배포 흐름]
CI Artifact 다운로드
    → AWS EC2 태그 기반 서버 탐색 (billage-prod-main-server)
    → SSH + SCP로 빌드 파일 전송
    → deploy.sh {service} 실행 (Blue-Green 전환)
    → health_check.sh {service} 실행
    → 실패 시 rollback.sh {service} 자동 실행

</code></pre>
<p>서버에 배치된 운영 스크립트 세 가지가 이 전략의 핵심이다:</p>

스크립트 | 역할
-- | --
deploy.sh | Blue-Green 전환. 새 인스턴스 기동 후 트래픽 전환
health_check.sh | 배포된 서비스의 정상 응답 확인
rollback.sh | 실패 시 이전 버전으로 즉시 복구


<p>BE와 AI의 Prod CD에는 이 세 스크립트가 모두 활성화되어 있다.
FE의 경우 현재 health check와 rollback이 준비되어 있으나 아직 주석 상태로, 안정화 후 활성화할 예정이다.</p>
<h3>서버 디렉토리 구조</h3>
<p>배포 경로를 일관되게 설계하여 운영 복잡도를 낮췄다.</p>
<pre><code>/opt/billage/                    ← 실행 디렉토리 (서비스별 분리)
├── frontend/                    ← PM2: billage-frontend (port 3000)
├── backend/                     ← PM2: billage-backend (ecosystem.config.js)
└── ai/                          ← PM2: billage-ai (port 5000)

/home/ubuntu/
├── deploy/                      ← 배포 임시 스테이징 영역
│   ├── frontend/
│   ├── backend/
│   └── ai/
└── scripts/                     ← 운영 스크립트 (deploy, health_check, rollback)

</code></pre>
<p>배포 파일은 먼저 <code>/home/ubuntu/deploy/</code>에 스테이징되고, 검증 후 <code>/opt/billage/</code>로 이동한다.
이 두 단계 분리 덕분에 배포 실패 시에도 실행 중인 서비스에 영향을 주지 않는다.</p>
<hr>
<h2>4. CI/CD 최적화 전략</h2>
<h3>이미 적용된 최적화</h3>
<h3>4-1. 빌드 캐싱</h3>
<p>각 서비스에서 패키지 매니저의 캐시를 적극 활용하고 있다.</p>
<ul>
<li><strong>FE:</strong> pnpm의 store 캐시 (<code>actions/setup-node</code>의 <code>cache: 'pnpm'</code>)</li>
<li><strong>BE:</strong> Gradle 캐시 (<code>actions/setup-java</code>의 <code>cache: 'gradle'</code>)</li>
<li><strong>AI:</strong> 별도 캐시 미적용 (의존성이 적어 pip install이 빠름)</li>
</ul>
<p>특히 BE의 Gradle 캐시는 멀티 모듈 프로젝트에서 효과가 크다. 변경되지 않은 모듈의 빌드 결과를 재사용하기 때문에, 단일 모듈 수정 시 전체 빌드 시간이 크게 단축된다.</p>
<h3>4-2. paths 필터를 통한 불필요한 실행 방지</h3>
<pre><code class="language-yaml"># FE - 문서 변경 시 CI 스킵
paths-ignore:
  - '**.md'
  - '.gitignore'
  - 'docs/**'

# BE - 소스코드/빌드 파일 변경 시에만 CI 실행
paths:
  - 'ktb-billage-*/src/**'
  - '**/build.gradle*'
  - 'settings.gradle'

</code></pre>
<p>FE는 &quot;이것만 빼겠다&quot;(<code>paths-ignore</code>), BE는 &quot;이것만 돌리겠다&quot;(<code>paths</code>) 방식이다.
BE가 명시적 포함 방식을 선택한 이유는, 멀티 모듈 프로젝트에서 이미지 파일이나 설계 문서(.drawio.png 등)가 레포에 포함되어 있어 이들의 변경으로 CI가 트리거되는 것을 방지하기 위해서다.</p>
<h3>4-3. Job 간 의존성 설계로 Early Fail</h3>
<pre><code>[BE CI Job 의존성]
build-and-test ──┬──▶ integration-test (main only)
                 └──▶ sonarcloud (main only)
                 └──▶ notify-failure (항상, 실패 시)

</code></pre>
<p>가장 빠르게 실패할 수 있는 검증(lint)을 먼저 배치하고, 비용이 큰 검증(통합 테스트)은 기본 검증 통과 후에만 실행한다. 린트에서 걸리면 빌드 자체를 하지 않으므로 CI 리소스를 절약한다.</p>
<h3>4-4. Artifact 기반 CI/CD 분리</h3>
<p>CI에서 빌드한 결과물을 Artifact로 저장하고, CD에서 이를 다운로드하여 배포한다.
CD에서 다시 빌드하지 않으므로:</p>
<ul>
<li><strong>재빌드 시간 절약</strong> — CD 파이프라인이 빌드 없이 배포만 수행</li>
<li><strong>빌드 일관성 보장</strong> — CI에서 검증된 바로 그 바이너리가 배포됨</li>
<li><strong>관심사 분리</strong> — CI는 검증, CD는 배포에만 집중</li>
</ul>
<h3>향후 적용 가능한 최적화</h3>
<h3>4-5. Docker 컨테이너화</h3>
<p>현재는 세 서비스 모두 EC2에 직접 배포하고 PM2로 관리하고 있다.
서비스가 성장하면 Docker 컨테이너화를 고려할 수 있다.</p>
<pre><code>[현재]
CI → Artifact (JAR/standalone) → SCP → PM2

[Docker 전환 시]
CI → Docker Build → ECR Push → EC2 Pull → Docker Compose / ECS

</code></pre>
<p>기대 효과:</p>
<ul>
<li>로컬/CI/운영 환경 완전 동일화 (Python venv 관리, Node.js 버전 등의 차이 해소)</li>
<li>Blue-Green 배포가 컨테이너 레벨에서 더 깔끔하게 구현 가능</li>
<li>서비스별 리소스 격리 (현재는 동일 EC2에서 PM2로 공존)</li>
</ul>
<h3>4-6. GitHub Actions Cache 고도화</h3>
<p>BE의 Gradle 캐시를 더 세밀하게 제어할 수 있다.</p>
<pre><code class="language-yaml"># 현재: actions/setup-java의 내장 캐시
cache: 'gradle'

# 개선: 모듈별 캐시 키 분리
- uses: actions/cache@v4
  with:
    path: |
      ~/.gradle/caches
      ~/.gradle/wrapper
    key: gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
    restore-keys: gradle-

</code></pre>
<p>Wrapper 버전이나 의존성이 변경되지 않았으면 캐시 히트율이 높아진다.</p>
<h3>4-7. 병렬 Job 확대</h3>
<p>현재 BE CI의 lint → build → test는 순차 실행된다.
Checkstyle과 Build를 병렬로 실행하면 전체 CI 시간을 줄일 수 있다.</p>
<pre><code>[현재]
Checkstyle → Build → Test (순차)

[최적화]
┌─ Checkstyle ──┐
│               ├──▶ Test (둘 다 성공 시)
└─ Build ───────┘

</code></pre>
<p>단, Build가 성공해야 Test가 가능하므로 Test는 Build 이후에 실행되어야 한다.
Checkstyle은 빌드와 독립적이므로 병렬 실행이 가능하다.</p>
<h3>4-8. 배포 알림 강화</h3>
<p>현재 Discord 알림은 성공/실패 텍스트 수준이다.
배포 내역을 더 풍부하게 전달하면 팀 전체의 상황 인식이 향상된다.</p>
<pre><code>개선된 알림 구성:
- 배포된 커밋 목록 (이전 배포 이후 변경사항)
- 배포 소요 시간
- 배포 환경 및 서비스 구분
- 롤백 발생 여부

</code></pre>
<h3>4-9. FE Prod Health Check 및 Rollback 활성화</h3>
<p>현재 FE Prod CD에서 health check와 rollback 스크립트가 주석 처리되어 있다.
BE/AI와 동일한 수준의 안전 장치를 FE에도 적용해야 한다.</p>
<pre><code class="language-yaml"># 현재 (주석 상태)
# - name: Health Check Frontend
#   run: bash /home/ubuntu/scripts/health_check.sh frontend

# 활성화 필요
- name: Health Check Frontend
  run: |
    ssh -i ~/.ssh/deploy_key ubuntu@${{ secrets.EC2_HOST }} \\\\
        'bash /home/ubuntu/scripts/health_check.sh frontend'

- name: Rollback on Failure
  if: failure()
  run: |
    ssh -i ~/.ssh/deploy_key ubuntu@${{ secrets.EC2_HOST }} \\\\
        'bash /home/ubuntu/scripts/rollback.sh frontend'

</code></pre>
<h3>4-10. AI CI에 테스트 단계 추가</h3>
<p>AI 서비스가 본격적으로 로직을 갖추면 CI에 테스트를 추가해야 한다.</p>
<pre><code class="language-yaml"># 추가 예정
- name: Run Tests
  run: |
    pip install -r requirements.txt
    pytest --cov=app tests/

</code></pre>
<p>현재는 린트만 적용되어 있지만, 모델 추론이나 API 로직이 추가되면 유닛 테스트 커버리지 확보가 필요하다.</p>
<hr>
<h2>5. 정리: 전체 파이프라인 흐름</h2>
<pre><code>Developer
    │
    ▼
feature/feat branch ──PR──▶ develop/dev ──PR──▶ main
                                │                  │
                    ┌───────────┘                  └───────────┐
                    ▼                                          ▼
              ┌─ CI ────────────────┐                  ┌─ CI ────────────────────┐
              │ Lint                │                  │ Lint                    │
              │ Build               │                  │ Build                   │
              │ Unit Test           │                  │ Unit Test               │
              │ Artifact Upload     │                  │ Integration Test (BE)   │
              └─────────┬──────────┘                  │ Static Analysis         │
                        │ (success)                   │ Artifact Upload         │
                        ▼                             └─────────┬──────────────┘
              ┌─ Dev CD ────────────┐                           │ (success)
              │ Download Artifact   │                           ▼
              │ SSH + SCP           │                 ┌─ Prod CD ───────────────┐
              │ Direct Replace      │                 │ Download Artifact       │
              │ PM2 Restart         │                 │ AWS Tag → Server IP     │
              │ Health Check        │                 │ SSH + SCP               │
              └─────────┬──────────┘                 │ Blue-Green Deploy       │
                        │                            │ Health Check            │
                        ▼                            │ Rollback (on failure)   │
                  Dev EC2 Server                     └─────────┬──────────────┘
               /opt/billage/{svc}                              │
                                                               ▼
                                                        Prod EC2 Server
                                                     /opt/billage/{svc}
                        │                                      │
                        └──────────┬───────────────────────────┘
                                   ▼
                          Discord Notification
                         (성공/실패 알림)

</code></pre>
<p>이 파이프라인은 <strong>&quot;작은 것부터 확실하게&quot;</strong> 라는 원칙으로 설계되었다.
화려한 Kubernetes 오케스트레이션 대신, EC2 + PM2 + Blue-Green이라는 검증된 조합으로 시작하되, CI/CD 파이프라인은 처음부터 갖추어 놓았다.
인프라는 나중에 얼마든지 교체할 수 있지만, 자동화된 빌드-검증-배포의 습관은 프로젝트 초기부터 만들어야 한다고 생각했기 때문이다.</p>
<!-- notionvc: 82bdc5d3-ce17-4868-b7e4-5748d9e856b0 -->