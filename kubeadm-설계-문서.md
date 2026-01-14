- [ ]  Kubeadm 도입 배경 및 기대 효과
- [ ]  **노드 구성**
    - 마스터 노드 수 및 스펙
    - 워커 노드 수 및 스펙
    - 노드 간 통신 방식
- [ ]  **네트워크 설정**
    - CNI 플러그인 선택 (Calico, Flannel 등)
    - Pod 네트워크 CIDR
- [ ]  **배포 전략**
    - 서비스별 Pod 배치 단위
    - Replica 수 산정 근거
- [ ]  **스케일 전략**
    - HPA 설정 (CPU/메모리 기준)
    - 메트릭 서버 구성
- [ ]  **운영 전략**
    - Rolling Update 정책
    - 장애 시 재시작 정책
    - ArgoCD / Helm Chart 활용 계획

### **2. 구성도 및 기술 명세**

- [ ]  각 서비스별 Deployment 설정
- [ ]  kubeadm init/join 명령 및 파라미터
- [x]  클러스터 아키텍처 다이어그램

# V1

# Kubeadm 오케스트레이션 설계

---

## 1. Kubernetes 도입

### 1.1 4단계 Docker Compose의 한계

4단계 Docker Compose 아키텍처는 MAU 30만명(피크 동접 18,000명)까지 성공적으로 서비스를 운영했습니다. 그러나 서비스가 수도권을 넘어 전국으로 확장되면서 다음과 같은 운영상의 한계에 직면했습니다.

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

### 2.2 Kubeadm 도입으로 해결되는 문제

| 4단계 문제 | Kubeadm 솔루션 | 기대 효과 |
| --- | --- | --- |
| 수동 스케일링 (20~30분) | HPA 자동 스케일링 | **2~3분 내 Pod 확장** |
| 고정 리소스 할당 | Pod 단위 동적 배치 | **리소스 효율 40% 향상** |
| 개별 서버 관리 (18대) | 선언적 배포 (kubectl apply) | **배포 복잡도 80% 감소** |
| 수동 장애 복구 (5~10분) | Self-healing (자동 재시작) | **MTTR 1분 이내** |
| 수동 서비스 디스커버리 | Kubernetes Service/DNS | **동적 엔드포인트 관리** |

### 2.3 기대 효과 정량화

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
- 5대 구성은 현 규모에서 오버스펙으로 판단함.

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

### values.yaml 예시

```yaml
# values-prod.yaml
global:
  environment: production
  imageRegistry: 123456789.dkr.ecr.ap-northeast-2.amazonaws.com

mainServer:
  replicaCount: 4
  image:
    repository: village/main-server
    tag: v1.0.0
  resources:
    requests:
      cpu: 1000m
      memory: 2Gi
    limits:
      cpu: 2000m
      memory: 4Gi
  hpa:
    enabled: true
    minReplicas: 4
    maxReplicas: 15
    targetCPU: 70

webServer:
  replicaCount: 3
  image:
    repository: village/web-server
    tag: v1.0.0
  resources:
    requests:
      cpu: 500m
      memory: 1Gi

chatServer:
  replicaCount: 3
  image:
    repository: village/chat-server
    tag: v1.0.0
  nodeSelector:
    node-group: realtime

```

---

## 7. 클러스터 구성 상세

### 7.1 Kubeadm 초기화

### 마스터 노드 초기화 (첫 번째 노드)

```bash
# 사전 요구사항 설치 (모든 노드)
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl

# containerd 설치
sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo systemctl restart containerd

# kubeadm, kubelet, kubectl 설치
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

# 마스터 노드 초기화
sudo kubeadm init \
  --control-plane-endpoint "k8s-api.village.internal:6443" \
  --upload-certs \
  --pod-network-cidr=192.168.0.0/16 \
  --apiserver-advertise-address=10.0.1.10

# kubeconfig 설정
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

```

### 추가 마스터 노드 Join

```bash
# 초기화 시 출력된 join 명령어 사용
sudo kubeadm join k8s-api.village.internal:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane \
  --certificate-key <certificate-key>

```

### 워커 노드 Join

```bash
# 워커 노드 Join (노드 그룹별 라벨 추가)
sudo kubeadm join k8s-api.village.internal:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>

# 노드 라벨 추가 (마스터에서 실행)
kubectl label nodes worker-1 node-group=general
kubectl label nodes worker-2 node-group=general
kubectl label nodes worker-3 node-group=general
kubectl label nodes worker-4 node-group=realtime
kubectl label nodes worker-5 node-group=realtime
kubectl label nodes worker-6 node-group=ai
kubectl label nodes worker-7 node-group=ai

```

### 7.2 Calico CNI 설치

```bash
# Calico 설치
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml

# Calico 설치 확인
kubectl get pods -n calico-system

```

### 7.3 Ingress Controller 설치 (Nginx)

```yaml
# nginx-ingress-controller.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ingress-nginx
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-ingress-controller
  namespace: ingress-nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-ingress
  template:
    metadata:
      labels:
        app: nginx-ingress
    spec:
      containers:
      - name: nginx-ingress-controller
        image: k8s.gcr.io/ingress-nginx/controller:v1.8.1
        args:
        - /nginx-ingress-controller
        - --publish-service=$(POD_NAMESPACE)/ingress-nginx-controller
        env:
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: POD_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace
        ports:
        - containerPort: 80
        - containerPort: 443

```

### 7.4 Ingress 설정

```yaml
# village-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: village-ingress
  namespace: village
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "20m"
spec:
  tls:
  - hosts:
    - village.example.com
    - api.village.example.com
    secretName: village-tls
  rules:
  - host: village.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-server
            port:
              number: 3000
  - host: api.village.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: main-server
            port:
              number: 8080
      - path: /chat
        pathType: Prefix
        backend:
          service:
            name: chat-server
            port:
              number: 3000
      - path: /notification
        pathType: Prefix
        backend:
          service:
            name: notification-server
            port:
              number: 8080
      - path: /search
        pathType: Prefix
        backend:
          service:
            name: search-server
            port:
              number: 8080
      - path: /ai
        pathType: Prefix
        backend:
          service:
            name: ai-server
            port:
              number: 5000

```

