# Billage 인프라 무중단 마이그레이션 아키텍처 설계서

## 1. 배경 및 목적

### 1.1 현재 아키텍처(AS-IS)의 한계

Billage는 현재 단일 EC2 인스턴스 위에서 모든 서비스가 동작하는 모놀리식 배포 구조를 채택하고 있다. 구체적으로 Systemd가 Spring Boot WAS 프로세스를 관리하고, Nginx가 리버스 프록시로 앞단에서 라우팅을 수행하며, MySQL과 Redis가 동일 인스턴스의 localhost에 설치되어 있다. 채팅 기능(WebSocket)은 단일 프로세스 메모리 기반으로 세션을 유지하고 있다.

이 구조는 다음과 같은 구조적 리스크를 내포한다.

- **단일 장애점(SPOF)**: 인스턴스 장애 = 전체 서비스 장애. WAS, DB, Cache, WebSocket 세션이 모두 하나의 장애 도메인에 묶여 있다.
- **수평 확장 불가**: 1000 QPS 목표 트래픽을 단일 인스턴스로 흡수하기 어렵고, 트래픽 급증 시 Auto Scaling이 불가능하다.
- **배포 시 다운타임**: Systemd restart 방식의 배포는 프로세스 재시작 동안 요청 유실이 발생한다.
- **WebSocket 세션 고정**: 메모리 기반 세션은 인스턴스가 2대 이상이 되는 순간 메시지 전파가 불가능하다.

### 1.2 목표 아키텍처(TO-BE)

| 계층 | AS-IS | TO-BE |
|------|-------|-------|
| **Load Balancer** | Nginx (단일 인스턴스) | ALB (Application Load Balancer) |
| **Compute** | 단일 EC2 + Systemd | ASG (Auto Scaling Group) + Docker |
| **Database** | localhost MySQL | Amazon RDS (Multi-AZ) |
| **Cache** | localhost Redis | Amazon ElastiCache for Redis |
| **WebSocket** | 프로세스 메모리 기반 | Redis Pub/Sub 기반 분산 세션 |
| **DNS** | Route53 → 단일 EIP | Route53 → ALB DNS |

### 1.3 핵심 제약 조건

| 제약 사항 | 상세 | 허용 범위 |
|-----------|------|-----------|
| **Zero Downtime** | 서비스 중단 없이 전환 완료 | HTTP 요청 유실 0건 |
| **데이터 정합성** | 마이그레이션 도중 데이터 유실 방지 | 유실 0건, RPO = 0 |
| **목표 트래픽** | k6 기반 부하 검증 | 1000 QPS sustained |

---

## 2. 핵심 기술적 의사결정 (Technical Decision Log)

### Decision #1: 데이터 계층 선행 전환 (Data First)

**문제 정의**

트래픽과 데이터를 동시에 옮기면 "Source of Truth가 2개"인 상태가 발생한다. 기존 서버의 localhost MySQL과 신규 RDS에 동시에 쓰기가 발생하면, 양방향 동기화(Double Write)가 필요해지고, 이는 충돌 해소(Conflict Resolution) 로직이 없는 현재 애플리케이션에서 데이터 정합성을 보장할 수 없다.

**해결 방안**

트래픽을 옮기기 **전에**, 기존 서버의 애플리케이션이 참조하는 DB/Redis 엔드포인트를 신규 RDS 및 ElastiCache로 먼저 전환한다.

```
[Phase 1] 기존 서버 → localhost MySQL/Redis  (현재)
[Phase 2] 기존 서버 → RDS / ElastiCache       (데이터 계층만 전환)
[Phase 3] 신규 ASG  → RDS / ElastiCache       (트래픽 전환)
```

**근거**

- Source of Truth를 항상 1개로 유지하여 Double Write 이슈를 원천 차단한다.
- Phase 2에서 문제가 발생하면 `application.yml`의 datasource URL만 localhost로 원복하면 되므로, 롤백이 단순하다.
- RDS Multi-AZ 전환 이후에는 DB 계층의 고가용성이 즉시 확보된다.

