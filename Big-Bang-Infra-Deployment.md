## 들어가며

이 문서는 Billage 프로젝트의 인프라를 설계하고 구축하면서 어떤 고민을 했고, 왜 이런 선택을 했는지를 정리한 글이다. 단순히 "이렇게 만들었다"가 아니라, **"왜 이렇게 만들었는가"** 에 초점을 맞추었다.

---

## 1. 왜 빅뱅 배포인가

Billage는 500 MAU, 동시 접속 50명 규모를 목표로 하는 서비스다. Frontend(Next.js), Backend(Spring Boot), AI Service(FastAPI), Database(MySQL)까지 총 4개의 컴포넌트로 구성된다.

처음에 고민한 선택지는 두 가지였다.

| 방식 | 장점 | 단점 |
| --- | --- | --- |
| 컴포넌트별 분리 배포 | 장애 격리, 독립 스케일링 | 비용 증가, 운영 복잡도 상승 |
| 단일 서버 빅뱅 배포 | 비용 절감, 운영 단순 | 장애 전파 리스크, 스케일 한계 |

500 MAU 규모에서 컴포넌트별로 EC2를 분리하면 월 비용이 3~4배로 뛴다. 이 규모에서는 과잉 설계다. 하나의 EC2 인스턴스에 모든 컴포넌트를 올리고, Nginx가 리버스 프록시로 트래픽을 분배하는 구조를 선택했다.

```
Client → Nginx(:80/:443)
              ├─ /        → Next.js (:3000)
              ├─ /api/    → Spring Boot (:8080)
              ├─ /ai/     → FastAPI (:5000)
              └─ /health  → 200 OK

```

트래픽이 커지면 그때 분리하면 된다. 지금 필요한 건 **동작하는 인프라**다.

---

## 2. 환경 분리 전략: Dev와 Prod를 어떻게 나눌 것인가

### 2.1 네트워크 레벨 분리

Dev와 Prod는 완전히 독립된 VPC를 사용한다.

- Dev  VPC: 10.0.0.0/16
- Prod VPC: 10.1.0.0/16

같은 VPC 안에서 서브넷으로 나누는 방법도 있었지만, 그렇게 하면 Security Group 설정 실수 하나로 Dev 트래픽이 Prod DB에 접근하는 사고가 발생할 수 있다. VPC 자체를 분리하면 네트워크 레벨에서 원천 차단된다. CIDR 대역도 10.0.x.x와 10.1.x.x로 나누어 혹시라도 VPC Peering을 하게 되더라도 충돌하지 않도록 했다.

---

## 3. 네트워크 설계

### 3.1 VPC 구성

```
VPC (10.0.0.0/16 or 10.1.0.0/16)
 └── Public Subnet (x.x.1.0/24)
      └── EC2 Instance
 └── Internet Gateway
 └── Route Table: 0.0.0.0/0 → IGW

```

`/16` 대역을 잡은 건 현재 서브넷이 하나뿐이지만, 나중에 Private Subnet을 추가하거나 AZ를 확장할 여유를 남겨두기 위해서다. 서브넷은 `/24`로 잡아 254개의 IP를 확보했다. 단일 인스턴스에는 과분하지만, 서브넷 CIDR는 생성 후 변경이 불가능하기 때문에 넉넉하게 잡았다.

### 3.2 왜 Public Subnet만 사용하는가

Private Subnet + NAT Gateway 조합이 보안상 더 좋다는 건 알고 있다. 하지만 NAT Gateway 비용이 월 약 $45다. 현재 EC2 인스턴스(t4g.medium) 비용이 월 약 $25인데, 네트워크 장비가 서버보다 비싸다는 건 안된다고 판단했다.

대신 Security Group을 타이트하게 잡아서 보안을 확보하는 방향을 택했다.

### 3.3 Elastic IP

EC2 인스턴스에 Elastic IP를 할당했다.

- 인스턴스를 재시작하면 Public IP가 바뀐다
- IP가 바뀌면 DNS 레코드를 수동으로 업데이트해야 한다

`dev.billages.com`과 같은 도메인의 A 레코드를 Elastic IP에 연결해두면, 인스턴스를 재시작해도 서비스가 끊기지 않는다.

---

## 4. Security Group 설계

### 4.2 Dev와 Prod의 보안 차이

