# 클릭 한 번에서 코드 한 줄로: Terraform 기반 인프라 자동화 전환기

---

## 1. 기존 콘솔 수작업 배포의 문제점

### 1.1 현재 상황

MVP 단계에서는 AWS 콘솔에서 직접 EC2, VPC, Security Group 등을 직접 생성하여 운영했다. 빠르게 인프라를 구축할 수 있었지만 다음과 같은 문제들이 발생했다.

### 1.2 문제점 분석

| 문제 | 상세 | 영향 |
| --- | --- | --- |
| **재현 불가능** | "이 EC2 어떻게 만들었지?" → 기억에 의존 | 장애 복구 시 동일 환경 구성 불가 |
| **환경 불일치** | Dev와 Prod 설정이 미묘하게 다름 | "Dev에서 됐는데 Prod에서 안 돼요" |
| **변경 이력 부재** | 누가 언제 Security Group 열었는지 모름 | 보안 감사 대응 불가, 책임 소재 불명확 |
| **휴먼 에러** | 클릭 실수로 Prod 리소스 삭제 | 서비스 장애, 데이터 손실 |
| **협업 불가** | 동시에 인프라 작업 시 충돌 | 작업 대기, 생산성 저하 |

---

## 2. IaC 도입 이유

### 2.1 Infrastructure as Code란?

인프라 구성을 코드로 정의하고, 버전 관리하며, 자동으로 프로비저닝하는 방식이다.

### 2.2 도입 기대 효과

| 기존 문제 | IaC 도입 후 |
| --- | --- |
| 재현 불가능 | 코드만 있으면 동일 환경 즉시 구축 |
| 환경 불일치 | 동일 코드로 Dev/Prod 생성, 변수만 다르게 |
| 변경 이력 부재 | Git 커밋 히스토리로 모든 변경 추적 |
| 휴먼 에러 | 코드 리뷰로 실수 사전 차단 |
| 협업 불가 | PR 기반 워크플로우로 충돌 방지 |

---

## 3. IaC 도구 비교

### 3.1 주요 도구 비교

| 항목 | Terraform | AWS CloudFormation | Pulumi | Ansible |
| --- | --- | --- | --- | --- |
| **제공사** | HashiCorp | AWS | Pulumi | Red Hat |
| **언어** | HCL (선언형) | JSON/YAML (선언형) | Python/TS/Go (명령형) | YAML (절차형) |
| **멀티 클라우드** | AWS, GCP, Azure 등 | AWS Only | 지원 | 지원 |
| **상태 관리** | State 파일 | CloudFormation 내부 | State 파일 | Stateless |
| **학습 곡선** | 중간 | 낮음 (AWS 익숙하면) | 높음 (프로그래밍 필요) | 낮음 |
| **커뮤니티** | 매우 활발 | AWS 문서 중심 | 성장 중 | 활발 |
| **모듈 생태계** | Terraform Registry (풍부) | 제한적 | 성장 중 | Ansible Galaxy |

### 3.2 CloudFormation을 선택하지 않은 이유

- **AWS Lock-in**: 현재는 AWS만 사용하지만, 향후 GCP 크레딧 활용(AI 서버) 가능성 존재
- **가독성**: JSON/YAML 수백 줄 vs HCL 수십 줄
- **모듈화**: CloudFormation Nested Stack은 복잡함

### 3.3 Pulumi를 선택하지 않은 이유

- **오버엔지니어링**: 단순 인프라에 Python/TypeScript는 과함
- **러닝커브**: 팀원 모두 HCL 학습이 더 빠름
- **레퍼런스 부족**: Terraform 대비 자료가 적음

### 3.4 Ansible을 선택하지 않은 이유

- **용도 차이**: Ansible은 Configuration Management(서버 설정)에 적합
- **Stateless**: 인프라 상태 추적 불가
- **보완재**: Terraform으로 인프라 생성 후, Ansible로 서버 설정하는 조합

---

## 4. Terraform 선정

### 4.1 선택 이유