**리스크 및 완화**

| 리스크 | 영향 | 완화 방안 |
|--------|------|-----------|
| RDS 전환 후 네트워크 레이턴시 증가 | 기존 localhost(~0.1ms) → VPC 내부(~1ms) | Phase 2 이후 k6로 레이턴시 베이스라인 측정. P99 < 10ms 확인 |
| 데이터 마이그레이션 중 쓰기 충돌 | 데이터 유실 가능 | MySQL → RDS 마이그레이션 시 짧은 쓰기 중단(maintenance window) 적용 후 DMS 또는 mysqldump + replication 활용 |

---

### Decision #2: Nginx 브릿지 전략 (The Nginx Bridge Strategy)

**문제 정의**

DNS(Route53) 레코드를 직접 변경하여 트래픽을 전환하면, DNS 캐싱(TTL)으로 인해 전환 시점을 정밀하게 제어할 수 없다. 클라이언트/ISP/중간 리졸버의 캐시 TTL이 제각각이므로, 문제 발생 시 롤백에 수십 분~수 시간이 소요될 수 있다.

**해결 방안**

DNS를 변경하지 않고, 기존 Nginx의 `proxy_pass` 대상을 새 ALB의 DNS 주소로 변경한다. Nginx가 "임시 게이트웨이" 역할을 수행하며, 트래픽 제어권을 Nginx Config 레벨에서 확보한다.

```nginx
# AS-IS: 기존 서버의 Nginx 설정
upstream billage_backend {
    server 127.0.0.1:8080;  # localhost WAS
}

# TO-BE (Phase 3): Nginx → ALB로 브릿지
upstream billage_backend {
    server billage-alb-xxxxxx.ap-northeast-2.elb.amazonaws.com:443;
}
```

```bash
# 적용: 무중단 Config Reload
sudo nginx -t && sudo nginx -s reload

# 롤백: 즉시 원복 (< 1초)
sudo nginx -t && sudo nginx -s reload  # upstream을 127.0.0.1로 되돌린 후
```

**근거**

- `nginx -s reload`는 기존 Worker Process를 graceful하게 종료하므로 진행 중인 요청이 유실되지 않는다.
- 롤백 소요 시간이 **1초 이내**로, DNS TTL 기반 롤백(수십 분)과 비교하여 압도적으로 빠르다.
- DNS 변경은 모든 검증이 완료된 **최종 단계에서만** 수행하여 리스크를 최소화한다.

**Architecture Diagram (Phase 3)**

```
Client → Route53 → 기존 서버 EIP → Nginx (Bridge) → ALB → ASG (신규 인스턴스들)
                                                       ↘
                                                   RDS / ElastiCache
```

---

### Decision #3: 가중치 기반 Canary 트래픽 전환

**문제 정의**

트래픽을 0%에서 100%로 한 번에 전환하면(Big Bang), 신규 환경의 미발견 이슈가 전체 사용자에게 즉시 영향을 미친다. 점진적 전환이 필요하지만, Nginx 단독으로는 가중치 기반 라우팅의 정밀도와 헬스체크 연동이 부족하다.

**해결 방안**

ALB 리스너 규칙의 **Weighted Target Group** 기능을 활용하여, 기존 서버 타겟 그룹과 신규 ASG 타겟 그룹 간의 트래픽 비율을 단계적으로 조절한다.

```
[Step 1]  기존 서버 TG: 100% | 신규 ASG TG:   0%   ← 초기 상태
[Step 2]  기존 서버 TG:  90% | 신규 ASG TG:  10%   ← 카나리 시작
[Step 3]  기존 서버 TG:  70% | 신규 ASG TG:  30%   ← 관찰 (30분)
[Step 4]  기존 서버 TG:  50% | 신규 ASG TG:  50%   ← 관찰 (30분)
[Step 5]  기존 서버 TG:   0% | 신규 ASG TG: 100%   ← 완전 전환
```

