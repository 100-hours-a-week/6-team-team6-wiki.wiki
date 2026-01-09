## 1. 도입 배경 및 선택 근거

### 1.1 왜 CD를 도입하려고 하는가?

 1단계에서 설계한 배포 방식은 빠른 출시라는 목표를 달성했지만, 운영 과정에서 다음과 같은 문제점들이 나타날 수 있다.

### 빅뱅 배포 수작업 방식의 문제점

- 휴먼 에러 발생 : SCP 파일 업로드, 경로 지정 등 수작업 과정에서 실수 발생
- 배포 시간 과다 : 로컬 빌드 → 업로드 → 배포 스크립트 실행까지 약 25분 소요
- 서비스 다운타임 : 매 배포 시 3~5분 서비스 중단
- 배포 빈도 제한 : 수작업 부담으로 주 1회로 배포 제한
- 표준화 미흡 : 배포자에 따라 절차 차이 발생

### CD 도입으로 기대하는 효과

| 개선 영역 | 수작업 배포 | CD 파이프라인 |
| --- | --- | --- |
| 배포 소요 시간 | 약 25분 (수작업) | 약 5분 (자동화) |
| 휴먼 에러 | 발생 가능 | 제거 |
| 배포 빈도 | 주 1~2회 | 일 1회 이상 가능 |
| 롤백 시간 | 5~10분 (수동) | 2분 이내 (자동) |
| 개발자 부담 | 심야 수작업 필요 | 자동 실행 |

---

## 2. 배포 전략 선택

### 2.1 두 전략 비교

| 구분 | Continuous Delivery | Continuous Deployment |
| --- | --- | --- |
| **정의** | 배포 가능한 상태까지 자동화, 운영 배포는 수동 승인 | 모든 변경사항이 자동으로 운영까지 배포 |
| **배포 트리거** | 수동 승인 (코드 리뷰, QA 후) | 자동 (CI 통과 시 즉시) |
| **안전성** | 높음 (사람이 최종 확인) | 상대적으로 낮음 (자동화에 의존) |
| **배포 속도** | 느림 (승인 대기 시간 존재) | 빠름 (즉시 반영) |
| **필요 조건** | 코드 리뷰어, QA 인력 | CI/테스트, Rollback 전략 |
| **적합한 상황** | 충분한 리뷰 인력 보유 시 | 소규모 팀, 빠른 iteration 필요 시 |

### 2.2 빌리지의 선택: Continuous Deployment

### 선택 배경

현재 개발팀 구성(BE 1명, FE 1명, Cloud 2명, AI 1명)상 상호 코드 리뷰를 충분히 수행하기 어려운 상황이다.

| 문제점 | 상세 |
| --- | --- |
| **리뷰 인력 부족** | 같은 도메인(FE↔FE, BE↔BE) 리뷰어 부재 |
| **병목 현상** | Delivery 방식 채택 시 승인 대기로 배포 지연 |
| **리뷰 품질 저하** | 바쁜 상황에서 형식적 승인으로 변질 가능성 |

Continuous Delivery의 핵심 가치인 "사람의 최종 검증"이 현실적으로 동작하기 어렵다면, 우리가 선택했을 때 이점이 없으므로 빠르게 배포할 수 있는 Deployment를 선택하고 Deployment의 단점을 보완할 수 있는 방법을 도입하기로 했다.

---

## 3. Deployment의 위험 보완 전략

Deployment 방식은 빠르지만 위험이 따른다. 이를 완화하기 위한 3가지 전략을 수립했다.

| 전략 | 목적 | 한계점 |
| --- | --- | --- |
| **① CI** | 배포 전 코드 품질 검증 | 실제 운영 환경 테스트 불가 |
| **② Staging 서버** | 운영과 유사한 환경에서 사전 검증 | 인프라 비용 증가, QA 인력 필요 |
| **③ 즉시 Rollback + 모니터링** | 문제 발생 시 즉시 이전 버전 복구, 즉시 대응 가능하도록 모니터링 수행. | 데이터 변경 롤백, 모니터링 별도 구축 필요 |

### 3.1 CI 구축