| 기준 | Terraform 적합성 |
| --- | --- |
| **멀티 클라우드** | AWS 메인 + GCP(AI 서버) 가능성 대비 |
| **학습 곡선** | HCL은 JSON보다 직관적이다. 1-2주면 실무 가능 |
| **생태계** | Terraform Registry에 검증된 모듈 풍부 |
| **채용 시장** | Terraform 경험자가 CloudFormation보다 많음 |
| **커뮤니티** | Stack Overflow, 블로그 자료, 인프런 강의 등… 풍부한 자료 |

### 4.2 Terraform의 강점

```markdown
1. 선언형 (Declarative)

2. Plan 기능
   - 실제 적용 전미리보기 제공
   - 실수 방지의 핵심

3. State 관리
   - 현재 인프라 상태를 파일로 추적
   - Drift Detection 기능 탑재 
   
4. 모듈화
   - 반복되는 패턴을 재사용 가능한 모듈로 추출
```

---

## 5. Terraform 기본 개념

### 5.1 핵심 구성 요소

```hcl
# Provider: 어떤 클라우드를 사용할지
provider "aws" {
  region = "ap-northeast-2"
}

# Resource: 생성할 인프라 리소스
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t4g.medium"
  
  tags = {
    Name = "billage-web"
  }
}

# Variable: 환경별로 다른 값
variable "instance_type" {
  default = "t4g.medium"
}

# Output: 생성된 리소스 정보 출력
output "instance_ip" {
  value = aws_instance.web.public_ip
}
```

### 5.2 Terraform 워크플로우

```
terraform init     # 프로바이더 플러그인 다운로드
    ↓
terraform plan     # 변경 사항 미리보기
    ↓
terraform apply    # 실제 인프라에 적용
    ↓
terraform destroy  # 인프라 삭제 (필요 시)
```

### 5.3 State 파일

```
terraform.tfstate
├── 현재 인프라 상태 저장
├── 리소스 ID, 속성 등 포함
├── 다음 plan 시 비교 기준
└── 민감 정보 포함 → 안전하게 관리 필수
```

---

## 6. 프로젝트 구조 및 모듈화

### 6.1 디렉토리 구조

```
terraform/
├── modules/                    # 재사용 가능한 모듈
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── ec2/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── security-group/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
├── envs/                       # 환경별 구성
│   ├── dev/
│   │   ├── main.tf            # 모듈 호출
│   │   ├── variables.tf       # Dev 환경 변수
│   │   ├── terraform.tfvars   # Dev 환경 값
│   │   └── backend.tf         # State 저장소 설정
│   └── prod/
│       ├── main.tf
│       ├── variables.tf
│       ├── terraform.tfvars
│       └── backend.tf
│
└── .github/workflows/          # CI/CD 파이프라인
    ├── ci.yml
    └── cd.yml
```

### 6.2 모듈화 전략

**modules/ec2/main.tf**

```hcl
resource "aws_instance" "this" {
  ami                    = var.ami_id
  instance_type          = var.instance_type
  subnet_id              = var.subnet_id
  vpc_security_group_ids = var.security_group_ids
  key_name               = var.key_name

  tags = merge(var.tags, {
    Name = var.name
  })
}`
```

**envs/dev/main.tf**

```hcl
module "web_server" {
  source = "../../modules/ec2"

  name               = "billage-web-dev"
  ami_id             = "ami-0c55b159cbfafe1f0"
  instance_type      = "t4g.small"        
  subnet_id          = module.vpc.public_subnet_ids[0]
  security_group_ids = [module.sg.web_sg_id]
  key_name           = "billage-dev-key"

  tags = {
    Environment = "dev"
    Project     = "billage"
  }
}`
```

**envs/prod/main.tf**

```hcl
`module "web_server" {
  source = "../../modules/ec2"

  name               = "billage-web-prod"
  ami_id             = "ami-0c55b159cbfafe1f0"
  instance_type      = "t4g.medium"       # Prod는 큰 스펙
  subnet_id          = module.vpc.public_subnet_ids[0]
  security_group_ids = [module.sg.web_sg_id]
  key_name           = "billage-prod-key"

  tags = {
    Environment = "prod"
    Project     = "billage"
  }
}