각 단계 전환 시 **k6로 1000 QPS 부하를 인가**하면서 아래 지표를 모니터링한다.

| 지표 | 임계값 (Abort Threshold) | 모니터링 도구 |
|------|--------------------------|---------------|
| HTTP 5xx Rate | > 1% | ALB CloudWatch + Grafana |
| P99 Latency | > 500ms | Prometheus + Grafana |
| Error Log Spike | 평소 대비 3x 이상 | Loki + Grafana Alert |
| ASG Instance Health | Unhealthy > 0 | ALB Target Group Health Check |

**근거**

- ALB의 가중치 변경은 API 호출 즉시 반영되므로, 이상 감지 시 **수 초 내 롤백**이 가능하다.
- 각 단계에서 30분간 관찰함으로써, 지연 발현(Delayed Manifestation) 이슈도 포착할 수 있다.
- k6 부하 테스트와 병행하여 실제 트래픽 + 인위적 부하 조건에서의 안정성을 동시에 검증한다.

---

### Decision #4: WebSocket / 채팅 마이그레이션

**문제 정의**

현재 WebSocket 세션은 단일 프로세스의 메모리에 저장되어 있다. ASG 환경(다중 인스턴스)에서는 사용자 A가 인스턴스 1에, 사용자 B가 인스턴스 2에 연결되면 메시지가 전파되지 않는다. 또한 트래픽 전환 과정에서 기존 WebSocket 연결을 강제 종료하면 메시지 유실이 발생한다.

**해결 방안**

**(A) Redis Pub/Sub 브릿지 도입**

모든 WAS 인스턴스가 ElastiCache Redis의 Pub/Sub 채널을 구독하여, 어떤 인스턴스에서 발생한 메시지든 전체 인스턴스로 전파되도록 한다.

```
[인스턴스 1] ──publish──→ [Redis Pub/Sub Channel: chat:{roomId}] ──subscribe──→ [인스턴스 2]
[인스턴스 2] ──publish──→ [Redis Pub/Sub Channel: chat:{roomId}] ──subscribe──→ [인스턴스 1]
```

Spring Boot에서의 구현 예시:

```java
// Redis Pub/Sub 설정
@Configuration
public class RedisPubSubConfig {
    @Bean
    public RedisMessageListenerContainer container(
            RedisConnectionFactory factory,
            MessageListenerAdapter adapter) {
        RedisMessageListenerContainer container = new RedisMessageListenerContainer();
        container.setConnectionFactory(factory);
        container.addMessageListener(adapter, new PatternTopic("chat:*"));
        return container;
    }
}

// WebSocket 메시지 핸들러에서 Redis로 발행
@Override
public void handleTextMessage(WebSocketSession session, TextMessage message) {
    ChatMessage chatMsg = parseMessage(message);
    // 로컬 세션 전파 대신 Redis Pub/Sub으로 발행
    redisTemplate.convertAndSend("chat:" + chatMsg.getRoomId(), chatMsg);
}
```

**(B) 소켓 이관 전략: Graceful Drain**

기존 연결을 강제로 끊지 않고, 클라이언트의 재연결 메커니즘에 의존하여 자연스럽게 신규 인스턴스로 이동시킨다.

```
[전환 전]
  Client ──WebSocket──→ 기존 서버 (메모리 기반)

[전환 중]
  기존 연결: Client ──WebSocket──→ 기존 서버 (유지, 자연 종료 대기)
  신규 연결: Client ──WebSocket──→ ALB ──→ ASG 인스턴스 (Redis Pub/Sub 기반)

[전환 후]
  모든 연결: Client ──WebSocket──→ ALB ──→ ASG 인스턴스 (Redis Pub/Sub 기반)
```

구체적인 전환 절차:

1. **사전 배포**: 기존 서버에도 Redis Pub/Sub 로직을 배포한다. 이 시점부터 기존 서버와 신규 서버 모두 동일한 Redis 채널을 구독하므로, 어디에 연결되어 있든 메시지가 전파된다.
2. **신규 연결 유도**: ALB의 WebSocket 경로(`/ws/**`)를 신규 ASG 타겟 그룹으로 라우팅한다.
3. **기존 연결 자연 종료 대기**: 기존 서버의 WebSocket idle timeout(예: 30분)이 만료되면 클라이언트가 재연결을 시도하고, 이때 ALB를 통해 신규 인스턴스로 연결된다.

**(C) 메시지 유실 방지 (Risk Management)**

전환 순간의 짧은 다운타임(재연결 과정)에서 메시지 유실이 발생할 수 있다. 이를 완화하기 위한 방안:

| 방안 | 설명 |
|------|------|
| **Redis Message Buffer** | 각 채팅방의 최근 N개 메시지를 Redis List에 별도 저장. 클라이언트 재연결 시 마지막 수신 메시지 ID 이후의 메시지를 fetch하여 갭을 메운다. |
| **클라이언트 재연결 로직** | Exponential Backoff 기반 자동 재연결. 재연결 성공 시 `GET /api/chat/{roomId}/messages?after={lastMessageId}`로 누락 메시지를 보충한다. |
| **전환 중 메시지 Persist** | 모든 채팅 메시지를 Redis Pub/Sub과 동시에 DB(MySQL)에 persist. WebSocket 전파 실패 시에도 데이터는 보존된다. |

**수용한 리스크**: 재연결 과정(수 초)에서 실시간 푸시가 일시 지연될 수 있으나, 메시지 자체는 DB에 persist되고 클라이언트 재연결 시 fetch되므로 **메시지 유실은 0건**을 목표로 한다. 사용자 경험 관점에서 "메시지가 늦게 도착"할 수는 있으나 "메시지가 사라지지는 않는다."

---

## 3. 단계별 마이그레이션 시나리오 (Step-by-Step)

### Phase 0: 준비 (D-7 ~ D-3)

| # | 작업 | 담당 | 완료 조건 |
|---|------|------|-----------|
| 0-1 | AWS 리소스 프로비저닝 (Terraform) | Cloud | RDS, ElastiCache, ALB, ASG, ECR 생성 완료 |
| 0-2 | Docker 이미지 빌드 및 ECR 푸시 | Backend | `docker run` 후 헬스체크(`/actuator/health`) 정상 응답 |
| 0-3 | ASG Launch Template 설정 | Cloud | 인스턴스 부팅 시 ECR에서 이미지 pull + 컨테이너 자동 시작 |
| 0-4 | Redis Pub/Sub 로직 개발 및 기존 서버 배포 | Backend | 기존 서버에서 Redis Pub/Sub 채널 구독/발행 정상 동작 확인 |
| 0-5 | 클라이언트 WebSocket 재연결 로직 검증 | Frontend | 서버 강제 종료 → 재연결 → 누락 메시지 fetch 성공 확인 |
| 0-6 | k6 부하 테스트 스크립트 작성 | Backend | HTTP + WebSocket 시나리오 포함, 1000 QPS 생성 가능 확인 |
| 0-7 | Grafana 대시보드 및 Alert 구성 | Cloud | ALB 5xx, P99 Latency, ASG Health 알림 동작 확인 |

### Phase 1: 데이터 계층 전환 (D-2)

```
실행 전: 기존 서버 → localhost MySQL + localhost Redis
실행 후: 기존 서버 → RDS + ElastiCache
```

| # | 작업 | 상세 |
|---|------|------|
| 1-1 | **DB 마이그레이션** | `mysqldump --single-transaction --master-data=2`로 전체 덤프 → RDS로 import. 이후 binlog replication 설정으로 실시간 동기화 시작. |
| 1-2 | **동기화 검증** | `SHOW SLAVE STATUS`에서 `Seconds_Behind_Master = 0` 확인. 주요 테이블 row count 비교. |
| 1-3 | **Redis 데이터 마이그레이션** | Redis 세션/캐시 데이터는 휘발성이므로, 애플리케이션 레벨에서 cache-miss 시 DB 조회 후 재적재되도록 설계. 별도 마이그레이션 불필요. |
| 1-4 | **Cutover (쓰기 전환)** | 짧은 maintenance window(~30초) 동안: ① 기존 서버 WAS 쓰기 일시 중단 (readOnly mode) ② Replication lag = 0 확인 ③ `application.yml`의 datasource를 RDS 엔드포인트로 변경 ④ WAS 재시작 ⑤ 쓰기 재개 |
| 1-5 | **검증** | k6로 기존 서버에 500 QPS 부하 인가. 에러율 0%, P99 Latency < 10ms 확인. |