---

## 8. 클러스터 아키텍처 다이어그램

```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                              Village Kubeadm Cluster                                  │
│                                                                                       │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐ │
│  │                            Control Plane (3 Masters)                             │ │
│  │                                                                                   │ │
│  │   ┌───────────────┐    ┌───────────────┐    ┌───────────────┐                   │ │
│  │   │   Master-1    │    │   Master-2    │    │   Master-3    │                   │ │
│  │   │ (AZ: 2a)      │    │ (AZ: 2b)      │    │ (AZ: 2c)      │                   │ │
│  │   │ t3.medium     │    │ t3.medium     │    │ t3.medium     │                   │ │
│  │   │               │    │               │    │               │                   │ │
│  │   │ • API Server  │    │ • API Server  │    │ • API Server  │                   │ │
│  │   │ • etcd        │    │ • etcd        │    │ • etcd        │                   │ │
│  │   │ • Scheduler   │    │ • Scheduler   │    │ • Scheduler   │                   │ │
│  │   │ • Controller  │    │ • Controller  │    │ • Controller  │                   │ │
│  │   └───────────────┘    └───────────────┘    └───────────────┘                   │ │
│  │                                                                                   │ │
│  └─────────────────────────────────────────────────────────────────────────────────┘ │
│                                         │                                             │
│                                    kube-apiserver                                     │
│                                         │                                             │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐ │
│  │                           Worker Nodes (7 Nodes)                                 │ │
│  │                                                                                   │ │
│  │  ┌─────────────────────────────────────────────────────────────────────────────┐│ │
│  │  │                    General Node Group (3 × t3.xlarge)                       ││ │
│  │  │                                                                              ││ │
│  │  │  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐          ││ │
│  │  │  │ Worker-1 (AZ:2a) │  │ Worker-2 (AZ:2b) │  │ Worker-3 (AZ:2c) │          ││ │
│  │  │  │                  │  │                  │  │                  │          ││ │
│  │  │  │ ┌──────────────┐ │  │ ┌──────────────┐ │  │ ┌──────────────┐ │          ││ │
│  │  │  │ │ Web Server   │ │  │ │ Web Server   │ │  │ │ Web Server   │ │          ││ │
│  │  │  │ │ (Next.js)    │ │  │ │ (Next.js)    │ │  │ │ (Next.js)    │ │          ││ │
│  │  │  │ └──────────────┘ │  │ └──────────────┘ │  │ └──────────────┘ │          ││ │
│  │  │  │ ┌──────────────┐ │  │ ┌──────────────┐ │  │ ┌──────────────┐ │          ││ │
│  │  │  │ │ Main Server  │ │  │ │ Main Server  │ │  │ │ Main Server  │ │          ││ │
│  │  │  │ │ (Spring)     │ │  │ │ (Spring)     │ │  │ │ (Spring)     │ │          ││ │
│  │  │  │ └──────────────┘ │  │ └──────────────┘ │  │ └──────────────┘ │          ││ │
│  │  │  │ ┌──────────────┐ │  │ ┌──────────────┐ │  │ ┌──────────────┐ │          ││ │
│  │  │  │ │ Main Server  │ │  │ │ Notification │ │  │ │ Search       │ │          ││ │
│  │  │  │ │ (Spring)     │ │  │ │ (Spring)     │ │  │ │ (Spring+ES)  │ │          ││ │
│  │  │  │ └──────────────┘ │  │ └──────────────┘ │  │ └──────────────┘ │          ││ │
│  │  │  └──────────────────┘  └──────────────────┘  └──────────────────┘          ││ │
│  │  └─────────────────────────────────────────────────────────────────────────────┘│ │
│  │                                                                                   │ │
│  │  ┌──────────────────────────────────┐  ┌──────────────────────────────────┐     │ │
│  │  │  Realtime Node Group             │  │  AI Node Group                   │     │ │
│  │  │  (2 × t3.large)                  │  │  (2 × t3.large)                  │     │ │
│  │  │                                   │  │                                   │     │ │
│  │  │ ┌─────────────┐ ┌─────────────┐  │  │ ┌─────────────┐ ┌─────────────┐  │     │ │
│  │  │ │ Worker-4    │ │ Worker-5    │  │  │ │ Worker-6    │ │ Worker-7    │  │     │ │
│  │  │ │             │ │             │  │  │ │             │ │             │  │     │ │
│  │  │ │┌───────────┐│ │┌───────────┐│  │  │ │┌───────────┐│ │┌───────────┐│  │     │ │
│  │  │ ││Chat Server││ ││Chat Server││  │  │ ││ AI Server ││ ││ AI Server ││  │     │ │
│  │  │ ││ (Node.js) ││ ││ (Node.js) ││  │  │ ││ (FastAPI) ││ ││ (FastAPI) ││  │     │ │
│  │  │ │└───────────┘│ │└───────────┘│  │  │ │└───────────┘│ │└───────────┘│  │     │ │
│  │  │ │┌───────────┐│ │             │  │  │ │             │ │             │  │     │ │
│  │  │ ││Chat Server││ │             │  │  │ │             │ │             │  │     │ │
│  │  │ ││ (Node.js) ││ │             │  │  │ │             │ │             │  │     │ │
│  │  │ │└───────────┘│ │             │  │  │ │             │ │             │  │     │ │
│  │  │ └─────────────┘ └─────────────┘  │  │ └─────────────┘ └─────────────┘  │     │ │
│  │  └──────────────────────────────────┘  └──────────────────────────────────┘     │ │
│  │                                                                                   │ │
│  └─────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                       │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐ │
│  │                              External Services                                   │ │
│  │                                                                                   │ │
│  │   ┌───────────────┐    ┌───────────────┐    ┌───────────────┐                   │ │
│  │   │   AWS ALB     │    │   AWS RDS     │    │   RunPod      │                   │ │
│  │   │ (Ingress LB)  │    │  (MySQL)      │    │ (AI Inference)│                   │ │
│  │   └───────────────┘    └───────────────┘    └───────────────┘                   │ │
│  │                                                                                   │ │
│  └─────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                       │
└──────────────────────────────────────────────────────────────────────────────────────┘

[트래픽 흐름]
Internet → ALB → Ingress Controller → Service → Pod
                                           │
                                     ┌─────┴─────┐
                                     ▼           ▼
                                  ClusterIP   ClusterIP
                                     │           │
                              ┌──────┴──────┐    │
                              ▼      ▼      ▼    ▼
                            Pod    Pod    Pod   Pod

```