- Unit Test, Integration Test 자동 실행
- 코드 정적 분석 (Lint, SonarQube)
- 빌드 검증

한계점 : CI는 코드 레벨 검증만 가능하며, 실제 운영 환경(DB 연결, 외부 API 등)에서의 동작은 검증하지 못한다.

### 3.2 Staging 서버 도입 여부

### 현재 상황 분석

| 환경 | 용도 | 데이터 |
| --- | --- | --- |
| **Dev 서버** | 개발/테스트 | 테스트 데이터 |
| **Staging 서버 (미도입)** | 운영 전 최종 검증 | 운영 데이터 동기화 필요 |
| **Production 서버** | 실제 서비스 | 실제 사용자 데이터 |

### Staging vs Dev 서버 차이점

현재 싱글 인스턴스 아키텍처에서 Staging 서버를 도입할 경우:

| 비교 항목 | Dev 서버 | Staging 서버 |
| --- | --- | --- |
| 데이터 | 테스트 데이터 | 운영 데이터 동기화 |
| 목적 | 기능 개발/테스트 | 운영 배포 전 최종 검증 |
| 인프라 비용 | 기존 | **추가 발생 (x2)** |

**문제점**: 싱글 인스턴스 환경에서 Dev 서버에 비해서 Staging서버만이 줄 수 있는 장점은 "운영 데이터로 테스트"인데, 데이터 동기화 파이프라인 구축 및 유지보수 비용이 크다. 또한 별도 QA 인력 없이는 Staging 검증 프로세스가 형식적으로 운영될 가능성이 높다.

### 결론: Staging 미도입, Rollback 강화

`Staging 미도입 → 운영 직접 배포 → 문제 시 즉시 Rollback`

Staging 도입 시 발생하는 비용 대비 효과가 크지 않다고 판단하여, Rollback 전략을 강화하는 방향으로 결정했다.

---

## 4. 배포 방식 (중단 vs 무중단)

### 4.1 서비스별 다운타임

| 서비스 | 기술 스택 | 중단 배포 시 예상 다운타임 | 비고 |
| --- | --- | --- | --- |
| **Frontend** | Next.js | 30초 ~ 1분 | 빌드 완료 후 컨테이너 교체 시간 |
| **Backend** | Spring Boot | 1분 ~ 2분 | JVM 웜업, 커넥션 풀 초기화 포함 |
| **AI** | FastAPI | 3~5초 | 모델은 별도 로드, 서버만 재시작 |

### 4.2 다운타임 영향도 분석

### FE/BE 중단 배포 시 문제점

| 문제 | 영향 |
| --- | --- |
| **서비스 전면 중단** | 다운타임 동안 모든 사용자 이용 불가 |
| **배포 시간 제약** | 새벽 시간대만 배포 가능 → 1일 1회 배포 어려움 |
| **사전 공지 필요** | 매일 점검 공지 → 사용자 신뢰도 하락 |
| **사용자 경험 저하** | 초기 사용자 확보 단계에서 치명적 |

> 빠르게 사용자를 유입해야 하는 초기 서비스 단계에서, 잦은 점검 공지는 서비스 신뢰도와 사용자 경험을 심각하게 저해할 것으로 예상했다.
> 

### AI 서버 중단 배포 허용 사유

| 항목 | 내용 |
| --- | --- |
| **기능 범위** | 게시물 사진 → 제목/내용 추천 (보조 기능) |
| **대체 가능성** | AI 추천 없이도 사용자가 직접 입력 가능 |
| **다운타임** | 모델은 별도 관리, FastAPI만 재시작 → 3~5초 |
| **영향도** | 서비스 핵심 기능에 영향 없음 |

## 5. 무중단 배포 전략: Blue-Green

### 5.1 Rolling, Canary를 선택하지 않은 이유

무중단 배포 전략으로 Rolling, Canary, Blue-Green을 검토했습니다.

**Rolling, Canary를 선택하지 않은 이유**

- 싱글 인스턴스 환경에서 Rolling이나 Canary를 제대로 구현하려면 인프라 확장이 필요
- 무중단 배포를 위해 인프라를 확장해서 고정 비용을 늘리는 것에 대한 부담이 있음.