**롤백 트리거**: P99 Latency > 50ms 또는 5xx Rate > 0.5%  
**롤백 방법**: `application.yml`을 localhost로 원복 후 WAS 재시작 (~30초)

### Phase 2: Nginx 브릿지 연결 (D-1)

```
실행 전: Client → Nginx → localhost:8080 (WAS)
실행 후: Client → Nginx → ALB → ASG + 기존 서버 TG
```

| # | 작업 | 상세 |
|---|------|------|
| 2-1 | **ALB 타겟 그룹 구성** | TG-Legacy: 기존 서버를 **포트 8080(WAS 직접)**으로 등록 (weight: 100). TG-New: ASG 인스턴스를 포트 8080으로 등록 (weight: 0). ⚠️ Nginx 포트(80)가 아닌 WAS 포트로 등록해야 Nginx→ALB→Nginx 순환 참조(Loop)를 방지할 수 있다. |
| 2-2 | **보안 그룹 인바운드 추가** | 기존 EC2 보안 그룹에 `TCP 8080 / Source: ALB 보안 그룹` 인바운드 규칙을 추가한다. 이 설정이 누락되면 ALB 헬스체크 실패 → 502 에러가 발생한다. |
| 2-3 | **ALB 헬스체크 확인** | 양쪽 TG 모두 `/actuator/health`에 200 응답 확인. |
| 2-4 | **Nginx upstream 변경** | `proxy_pass`를 ALB DNS로 변경. `nginx -t && nginx -s reload` 실행. |
| 2-5 | **E2E 검증** | 브라우저에서 전체 사용자 플로우(회원가입 → 로그인 → 대여 등록 → 채팅) 수동 테스트. |
| 2-6 | **부하 검증** | k6로 1000 QPS 인가. 기존 서버 TG 100%인 상태에서 Nginx → ALB 경유 시 추가 레이턴시 측정. |

**롤백 트리거**: E2E 테스트 실패 또는 레이턴시 20ms 이상 증가  
**롤백 방법**: Nginx upstream을 `127.0.0.1:8080`으로 원복 후 reload (~1초)

### Phase 3: 가중치 기반 트래픽 전환 (D-Day)

| # | 가중치 (Legacy:New) | 지속 시간 | 검증 항목 |
|---|---------------------|-----------|-----------|
| 3-1 | 90:10 | 30분 | 5xx < 1%, P99 < 500ms, 에러 로그 스파이크 없음 |
| 3-2 | 70:30 | 30분 | 동일 기준 + ASG CPU < 70% |
| 3-3 | 50:50 | 30분 | 동일 기준 + WebSocket 메시지 전파 정상 확인 |
| 3-4 | 0:100 | 1시간 | 전체 지표 안정화 확인 |

각 단계 전환 시 실행하는 명령:

```bash
# AWS CLI로 ALB 가중치 변경 (예: 90:10 → 70:30)
aws elbv2 modify-rule \
  --rule-arn $RULE_ARN \
  --actions '[
    {
      "Type": "forward",
      "ForwardConfig": {
        "TargetGroups": [
          {"TargetGroupArn": "'$TG_LEGACY_ARN'", "Weight": 70},
          {"TargetGroupArn": "'$TG_NEW_ARN'", "Weight": 30}
        ]
      }
    }
  ]'
```