---

## 9. 장애 대응 시나리오

### 9.1 워커 노드 장애 시

```
[시나리오] Worker-1 노드 장애 발생

[T+0초] 노드 장애 발생
        └── Worker-1의 모든 Pod NotReady 상태

[T+40초] Node Controller가 노드 상태를 NotReady로 변경
        └── 기본 node-monitor-grace-period: 40초

[T+5분] Pod Eviction 시작
        └── 기본 pod-eviction-timeout: 5분

[T+5분 30초] 다른 노드에 Pod 재스케줄링
        ├── Web Server Pod: Worker-2로 이동
        ├── Main Server Pod: Worker-3으로 이동
        └── Service 자동 업데이트 (Endpoint 갱신)

총 복구 시간: 약 6분 (자동)

```

### 9.2 마스터 노드 장애 시

```
[시나리오] Master-1 노드 장애 발생

[T+0초] Master-1 장애 발생
        └── etcd 클러스터 2/3 유지 (정상)

[T+즉시] API Server HA
        └── 다른 마스터 노드의 API Server가 요청 처리
        └── 서비스 영향 없음

[복구 절차]
1. 장애 원인 파악 (AWS EC2 콘솔)
2. 인스턴스 복구 또는 새 인스턴스로 교체
3. kubeadm join --control-plane 재실행
4. etcd 멤버 재추가

총 다운타임: 0분 (3대 HA 구성)

```

### 9.3 Pod 장애 시

```
[시나리오] Main Server Pod 1개 OOMKilled

[T+0초] Pod OOMKilled
        └── Container 재시작 (restartPolicy: Always)

[T+30초] Pod CrashLoopBackOff (재시작 반복 시)
        └── Kubernetes 지수 백오프 적용

[T+60초] Liveness Probe 실패 감지
        └── kubelet이 Pod 재시작

[T+90초] 신규 Pod Ready
        └── Readiness Probe 통과
        └── Service Endpoint에 추가

총 복구 시간: 약 90초 (자동)

```

---

## 10. 모니터링 및 로깅

### 10.1 메트릭 수집 (Prometheus)

```yaml
# prometheus-values.yaml (Helm)
prometheus:
  prometheusSpec:
    retention: 15d
    resources:
      requests:
        cpu: 500m
        memory: 2Gi
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: gp3
          resources:
            requests:
              storage: 50Gi

```

### 10.2 주요 알림 규칙

```yaml
# alerting-rules.yaml
groups:
- name: village-alerts
  rules:
  - alert: HighCPUUsage
    expr: avg(rate(container_cpu_usage_seconds_total{namespace="village"}[5m])) by (pod) > 0.8
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "Pod {{ $labels.pod }}의 CPU 사용률이 80%를 초과했습니다"

  - alert: HighMemoryUsage
    expr: container_memory_usage_bytes{namespace="village"} / container_spec_memory_limit_bytes > 0.85
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "Pod {{ $labels.pod }}의 메모리 사용률이 85%를 초과했습니다"

  - alert: PodCrashLooping
    expr: rate(kube_pod_container_status_restarts_total{namespace="village"}[15m]) > 0
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "Pod {{ $labels.pod }}가 반복적으로 재시작되고 있습니다"

```

### 10.3 로깅 (EFK Stack)

```
[로그 수집 흐름]

Pod → Fluent Bit (DaemonSet) → Elasticsearch → Kibana

각 노드에 Fluent Bit이 DaemonSet으로 배포되어
모든 Pod의 stdout/stderr 로그를 자동 수집

```

---

## 11. 비용 분석

### 11.1 인프라 비용 (월간)

| 리소스 | 수량 | 스펙 | 단가 (월) | 합계 |
| --- | --- | --- | --- | --- |
| Master Node | 3 | t3.medium | 55,000원 | 165,000원 |
| Worker (general) | 3 | t3.xlarge | 220,000원 | 660,000원 |
| Worker (realtime) | 2 | t3.large | 110,000원 | 220,000원 |
| Worker (ai) | 2 | t3.large | 110,000원 | 220,000원 |
| EBS (Master) | 150GB | gp3 | 15,000원 | 45,000원 |
| EBS (Worker) | 350GB | gp3 | 35,000원 | 122,500원 |
| ALB | 1 | - | 30,000원 | 30,000원 |
| **합계** |  |  |  | **약 1,462,500원** |

### 11.2 4단계 대비 비용 비교

| 항목 | 4단계 (Docker) | 5단계 (Kubeadm) | 비고 |
| --- | --- | --- | --- |
| EC2 인스턴스 | 약 150만원 | 약 126.5만원 | 리소스 효율화 |
| 스토리지 | 약 20만원 | 약 16.75만원 | 공유 스토리지 |
| 네트워크 (ALB) | 약 3만원 | 약 3만원 | 동일 |
| **총 비용** | **약 173만원** | **약 146.25만원** | **15% 절감** |

---

## 12. 요약

### 12.1 핵심 결정 사항