```

### 6.3 모듈화의 장점

| 장점 | 설명 |
| --- | --- |
| **재사용성** | EC2 모듈 한 번 만들면 Dev/Prod에서 재사용 |
| **일관성** | 같은 모듈 사용으로 환경 간 구조 동일 |
| **유지보수** | 모듈 수정하면 모든 환경에 반영 |
| **테스트** | 모듈 단위로 검증 가능 |

## 7. Terraform 협업 전략

### 7.1 Git 브랜치 전략

```hcl

main (보호됨)
  ↑
  └── PR + Review + CI 통과 필수
  ↑
feature/infra-이슈번호
  └── 인프라 변경 작업
```

### 7.2 코드 컨벤션

| 항목 | 규칙 |
| --- | --- |
| **파일명** | 소문자, 하이픈 구분 (security-group.tf) |
| **리소스명** | 스네이크 케이스 (aws_instance.web_server) |
| **변수명** | 스네이크 케이스 (instance_type) |
| **태그** | 필수: Name, Environment, Project |
| **포맷** | `terraform fmt` 필수 적용 |

### 7.3 CI 파이프라인

```yaml
name: Terraform CI

on:
  pull_request:
    paths:
      - 'envs/**'
      - 'modules/**'

jobs:
  ci-dev:
    runs-on: ubuntu-latest
    steps:
      # 1. 코드 체크아웃
      - uses: actions/checkout@v4
      
      # 2. Terraform 설치
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.7.0

      # 3. 포맷 검사 - 코드 스타일 통일
      - name: Terraform Format Check
        run: terraform fmt -check -recursive

      # 4. 문법 검증
      - name: Terraform Init (Dev)
        working-directory: ./envs/dev
        run: terraform init -backend=false

      - name: Terraform Validate (Dev)
        working-directory: ./envs/dev
        run: terraform validate

      # 5. Lint 검사 - 베스트 프랙티스 준수 확인
      - uses: terraform-linters/setup-tflint@v4
      - name: Run TFLint (Dev)
        working-directory: ./envs/dev
        run: |
          tflint --init
          tflint

      # 6. 보안 스캔 - 취약한 설정 탐지
      - name: Checkov Security Scan (Dev)
        uses: bridgecrewio/checkov-action@v12
        with:
          directory: envs/dev/
          soft_fail: true`
```

**CI 검사 항목:**

| 검사 | 도구 | 목적 |
| --- | --- | --- |
| **Format** | terraform fmt | 코드 스타일 통일 |
| **Validate** | terraform validate | HCL 문법 오류 검사 |
| **Lint** | TFLint | 베스트 프랙티스 준수 |
| **Security** | Checkov | 보안 취약점 탐지 (SG 0.0.0.0/0 등) |

### 7.4 CD 파이프라인 (main 머지 시 자동 배포)

```yaml
name: Terraform CD

on:
  push:
    branches: [main]
    paths:
      - 'envs/**'
      - 'modules/**'

jobs:
  # 1단계: Dev 환경 배포
  terraform-dev:
    runs-on: ubuntu-latest
    environment: dev              
    steps:
      - uses: actions/checkout@v4
      
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ [secrets.AWS](http://secrets.AWS)_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ [secrets.AWS](http://secrets.AWS)_SECRET_ACCESS_KEY }}
          aws-region: ap-northeast-2

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.7.0

      - name: Terraform Init
        working-directory: ./envs/dev
        run: terraform init

      - name: Terraform Plan
        working-directory: ./envs/dev
        run: terraform plan -out=tfplan

      - name: Terraform Apply
        working-directory: ./envs/dev
        run: terraform apply tfplan

  # 2단계: Prod 환경 배포 (Dev 성공 후)
  terraform-prod:
    runs-on: ubuntu-latest
    environment: prod             # Prod는 수동 승인 설정 권장
    needs: terraform-dev          # Dev 완료 후 실행
    steps:
      # ... (동일한 구조)

```

**CD 배포 흐름:**

```yaml

main 브랜치 Push
       ↓
  ┌─────────────┐
  │  Dev 배포   │ ← 자동 실행
  └─────────────┘
       ↓ (성공 시)
  ┌─────────────┐
  │ Prod 배포   │ ← 수동 승인 후 실행 (선택)
  └─────────────┘

```

### 7.5 협업 워크플로우