**롤백 트리거**: 임계값 초과 시 즉시 이전 가중치로 원복  
**롤백 방법**: 동일 CLI 명령으로 가중치 역전환 (~5초)

### Phase 4: DNS 최종 전환 및 정리 (D+1 ~ D+3)

| # | 작업 | 상세 |
|---|------|------|
| 4-1 | **Route53 레코드 변경** | A Record(Alias)를 기존 EIP에서 ALB DNS로 변경. TTL을 사전에 60초로 낮춰 놓는다. |
| 4-2 | **Nginx 브릿지 제거** | DNS 전파 완료(~24시간) 후 기존 Nginx 인스턴스를 라우팅에서 제거. |
| 4-3 | **기존 서버 ALB TG 등록 해제** | TG-Legacy에서 기존 서버 인스턴스 제거. |
| 4-4 | **기존 서버 종료** | 1주간 standby 유지 후 종료. AMI 백업 보관(30일). |
| 4-5 | **비용 정리** | 미사용 EIP 해제, 기존 EBS 스냅샷 정리. |

---

## 4. 리허설 및 검증 계획 (Dev Server)

### 4.1 k6 부하 테스트 시나리오

모든 부하 테스트는 **Dev 환경에서 리허설 후 Production에 적용**한다.

**HTTP 부하 테스트 스크립트 (k6)**

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  scenarios: {
    canary_load: {
      executor: 'constant-arrival-rate',
      rate: 1000,            // 1000 QPS
      timeUnit: '1s',
      duration: '30m',
      preAllocatedVUs: 200,
      maxVUs: 500,
    },
  },
  thresholds: {
    http_req_failed: ['rate<0.01'],       // 에러율 < 1%
    http_req_duration: ['p(99)<500'],     // P99 < 500ms
  },
};

export default function () {
  const res = http.get('https://billages.com/api/health');
  check(res, {
    'status is 200': (r) => r.status === 200,
  });
}
```

**WebSocket 부하 테스트 스크립트 (k6)**

```javascript
import ws from 'k6/ws';
import { check } from 'k6';

export const options = {
  scenarios: {
    websocket_test: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '2m', target: 500 },   // 500 동시 연결까지 증가
        { duration: '10m', target: 500 },   // 유지
        { duration: '2m', target: 0 },      // 종료
      ],
    },
  },
};