| 결정 | 선택 | 핵심 근거 |
| --- | --- | --- |
| 오케스트레이션 | **Kubeadm** | 비용 효율, 기술 역량 축적, 향후 EKS 전환 용이 |
| CNI | **Calico** | Network Policy 지원, 성능, 안정성 |
| 노드 구성 | **마스터 3 + 워커 7** | HA 보장, 서비스 특성별 분리 |
| 배포 전략 | **Rolling Update** | 무중단 배포, maxUnavailable: 0 |
| 스케일링 | **HPA + metrics-server** | CPU/메모리 기반 자동 스케일링 |
| GitOps | **ArgoCD + Helm** | 선언적 배포, 버전 관리 |

### 12.2 4단계 대비 개선 효과

| 지표 | 4단계 (Docker) | 5단계 (Kubeadm) | 개선율 |
| --- | --- | --- | --- |
| 스케일링 시간 | 20~30분 | 2~3분 | **90% 단축** |
| 배포 시간 | 15분/서비스 | 3분/전체 | **80% 단축** |
| 장애 복구 시간 | 5~10분 | < 1분 | **90% 단축** |
| 리소스 활용률 | 50~60% | 70~80% | **30% 향상** |
| 인프라 비용 | 약 173만원 | 약 146만원 | **15% 절감** |
| 대응 가능 RPS | 1,800 | 6,000 | **3.3배 향상** |

### 12.3 향후 개선 방향 (6단계 EKS 전환 시)

| 개선 사항 | 기대 효과 |
| --- | --- |
| EKS 관리형 컨트롤 플레인 | 마스터 노드 운영 부담 제거 |
| Karpenter 도입 | 더 빠른 노드 프로비저닝 (분 → 초) |
| AWS Fargate | 서버리스 Pod 실행 옵션 |
| ALB Ingress Controller | AWS 네이티브 로드밸런싱 |
| AWS Secrets Manager 연동 | 시크릿 관리 중앙화 |

---

# 과거 버전

## 1. 5단계 시나리오 개요

<aside>
📊

**5단계 진입 시점**: 런칭 후 1년 6개월 (B2B 계약 본격화)

</aside>

### 1.1 비즈니스 시나리오

#### 4단계 → 5단계 전환 시점

4단계 Docker Compose 아키텍처는 **MAU 30만명**(피크 동접 18,000명)까지 대응했습니다. 서비스가 수도권을 넘어 전국으로 확장되면서 쿠버네티스의 도입을 고려하게 되었습니다.

#### 트래픽 산정: MAU 100만명 기준

| 지표 | 산정 근거 | **예상 값** |
| --- | --- | --- |
| **MAU** | 당근마켓 +3년 기준 (2018년) | **1,000,000명** |
| **DAU** | MAU의 20% (필요 시 사용하는 서비스 특성) | **200,000명** |
| **피크 동시접속** | DAU의 30% (점심/퇴근 시간대 집중) | **60,000명** |
| **스파이크** | 피크의 2배 (이벤트, 바이럴 시) | **~120,000명** |

#### 요청량 산정 (RPS)

**동시접속 60,000명 기준**

- 평균 체류 시간: 5분
- 분당 요청 수: 3회 (페이지 이동, API 호출)
- **초당 요청(RPS): 60,000 × 3 / 60 = 3,000 RPS**

**스파이크 시 (동시접속 120,000명)**

- **초당 요청(RPS): 120,000 × 3 / 60 = 6,000 RPS**

#### 4단계 대비 트래픽 증가

| 지표 | 4단계 (Docker) | **5단계 (Kubeadm)** | 증가율 |
| --- | --- | --- | --- |
| **MAU** | 30만명 | **100만명** | 3.3배 |
| **DAU** | 6만명 | **20만명** | 3.3배 |
| **피크 동접** | 18,000명 | **60,000명** | 3.3배 |
| **피크 RPS** | 900 RPS | **3,000 RPS** | 3.3배 |
| **스파이크 RPS** | 1,800 RPS | **6,000 RPS** | 3.3배 |

#### 성능 목표

| 항목 | 목표 | 근거 |
| --- | --- | --- |
| **응답시간 (p95)** | < 300ms | 사용자 체감 성능 향상 |
| **가용성** | 99.9% | 월 ~43분 다운타임 허용 |
| **피크 RPS** | 3,000 | 동접 60,000명 기준 |
| **스파이크 RPS** | 6,000 | 동접 120,000명 기준 |

### 1.2 빌리지 서비스 구조 (6개 서비스)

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

└── MySQL (Database) → RDS 외부화