```yaml
1. feature 브랜치 생성
   └── git checkout -b feature/add-redis

2. 코드 작성 및 로컬 테스트
   └── terraform plan (로컬에서 확인)

3. PR 생성
   └── CI 자동 실행 (fmt, validate, lint, security)

4. 코드 리뷰
   └── Plan 결과 확인, 변경 사항 검토

5. main 머지
   └── CD 자동 실행 (Dev → Prod)

6. 배포 확인
   └── AWS 콘솔에서 리소스 확인
```

## 8. 테라폼 실행 환경 및 State 관리 전략

### 8.1 실행 환경

| 방식 | 특징 | 장점 | 단점 |
| --- | --- | --- | --- |
| 로컬 실행 | 개발자 PC에서 직접 terraform apply 수행 | 구축이 빠르고 간편함, 디버깅 빠름 | 개발자마다 Admin 권한 키 보유 필요(보안 위험), Terraform 버전 파편화로 State 꼬임, 리뷰 없이 프로덕션 리소스 삭제 가능, 배포 이력 추적 불가 |
| GitHub Actions | PR 생성 시 Plan 자동 실행, Merge 시 Apply 실행 | 개발자 PC에 AWS 키 불필요(CI 서버만 보유), 코드 리뷰 강제됨, 모든 배포 이력이 PR과 CI 로그에 남음 | 초기 파이프라인 구축에 시간 소요 |
| Atlantis | PR 댓글로 atlantis apply 입력하면 서버가 배포 수행 | Lock 상태 UI 확인 가능, PR 기반 워크플로우 | 별도 서버 운영 필요, 서버 관리 비용 발생 |
| Terraform Cloud | HashiCorp 제공 SaaS 서비스 | 설정 간편, State 내용 웹 UI 제공, Lock 시각화 | 유료 플랜 비용 발생, State가 외부(HashiCorp) 서버에 저장됨 |

### 8.2 State 관리 전략 (Backend)

| 방식 | 특징 | 장점 | 단점 |
| --- | --- | --- | --- |
| 로컬 저장 | 내 컴퓨터에 terraform.tfstate 파일 보관 | 없음 | 컴퓨터 고장 시 인프라 복구 불가, 팀원 공유 불가능 |
| Git 커밋 | tfstate 파일을 GitHub에 push | 버전 관리되는 것처럼 보임 | DB 비밀번호 등 민감 정보가 평문으로 영구 저장됨, 동시 작업 시 Git Conflict 발생 |
| S3 + DynamoDB | S3에 파일 저장, DynamoDB로 동시 수정 방지 Lock | 비용 거의 무료, AWS 내구성(99.999...%), 버전 관리로 복구 가능, IAM 접근 제어 및 암호화 가능 | S3 버킷과 DynamoDB 테이블 사전 생성 필요 |
| Terraform Cloud | HashiCorp 클라우드에 저장 | 설정이 한 줄로 끝남, 웹 UI로 State 확인 가능 | State 데이터가 외부 서버에 저장됨, 데이터 위치에 민감한 환경에서 이슈 가능 |

---

### 8.3 선택: GitHub Actions + S3/DynamoDB

### 8.3.1 CI/CD 실행 환경: GitHub Actions

### 선택 이유

기존 CI/CD 파이프라인을 GitHub Actions로 운영하고 있어서 **추가 인프라 없이** Terraform 워크플로우를 통합할 수 있다. 5명 규모의 팀에서 별도 서버를 관리하는 것은 오버엔지니어링이다.

### 대안 비교

| 방식 | 미선택 이유 |
| --- | --- |
| **로컬 실행** | 팀원 전원이 AWS Admin 키를 보유해야 함 → 키 유출 시 전체 인프라 위험. 리뷰 프로세스 부재로 실수 방지 불가. 배포 이력 추적 불가. |
| **Atlantis** | PR 기반 워크플로우는 장점이나, 별도 서버 구축/관리 필요. EC2 운영하면서 Atlantis 서버까지 관리하는 것은 부담. |
| **Terraform Cloud** | 무료 플랜 기능 제한, 유료 플랜은 현재 규모에서 비용 대비 효용 낮음. State 데이터가 AWS 외부로 나가는 불필요한 의존성. |

---

### 8.4 State 저장소: S3 + DynamoDB

### 선택 이유