**Blue-Green 선택 이유**

- 싱글 인스턴스에서 서버 2대를 포트만 다르게 올려서 구현 가능
- 포트 충돌 문제만 주의하면 추가 인프라 없이 가능
- Nginx upstream 설정으로 트래픽 전환 관리

### 5.2 Blue-Green 배포 방식

```
[Blue-Green 배포 흐름]

1. 현재 상태: Blue(v1)가 8080 포트에서 서비스 중

   Nginx → Blue(v1):8080 [운영 중]

2. 새 버전 배포: Green(v2)을 8081 포트로 시작

   Nginx → Blue(v1):8080 [운영 중]
           Green(v2):8081 [대기 중, 헬스체크]

3. 헬스체크 통과 후 트래픽 전환

   Nginx → Green(v2):8081 [운영 중]
           Blue(v1):8080 [종료 대기]

4. Blue(v1) 종료, 완료

   Nginx → Green(v2):8081 [운영 중]

```

### 5.3 포트 충돌 문제 해결

싱글 인스턴스에서 서버 2대를 올리기 때문에 포트 충돌 문제를 고려해야 합니다.

| 컴포넌트 | Blue 포트 | Green 포트 |
| --- | --- | --- |
| Backend | 8080 | 8081 |
| Frontend | 3000 | 3001 |

Nginx 설정으로 upstream을 관리하고, 배포 스크립트에서 포트를 동적으로 전환합니다.

---

## 6. 모니터링 전략: CloudWatch

### 6.1 왜 모니터링이 중요한가?

**빌리지는 dev:deploy** → **prod:deploy** 구조의 Continuous Deployment를 선택했습니다. 승인 절차 없이 빠르게 배포하는 만큼, **모니터링을 철저히 해야 합니다**. 배포 후 문제가 발생하면 빠르게 감지하고 대응해야 합니다.

### 6.2 모니터링 도구 선택: CloudWatch vs Prometheus/Grafana

| 비교 항목 | CloudWatch | Prometheus + Grafana |
| --- | --- | --- |
| 인프라 추가 | 필요 없음 (AWS 관리형) | 별도 서버 필요 또는 기존 서버에 설치 |
| 메모리 부담 | 없음 | Prometheus 400MB, Grafana 300MB |
| 설정 복잡도 | 낮음 (Agent 설치만) | 높음  |
| 비용 | 기본 메트릭 무료, 커스텀 메트릭 유료 | 서버 비용 (또는 메모리 점유) |
| AWS 통합 | 네이티브 | 추가 설정 필요 |

**CloudWatch 선택 이유**

1. **인프라 추가 없음**: Prometheus/Grafana를 쓰려면 별도 서버를 띄우거나 기존 서버에 설치해야 합니다. 현재 Blue-Green 배포에 메모리 여유분을 쓰고 있는데 Prometheus까지 올리면 메모리가 빠듯해집니다.
2. **MVP에 적합한 복잡도**: CloudWatch Agent만 설치하면 바로 사용 가능합니다. Prometheus는 설치, 설정, Grafana 연동, 대시보드 구성까지 해야함.
3. **AWS 네이티브 통합**: EC2, ALB 등 AWS 서비스와 자연스럽게 연동됩니다.

### 6.3 CloudWatch 메트릭 수집

**EC2 기본 메트릭 (무료)**

EC2 인스턴스를 생성하면 자동으로 수집되는 메트릭입니다.

| 메트릭 | 설명 | 용도 |
| --- | --- | --- |
| CPUUtilization | CPU 사용률 | 서버 부하 감지 |
| NetworkIn/Out | 네트워크 트래픽 | 트래픽 급증 감지 |
| DiskReadBytes/WriteBytes | 디스크 I/O | 디스크 병목 감지 |
| StatusCheckFailed | 인스턴스 상태 | 서버 다운 감지 |

**CloudWatch Agent 추가 메트릭**

EC2 기본 메트릭에는 **메모리 사용률**이 포함되지 않습니다. CloudWatch Agent를 설치해서 추가 메트릭을 수집합니다.