총 6개 서비스
```

### 1.3 서비스별 특성 분석

| 서비스 | 기술 스택 | 트래픽 패턴 | 리소스 특성 | 스케일링 필요성 |
| --- | --- | --- | --- | --- |
| **Web Server** | Next.js | 높음 (모든 요청 진입) | CPU 낮음, 메모리 중간 | 높음 (사용자 진입점) |
| **Main Server** | Spring Boot | 일정 (CRUD 위주) | CPU 중간, 메모리 높음 | 높음 (핵심 API) |
| **Chat Server** | Node.js | 피크 시 급증 | 커넥션 유지 (메모리) | 중간 (WebSocket) |
| **Notification** | Spring Boot | 비동기, 버스트 | I/O 집약적 | 낮음 (큐 기반) |
| **Search Server** | Spring + ES | 읽기 집중 | CPU 높음 (검색) | 높음 (검색 트래픽) |
| **AI Server** | FastAPI | 불규칙 (추론) | CPU 높음, 메모리 높음 | 중간 (RunPod 분산) |

---

## 2. Kubeadm 도입 근거

### 2.1 왜 Kubernetes인가? (vs 기존 방식)

4단계 Docker Compose 환경에서 5단계로 전환 시, **AWS Scaling**과 **Kubernetes** 두 가지 선택지가 있습니다.

| 비교 항목 | AWS ASG | Kubernetes | **우리에게 주는 이점** |
| --- | --- | --- | --- |
| **스케일링 속도** | 2~5분 (EC2 부팅) | 10~30초 (Pod) | 점심 피크 대응 5배 빠름 |
| **자원 효율성** | 인스턴스 단위 고정 | Pod 단위 세밀 할당 | 비용 30% 절감 |
| **배포 전략** | 직접 구현 필요 | 롤링/카나리 기본 제공 | 무중단 배포 자동화 |
| **장애 복구** | 5~10분 (Alarm→Lambda) | 10초 (자동 재시작) | 다운타임 최소화 |
| **서비스 디스커버리** | Route53 수동 등록 | K8s Service 자동 | 관리 포인트 감소 |
| **환경 일관성** | 환경별 별도 구성 | 동일 매니페스트 | 배포 실수 감소 |

<aside>
🎯

**결론**: 동시접속 1,000명, 일 10회 배포 환경에서 **Kubernetes의 빠른 스케일링과 무중단 배포**가 필수적

</aside>

### 2.2 왜 Kubeadm인가? (vs EKS)

| 항목 | **Kubeadm** | AWS EKS |
| --- | --- | --- |
| **학습 가치** | **월 비용** | EC2 비용만 |
| K8s 내부 구조 이해 | K8s 내부 구조 직접 운영 | 관리형이라 블랙박스 |
| **비용** | **운영 부담** | 높음 (Control Plane 관리) |
| **커스터마이징** | CNI, 보안정책 직접 제어 | 제한적 |
| **생태계** |  |  |

**Kubeadm 선택 이유**:

1. **비용**: EKS 관리 비용 월 ~73,000원 절감
2. **학습**: 6단계 EKS 전환 전 K8s 내부 동작 이해
3. **점진적 전환**: Kubeadm → EKS 자연스러운 마이그레이션 경로

---

## 3. Kubeadm 클러스터 아키텍처

### 3.1 노드 구성

```
[Kubeadm 클러스터]

Master Node: t4g.medium x 1
├── API Server, etcd, Scheduler, Controller Manager

Worker Node: t4g.large x 3
├── Node 1: web-server (x2), main-server (x2), chat-server (x2)
├── Node 2: web-server (x2), main-server (x2), search-server (x2)
└── Node 3: notification-server (x2), ai-server (x2)

AI 추론: RunPod (외부 GPU 서비스)

Database: RDS MySQL db.t4g.medium (Multi-AZ)
Cache: ElastiCache Redis cache.t4g.micro
```

### 3.2 노드 상세 스펙

| 노드 | 역할 | 인스턴스 | 스펙 | 월 비용 |
| --- | --- | --- | --- | --- |
| **Master Node** | Control Plane | t4g.medium x 1 | 2 vCPU, 4GB RAM | 34,000원 |
| **Worker Node 1** | web-server, main-server, chat-server | t4g.large | 2 vCPU, 8GB RAM | 68,000원 |
| **Worker Node 2** | web-server, main-server, search-server | t4g.large | 2 vCPU, 8GB RAM | 68,000원 |
| **Worker Node 3** | notification-server, ai-server | t4g.large | 2 vCPU, 8GB RAM | 68,000원 |

### 3.3 아키텍처 다이어그램

```
┌─────────────────────────────────────────────────────────────────────────────┐

│                                AWS VPC                                       │

│                                                                              │

│  ┌─────────────────────────────────────────────────────────────────────┐   │

│  │                    Kubernetes Cluster (Kubeadm)                      │   │

│  │                                                                      │   │

│  │   ┌────────────────────┐                                            │   │

│  │   │    Master Node     │                                            │   │

│  │   │   (t4g.medium)     │                                            │   │

│  │   │ ┌────────────────┐ │                                            │   │

│  │   │ │ API Server     │ │                                            │   │

│  │   │ │ etcd           │ │                                            │   │

│  │   │ │ Scheduler      │ │                                            │   │

│  │   │ │ Controller Mgr │ │                                            │   │

│  │   │ └────────────────┘ │                                            │   │

│  │   └─────────┬──────────┘                                            │   │

│  │             │ Calico CNI (Pod Network)                              │   │

│  │   ┌─────────┴──────────────────────────────────────┐               │   │

│  │   │                                                 │               │   │

│  │   ▼                    ▼                            ▼               │   │

│  │ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                 │   │

│  │ │ Worker Node 1│ │ Worker Node 2│ │ Worker Node 3│                 │   │

│  │ │ (t4g.large)  │ │ (t4g.large)  │ │ (t4g.large)  │                 │   │

│  │ │              │ │              │ │              │                 │   │

│  │ │ web x2       │ │ web x2       │ │ notif x2     │                 │   │

│  │ │ main x2      │ │ main x2      │ │ ai x2        │                 │   │

│  │ │ chat x2      │ │ search x2    │ │              │                 │   │

│  │ └──────────────┘ └──────────────┘ └──────────────┘                 │   │

│  │                                                                      │   │

│  └──────────────────────────────────────────────────────────────────────┘   │

│                              │                                              │

│                              ▼                                              │

│  ┌────────────────────────────────────────────────────────────────────┐    │

│  │                    AWS Managed Services                             │    │

│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │    │

│  │  │ RDS MySQL    │  │ ElastiCache  │  │ ALB          │              │    │

│  │  │ (Multi-AZ)   │  │ Redis        │  │ Ingress      │              │    │

│  │  └──────────────┘  └──────────────┘  └──────────────┘              │    │

│  └────────────────────────────────────────────────────────────────────┘    │

│                                                                              │

│                    ┌──────────────────┐                                     │

│                    │    RunPod        │ ◄── AI 모델 추론 (GPU)             │

│                    │  (외부 서비스)    │                                     │

│                    └──────────────────┘                                     │