| 기준 | S3 + DynamoDB |
| --- | --- |
| **비용** | 거의 무료 |
| **관리** | AWS 안에서 완결 |
| **레퍼런스** | 업계 표준, 트러블슈팅 자료 풍부 |
| **확장성** | 팀원 증가 시 온보딩 용이 |

### 대안 비교

| 방식 | 미선택 이유 |
| --- | --- |
| **Git 커밋** | tfstate에 DB 비밀번호, API 키 등 민감 정보가 평문으로 포함됨. GitHub 히스토리에 영구 저장되어 삭제 어려움. 동시 작업 시 Conflict 발생. **최악의 패턴.** |
| **로컬 저장** | PC 장애 시 인프라 상태 복구 불가. 팀원 간 공유 불가. 개인 연습 외 사용 불가. |

---

## 8.5. 선택한 방식의 한계 및 대응

| 한계 | 대응 방안 |
| --- | --- |
| **초기 파이프라인 구축 시간** | workflow 파일, Plan 결과 PR 코멘트, 환경별 분기 처리 등 초기 세팅 필요. 단, 한번 구축하면 재사용 가능. |
| **Bootstrap 문제** | S3 버킷과 DynamoDB 테이블은 Terraform 적용 전 수동 생성 또는 별도 bootstrap 코드로 1회 실행 필요. |
| **GitHub Actions 비용** | Private 레포 월 2,000분 무료 후 과금. 인프라 변경 빈도가 높지 않아 무료 범위 내 충분. |

### 8.6. Terraform State 분리

각 환경의 Terraform 상태 파일도 완전히 분리했다.

| 환경 | S3 Bucket | DynamoDB Lock Table |
| --- | --- | --- |
| Dev | `billage-terraform-state-dev` | `billage-terraform-lock-dev` |
| Prod | `billage-terraform-state-prod` | `billage-terraform-lock-prod` |

State 파일을 하나의 버킷에 넣고 키만 다르게 할 수도 있었다. 하지만 실수로 Dev 작업하다가 Prod State를 건드리는 상황을 방지하려면, 버킷 자체를 분리하는 게 안전하다. DynamoDB 테이블도 환경별로 분리해서 동시 작업 시 Lock 충돌도 방지했다.

## 9. 서버 환경 구축하기

### 9.1 Terraform vs Ansible 역할 분담

| 영역 | Terraform | Ansible |
| --- | --- | --- |
| **인프라 생성** | EC2, VPC, RDS 등 | X |
| **서버 설정** | (가능하지만 비권장) | 패키지 설치, 설정 파일 |
| **상태 관리** | State 파일로 추적 | Stateless (멱등성) |

### 9.2 User Data 스크립트

EC2 생성 시 초기 설정을 자동화하는 방법이다.

**장점:** 간단한 초기 설정에 적합

**단점:** 스크립트가 길어지면 관리 어려움, 디버깅 어려움

### 9.3 Golden AMI 전략

미리 설정이 완료된 AMI를 만들어두고 사용하는 방식이다.

**장점:**

- EC2 시작 시간 단축 (이미 설정 완료)
- 일관된 환경 보장
- 롤백 용이 (이전 AMI로 변경)

**단점:**

- AMI 관리 필요 (버전, 정리)
- 빌드 시간 소요

---

### Ansible을 선택하지 않은 이유

Ansible은 서버 설정 자동화의 표준 도구다. 하지만 현재 상황에서는 오버엔지니어링이라고 판단했다.

| 고려 사항 | 현재 상황 | 판단 |
| --- | --- | --- |
| **환경 수** | Dev + Prod (2개) | Ansible Playbook 관리 오버헤드 |
| **서버 수** | EC2 2대 | 수작업으로도 충분히 관리 가능 |
| **변경 빈도** | 초기 세팅 후 거의 없음 | 반복 실행 이점 낮음 |
| **팀 역량** | Ansible 경험 없음 | 러닝커브 발생 |
| **배포 방식** | 아직 컨테이너 미도입 | Ansible 필요성 낮음 |

MVP 단계에서 2대 서버 초기 설정을 위해 Ansible을 도입하는 것은 수작업으로 빠르게 환경 설정하는 것에 비해 과도한 시간 투자가 필요한 방식이라고 판단했다.