| 메트릭 | 설명 | 용도 |
| --- | --- | --- |
| mem_used_percent | 메모리 사용률 | Blue-Green 배포 시 메모리 부족 감지 |
| disk_used_percent | 디스크 사용률 | 로그 누적으로 인한 디스크 부족 감지 |

**CloudWatch Agent 설치**

```bash
# CloudWatch Agent 설치
sudo yum install -y amazon-cloudwatch-agent

# 또는 Ubuntu
wget https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb
sudo dpkg -i amazon-cloudwatch-agent.deb

```

**CloudWatch Agent 설정 파일**

```json
// /opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json
{
  "metrics": {
    "namespace": "Village/EC2",
    "metrics_collected": {
      "mem": {
        "measurement": ["mem_used_percent"],
        "metrics_collection_interval": 60
      },
      "disk": {
        "measurement": ["disk_used_percent"],
        "resources": ["/"],
        "metrics_collection_interval": 60
      }
    }
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/home/ubuntu/logs/backend.log",
            "log_group_name": "village-backend",
            "log_stream_name": "{instance_id}"
          },
          {
            "file_path": "/var/log/nginx/error.log",
            "log_group_name": "village-nginx-error",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  }
}

```

**Agent 시작**

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config \
  -m ec2 \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json \
  -s

```

### 6.4 CloudWatch Alarms 설정

임계값을 초과하면 알람을 발생시킵니다.

| 알람 | 조건 | 임계값 | 설정 근거 |
| --- | --- | --- | --- |
| CPU 높음 | CPUUtilization > 80% | 5분간 지속 | 서버 과부하 조기 감지 |
| 메모리 높음 | mem_used_percent > 85% | 5분간 지속 | Blue-Green 배포 실패 방지 |
| 디스크 높음 | disk_used_percent > 80% | - | 로그 누적 경고 |
| 인스턴스 다운 | StatusCheckFailed > 0 | 1분간 지속 | 서버 다운 즉시 감지 |

**알람 생성 예시 (AWS CLI)**

```bash
# CPU 80% 초과 알람
aws cloudwatch put-metric-alarm \
  --alarm-name "village-cpu-high" \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 1 \
  --dimensions Name=InstanceId,Value=i-xxxxxxxxx \
  --alarm-actions arn:aws:sns:ap-northeast-2:123456789:village-alerts

# 메모리 85% 초과 알람
aws cloudwatch put-metric-alarm \
  --alarm-name "village-memory-high" \
  --metric-name mem_used_percent \
  --namespace Village/EC2 \
  --statistic Average \
  --period 300 \
  --threshold 85 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 1 \
  --alarm-actions arn:aws:sns:ap-northeast-2:123456789:village-alerts

```

### 6.5 애플리케이션 로그 수집 및 에러 알림

**로그 수집**

CloudWatch Agent 설정에서 애플리케이션 로그 파일을 지정하면 CloudWatch Logs로 자동 수집됩니다.

| 로그 | 파일 경로 | Log Group |
| --- | --- | --- |
| Backend 로그 | /home/ubuntu/logs/backend.log | village-backend |
| Nginx 에러 로그 | /var/log/nginx/error.log | village-nginx-error |
| AI Server 로그 | /home/ubuntu/logs/ai-server.log | village-ai-server |

**에러 로그 필터 및 알림**

CloudWatch Logs에서 특정 패턴(예: ERROR, 5xx)을 감지하면 알람을 발생시킵니다.

```bash
# 에러 로그 필터 생성
aws logs put-metric-filter \
  --log-group-name village-backend \
  --filter-name "error-filter" \
  --filter-pattern "ERROR" \
  --metric-transformations \
    metricName=ErrorCount,metricNamespace=Village/Logs,metricValue=1

# 5분간 에러 10건 초과 시 알람
aws cloudwatch put-metric-alarm \
  --alarm-name "village-error-spike" \
  --metric-name ErrorCount \
  --namespace Village/Logs \
  --statistic Sum \
  --period 300 \
  --threshold 10 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 1 \
  --alarm-actions arn:aws:sns:ap-northeast-2:123456789:village-alerts