└──────────────────────────────────────────────────────────────────────────────┘
```

## 월 비용 산정

| 항목 | 월 비용 |
| --- | --- |
| Master t4g.medium x 1 | 34,000원 |
| Worker t4g.large x 3 | 204,000원 |
| RDS db.t4g.medium (Multi-AZ) | 100,000원 |
| ElastiCache cache.t4g.micro | 30,000원 |
| RunPod (GPU) | 150,000원 |
| EBS, 트래픽 등 | 50,000원 |
| **합계** | **약 570,000원** |

---

## 4. 서비스별 배포 전략

### 4.1 Pod 배포 단위 및 리소스 할당

| 서비스 | Replicas | CPU Request/Limit | CPU Req/Limit | Memory Req/Limit |
| --- | --- | --- | --- | --- |
| **Frontend (Next.js)** | **main-server** | 4 (2+2) | 250m / 1000m | 512Mi / 1Gi |
| **chat-server** | 100m / 500m | 200m / 500m | Worker 1 | Node 1 |
| **Backend (Spring Boot)** | **notification-server** | 250m / 1000m | 200m / 500m | 256Mi / 512Mi |
| **search-server** | 2 | 500m / 1500m | Worker 1 | Node 2 |
| **AI (FastAPI)** | **ai-server** | 2 | 500m / 1500m | Worker 2 |

### 4.2 main-server 분산 배치 이유

main-server가 **Node 1과 Node 2에 분산 배치**되는 이유:

1. **핵심 API**: 물품 CRUD, 인증 등 모든 요청의 진입점
2. **고가용성**: 한 노드 장애 시에도 50% 용량 유지
3. **부하 분산**: 점심 피크(1,000명) 대응을 위한 여유 확보

```yaml
# main-server-deployment.yaml
spec:
  replicas: 4
  template:
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: main-server
            topologyKey: "[kubernetes.io/hostname](http://kubernetes.io/hostname)"
```

### 4.3 오토스케일링 전략 (HPA)

| 서비스 | Min | Max | Scale-out 조건 | Scale-in 조건 |
| --- | --- | --- | --- | --- |
| web-server | 4 | 8 | CPU > 70% | CPU < 30% (5분) |
| main-server | 4 | 8 | CPU > 70% | CPU < 30% (5분) |
| chat-server | 2 | 4 | Connection > 500/pod | Connection < 100 (5분) |
| search-server | 2 | 4 | CPU > 80% | CPU < 40% (5분) |
| ai-server | 2 | 4 | Request Queue > 10 | Queue < 2 (10분) |
| notification | 2 | 4 | CPU > 70% | CPU < 30% (5분) |

---

## 5. 외부 서비스 통합

### 5.1 Database: RDS MySQL 외부화

**왜 Pod 내 MySQL이 아닌 RDS인가?**

| 항목 | Pod 내 MySQL | RDS MySQL |
| --- | --- | --- |
| **데이터 안정성** | Node 장애 시 데이터 손실 위험 | Multi-AZ 자동 페일오버 |
| **백업** | 직접 구현 | 자동 백업 + Point-in-time |
| **유지보수** | 패치, 업그레이드 직접 | AWS 관리 |
| **비용** | Pod 리소스 점유 | 월 100,000원 |

**RDS 설정**:

- 인스턴스: db.t4g.medium
- 스토리지: 100GB gp3
- Multi-AZ: 활성화 (고가용성)
- 자동 백업: 7일 보관

### 5.2 Cache: ElastiCache Redis

**용도**:

- 세션 저장 (chat-server WebSocket 세션)
- API 응답 캐싱 (search-server 검색 결과)
- 키워드 알림 큐 (notification-server)

**설정**:

- 인스턴스: cache.t4g.micro
- 노드 수: 1 (추후 클러스터 확장)

### 5.3 AI 추론: RunPod

**왜 클러스터 내 GPU가 아닌 RunPod인가?**

| 항목 | EC2 GPU (g4dn) | RunPod |
| --- | --- | --- |
| **비용** | 월 400,000원+ (상시) | 월 150,000원 (사용량 기반) |
| **유휴 비용** | 야간에도 과금 | 요청 시에만 과금 |
| **스케일링** | GPU 노드 추가 복잡 | 자동 스케일링 |

**ai-server ↔ RunPod 통신**:

```
[사용자 요청] → [ai-server (FastAPI)] → [RunPod API] → [GPU 추론]
                      ↓
              전처리/후처리만 담당
              (CPU 기반)
