# Kubeadm 오케스트레이션 설계

---

## 1. Kubernetes 도입

### 1.1 4단계 Docker Compose의 한계

4단계 Docker Compose 아키텍처는 MAU 30만명(피크 동접 18,000명)까지 성공적으로 서비스를 운영했습니다. 그러나 서비스가 수도권을 넘어 전국으로 확장되면서 다음과 같은 운영상의 한계에 직면했습니다.ss

| 문제 영역 | 4단계 한계 | 영향 |
| --- | --- | --- |
| **스케일링 속도** | 수동 인스턴스 추가 → 20~30분 소요 | 피크 트래픽 대응 지연, 사용자 이탈 |
| **리소스 효율성** | 서비스별 EC2 인스턴스 고정 할당 | 유휴 리소스 발생, 비용 낭비 |
| **배포 복잡도** | 6개 서비스 × 2~3대 = 최대 18대 개별 관리 | 배포 시간 증가, 휴먼 에러 가능성 |
| **장애 복구** | 수동 인스턴스 재시작 → 5~10분 | 서비스 가용성 저하 |
| **서비스 디스커버리** | Nginx 설정 수동 변경 | 동적 스케일링 제한 |

### 1.2 트래픽 산정: MAU 100만명 기준

당근마켓의 성장 패턴(2018년 기준 +3년)을 벤치마킹하여 목표 트래픽을 산정했습니다.

| 지표 | 산정 근거 | 예상 값 |
| --- | --- | --- |
| MAU | 당근마켓 +3년 기준 (2018년) | 1,000,000명 |
| DAU | MAU의 20% (필요 시 사용하는 서비스 특성) | 200,000명 |
| 피크 동시접속 | DAU의 30% (점심/퇴근 시간대 집중) | 60,000명 |
| 스파이크 | 피크의 2배 (이벤트, 바이럴 시) | ~120,000명 |

**요청량 산정 (RPS)**

동시접속 60,000명 기준:

- 평균 체류 시간: 5분
- 분당 요청 수: 3회 (페이지 이동, API 호출)
- **초당 요청(RPS): 60,000 × 3 / 60 = 3,000 RPS**

스파이크 시 (동시접속 120,000명):

- **초당 요청(RPS): 120,000 × 3 / 60 = 6,000 RPS**

### 1.3 4단계 대비 트래픽 증가

| 지표 | 4단계 (Docker) | 5단계 (Kubeadm) |
| --- | --- | --- |
| MAU | 30만명 | 100만명 |
| DAU | 6만명 | 20만명 |
| 피크 동접 | 18,000명 | 60,000명 |
| 피크 RPS | 900 RPS | 3,000 RPS |
| 스파이크 RPS | 1,800 RPS | 6,000 RPS |

### 1.4 성능 목표

| 항목 | 목표 | 근거 |
| --- | --- | --- |
| 응답시간 (p95) | < 300ms | 사용자 체감 성능 향상 |
| 가용성 | 99.9% | 월 ~43분 다운타임 허용 |
| 피크 RPS | 3,000 | 동접 60,000명 기준 |
| 스파이크 RPS | 6,000 | 동접 120,000명 기준 |

---

## 2. Kubeadm 도입 이유 및 기대 효과

### 2.1 왜 Kubeadm인가? (vs EKS/GKE)

- 파드 단위 스케줄링
- 클러스터 네트워킹
- 지능형 스케줄링
- 벤더 종속성을 낮춤 - 표준화된 배포 파이프라인 구축

| 비교 항목 | Kubeadm (Self-managed) | EKS (AWS Managed) |
| --- | --- | --- |
| **컨트롤 플레인 비용** | EC2 비용만 (월 ~10만원) | 클러스터당 월 $73 (~10만원) + EC2 |
| **커스터마이징** | 완전한 제어 (CNI, 스토리지, 인증) | AWS 정책 내 제한적 |
| **학습 가치** | Kubernetes 내부 구조 이해 | 추상화된 관리 |
| **운영 부담** | 높음 (컨트롤 플레인 관리 필요) | 낮음 (AWS가 관리) |
| **장애 복구** | 수동 대응 필요 | 자동 복구 |

**Kubeadm 선택 이유:**