```

### 6.6 헬스체크 모니터링

배포 시점뿐만 아니라 **운영 중에도 지속적으로** 헬스체크를 수행합니다.

**Route 53 Health Check 활용**

| 설정 | 값 | 설명 |
| --- | --- | --- |
| 엔드포인트 | https://village.example.com/api/health | Backend 헬스체크 |
| 체크 간격 | 30초 |  |
| 실패 임계값 | 3회 연속 | 3회 연속 실패 시 알람 |

지속적으로 모니터링 하고 운영 중 문제 발생시 바로 롤백을 합니다.

Prometheus/Grafana를 위한 별도 서버(월 3만원+)보다 훨씬 저렴합니다.

### 6.9 모니터링 요약

| 영역 | 수집 항목 | 알람 조건 |
| --- | --- | --- |
| 인프라 | CPU, 메모리, 디스크 | CPU > 80%, 메모리 > 85%, 디스크 > 80% |
| 애플리케이션 | 에러 로그 | 5분간 ERROR 10건 초과 |
| 가용성 | 헬스체크 | 3회 연속 실패 |
| 서버 상태 | StatusCheckFailed | 인스턴스 다운 |

---

## 7. 롤백 전략

### 7.1 배포 시점 검증

**헬스체크**

배포 후 서비스가 정상적으로 시작되었는지 확인합니다.

| 컴포넌트 | 엔드포인트 | 타임아웃 | 설정 근거 |
| --- | --- | --- | --- |
| Backend | `/api/health` | 150초 | JVM 웜업 시간(60초) + 여유분(90초) |
| AI Server | `/ai/ping` | 60초 | Python 시작 + 모델 로딩 + 여유분 |
| Frontend | `/` | 30초 | 정적 파일 서빙이라 빠름 |

**Backend 150초 설정 이유**

Spring Boot는 JVM 기반이므로 서비스 시작 후 웜업 시간이 필요합니다.

- JVM 시작: 5~10초
- Spring Context 초기화: 10~30초
- DB 커넥션 풀 생성: 5~10초
- JIT 컴파일 웜업: 10~30초
- 총 웜업 시간: 30초~1분+

여유분을 포함하여 150초(5초 × 30회 재시도)로 설정했습니다.

**스모크 테스트**

헬스체크는 "서버가 살아있는가?"만 확인합니다. 스모크테스트는 "주요 기능이 동작하는가?"를 확인합니다.

| 테스트 | 엔드포인트 | 성공 조건 | 목적 |
| --- | --- | --- | --- |
| 헬스체크 | `GET /api/health` | 200 OK | 서버 생존 확인 |
| 물품 목록 | `GET /api/items` | 200 OK + JSON | DB 연결 + 핵심 API |
| 메인 페이지 | `GET /` | 200 OK + HTML | Frontend 동작 |

### 7.2 자동 롤백

헬스체크 또는 스모크테스트 실패 시 자동으로 이전 버전으로 롤백합니다.

**롤백 트리거 조건**

- 헬스체크 타임아웃 초과
- 스모크테스트 실패 (HTTP 5xx 응답)
- 배포 스크립트 오류

**롤백 프로세스**

1. 검증 실패 감지
2. Discord 알림: "배포 실패, 롤백 시작"
3. Nginx upstream을 이전 버전(Blue)으로 전환
4. 신규 버전(Green) 프로세스 종료
5. 헬스체크 확인
6. Discord 알림: "롤백 완료"

**예상 롤백 소요 시간: 약 1분**

Blue-Green 방식이므로 이전 버전이 아직 대기 상태로 남아있어, Nginx 설정만 변경하면 즉시 롤백됩니다.

### 7.3 운영 중 롤백

배포 직후가 아니라 **운영 중에 문제가 발견되는 경우**도 있습니다. 예를 들어 배포 후 1시간 뒤에 특정 기능에서 버그가 발견되는 경우입니다.

이 경우 수동으로 롤백을 실행합니다.

```bash
# 수동 롤백 실행
ssh ubuntu@<EC2_HOST> 'bash /home/ubuntu/scripts/rollback.sh'