```

---

## 6. 운영 시나리오

### 6.1 시나리오 A: 점심 피크 트래픽 (1,000명 동시접속)

**상황**: 평일 12:00~13:00 점심시간에 대기업 직원들이 동시에 접속

```
[11:50] 평시 상태
│
├─ 실행 중이던 Pod 즉시 종료
│   - frontend-pod-a: Lost
│   - frontend-pod-b: Lost
│   - backend-api-pod-a: Lost
│   - backend-api-pod-b: Lost
│
├─ ⚠️ 서비스 다운 시작
│   - 사용자 요청: 504 Gateway Timeout
│
▼
[T+10초] kube-controller-manager 감지
│
├─ Node Controller가 Worker Node 1 상태 확인
│   - kubelet heartbeat 없음
│   - Node 상태: Ready → Unknown
│
▼
[T+40초] Node 상태 변경
│
├─ 
```

```jsx
[T+0초] Worker Node 1 다운
│
├─ main-server: 4 pods (CPU 40%)
├─ search-server: 2 pods (CPU 35%)
├─ 동시접속: 300명
│
▼
[T+10초] kube-controller-manager 감지
│
├─ Node Controller가 Worker Node 1 상태 확인
[12:00] 트래픽 급증 시작
│   - Node 상태: Ready → Unknown
├─ main-server CPU: 40% → 75% (HPA 트리거)
├─ search-server CPU: 35% → 85% (HPA 트리거)
│
├─ 
[12:01] HPA 스케일 아웃
├─ main-server: 4 → 6 → 8 pods (30초)
├─ search-server: 2 → 3 → 4 pods (30초)
├─ 신규 Pod Ready: 약 15초 (Spring Boot 최적화)
│
├─ Rolling Update 전략 적용
│   - maxSurge: 1
│   - maxUnavailable: 0
│
├─ 현재 상태:
│   - backend-api-pod-a (v1.1.0): Running
│   - backend-api-pod-b (v1.1.0): Running
│
▼
[T+0분 30초] 신규 Pod 생성
│
├─ backend-api-pod-c (v1.2.0): ContainerCreating
│   - 이미지 Pull: 15초
│   - Container Start: 5초
│   - Spring Boot 시작: 30초
│
▼
[T+1분 20초] Readiness Probe 시작
│
├─ GET /api/health 호출
│   - 응답: 500 Internal Server Error
│   - 원인: DB 마이그레이션 누락으로 테이블 없음
│
├─ Readiness Probe 실패 (3회 연속)
│   - initialDelaySeconds: 30
│   - periodSeconds: 5
│   - failureThreshold: 3
│
▼
[T+2분] Pod 상태 변경
│
├─ backend-api-pod-c (v1.2.0): Running but NOT Ready
│   - Endpoint에서 제외됨
│   - 트래픽 수신 안 함
│
├─ Rolling Update 자동 중단
│   - 신규 Pod가 Ready 되지 않아 다음 단계 진행 불가
│   - 기존 Pod 유지: backend-api-pod-a, pod-b (v1.1.0)
│
├─ ✅ 서비스 영향 없음 (기존 버전으로 계속 운영)
│
▼
[T+2분 30초] 알람 발생
│
├─ Prometheus Alert: "DeploymentReplicasUnavailable"
├─ Slack 알림: "backend-api 배포 실패 - Pod Not Ready"
│
▼
[T+5분] 운영자 확인 및 롤백 결정
│
├─ kubectl 명령으로 현황 확인:
│   $ kubectl get pods -n village
│   NAME                    READY   STATUS    RESTARTS
│   backend-api-xxx-a       1/1     Running   0          (v1.1.0)
│   backend-api-xxx-b       1/1     Running   0          (v1.1.0)
│   backend-api-xxx-c       0/1     Running   0          (v1.2.0) ← 문제
│
├─ 롤백 실행 방법 1: ArgoCD UI에서 이전 커밋으로 Sync
├─ 롤백 실행 방법 2: kubectl rollout undo
│   $ kubectl rollout undo deployment/backend-api -n village
│
▼
[T+5분 30초] 롤백 완료
│
├─ backend-api-pod-c (v1.2.0): Terminating
├─ 모든 Pod: v1.1.0 유지
│
└─ 서비스 정상 (다운타임: 0초)
```

```jsx
[T+0분] ArgoCD가 backend-api:v1.2.0 배포 시작
│
▼
[T+0분 30초] 신규 Pod 생성
│
├─ backend-api-pod-c (v1.2.0): ContainerCreating
│   - 이미지 Pull: 15초
│   - Container Start: 5초
│   - Spring Boot 시작: 30초
│
▼
[12:02] 서비스 안정화
│
├─ 동시접속 1,000명 정상 처리
├─ 응답시간: 150ms 유지
├─ Readiness Probe 실패 (3회 연속)
│   - initialDelaySeconds: 30
[13:00] 트래픽 감소
│   - failureThreshold: 3
├─ HPA 쿨다운 (5분)
├─ main-server: 8 → 6 → 4 pods
└─ 비용 최적화 완료
```

**핵심**: Pod 스케일링 **30초** vs EC2 스케일링 **3~5분**

### 6.2 시나리오 B: Worker Node 장애

**상황**: Worker Node 1 (main-server x2, chat-server x2) 장애

```
[T+0초] Worker Node 1 다운
│
├─ 영향 범위:
│   - main-server pod 2개 손실 (50%)
│   - chat-server pod 2개 손실 (100%)
├─ Rolling Update 자동 중단
│   - 신규 Pod가 Ready 되지 않아 다음 단계 진행 불가
[T+10초] kube-controller-manager 감지
│
├─ Node 상태: Ready → Unknown
[T+2분 30초] 알람 발생
│
├─ kubectl 명령으로 현황 확인:
│   $ kubectl get pods -n village
│   NAME                    READY   STATUS    RESTARTS
│   backend-api-xxx-a       1/1     Running   0          (v1.1.0)
│   backend-api-xxx-b       1/1     Running   0          (v1.1.0)
│   backend-api-xxx-c       0/1     Running   0          (v1.2.0) ← 문제
[T+40초] Pod Eviction 시작
├─ 롤백 실행 방법 1: ArgoCD UI에서 이전 커밋으로 Sync
├─ main-server: Node 2, 3로 재스케줄링
├─ chat-server: Node 2, 3로 재스케줄링
│
▼
[T+1분 30초] 서비스 복구
│
├─ main-server: Node 2에서 4 pods 정상 운영
│   (기존 Node 2의 2개 + 재스케줄링 2개)
├─ chat-server: 재연결 후 정상
└─ 서비스 영향: 약 1분 (chat-server만 일시 중단)
```

**대응 설계**:

- main-server: Anti-Affinity로 노드 분산 → **즉시 50% 가용**
- chat-server: 재연결 로직 구현 필수

### 6.3 시나리오 C: 서비스별 독립 배포 (일 10회)

**상황**: main-server v2.1.0 배포 (다른 서비스 영향 없이)

```
[T+0분] ArgoCD가 main-server:v2.1.0 Sync

│

├─ 기존 워크로드 상태:

│   - Worker Node 1, 2의 모든 Pod: 정상 Running

│   - 서비스 트래픽: 정상 처리 중

│

├─ 영향:

│   - kubectl 명령 불가 (API Server 없음)

│   - HPA 동작 불가 (Metrics Server → API Server 통신 불가)

│   - 신규 배포 불가

│   - Pod 장애 시 자동 복구 불가

│

▼

[T+5분] 운영자 인지

│