1. **비용 효율성**: EKS 대비 컨트롤 플레인 비용 절감
    - EKS: 클러스터당 월 $73 고정 비용
    - Kubeadm: 마스터 노드 EC2 비용만 (t3.medium 월 ~5.5만원)
2. **기술 역량 축적**: 팀 내 Kubernetes 운영 경험 축적
    - Cloud 인프라 담당의 집중 학습 및 운영
    - 향후 EKS 전환 시에도 내부 이해도 기반 최적화 가능
3. **커스터마이징 자유도**: 서비스 특성에 맞는 세밀한 설정
    - CNI, Ingress Controller, 모니터링 스택 자유 선택
    - 비용 최적화를 위한 노드 구성 유연성
4. **단계적 전환 전략**: Kubeadm → EKS 마이그레이션 용이
    - Kubernetes 표준 준수로 향후 EKS 전환 시 워크로드 호환
5. 벤더 종속성 :
    1. 종속되지 않는 쿠버아담 

### 2.2 Kubeadm 도입으로 해결되는 문제

| 4단계 문제 | Kubeadm 솔루션 | 기대 효과 |
| --- | --- | --- |
| 수동 스케일링 (20~30분) | HPA 자동 스케일링 | **2~3분 내 Pod 확장** |
| 고정 리소스 할당 | Pod 단위 동적 배치 | **리소스 효율 40% 향상** |
| 개별 서버 관리 (18대) | 선언적 배포 (kubectl apply) | **배포 복잡도 80% 감소** |
| 수동 장애 복구 (5~10분) | Self-healing (자동 재시작) | **MTTR 1분 이내** |
| 수동 서비스 디스커버리 | Kubernetes Service/DNS | **동적 엔드포인트 관리** |

### 2.3 기대 효과 정량화

배포 시간 단축 , 스케일링 시간 단축

- 하자있게 Instance Refresh 스케일링 4대 컨테이너 교체하는게 아니라서

| 지표 | 4단계 (Docker) | 5단계 (Kubeadm) | 개선율 |
| --- | --- | --- | --- |
| 스케일링 시간 | 20~30분 | 2~3분 | **90% 단축** |
| 배포 시간 | 15분/서비스 | 3분/전체 | **80% 단축** |
| 장애 복구 시간 (MTTR) | 5~10분 | < 1분 | **90% 단축** |
| 리소스 활용률 | 50~60% | 70~80% | **30% 향상** |
| 인프라 비용 (월) | 약 150만원 | 약 120만원 | **20% 절감** |

---

## 3. 클러스터 아키텍처 설계

### 3.1 빌리지 서비스 구조

```
[빌리지 서비스 구조]
├── Web Server (Next.js)
│   └── 프론트엔드 SSR/CSR, 정적 자산 서빙
│
├── Main Server (Spring Boot)
│   └── 물품 CRUD, 그룹 관리, 인증
│
├── Chat Server (Node.js)
│   └── WebSocket 1:1 채팅
│
├── Notification Server (Spring Boot)
│   └── 푸시 알림, 키워드 알림
│
├── Search Server (Spring Boot + Elasticsearch)
│   └── 물품 검색
│
├── AI Server (FastAPI)
│   ├── 비슷한 물품 추천 (상세 페이지)
│   ├── 개인화 맞춤 물품 리스트
│   ├── 이미지 분석 → 게시글 자동 작성
│   └── 금액 추천
│   └── (모델 추론은 RunPod 호출)
│
└── MySQL → RDS 외부화 (클러스터 외부)

총 6개 서비스 (DB 제외)

```

### 3.2 노드 구성

### 마스터 노드 (Control Plane)

- 단일 마스터 vs  멀티 마스터
- 단일 마스터
- 쿠버네티스 데이터 저장소 etcd의 분산합이ㅡ 알고리즘을 사용합니다..
- 분산합의 알고리즘?
    - 분산 시스템에서 합의를 이루어 리더를 선출해내는 알고리즘입니다.

| 항목 | 스펙 | 근거 |
| --- | --- | --- |
| 수량 | 3대 | 고가용성 (etcd quorum 유지) |
| 인스턴스 타입 | t3.medium (2 vCPU, 4GB RAM) | API Server, etcd 워크로드 |
| 디스크 | gp3 50GB | etcd 데이터 저장 |
| 가용영역 | ap-northeast-2a, 2b, 2c 분산 | AZ 장애 대비 |