export default function () {
  const url = 'wss://billages.com/ws/chat';
  const res = ws.connect(url, {}, function (socket) {
    socket.on('open', () => {
      socket.send(JSON.stringify({
        type: 'JOIN',
        roomId: `room-${__VU}`,
      }));
    });
    socket.on('message', (data) => {
      check(data, {
        'message received': (d) => d.length > 0,
      });
    });
    socket.setTimeout(() => socket.close(), 60000);
  });
  check(res, { 'ws status is 101': (r) => r && r.status === 101 });
}
```

### 4.2 WebSocket 재연결 테스트

| 테스트 케이스 | 절차 | 기대 결과 |
|--------------|------|-----------|
| **서버 강제 종료** | 채팅 중 WAS 프로세스 kill | 클라이언트 5초 이내 재연결, 누락 메시지 fetch 성공 |
| **ALB 가중치 전환** | 채팅 중 가중치 100→0 전환 | 기존 연결 유지, 신규 연결만 새 TG로 이동 |
| **인스턴스 교체** | ASG에서 인스턴스 1대 terminate | 재연결 후 메시지 정상 수신, Redis Pub/Sub 경유 전파 확인 |
| **네트워크 단절** | 클라이언트 네트워크 30초 끊김 | 재연결 후 `lastMessageId` 기반 갭 메시지 fetch 성공 |

### 4.3 Dev 환경 리허설 체크리스트

Phase 0~4 전체 절차를 Dev 환경에서 최소 **2회 리허설**한다. 리허설 시 아래 항목을 기록한다.

| 항목 | 기록 내용 |
|------|-----------|
| 각 Phase 소요 시간 | 예: Phase 1 Cutover = 28초 |
| 발생한 이슈 | 예: RDS Security Group 인바운드 누락 |
| 롤백 테스트 결과 | 예: Nginx 원복 1.2초, ALB 가중치 원복 4초 |
| k6 부하 테스트 결과 | P50/P95/P99 레이턴시, 에러율, 처리량 |

---

## 5. 롤백 계획 (Rollback Plan)

### 5.1 Phase별 롤백 매트릭스

| Phase | 트리거 조건 | 롤백 행동 | 소요 시간 | 데이터 영향 |
|-------|------------|-----------|-----------|-------------|
| **Phase 1** (Data) | RDS 연결 실패, P99 > 50ms | `application.yml` → localhost, WAS 재시작 | ~30초 | RDS 데이터는 보존, localhost DB를 다시 primary로 사용 |
| **Phase 2** (Bridge) | Nginx→ALB 경유 시 에러 발생 | Nginx upstream → `127.0.0.1:8080`, reload | ~1초 | 없음 |
| **Phase 3** (Canary) | 5xx > 1% 또는 P99 > 500ms | ALB 가중치를 이전 단계로 원복 | ~5초 | 없음 (Source of Truth = RDS 단일) |
| **Phase 4** (DNS) | ALB 접근 불가 | Route53 레코드를 기존 EIP로 원복 (TTL 60초) | ~60초 | 없음 (기존 서버 standby 유지) |

### 5.2 전체 롤백 (Worst Case)

만약 신규 환경 전체에 치명적 이슈가 발생하여 전면 원복이 필요한 경우:

```
1. ALB 가중치를 Legacy:100, New:0으로 변경          (~5초)
2. Nginx upstream을 127.0.0.1:8080으로 원복          (~1초)
3. application.yml을 localhost DB/Redis로 원복        (~30초, WAS 재시작 필요)
4. Route53을 기존 EIP로 원복 (Phase 4 이후인 경우)    (~60초 + TTL 전파)
```

총 소요 시간: **Phase 3까지 진행한 상태에서 약 2분 이내 전면 원복 가능.**

### 5.3 롤백 판단 기준

| 지표 | 정상 범위 | 경고 (Watch) | 위험 (Rollback) |
|------|-----------|-------------|-----------------|
| HTTP 5xx Rate | < 0.1% | 0.1% ~ 1% | > 1% |
| P99 Latency | < 200ms | 200ms ~ 500ms | > 500ms |
| ASG Unhealthy Instances | 0 | 1 | ≥ 2 |
| WebSocket 재연결 실패율 | < 1% | 1% ~ 5% | > 5% |
| Error Log Rate | baseline | 2x baseline | 3x baseline |

**경고(Watch)** 단계에서는 15분간 추가 관찰 후 판단하고, **위험(Rollback)** 단계에서는 즉시 롤백을 실행한다.

---

## Appendix: 마이그레이션 타임라인 요약

```
D-7 ~ D-3  ┃ Phase 0: 인프라 프로비저닝 + 코드 준비 + 리허설
           ┃
D-2        ┃ Phase 1: 데이터 계층 전환 (localhost → RDS/ElastiCache)
           ┃          └─ 검증: k6 500 QPS, 레이턴시 베이스라인
           ┃
D-1        ┃ Phase 2: Nginx 브릿지 연결 (Nginx → ALB)
           ┃          └─ 검증: E2E 테스트, k6 1000 QPS
           ┃
D-Day      ┃ Phase 3: Canary 트래픽 전환 (10% → 30% → 50% → 100%)
           ┃          └─ 검증: 각 단계 30분 관찰, k6 병행
           ┃
D+1 ~ D+3  ┃ Phase 4: DNS 전환 + Nginx 브릿지 제거 + 정리
           ┃
D+7        ┃ 기존 서버 최종 종료 (AMI 백업 보관)
```

---

> **Note**: 본 문서는 Living Document로서, 리허설 결과와 팀 리뷰를 반영하여 지속적으로 업데이트한다. 각 Phase 실행 전 반드시 최신 버전을 확인할 것.