**Dev 환경:**

```hcl
ssh_allowed_cidr = ["203.0.113.45/32"]   # 팀원 IP로 제한
db_allowed_cidr  = ["203.0.113.45/32"]   # 팀원 IP로 제한

```

Dev에서는 로컬 머신의 IDE(DataGrip, DBeaver 등)로 DB에 직접 접속해서 데이터를 확인하는 일이 잦다. 매번 SSH 터널을 설정하는 건 개발 속도를 떨어뜨린다. Dev 환경의 데이터는 테스트 데이터이므로 보안 리스크를 감수할 수 있다.

**Prod 환경:**

```hcl
ssh_allowed_cidr = ["203.0.113.45/32"]   # 팀원 IP로 제한
```

Prod의 MySQL은 VPC 내부에서만 접근할 수 있도록 제한했다. 외부에서 Prod DB에 직접 접근할 이유가 없다. 필요한 경우 SSH 터널을 통해 접근하면 된다. SSH는 현재 전체 개방이지만, 팀의 고정 IP가 확정되면 해당 IP로 제한할 계획이다. → 현재 팀의 고정 IP로 할당함.

---

## 5. EC2 인스턴스 설계

### 5.1 인스턴스 타입 선정: t4g.medium

| 항목 | 사양 |
| --- | --- |
| 아키텍처 | ARM64 (Graviton2) |
| vCPU | 2 |
| 메모리 | 4 GB |
| 네트워크 | Up to 5 Gbps |
| 월 비용 | 약 34,000원 |

### 5.5 Prod 전용 보호 장치

Prod 인스턴스에는 종료 보호(Termination Protection)를 활성화했다. .

---

## 6. S3 이미지 저장소 설계

### 6.1 왜 Presigned URL 방식인가

이미지 업로드/다운로드에 Presigned URL 패턴을 채택했다.

```
[업로드 흐름]
Client → Backend: "이미지 업로드 요청"
Backend → S3: Presigned URL 생성
Backend → Client: Presigned URL 반환
Client → S3: 직접 업로드 (Presigned URL 사용)

[다운로드 흐름]
Client → Backend: "이미지 조회 요청"
Backend → S3: Presigned URL 생성
Backend → Client: Presigned URL 반환
Client → S3: 직접 다운로드

```

S3 버킷을 Public으로 열어두면 간단하지만, 누구나 URL만 알면 이미지에 접근할 수 있다. Presigned URL은 시간 제한이 있는 일회성 URL이므로, 버킷을 완전히 비공개로 유지하면서도 필요한 접근만 허용할 수 있다.

### 6.2 버킷 보안 설정

```hcl
resource "aws_s3_bucket_public_access_block" "images" {
  bucket                  = aws_s3_bucket.images.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

```

네 가지 Public Access Block을 모두 활성화했다. "실수로 Public 정책을 추가하는 것"까지 차단한다.

### 6.3 Dev와 Prod의 차이

**CORS 설정:**

```hcl
# Dev
cors_allowed_origins = ["<http://localhost:3000>", "<https://dev.billages.com>"]

# Prod
cors_allowed_origins = ["<https://www.billages.com>"]

```

Dev에서는 로컬 개발 환경(localhost:3000)에서도 이미지 업로드가 가능해야 한다. Prod에서는 프로덕션 도메인만 허용한다.

**버전 관리:**

Prod 버킷은 버전 관리를 활성화해서 실수로 이미지를 삭제해도 복구할 수 있게 했다. Dev는 테스트 이미지가 쌓이면 스토리지 비용만 늘어나므로 비활성화했다.

### 6.4 IAM 접근 전략: 이중 구조

S3 접근에 두 가지 IAM 엔티티를 만들었다.

| 엔티티 | 용도 | 사용 환경 |
| --- | --- | --- |
| IAM User + Access Key | 로컬 개발용 | 개발자 PC |
| IAM Role + Instance Profile | 서버 배포용 | EC2 인스턴스 |

로컬에서 개발할 때는 IAM User의 Access Key를 사용한다. EC2에서는 Instance Profile(IAM Role)을 사용한다. Role은 임시 자격 증명을 자동으로 순환하므로 Access Key를 서버에 하드코딩할 필요가 없다. 보안상 더 안전한 방식이다.

---