**마스터 노드 3대 구성 이유:**

- etcd는 Raft 합의 알고리즘 사용 → 과반수(quorum) 필요
- 3대 구성 시 1대 장애에도 클러스터 정상 운영 가능  - 단일 마스터 노드의
- 5대 구성은 99.9% slo 기준으로 오버스펙으로 판단함.

### 워커 노드 (Data Plane)

| 노드 그룹 | 수량 | 인스턴스 타입 | 용도 | 근거 |
| --- | --- | --- | --- | --- |
| **general** | 3대 | t3.xlarge (4 vCPU, 16GB) | Web, Main, Notification, Search | API 서버 워크로드 |
| **realtime** | 2대 | t3.large (2 vCPU, 8GB) | Chat Server | WebSocket 연결 유지 특성 |
| **ai** | 2대 | t3.large (2 vCPU, 8GB) | AI Server | RunPod 호출 대기 (CPU 경량) |

**노드 그룹 분리 이유:**

1. **general 그룹**: 일반 API 서버들은 유사한 리소스 패턴
2. **realtime 그룹**: WebSocket 연결은 메모리 기반으로 별도 관리 필요
3. **ai 그룹**: 모델 추론은 RunPod에서 처리, 로컬은 중개 역할

### 워커 노드 스펙 산정

**general 그룹 (3대 × t3.xlarge)**

| 서비스 | Pod 수 | CPU 요청 | 메모리 요청 | 합계 |
| --- | --- | --- | --- | --- |
| Web Server | 3 | 500m × 3 | 1Gi × 3 | 1.5 CPU, 3Gi |
| Main Server | 4 | 1000m × 4 | 2Gi × 4 | 4 CPU, 8Gi |
| Notification | 2 | 500m × 2 | 1Gi × 2 | 1 CPU, 2Gi |
| Search | 2 | 500m × 2 | 1Gi × 2 | 1 CPU, 2Gi |
| **합계** | 11 | 7.5 CPU | 15Gi | - |
- 3대 × 4 vCPU = 12 vCPU (여유율 37%)
- 3대 × 16GB = 48GB (여유율 68%)

**realtime 그룹 (2대 × t3.large)**

| 서비스 | Pod 수 | CPU 요청 | 메모리 요청 | 합계 |
| --- | --- | --- | --- | --- |
| Chat Server | 3 | 500m × 3 | 2Gi × 3 | 1.5 CPU, 6Gi |
- 2대 × 2 vCPU = 4 vCPU (여유율 62%)
- 2대 × 8GB = 16GB (여유율 62%)

**ai 그룹 (2대 × t3.large)**

| 서비스 | Pod 수 | CPU 요청 | 메모리 요청 | 합계 |
| --- | --- | --- | --- | --- |
| AI Server | 2 | 500m × 2 | 1Gi × 2 | 1 CPU, 2Gi |
- 2대 × 2 vCPU = 4 vCPU (여유율 75%)
- 2대 × 8GB = 16GB (여유율 87%)

### 3.3 네트워크 설정

### CNI 비교 분석

#### CNI(Container Network Interface)란?

Kubernetes에서 Pod 간 네트워크 통신을 담당하는 플러그인입니다. CNI 선택은 클러스터의 **보안**, **성능**, **운영 복잡도**에 직접적인 영향을 미칩니다.

#### 후보 CNI 상세 비교