```

롤백 스크립트는 백업된 이전 버전(app_backup_latest.jar)을 복원합니다.

---

## 8. 시크릿 관리

### 8.1 GitHub Secrets 선택 이유

| 방법 | 장점 | 단점 | 적합성 |
| --- | --- | --- | --- |
| 코드에 하드코딩 | 간단함 | 보안 위험 | 절대 금지 |
| .env 파일 | 간단함 | Git 커밋 위험 |  주의 필요 |
| **GitHub Secrets** | 암호화, 무료 | GitHub 종속 | 선택 |
| AWS Secrets Manager | 중앙화 | 비용 발생 | MVP에 과함 |

GitHub Actions를 CI/CD 도구로 사용하므로, GitHub Secrets가 가장 자연스럽게 통합됩니다. 무료이고, MVP 단계에 적합한 보안 수준을 제공합니다.

### 8.2 시크릿 구성

**Repository Secrets**

- `EC2_HOST`: 운영 서버 IP
- `EC2_USER`: SSH 접속 사용자 (ubuntu)
- `EC2_SSH_KEY`: SSH 프라이빗 키 (PEM)
- `DISCORD_WEBHOOK`: Discord 알림 웹훅 URL
- `DB_PASSWORD`: MySQL 비밀번호

---

## 9. 알림 설정: Discord

### 9.1 Discord 선택 이유

팀이 이미 Discord로 소통하고 있어서, 배포 알림도 Discord로 통합합니다. Slack 무료 플랜은 90일 메시지 보관 제한이 있지만, Discord는 완전 무료입니다.

### 9.2 알림 종류

| 이벤트 | 알림 내용 | 발생 시점 |
| --- | --- | --- |
| 배포 시작 |  배포 시작: {버전} | CD 파이프라인 시작 |
| 배포 완료 |  배포 완료: {버전} | 헬스체크 통과 후 |
| 배포 실패 |  배포 실패: {에러} @here | 헬스체크/스모크테스트 실패 |
| 롤백 완료 | 🔄 롤백 완료 | 롤백 완료 후 |
| CPU 높음 | 🚨 CPU 80% 초과 | CloudWatch Alarm |
| 메모리 높음 | 🚨 메모리 85% 초과 | CloudWatch Alarm |
| 에러 급증 | 🚨 에러 로그 급증 | CloudWatch Logs 필터 |
| 헬스체크 실패 | 🚨 서비스 응답 없음 | Route 53 Health Check |

---

## 10. CD 파이프라인 전체 흐름

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                           CD 파이프라인 전체 흐름                                   │
├──────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│   main 브랜치 Push                                                               │
│        │                                                                         │
│        ↓                                                                         │
│   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│   │ CI 아티팩트  │ → │ Blue-Green  │ → │ 헬스체크    │ → │ 스모크테스트 │       │
│   │ 다운로드    │    │ 배포        │    │             │    │             │       │
│   └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘      │
│                                                                  │              │
│                                                     ┌────────────┴────────────┐ │
│                                                     │                         │ │
│                                                  성공 시                   실패 시│
│                                                     │                         │ │
│                                                     ↓                         ↓ │
│                                              ┌─────────────┐          ┌─────────────┐
│                                              │ Discord     │          │ 자동 롤백   │
│                                              │ 완료 알림   │          │ + 실패 알림 │
│                                              └─────────────┘          └─────────────┘
│                                                                                  │
│   [운영 중 모니터링]                                                              │
│   CloudWatch → 메트릭/로그 수집 → 임계값 초과 시 → SNS → Lambda → Discord 알림   │
│                                                                                  │
└──────────────────────────────────────────────────────────────────────────────────┘

```

### 10.1 CI 아티팩트 활용

CD에서 빌드하지 않고, **CI에서 생성한 아티팩트를 재사용**합니다.

- **빌드 일관성**: CI에서 테스트 통과한 동일 바이너리 배포
- **시간 절약**: CD에서 재빌드 시 2~3분 추가 소요
- **리스크 제거**: 재빌드 시 의존성 변화로 다른 결과 가능

---

## 11. 구현 상세

### 11.1 GitHub Actions 워크플로우