## 7. 전체 아키텍처 요약

### Dev 환경

```
           Internet
              │
     ┌────────┴────────┐
     │  Internet GW    │
     └────────┬────────┘
              │
VPC: 10.0.0.0/16
┌─────────────┴──────────────┐
│  Public Subnet: 10.0.1.0/24│
│  ┌───────────────────────┐ │
│  │   EC2 (t4g.medium)    │ │
│  │   EIP 할당             │ │
│  │                       │ │
│  │   Nginx (:80/:443)    │ │
│  │    ├ Next.js  │ │
│  │    ├ Spring   │ │
│  │    ├ FastAPI   │ │
│  │    └ MySQL            │ │
│  └───────────────────────┘ │
│                            │
│                            │
└────────────────────────────┘

S3: billage-images-dev
  - 버전관리: OFF
  - CORS: localhost + dev 도메인

```

### Prod 환경

```
           Internet
              │
     ┌────────┴────────┐
     │  Internet GW    │
     └────────┬────────┘
              │
VPC: 10.1.0.0/16
┌─────────────┴──────────────┐
│  Public Subnet: 10.1.1.0/24│
│  ┌───────────────────────┐ │
│  │   EC2 (t4g.medium)    │ │
│  │   EIP 할당             │ │
│  │   종료 보호 활성화      │ │
│  │                       │ │
│  │   Nginx (:80/:443)    │ │
│  │    ├ Next.js   │ │
│  │    ├ Spring    │ │
│  │    ├ FastAPI   │ │
│  │     │ │
│  └───────────────────────┘ │
│                            │
│      │
└────────────────────────────┘

S3: billage-images-prod
  - 버전관리: ON
  - CORS: prod 도메인만

```

---

---

## 8. 비용 구조

| 리소스 | 월 비용 (예상) |
| --- | --- |
| EC2 t4g.medium | ~34,000원 |
| EBS 30GB gp3 | ~2,000원 |
| Elastic IP | 무료 (연결 시) |
| S3 (이미지) | 사용량에 따라 변동 |
| Route 53 | ~500원 |
| **환경당 합계** | **~37,000원/월** |
| **Dev + Prod 합계** | **~74,000원/월** |

NAT Gateway($45/월)를 사용하지 않은 것이 비용 절감의 핵심이다. RDS를 사용하지 않고 EC2에 직접 MySQL을 설치한 것도 같은 맥락이다. RDS 최소 사양이 월 $15~20인데, 이 비용이면 EC2 인스턴스를 하나 더 띄울 수 있다.

---

## 12. 향후 개선 포인트

현재 인프라는 "동작하는 최소한의 안전한 인프라"를 목표로 설계했다. 트래픽이 증가하거나 팀 규모가 커지면 다음을 고려해야 한다.

1. **Private Subnet 도입**: 트래픽이 늘어 NAT Gateway 비용을 감당할 수 있을 때
2. **DB 분리**: MySQL을 RDS로 이전하거나 별도 인스턴스로 분리
3. **모니터링**: CloudWatch Alarm, 로그 중앙화
4. **백업**: EBS 스냅샷 자동화, MySQL 백업 스크립트

---

## 마치며

이 인프라는 "완벽한 아키텍처"가 아니라 "현재 규모에 적합한 아키텍처"를 목표로 설계했다. 모든 설계 결정에는 트레이드오프가 있었고, 500 MAU라는 규모와 제한된 예산이라는 제약 조건 안에서 최선의 선택을 했다. Terraform 모듈 구조를 잘 잡아두었기 때문에, 나중에 규모가 커지더라도 모듈을 교체하거나 확장하는 방식으로 점진적인 개선이 가능하다.

---

애매한 거  

빼기

### 4.3 애플리케이션 포트를 왜 열어두는가

Nginx가 80/443으로 리버스 프록시를 하는데 왜 백엔드 포트를 직접 열어두는지 의문이 들 수 있다. 이유는 **디버깅과 헬스체크** 때문이다. 배포 후 Nginx 설정에 문제가 있을 때, 애플리케이션 포트로 직접 접근해서 문제가 Nginx인지 애플리케이션인지 빠르게 판단할 수 있다. 서비스가 안정화되면 이 포트들을 닫고 Nginx를 통한 접근만 허용하는 것이 바람직하다.