| 비교 항목 | **Cilium** | **Flannel** | **Calico** |
| --- | --- | --- | --- |
| **핵심 철학** | eBPF 기반 차세대 네트워킹 | 단순함, 최소 기능 | 엔터프라이즈급 네트워크 제어 |
| **네트워크 방식** | eBPF (커널 레벨 직접 실행) | VXLAN 오버레이 | BGP 기반 L3 라우팅 |
| **Network Policy** |  L3-L7 지원 | 미지원 | L3-L4 지원 |
| **성능** | 최상 (iptables 우회) | 중간 | 상 (오버레이 없음) |
| **트래픽 암호화** | WireGuard 내장 | 미지원 | WireGuard 지원 |
| **관찰성(Observability)** | Hubble 내장 | 없음 | 별도 구성 필요 |
| **서비스 메시** | 내장 (Istio 대체 가능) | 없음 | 없음 |
| **멀티 클러스터** | Cluster Mesh | 미지원 | 별도 구성 |
| **커널 요구사항** | Linux 5.4+ 필요 | 제약 없음 | 제약 없음 |
| **학습 곡선** | 높음 | 낮음 | 중간 |
| **레퍼런스** | 급성장 중 | 많음 (초보자용) | 가장 많음 (프로덕션) |

#### 각 CNI 상세 분석

**Cilium**

- **강점**: iptables/kube-proxy를 우회하여 커널 레벨에서 네트워크 로직 직접 실행 → 고성능
- **기능**: L7 네트워크 정책, Hubble 실시간 트래픽 관찰, 서비스 메시 내장
- **약점**: Linux 커널 5.4+ 필수, 운영 복잡도 높음, 문제 발생 시 디버깅 어려움

**Flannel**

- **강점**: 설치 직후 별도 설정 없이 Pod 간 통신 가능, 가장 단순하고 가벼움
- **용도**: "Pod 간 통신만 되면 된다"는 단순한 환경에 적합
- **약점**: Network Policy 미지원, 트래픽 암호화 없음, 프로덕션 부적합

**Calico**

- **강점**: 순수 L3 라우팅(BGP)으로 오버레이 캡슐화 없이 효율적 네트워크 경로 제공
- **동작**: 각 노드가 BGP 라우터처럼 동작하여 자신의 Pod IP 대역을 다른 노드에 광고
- **약점**: 네트워크에 대한 이해 필요, 초기 설정 복잡도 있음

---

### Calico 선택 이유

**빌리지 서비스는 Calico를 선택합니다.**

#### 선택 근거

| 요구사항 | Calico의 충족 방식 |
| --- | --- |
| **1. Network Policy 필수** | 서비스 간 통신 제어 가능 (AI Server → RunPod만 외부 허용, Chat → Main만 내부 허용) |
| **2. 검증된 안정성** | 가장 널리 사용되는 프로덕션 CNI] |
| **3. 성능** | BGP 기반 라우팅으로 오버레이 오버헤드 최소화 |
| **4. 적절한 학습 곡선** | Cilium보다 단순하면서도 Flannel보다 기능 충분 |
| **5. 커널 호환성** | AWS EC2 기본 커널에서 바로 사용 가능 (Cilium은 커널 업그레이드 필요) |

---

### Calico 선택으로 잃는 것

| 포기 항목 | 영향 | 대안/완화 방안 |
| --- | --- | --- |
| **eBPF 기반 고성능** | Cilium 대비 10~20% 낮은 처리량 (대규모 트래픽에서 차이 발생) | 현재 MAU 100만 규모에서는 Calico로 충분, 6단계 EKS 전환 시 Cilium 재검토 |
| **L7 Network Policy** | HTTP 메서드/경로 기반 세밀한 정책 불가 (L3-L4만 가능) | Ingress Controller(Nginx)에서 L7 제어, 또는 Istio 별도 도입 |
| **내장 Observability** | Hubble 같은 실시간 트래픽 시각화 없음 | Prometheus + Grafana로 별도 모니터링 스택 구성 |
| **서비스 메시 내장** | mTLS, 트래픽 분할 등 서비스 메시 기능 없음 | 필요 시 Istio/Linkerd 별도 도입 (현재 규모에서는 불필요) |
| **멀티 클러스터 연결** | Cluster Mesh 같은 간편한 멀티 클러스터 연결 없음 | 6단계 EKS 전환 시 AWS VPC Peering 또는 Cilium 전환으로 해결 |

### 네트워크 CIDR 설계

| 네트워크 | CIDR | 용도 |
| --- | --- | --- |
| VPC | 10.0.0.0/16 | 전체 네트워크 |
| Pod Network | 192.168.0.0/16 | Pod 간 통신 |
| Service Network | 10.96.0.0/12 | Kubernetes Service |
| Public Subnet | 10.0.1.0/24, 10.0.2.0/24, 10.0.3.0/24 | 마스터/워커 노드 (AZ별) |
| Private Subnet | 10.0.11.0/24, 10.0.12.0/24, 10.0.13.0/24 | RDS, 내부 리소스 (AZ별) |