```yaml
# .github/workflows/cd.yml
name: CD - Production Deploy

on:
  workflow_run:
    workflows: ["CI - Build and Test"]
    types:
      - completed
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Download CI Artifacts
        uses: dawidd6/action-download-artifact@v3
        with:
          workflow: ci.yml
          run_id: ${{ github.event.workflow_run.id }}
          path: artifacts/

      - name: Notify Deploy Start
        run: |
          curl -H "Content-Type: application/json" \
               -X POST \
               -d '{"content": "🚀 **배포 시작**: `${{ github.sha }}`"}' \
               ${{ secrets.DISCORD_WEBHOOK }}

      - name: Setup SSH
        run: |
          mkdir -p ~/.ssh
          echo "${{ secrets.EC2_SSH_KEY }}" > ~/.ssh/deploy_key
          chmod 600 ~/.ssh/deploy_key
          ssh-keyscan -H ${{ secrets.EC2_HOST }} >> ~/.ssh/known_hosts

      - name: Transfer Artifacts
        run: |
          scp -i ~/.ssh/deploy_key -r artifacts/* \
              ${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}:/home/ubuntu/deploy/

      - name: Deploy (Blue-Green)
        run: |
          ssh -i ~/.ssh/deploy_key \
              ${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }} \
              'bash /home/ubuntu/scripts/blue_green_deploy.sh'

      - name: Health Check & Smoke Test
        run: |
          ssh -i ~/.ssh/deploy_key \
              ${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }} \
              'bash /home/ubuntu/scripts/health_check.sh'

      - name: Notify Success
        if: success()
        run: |
          curl -H "Content-Type: application/json" \
               -X POST \
               -d '{"content": " **배포 완료**"}' \
               ${{ secrets.DISCORD_WEBHOOK }}

      - name: Rollback on Failure
        if: failure()
        run: |
          ssh -i ~/.ssh/deploy_key \
              ${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }} \
              'bash /home/ubuntu/scripts/rollback.sh'

      - name: Notify Failure
        if: failure()
        run: |
          curl -H "Content-Type: application/json" \
               -X POST \
               -d '{"content": "🚨 **배포 실패 및 롤백 완료** @here"}' \
               ${{ secrets.DISCORD_WEBHOOK }}

```

### 11.2 Blue-Green 배포 스크립트

```bash
#!/bin/bash
# /home/ubuntu/scripts/blue_green_deploy.sh

set -e

echo "=========================================="
echo " Blue-Green 배포 시작: $(date)"
echo "=========================================="

DEPLOY_DIR="/home/ubuntu/deploy"
APP_DIR="/home/ubuntu"
BACKUP_DIR="/home/ubuntu/backups"
NGINX_CONF="/etc/nginx/conf.d/upstream.conf"

# 현재 활성 포트 확인 (Blue: 8080, Green: 8081)
CURRENT_PORT=$(grep -oP 'localhost:\K[0-9]+' $NGINX_CONF | head -1)
if [ "$CURRENT_PORT" == "8080" ]; then
    NEW_PORT=8081
    OLD_PORT=8080
else
    NEW_PORT=8080
    OLD_PORT=8081
fi

echo "현재 포트: $OLD_PORT → 새 포트: $NEW_PORT"

# 1. 현재 버전 백업
echo "[1/5] 현재 버전 백업 중..."
mkdir -p $BACKUP_DIR
cp $APP_DIR/app.jar $BACKUP_DIR/app_backup_latest.jar 2>/dev/null || true

# 2. Frontend 배포 (정적 파일 교체)
echo "[2/5] Frontend 배포 중..."
if [ -d "$DEPLOY_DIR/frontend" ]; then
    cp -r $DEPLOY_DIR/frontend/.next /var/www/html/
    echo "  Frontend 완료"
fi

# 3. Backend 새 버전 시작 (Green)
echo "[3/5] Backend 새 버전 시작 중 (포트: $NEW_PORT)..."
if [ -f "$DEPLOY_DIR/backend/app.jar" ]; then
    cp $DEPLOY_DIR/backend/app.jar $APP_DIR/app_new.jar
    java -jar $APP_DIR/app_new.jar --server.port=$NEW_PORT &
    NEW_PID=$!

    # 헬스체크 대기
    for i in $(seq 1 30); do
        if curl -sf http://localhost:$NEW_PORT/api/health > /dev/null 2>&1; then
            echo "  새 버전 준비 완료"
            break
        fi
        if [ $i -eq 30 ]; then
            echo "  헬스체크 실패"
            kill $NEW_PID 2>/dev/null || true
            exit 1
        fi
        sleep 5
    done
fi

# 4. Nginx 트래픽 전환
echo "[4/5] 트래픽 전환 중..."
sudo sed -i "s/localhost:$OLD_PORT/localhost:$NEW_PORT/g" $NGINX_CONF
sudo nginx -s reload
echo "  트래픽 전환 완료"

# 5. 이전 버전 종료
echo "[5/5] 이전 버전 종료 중..."
OLD_PID=$(lsof -ti:$OLD_PORT) || true
if [ -n "$OLD_PID" ]; then
    kill -TERM $OLD_PID 2>/dev/null || true
    sleep 5
fi
mv $APP_DIR/app_new.jar $APP_DIR/app.jar
rm -rf $DEPLOY_DIR/*

echo "=========================================="
echo " Blue-Green 배포 완료: $(date)"
echo "=========================================="

```