├─ 모니터링 알람: "API Server Unreachable"

├─ kubectl 명령 시 오류:

│   $ kubectl get nodes

│   The connection to the server was refused

│

▼

[T+10분] 긴급 복구 절차 시작

│

├─ 옵션 1: Master Node 재시작 시도

│   - EC2 콘솔에서 Reboot

│   - 성공 시 복구 시간: 5~10분

│

├─ 옵션 2: 새 Master Node로 복구 (etcd 백업 필요)

│   - 사전에 etcd 스냅샷 필수

│   $ etcdctl snapshot save /backup/etcd-$(date +%Y%m%d).db

│   - 신규 EC2 생성 + kubeadm init --config=backup-config.yaml

│   - 복구 시간: 30분~1시간

│

▼

[T+20분] Master Node 복구 완료

│

├─ API Server 정상 동작

├─ 모든 Worker Node 자동 재연결

├─ Pending 상태였던 작업 재개

│

└─ 클러스터 정상화
```

```jsx
[T+0분] Master Node 다운
│
├─ Rolling Update 시작
│   - maxSurge: 1 (5 pods 동시 운영)
│   - maxUnavailable: 0
│
├─ 다른 서비스 상태:
│   - chat-server: 영향 없음 (별도 Deployment)
│   - search-server: 영향 없음
│   - notification-server: 영향 없음
│   - ai-server: 영향 없음
│
▼
[T+2분] main-server 배포 완료
│
├─ v2.0.0 pods: Terminated
├─ v2.1.0 pods: 4 Running
│
└─ 서비스 다운타임: 0초
```

**일 10회 배포 가능 이유**:

1. **서비스 격리**: 각 서비스가 독립 Deployment
2. **무중단**: Rolling Update로 트래픽 유지
3. **빠른 롤백**: ArgoCD에서 이전 커밋으로 즉시 Sync

### 6.4 시나리오 D: Master Node 장애 (Kubeadm 약점)

**상황**: Master Node 다운 → Control Plane 전체 장애

**영향**:

- kubectl 명령 불가
- HPA 동작 불가
- 신규 배포 불가
- **단, 기존 Pod는 계속 동작** (kubelet 독립 동작)

**대응 계획**:

```
[복구 옵션 1] Master Node 재시작
├─ EC2 콘솔에서 Reboot
└─ 복구 시간: 5~10분

[복구 옵션 2] etcd 백업으로 신규 Master 구축
├─ 사전 조건: 매일 etcd 스냅샷 백업
└─ 복구 시간: 30분~1시간
```

**필수 백업 항목**:

| 항목 | 백업 주기 | 저장 위치 |
| --- | --- | --- |
| **etcd 스냅샷 백업** | etcd 스냅샷 | S3 버킷 |
| **kubeadm 설정 백업** | 변경 시 | /etc/kubernetes/pki (인증서) |
| **kubeconfig 백업** | 변경 시 | 로컬 + S3 |

---

## 7. GitOps 및 배포 자동화

### 7.1 ArgoCD 배포 파이프라인

```
[개발자]                    [GitHub]                    [ArgoCD]                 [클러스터]

│                          │                           │                          │

│  git push                │                           │                          │

├─────────────────────────►│                           │                          │

│                          │  이미지 빌드 (Actions)     │                          │

│                          ├──────────────────────────►│                          │

│                          │  매니페스트 업데이트        │                          │

│                          ├──────────────────────────►│                          │

│                          │                           │  자동 Sync               │

│                          │                           ├─────────────────────────►│

│                          │                           │  Rolling Update          │

│                          │                           │◄─────────────────────────┤

│                          │                           │  배포 완료               │

│◄─────────────────────────┴───────────────────────────┴──────────────────────────┤
```

### 7.2 Helm Chart 구조

```
village-chart/

├── Chart.yaml

├── values.yaml

├── values-prod.yaml

└── templates/

├── web-server/

│   ├── deployment.yaml

│   ├── service.yaml

│   └── hpa.yaml

├── main-server/

│   ├── deployment.yaml

│   ├── service.yaml

│   └── hpa.yaml

├── chat-server/

│   ├── deployment.yaml

│   └── service.yaml

├── notification-server/

│   ├── deployment.yaml

│   └── service.yaml

├── search-server/

│   ├── deployment.yaml

│   ├── service.yaml

│   └── hpa.yaml

├── ai-server/

│   ├── deployment.yaml

│   └── service.yaml

├── ingress.yaml

└── configmap.yaml
```

---

## 8. 4단계 → 5단계 전환 비교

| 항목 | 4단계 Docker Compose | 5단계 Kubeadm |
| --- | --- | --- |
| **인프라** | t4g.large x 1 | Master x1 + Worker x3 |
| **서비스 수** | 6개 (단일 인스턴스) | 6개 (분산) |
| **동시접속** | 100명 | 1,000명 |
| **스케일링** | 수직 (인스턴스 업그레이드) | 수평 (Pod 자동 확장) |
| **스케일링 속도** | 3~5분 | 30초 |
| **배포** | 전체 재시작 | 서비스별 Rolling Update |
| **가용성** | 단일 장애점 | 노드 분산, 자동 복구 |
| **DB** | 컨테이너 내 MySQL | RDS Multi-AZ |
| **월 비용** | 120,000원 | 570,000원 |
| **비용 증가 사유** | - | 고가용성, 스케일링, 관리형 DB |

---

## 9. 6단계 EKS 전환 트리거

다음 조건 충족 시 **6단계 EKS로 전환**:

| 트리거 조건 | 임계값 | 이유 |
| --- | --- | --- |
| Worker Node 수 | 5대 이상 | Kubeadm 운영 부담 증가 |
| 동시접속 | 3,000명 이상 | 멀티 리전 필요 |
| SLA 요구 | 99.9% 이상 | B2B 계약 요구사항 |
| 팀 규모 | 30명 이상 | DevOps 전담팀 필요 |