### 노드 간 통신 방식

```
[클러스터 내부 통신]

                    ┌─────────────────────────────────────────┐
                    │            Kubernetes Cluster           │
                    │                                         │
                    │   ┌─────────┐  ┌─────────┐  ┌─────────┐│
                    │   │Master-1 │  │Master-2 │  │Master-3 ││
                    │   │(etcd)   │  │(etcd)   │  │(etcd)   ││
                    │   └────┬────┘  └────┬────┘  └────┬────┘│
                    │        │            │            │      │
                    │        └────────────┼────────────┘      │
                    │                     │                    │
                    │              ┌──────┴──────┐            │
                    │              │ kube-apiserver           │
                    │              └──────┬──────┘            │
                    │                     │                    │
                    │   ┌─────────────────┼─────────────────┐ │
                    │   │                 │                 │ │
                    │ ┌─┴───┐  ┌─────┐  ┌─┴───┐  ┌─────┐   │ │
                    │ │Node1│  │Node2│  │Node3│  │Node4│...│ │
                    │ └─────┘  └─────┘  └─────┘  └─────┘   │ │
                    │                                       │ │
                    │   Calico BGP Mesh (Pod Network)       │ │
                    └───────────────────────────────────────┘ │
                    └─────────────────────────────────────────┘

[외부 통신]
Internet → ALB (Ingress) → Ingress Controller → Service → Pod

```

---

## 4. 배포 전략

### 4.1 서비스별 Pod 배치 단위

| 서비스 | Kubernetes 리소스 | Replica 수 | 노드 그룹 | 근거 |
| --- | --- | --- | --- | --- |
| Web Server | Deployment | 3 | general | Stateless, SSR 부하 분산 |
| Main Server | Deployment | 4 | general | 핵심 API, 높은 가용성 |
| Chat Server | Deployment | 3 | realtime | WebSocket Sticky Session |
| Notification | Deployment | 2 | general | 알림 발송 (비동기) |
| Search Server | Deployment | 2 | general | Elasticsearch 연동 |
| AI Server | Deployment | 2 | ai | RunPod 호출 (경량) |

### 4.2 Replica 수 산정

**Main Server (4 Replicas)**

| 산정 항목 | 값 | 계산 |
| --- | --- | --- |
| 목표 RPS | 3,000 RPS | - |
| Main Server 비율 | 60% | 물품 CRUD, 인증이 대부분 |
| Main Server RPS | 1,800 RPS | 3,000 × 0.6 |
| Pod당 처리량 | 500 RPS | 부하테스트 기준 |
| 필요 Pod 수 | 3.6 → **4** | 1,800 / 500 (올림) |

**Web Server (3 Replicas)**

| 산정 항목 | 값 | 계산 |
| --- | --- | --- |
| 목표 RPS | 3,000 RPS | - |
| Web Server 비율 | 25% | SSR 페이지 요청 |
| Web Server RPS | 750 RPS | 3,000 × 0.25 |
| Pod당 처리량 | 300 RPS | Next.js SSR 기준 |
| 필요 Pod 수 | 2.5 → **3** | 750 / 300 (올림) |

**Chat Server (3 Replicas)**

| 산정 항목 | 값 | 계산 |
| --- | --- | --- |
| 피크 동시접속 | 60,000명 | - |
| 채팅 사용률 | 10% | 활성 채팅 사용자 비율 |
| 동시 채팅 연결 | 6,000 | 60,000 × 0.1 |
| Pod당 연결 | 2,000 | WebSocket 연결 기준 |
| 필요 Pod 수 | 3 | 6,000 / 2,000 |

### 4.3 Node Affinity 설정

각 서비스를 지정된 노드 그룹에 배치하기 위한 nodeSelector/affinity 설정:

```yaml
# Main Server Deployment 예시
apiVersion: apps/v1
kind: Deployment
metadata:
  name: main-server
  namespace: village
spec:
  replicas: 4
  selector:
    matchLabels:
      app: main-server
  template:
    metadata:
      labels:
        app: main-server
    spec:
      nodeSelector:
        node-group: general
      containers:
      - name: main-server
        image: village/main-server:v1.0.0
        resources:
          requests:
            cpu: "1000m"
            memory: "2Gi"
          limits:
            cpu: "2000m"
            memory: "4Gi"
        ports:
        - containerPort: 8080
        readinessProbe:
          httpGet:
            path: /api/health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /api/health
            port: 8080
          initialDelaySeconds: 60
          periodSeconds: 20

```

```yaml
# Chat Server Deployment 예시
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chat-server
  namespace: village
spec:
  replicas: 3
  selector:
    matchLabels:
      app: chat-server
  template:
    metadata:
      labels:
        app: chat-server
    spec:
      nodeSelector:
        node-group: realtime
      containers:
      - name: chat-server
        image: village/chat-server:v1.0.0
        resources:
          requests:
            cpu: "500m"
            memory: "2Gi"
          limits:
            cpu: "1000m"
            memory: "4Gi"
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"

```

---

## 5. 스케일 전략

### 5.1 HPA 설정

### 메트릭 서버 구성

```yaml
# metrics-server 설치
apiVersion: v1
kind: ServiceAccount
metadata:
  name: metrics-server
  namespace: kube-system
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: metrics-server
  namespace: kube-system
spec:
  selector:
    matchLabels:
      k8s-app: metrics-server
  template:
    metadata:
      labels:
        k8s-app: metrics-server
    spec:
      containers:
      - name: metrics-server
        image: k8s.gcr.io/metrics-server/metrics-server:v0.6.1
        args:
        - --kubelet-insecure-tls
        - --kubelet-preferred-address-types=InternalIP

```

### 서비스별 HPA 설정

| 서비스 | Min | Max | CPU 임계값 | 메모리 임계값 | Scale-up 안정화 | Scale-down 안정화 |
| --- | --- | --- | --- | --- | --- | --- |
| Web Server | 3 | 10 | 70% | 80% | 0초 | 300초 |
| Main Server | 4 | 15 | 70% | 80% | 0초 | 300초 |
| Chat Server | 3 | 8 | 60% | 70% | 0초 | 600초 |
| Notification | 2 | 6 | 70% | 80% | 0초 | 300초 |
| Search Server | 2 | 6 | 70% | 80% | 0초 | 300초 |
| AI Server | 2 | 5 | 50% | 70% | 0초 | 300초 |

**Chat Server 특수 설정 이유:**

- WebSocket 연결은 Pod 종료 시 재연결 필요 → Scale-down 600초로 보수적
- CPU 임계값 60%로 낮춰 빠른 Scale-up 유도

```yaml
# Main Server HPA 예시
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: main-server-hpa
  namespace: village
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: main-server
  minReplicas: 4
  maxReplicas: 15
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
      - type: Pods
        value: 4
        periodSeconds: 15
      selectPolicy: Max
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60

```

### 5.2 스케일링 시나리오

### 평시 → 피크 전환 (점심시간 12:00)

```
[12:00] 트래픽 급증 감지
        ├── Main Server: CPU 75% 도달
        └── HPA 트리거

[12:00:15] Scale-up 시작
        ├── Main Server: 4 → 8 Pods (+4)
        └── Web Server: 3 → 5 Pods (+2)

[12:02:00] 신규 Pod Ready
        ├── Main Server: 8 Pods 운영 중
        └── 응답시간 정상화 (< 200ms)

총 소요시간: 약 2분

```

### 스파이크 대응 (바이럴 이벤트)

```
[이벤트 시작] RPS 3,000 → 6,000 급증
        ├── 모든 서비스 CPU 80% 초과
        └── HPA 동시 트리거

[+15초] 대규모 Scale-up
        ├── Main Server: 4 → 15 Pods (Max)
        ├── Web Server: 3 → 10 Pods (Max)
        └── Chat Server: 3 → 8 Pods (Max)

[+3분] 클러스터 안정화
        ├── 전체 Pod 수: 16 → 45
        └── 응답시간 < 300ms 유지

총 소요시간: 약 3분

```

---

## 6. 운영 전략