### 11.3 롤백 스크립트

```bash
#!/bin/bash
# /home/ubuntu/scripts/rollback.sh

set -e

echo "=========================================="
echo "⚠️ 롤백 시작: $(date)"
echo "=========================================="

NGINX_CONF="/etc/nginx/conf.d/upstream.conf"
BACKUP_DIR="/home/ubuntu/backups"

CURRENT_PORT=$(grep -oP 'localhost:\K[0-9]+' $NGINX_CONF | head -1)
if [ "$CURRENT_PORT" == "8080" ]; then
    ROLLBACK_PORT=8081
else
    ROLLBACK_PORT=8080
fi

# 이전 버전이 실행 중인지 확인
if curl -sf http://localhost:$ROLLBACK_PORT/api/health > /dev/null 2>&1; then
    # 즉시 트래픽 전환
    sudo sed -i "s/localhost:$CURRENT_PORT/localhost:$ROLLBACK_PORT/g" $NGINX_CONF
    sudo nginx -s reload
    echo " 즉시 롤백 완료"
else
    # 백업에서 복원
    echo "백업에서 복원 중..."
    cp $BACKUP_DIR/app_backup_latest.jar /home/ubuntu/app.jar
    sudo systemctl restart backend
    echo " 백업 롤백 완료"
fi

echo "=========================================="
echo " 롤백 완료: $(date)"
echo "=========================================="

```

---

## 12. 요약

### 핵심 결정 사항

| 결정 | 선택 | 핵심 근거 |
| --- | --- | --- |
| 배포 방식 | **Continuous Deployment** | MVP는 빠른 피드백이 핵심, 승인 대기가 오히려 리스크 |
| 환경 구성 | **dev + prod (스테이징 없음)** | dev가 사실상 staging 역할, 비용 2배 증가 방지, QA 인력 없음 |
| AI Server | **중단 배포** | 코드 변경 적음, API 1개, 새벽 배포로 영향 최소 |
| FE, BE | **무중단 배포 (Blue-Green)** | 잦은 배포, 사용자 신뢰도 유지, 메모리 여유로 비용 추가 없음 |
| 배포 전략 | **Blue-Green** | 싱글 인스턴스에서 포트만 분리하여 구현, Rolling/Canary는 오버엔지니어링 |
| 모니터링 | **CloudWatch** | 인프라 추가 없음, MVP에 적합한 복잡도, 월 3,000원 |
| 롤백 | **자동 롤백 + 수동 롤백** | 배포 시점 자동 롤백, 운영 중 수동 롤백 |

### 기대 효과

| 지표 | Before (수작업) | After (CD) |
| --- | --- | --- |
| 배포 소요 시간 | 25분 | 5분 |
| 다운타임 (FE/BE) | 3~5분/회 | 0초 |
| 배포 빈도 | 주 1회 | 일 1회 ~ ㅈ회 |
| 롤백 시간 | 5~10분 | 1분 |
| 장애 감지 | 수동 확인 | CloudWatch 자동 알림 |