### 현재 방식: User Data + Shell Script

Terraform의 `user_data`를 활용해 EC2 생성 시 초기 환경을 자동으로 구축한다.

```yaml
resource "aws_instance" "backend" {
  ami           = var.ami_id
  instance_type = var.instance_type

  user_data = <<-EOF
    #!/bin/bash
    set -e
    
    # 시스템 업데이트
    yum update -y
    
    # Java 설치 (Spring Boot용)
    yum install -y java-21-amazon-corrett
    
    # CloudWatch Agent 설치
    yum install -y amazon-cloudwatch-agent
    
    # 애플리케이션 디렉토리 생성
    mkdir -p /home/ec2-user/app
    chown ec2-user:ec2-user /home/ec2-user/app
  EOF

  tags = {
    Name = "billage-backend"
  }
}`
```

이 방식의 장점은 명확하다. Terraform과 자연스럽게 통합되고, 별도 도구 없이 인프라 코드 안에서 모든 것이 해결된다.

### 하지만 운영하면서 느낀 한계

User Data 방식으로  운영하면서 다음과 같은 문제들을 경험했다.

**1. 디버깅의 어려움**

User Data는 EC2 부팅 시 한 번만 실행된다. 스크립트가 실패하면 `/var/log/cloud-init-output.log`를 SSH로 접속해서 확인해야 한다. 어디서 실패했는지 찾는 데 시간이 걸린다.

**2. 변경 시 인스턴스 재생성**

User Data를 수정하면 Terraform은 인스턴스를 삭제하고 새로 만든다. 단순히 패키지 하나 추가하려고 해도 전체 서버가 재생성된다. 이건 무중단 운영과 맞지 않는다.

**3. 롤백 불가**

스크립트가 잘못되면 롤백할 방법이 없다. 인스턴스를 새로 만들어야 한다. 장애 상황에서 복구 시간이 길어진다.

### 향후 확장 방향: Docker 컨테이너화

이러한 한계를 해결하기 위해 4단계에서 Docker를 도입할 예정이다.

| User Data 문제 | Docker 해결 방안 |
| --- | --- |
| 디버깅 어려움 | 로컬에서 동일 이미지로 테스트 |
| 인스턴스 재생성 | 컨테이너만 교체, 서버 유지 |
| 환경 간 차이 | 이미지로 환경 고정 |
| 롤백 불가 | 이전 이미지 태그로 즉시 롤백 |

현재는 MVP 단계에서 User Data로 충분히 운영 가능하다고 판단했다. 하지만 서비스가 성장하고 배포 빈도가 높아지면 Docker 전환은 필수다.

## 10. 요약

### 10.1 도입 전후 비교

| 항목 | Before | After |
| --- | --- | --- |
| **인프라 생성** | 콘솔 클릭 30분 | `terraform apply` 5분 |
| **환경 복제** | 불가능 | 코드 복사 후 변수 변경 |
| **변경 이력** | CloudTrail 확인하기 | Git 커밋 히스토리 |
| **코드 리뷰** | 없음 | PR 필수 |
| **롤백** | 수동 복구 | `git revert` + apply |
| **협업** | 어려움 | 동시 작업 가능 |

### 10.2 최종 아키텍처

```
[개발자]
    ↓ git push
[GitHub]
    ↓ PR 생성
[CI: Format + Validate + Lint + Security]
    ↓ 통과 + 리뷰 승인
[main 머지]
    ↓
[CD: Dev 배포 → Prod 배포]
    ↓
[AWS 인프라 변경]
    ↓
[S3: State 저장] + [DynamoDB: Lock]
```

### 10.3 핵심 결정 사항

| 결정 | 선택 | 근거 |
| --- | --- | --- |
| IaC 도구 | **Terraform** | 멀티 클라우드, 생태계, 채용 시장 |
| 실행 환경 | **GitHub Actions** | 기존 CI/CD 활용, 추가 인프라 불필요 |
| State 관리 | **S3 + DynamoDB** | 무료, AWS 네이티브, 업계 표준 |
| 구조 | **modules + envs** | 재사용성, 환경 분리 |
| 서버 설정 | **User Data** | 현재 규모에 적합, 단순함 |