### 6.1 Rolling Update 정책

모든 Deployment에 Rolling Update 전략을 적용하여 무중단 배포를 보장합니다.

```yaml
# Deployment Strategy 설정
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%        # 최대 125% Pod 동시 운영
      maxUnavailable: 0    # 항상 100% 가용성 유지

```

| 서비스 | maxSurge | maxUnavailable | 근거 |
| --- | --- | --- | --- |
| Main Server | 25% | 0 | 핵심 서비스, 무중단 필수 |
| Web Server | 25% | 0 | 사용자 경험 직접 영향 |
| Chat Server | 50% | 0 | WebSocket 재연결 최소화 |
| Notification | 50% | 25% | 비동기, 일시적 지연 허용 |
| Search Server | 25% | 0 | 검색 기능 가용성 |
| AI Server | 50% | 25% | 비동기, 일시적 지연 허용 |

### 6.2 장애 시 재시작 정책

### Pod Restart Policy

```yaml
spec:
  restartPolicy: Always  # 모든 Pod에 적용

```

### Liveness/Readiness Probe 설정

| 서비스 | Liveness 경로 | Readiness 경로 | 초기 지연 | 주기 |
| --- | --- | --- | --- | --- |
| Main Server | /api/health | /api/health | 60초 | 20초 |
| Web Server | /health | /health | 30초 | 10초 |
| Chat Server | /health | /health | 15초 | 10초 |
| Notification | /api/health | /api/health | 60초 | 20초 |
| Search Server | /api/health | /api/health | 60초 | 20초 |
| AI Server | /health | /health | 30초 | 15초 |

**Main Server Liveness 초기 지연 60초 이유:**

- Spring Boot JVM 웜업 시간 필요 (30초~1분)
- DB 커넥션 풀 초기화 시간 포함
- 너무 짧으면 정상 기동 중 재시작 루프 발생

### 6.3 Pod Disruption Budget (PDB)

유지보수(노드 드레인) 시에도 최소 가용성을 보장합니다.

```yaml
# Main Server PDB
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: main-server-pdb
  namespace: village
spec:
  minAvailable: 75%  # 최소 75% Pod 유지
  selector:
    matchLabels:
      app: main-server

```

| 서비스 | minAvailable | 근거 |
| --- | --- | --- |
| Main Server | 75% | 핵심 서비스, 높은 가용성 |
| Web Server | 66% | 2/3 이상 유지 |
| Chat Server | 66% | WebSocket 연결 유지 |
| Notification | 50% | 지연 허용 가능 |
| Search Server | 50% | 지연 허용 가능 |
| AI Server | 50% | 지연 허용 가능 |

### 6.4 ArgoCD 활용 계획

### GitOps 워크플로우

```
[GitOps 배포 흐름]

Developer → Git Push → GitHub Repository
                              │
                              ▼
                         ArgoCD Sync
                              │
                              ▼
                      Kubernetes Cluster
                              │
                    ┌─────────┼─────────┐
                    ▼         ▼         ▼
              Deployment  Service  ConfigMap

```

### ArgoCD 프로젝트 구조

```
village-k8s-manifests/
├── apps/
│   ├── web-server/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── hpa.yaml
│   ├── main-server/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── hpa.yaml
│   │   └── configmap.yaml
│   ├── chat-server/
│   ├── notification-server/
│   ├── search-server/
│   └── ai-server/
├── base/
│   ├── namespace.yaml
│   ├── network-policy.yaml
│   └── secrets.yaml
└── argocd/
    └── application.yaml

```

### ArgoCD Application 설정

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: village-production
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/village/k8s-manifests.git
    targetRevision: main
    path: apps
  destination:
    server: https://kubernetes.default.svc
    namespace: village
  syncPolicy:
    automated:
      prune: true       # 삭제된 리소스 자동 정리
      selfHeal: true    # Drift 자동 복구
    syncOptions:
    - CreateNamespace=true

```

### 6.5 Helm Chart 활용 계획

### Chart 구조

```
village-helm/
├── Chart.yaml
├── values.yaml
├── values-dev.yaml
├── values-prod.yaml
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── hpa.yaml
    ├── configmap.yaml
    └── _helpers.tpl

```