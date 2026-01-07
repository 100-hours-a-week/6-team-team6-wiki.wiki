## 1. 도입 배경 및 선택 근거

### 1.1 왜 Big Bang 수작업 배포인가?

**물품 대여 플랫폼**의 MVP를 출시하는 초기 스타트업 상황을 가정하고 있습니다. 현상황에서 복잡한 CI/CD 파이프라인, 컨테이너 오케스트레이션, 무중단 배포 등은 분명 좋은 기술이지만 가장 중요한 것은 빠르게 시장에 출시하여 가설을 검증해야 한다고 판단했습니다.

| 판단 기준 | 현재 상황 | 선택 |
| --- | --- | --- |
| 출시 일정 | 1주 내 MVP 배포 | 인프라 구축 시간 최소화 |
| 팀 규모 | 5명 (BE 1, FE 1, Infra 2, AI 1) | 복잡한 인프라 관리보다 기능 개발 집중 |
| 예산 | 130만원 | 최소 비용 |

---

### 1.2 MVP 타깃 선정

**벤치마크**: 당근마켓은 2015년 **판교 직장인**만을 타깃으로 시작하여 중고 거래 서비스를 검증한 후 전국으로 확장했습니다. 당근마켓 초기 MVP 출시 당시 중고거래 서비스로 시작으로했고 빌리지의 물품 대여 서비스와 유사한 패턴을 보이고 있습니다. 그래서 당근마켓을 벤치마킹하여 목표 트래픽을 산정했습니다.

빌리지는 다음과 같은 이유로 **카카오 재직자**를 타깃으로 설정했습니다.

1. **신뢰 기반 커뮤니티 :** 같은 회사 동료 → 신뢰 관계 이미 형성됨
2. **물리적 접근성 :** 같은 건물/캠퍼스 → 물품 대여/반납 용이
3. **바이럴 채널 :** 사내 슬랙, 아지트 → 마케팅 비용 없이 확산 가능
4. **피드백 품질 :** IT 친화적 사용자 → 서비스 개선에 유용한 피드백 기대
5. **확장 방향 :** 카카오 → 판교 IT기업 → 전국

---

### 1.3 목표 트래픽 산정

MVP를 빠르게 출시해야 하는 스타트업 입장에서 인프라를 과도하게 구축하는 것은 필요없는 고정 비용을 지출해야 하고 시스템 복잡도를 키워 개발 비용을 소모하게 됩니다.  반대로 너무 적게 잡으면 서비스의 장애 발생으로 인한 서비스 신뢰도를 낮추는 문제가 생깁니다.

- MVP 검증이 가능하면서 최소한의 인프라로 감당할 수 있는 트래픽을 산정해야 합니다.

---

- **목표 사용자 수 설정**
    
    타깃 시장 → MAU 산정
    
    **카카오 재직자 4,028명 중 얼마나 MAU가 될까?**
    
    | 단계 | 전환율 | 인원 | 근거 |
    | --- | --- | --- | --- |
    | 타깃 시장 | - | 4,028명 | 카카오 본사 재직자 |
    | 서비스 인지 | 50% | 약 2,000명 | 사내 슬랙/아지트 바이럴로 절반이 서비스 존재 인지 |
    | 가입 전환 | 25% | 약 500명 | 인지한 사람 중 1/4이 실제 가입 (호기심, 필요성) |
    | 월간 활성화 | 100% | **500명** | MVP 초기, 가입자 ≒ MAU |
    
    **왜 가입자 = MAU인가?**
    
    MVP 런칭 직후 1~2개월은 가입자 대부분이 최소 한 번은 서비스를 사용합니다. 시간이 지나면 이탈이 발생하지만, 초기에는 **가입자 ≒ MAU**로 보는 것이 현실적입니다.
    
    ---
    
    ### MAU → DAU 산정
    
    **MAU 500명 중 하루에 얼마나 접속할까?**
    
    물품 대여 서비스는 "매일 쓰는 서비스"가 아닙니다. 필요할 때만 접속하는 특성이 있습니다.
    
    | 서비스 유형 | DAU/MAU 비율 | 특성 |
    | --- | --- | --- |
    | SNS (인스타, 틱톡) | 50~60% | 매일 습관적 사용 |
    | 커머스 (쿠팡) | 20~30% | 필요 시 사용 |
    | 중고거래 (당근) | 15~25% | 필요 시 사용 |
    | **물품 대여 (우리 서비스)** | **20%** | 당근과 유사, 필요 시 사용 |
    
    **DAU 계산**: MAU 500명 × 20% = **DAU 100명**
    
    ---
    
    
    ### 스파이크 트래픽 대비
    
    MVP라도 **예상치 못한 상황**에 대비해야 합니다.
    
    | 시나리오 | 예상 동시접속 | 발생 가능성 |
    | --- | --- | --- |
    | 일반적인 날 | 5~10명 | 높음 |
    | 사내 슬랙에서 화제될 때 | 20~30명 | 중간 |
    | 런칭 이벤트/프로모션 | 30~50명 | 낮음 |
    
    일반 상황만 고려하면 바이럴 발생 시 장애가 발생합니다. 따라서:
    
    - **일반 동시접속**: 10명 (기본 감당)
    - **스파이크 동시접속**: 50명 (특수 상황 대비)
    
    ---
    
    ### 트래픽 산정 요약
    
    | 단계 | 수치 | 산정 근거 |
    | --- | --- | --- |
    | 타깃 시장 | 4,028명 | 카카오 본사 재직자 |
    | 서비스 인지 | 2,000명 (50%) | 사내 바이럴 |
    | 가입자 / MAU | 500명 (25%) | 인지 → 가입 전환, MVP 초기 가입자 ≒ MAU |
    | DAU | 100명 (20%) | 필요 시 사용하는 서비스 특성 |
    | **일반 동시접속** | **10명** | 피크 타임 분석 |
    | **스파이크 동시접속** | **50명** | 바이럴/이벤트 대비 |

### 1.4 아키텍처

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/69893122-8a20-4855-a899-6937373cf4f5" />

### 1.5 클라우드 서비스 선정

- 서울 리전을 제공하고 사용자 점유율이 높은 클라우드 사업자 GCP, AWS, NCP, AWS 를 선정하고 비용을 분석했습니다.
- 모든 가격 비교는 서울 리전 기준으로 진행했으며, 인스턴스 요금제는 할인형을 제외한 온디맨드 가격으로 비교했습니다.
- Arm 기반 , x86 기반 프로세서를 탑재한 Server를 비교합니다.

### 비교 기준

| 항목 | 기준 |
| --- | --- |
| 스펙 | 2 vCPU, 4GB RAM (동일 조건) |
| 리전 | 한국 (서울/Korea) |
| 과금 방식 | 온디맨드 (시간당 과금) |
| 비교 대상 | Burstable 또는 범용 인스턴스 |

### x86 기반 인스턴스 비교

| 클라우드 | 인스턴스 타입 | vCPU | RAM | 프로세서 | 시간당 비용 | 월 비용 (730h) |
| --- | --- | --- | --- | --- | --- | --- |
| **AWS** | t3.medium | 2 | 4GB | Intel Xeon | $0.052 | ~$38 (55,000원) |
| **AWS** | t3a.medium | 2 | 4GB | AMD EPYC | $0.0468 | ~$34(49,200원) |
| **GCP** | e2-medium | 2 | 4GB | Intel/AMD | $0.04298286 | ~$31 (44,800원) |
| NCP(1세대) | c2-g2-h50 | 2 | 4GB | Intel | 96원 | 69,000원 |
| NCP(2세대) | Standard-g1 | 2 | 4GB | Intel | 96 원 | 69,000 원 |
| NCP(3세대) | c2-g3, c2-g3a | 2 | 4GB | Intel/AMD | 110 원 | 78,740 원 |
| **Azure** | B2ls v2 | 2 | 4GB | Intel Xeon | **$0.0478** | ~$34(49,200원) |

---

### ARM 기반 인스턴스 비교

| 클라우드 | 인스턴스 타입 | vCPU | RAM | 프로세서 | 시간당 비용 | 월 비용 (730h) |
| --- | --- | --- | --- | --- | --- | --- |
| **AWS** | t4g.medium | 2 | 4GB | Graviton2 (ARM) | $0.0416 | ~$30(43,400원) |
| **GCP** | Tau T2A | - | - | Asia 서울 리전 미지원 | - | - |
| **NCP** | - | - | - | ARM 미지원 | - | - |
| **Azure** | Bps v2 시리즈 | - | - | Asia 서울 리전 미지원 | - | - |

---

### 전체 비용 비교 요약

| 순위 | 클라우드 | 인스턴스 | 아키텍처 | 월 비용 |
| --- | --- | --- | --- | --- |
| 1 | **AWS** | **t4g.medium** | **ARM** | 43,400원 |
| 2 | GCP | e2-medium | x86 | 44,800원 |
| 3 | Azure | B2ls v2 | x86 | 49,200원 |
| 3 | AWS | t3a.medium | x86 | 49,200원 |
| 5 | AWS | t3.medium | x86 | 55,000원 |
| 6 | NCP | c2-g2-h50 | x86 | 69,000원 |
| 7 | NCP | Standard-g1 | x86 | 69,000원 |
| 8 | NCP | c2-g3, c2-g3a | x86 | 78,740원 |

### 최종적으로 AWS를 선정 이유 :

- 국내 리전(서울)으로 낮은 레이턴시 확보
- AWS 는 가장 많은 사용자 점유율 보이고 있고 AWS 서비스에 필요한 레퍼런스가 풍부합니다.
- 팀원 모두 AWS를 익숙하게 사용해왔기 때문에 러닝 커브가 적습니다.
    - MVP 출시를 위한 빠른 배포라는 목표와 잘 부합합니다.
- 향후 서비스 확장시 다양한 AWS 관리형 서비스와의 통합을 고려했습니다.
- AWS의 t3 가 55,000원으로 비싸지만, Arm 프로세서 기반의 t4g 를 서버로 이용하면 비용절감이 가능하다고 판단했습니다.

### 1.6 ARM (t4g) 선택 시 고려사항

t4g는 x86 대비 20% 저렴하지만, ARM 아키텍처 사용으로 인한 **호환성 이슈**를 인지해야 합니다.

**우리 기술 스택의 ARM 호환성 검토**

| 기술 | ARM 지원 여부 | 비고 |
| --- | --- | --- |
| Java (Spring Boot) | 지원 | OpenJDK ARM64 정식 지원 |
| Node.js (Next.js) | 지원 | v12 이상 ARM64 정식 지원 |
| Python (FastAPI) | 지원 | 문제 없음 |
| MySQL | 지원 | ARM64 공식 이미지 제공 |
| Nginx | 지원 | ARM64 공식 이미지 제공 |

우리 기술 스택은 모두 ARM을 지원하므로 호환성 문제 없음

## 문제점 및 대응 방안


### 도커 관련 호환성 문제

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/140ba976-6534-4733-b30c-96d438419883" />

> 저장소 설치 시 arm64 용 커맨드를 입력해야 합니다.
> 

### 도커 이미지 호환성 문제

- 일부 이미지는 x86-64만 지원하는 경우가 있습니다.
- 해당 부분은 커스텀 이미지만을 사용하는 경우가 많고 대부분의 서비스는 Arm을 지원합니다.
- 만약, 지원하지 않는 이미지를 사용해야 한다면, 해당 이미지와 공개된 도커파일을 가져와서 멀티 플랫폼 이미지 빌드를 해서 사용하면 됩니다.

bash

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64 -t myimage:latest --push .
```

---

### 최종 선택: t4g.large

| 항목 | 선택 | 근거 |
| --- | --- | --- |
| 인스턴스 | **t4g.large** | ARM 호환성 확보됨, 월 20% 비용 절감 |
| 스펙 | 2 vCPU, 8GB RAM | 동시접속 10명(스파이크 50명) 감당 가능 |
| 월 비용 | **~$30 (약 4만원)** | 스타트업 예산에 적합 |

**t4g 선택 이유 요약**

1. **비용 효율**: t3 대비 20% 저렴
2. **호환성 확보**: 우리 기술 스택 모두 ARM 지원
3. **대응 방안 존재**: ARM 미지원 이미지는 buildx로 직접 빌드
---

### EC2 인스턴스 스펙  선정: t4g.medium, large , small

**트래픽 스파이크 시 - 동시접속 50명 + 모든 컴포넌트**를 감당할 수 있는 최소 스펙을 산정합니다.

**각 컴포넌트별 최소 리소스 요구량**:

| 컴포넌트 | RAM 사용량 | 비고 | 참고링크 | 참고링크 2 |
| --- | --- | --- | --- | --- |
| Frontend | 0.3~0.5GB | 빌드된 정적 파일 서빙 | [[250 ram으로 돌렸다는 글](https://community.fly.io/t/high-memory-usage-in-deployed-next-js-project/12954)](https://community.fly.io/t/high-memory-usage-in-deployed-next-js-project/12954) | [[250은 버거웠고 500부터 할만 했다는 글](https://github.com/vercel/next.js/discussions/50112)](https://github.com/vercel/next.js/discussions/50112) |
| Backend | 1GB~ 1.5GB | JVM 힙 최소화 | [[jvm 스레드 다이어트 게시물](https://www.baeldung.com/spring-boot-memory-usage-optimization)](https://www.baeldung.com/spring-boot-memory-usage-optimization) |  |
| Database | 0.8GB | MySQL 기본 설정 |  |  |
|  |  |  |  |  |
| OS/기타 | 0.5GB | 시스템 운영 | [[우분투 실행 시 250-500MB 든다는 글](https://www.quora.com/How-much-RAM-is-sufficient-for-running-Ubuntu)](https://www.quora.com/How-much-RAM-is-sufficient-for-running-Ubuntu) |  |
| **합계** | **약 3.5GB** |  |  |  |


컴포넌트 | RAM 사용량 | 비고 | 참고링크 | 참고링크 2
-- | -- | -- | -- | --
Frontend | 0.3~0.5GB | 빌드된 정적 파일 서빙 | 250 ram으로 돌렸다는 글 | 250은 버거웠고 500부터 할만 했다는 글
Backend | 0.7GB | JVM 힙 최소화 | jvm 스레드 다이어트 게시물 |  
Database | 0.5GB | MySQL 기본 설정 |   |  
  |   |   |   |  
OS/기타 | 0.3GB | 시스템 운영 | 우분투 실행 시 250-500MB 든다는 글 |  
합계 | 약 2.5GB |   |   |  
  |   |   |   |  


<!-- notionvc: 3f89c959-efe3-4691-a5d8-39279ec9d8b7 -->| 컴포넌트 | RAM 사용량 | 비고 | 참고링크 | 참고링크 2 |
| --- | --- | --- | --- | --- |
| Frontend | 0.3~0.5GB | 빌드된 정적 파일 서빙 | [[250 ram으로 돌렸다는 글](https://community.fly.io/t/high-memory-usage-in-deployed-next-js-project/12954)](https://community.fly.io/t/high-memory-usage-in-deployed-next-js-project/12954) | [[250은 버거웠고 500부터 할만 했다는 글](https://github.com/vercel/next.js/discussions/50112)](https://github.com/vercel/next.js/discussions/50112) |
| Backend | 0.7GB | JVM 힙 최소화 | [[jvm 스레드 다이어트 게시물](https://www.baeldung.com/spring-boot-memory-usage-optimization)](https://www.baeldung.com/spring-boot-memory-usage-optimization) |  |
| Database | 0.5GB | MySQL 기본 설정 |  |  |
|  |  |  |  |  |
| OS/기타 | 0.3GB | 시스템 운영 | [[우분투 실행 시 250-500MB 든다는 글](https://www.quora.com/How-much-RAM-is-sufficient-for-running-Ubuntu)](https://www.quora.com/How-much-RAM-is-sufficient-for-running-Ubuntu) |  |
| **합계** | **약 2.5GB** |  |  |  |
|  |  |  |  |  |



**사용하는 메모리 계산**

mongo와 mysql 이외에도 사용되는 메모리가 있을 것을 감안하여, 평균 동시 접속자 1명당 0.1GB를 사용할 것으로 산정하겠다.


현재 트래픽 받기 전을 기준으로 했을 때, 기본 메모리 사용량이 2.5GB 수준이다.

안정적인 서비스를 위한 메모리 목표 사용량을 80% 이하로 기준하고 비교한 결과,

4GB : 

- 동시접속자 5-6명 예상

8GB :

- 안정적인 서비스를 위한 메모리 목표 사용량을 80% 이하로 기준했을 때, 동시접속자 40명 정도 까지는 안정적으로 수용할 수 있을 것으로 추정된다.

[[보통 jvm은 메모리의 70프로정도 잡으라는 글](https://techdocs.broadcom.com/us/en/ca-enterprise-software/it-operations-management/capacity-management/2-9-2/installing/capacity-command-center/post-installation-tasks/increase-jvm-heap-size.html)](https://techdocs.broadcom.com/us/en/ca-enterprise-software/it-operations-management/capacity-management/2-9-2/installing/capacity-command-center/post-installation-tasks/increase-jvm-heap-size.html)

<details>
<summary>서버 메모리 부하 테스트 및 수용량 실험</summary>
<br>

### 1. 초기 환경 및 베이스라인 (Baseline)
* 서버 스펙: RAM 8GB
* 초기 메모리 총 사용량: 약 2.5GB (트래픽 유입 전)
  * MySQL: 476MB (Buffer Pool 128MB 포함 / 순수 오버헤드 약 350MB)
  * WAS: 709MB
  * 기타: MongoDB(100MB+), Tomcat Thread(10MB), OS 기본 점유 등 포함

### 2. 부하 테스트 결과 (VUs 10 기준)
| 시나리오 | 대상 | 피크 메모리 (Peak) | 메모리 상승폭 (Delta) |
| :--- | :--- | :--- | :--- |
| 쓰기 작업 | MySQL | ~900 MB | + 0.55 GB |
| (Write) | WAS | ~900 MB | + 0.20 GB |
| 읽기 작업 | MySQL | ~1.3 GB | + 0.95 GB |
| (Read) | WAS | ~1.3 GB | + 0.60 GB |

> 관측 결과: 동일 VUs(10) 기준, 조회(Read) 작업이 쓰기 작업 대비 순간적인 메모리 스파이크가 약 1.4~1.5배 더 높게 발생함.

### 3. 수용량 산정
① 사용자 당 리소스 비용 산정
* MySQL/WAS 상승분을 1인당 0.1GB로 산정.

② 최대 수용 동시 접속자 수 (Concurrent Users)
* 목표 안정성 기준: 전체 메모리의 75% (Socket 연결 및 스파이크 대비 여유분 확보)
* 산식: (전체 8GB × 0.75 - 초기 2.5GB) ÷ 1인당 0.1GB
* 결론:
  > 안정적인 서비스를 위해 동시 접속자 약 40명 수용 가능할 것으로 추정

[[보통 jvm은 메모리의 70프로정도 잡으라는 글](https://techdocs.broadcom.com/us/en/ca-enterprise-software/it-operations-management/capacity-management/2-9-2/installing/capacity-command-center/post-installation-tasks/increase-jvm-heap-size.html)](https://techdocs.broadcom.com/us/en/ca-enterprise-software/it-operations-management/capacity-management/2-9-2/installing/capacity-command-center/post-installation-tasks/increase-jvm-heap-size.html)

</details>


**인스턴스 비교**:

| 인스턴스 | vCPU | RAM | 월 비용 |
| --- | --- | --- | --- |
| t4g.medium | 2 | 4GB | 34,000 |
| **t4g.large** | **2** | 8GB | 69,000 |

**선택: t4g.large (2 vCPU, 8GB RAM)** 

- 월 비용 약 6.9만원으로 스타트업 예산에 적합
- 동시접속 50명 + 모든 컴포넌트 운영 가능
- 약 2.5GB 여유 공간으로 예상치 못한 부하 대응

### **1.4 아키텍처 선택 근거**

### **인스턴스 스펙 선정: 비용 vs 안정성 트레이드오프**

**고민한 두 가지 선택지**:

| **선택지** | **스펙** | **월 비용** | **장점** | **단점** |
| --- | --- | --- | --- | --- |
| **A. 터지면 대응** | t4g.medium (2 vCPU, 4GB) | ~3.4만원 | 최소 비용  | 바이럴 시 바로 장애 → 서비슷 신뢰도 하락 |
| **B. 버퍼 확보** | t4g.large (2 vCPU, 8GB) | ~6.9만원 | 안정적 운영 가능 | 월 고정 지출 비용 3.5만원 증가 |

**각 선택지의 리스크**:

- **A 선택 시**: 런칭 이벤트나 사내 슬랙에서 화제가 됐을 때 서버가 터지면 초기 사용자들의 신뢰를 잃고 재방문율이 급락할 수 있음
- **B 선택 시**: 아직 검증도 안 된 서비스에 월3만원을 더 투자하는 것이 부담이 될 수 도 있음.부담

### **우리의 선택: t4g.Large**

| **항목** | **내용** |
| --- | --- |
| 스펙 | t4g.Large (2 vCPU, 8GB RAM) |
| 월 비용 | 6.9만원 |
| 운영 방식 | FE + BE + DB를 최대한 효율적으로 운영 |

**선택 이유**:

1. **유저 신뢰 확보가 우선**
    - MVP라도 런칭 때 서버가 터지면 서비스 신뢰도가 떨어짐
    - 초기 사용자 경험이 서비스 성패를 좌우함
    - 최소한의 신뢰성은 확보해야 한다고 판단
2. **월 3만원 미만은 허용 가능한 수준**
    - 스타트업 예산 기준, 월 3만원 고정 지출은 감당 가능하다고 판단
3. **t4g Burstable 특성 활용**
    - t4g 인스턴스는 평소 사용량이 낮으면 CPU 크레딧이 축적됨
    - 피크 시간에 축적된 크레딧으로 버스트 성능 발휘
    - MVP 특성상 평소 트래픽은 낮고 가끔 피크가 발생하는 패턴에 적합

### **2. 아키텍처 구성**

**Public Subnet - 단일 EC2 인스턴스 (t3.medium)**

| **구성 요소** | **기술 스택** | **역할** |
| --- | --- | --- |
| Reverse Proxy | Nginx | 도메인 기반 라우팅, SSL 처리 |
| Frontend | Next.js | 정적 파일 서빙, SSR |
| Backend | Spring Boot | REST API, 비즈니스 로직 |
| AI Server | FastAPI (Python) | 이미지 분석 API |
| Database | MySQL | 데이터 저장 |

### **2.2 요청 흐름**

```bash
사용자 → Route 53 (DNS) → Internet Gateway → Nginx
    ├── / → Next.js (Frontend)
    ├── /api → Spring Boot (Backend) → MySQL
    └── /ai → FastAPI (AI Server) → MySQL
```

### **2.3 배포 전/후 상태**

**배포 전 (정상 운영 상태)**

| **구성 요소** | **상태** | **포트** |
| --- | --- | --- |
| Nginx | Running | 80, 443 |
| Next.js | Running | 3000 |
| Spring Boot | Running | 8080 |
| FastAPI | Running | 5000 |
| MySQL | Running | 3306 |

**배포 중 (서비스 중단 상태)**

| **구성 요소** | **상태** | **비고** |
| --- | --- | --- |
| Nginx | Running | 유지 (503 응답 반환) |
| Next.js | Deploying | 빌드 파일 교체 중 |
| Spring Boot | Stopped | JAR 교체 후 재시작 |
| FastAPI | Stopped | 코드 교체 후 재시작 |
| MySQL | Running | 유지 |

**배포 후 (정상 운영 복귀)**

| **구성 요소** | **상태** | **확인 사항** |
| --- | --- | --- |
| Nginx | Running | 라우팅 정상 |
| Next.js | Running | 페이지 로딩 확인 |
| Spring Boot | Running | /api 헬스체크 |
| FastAPI | Running | /ai/ping 헬스체크 |
| MySQL | Running | 커넥션 정상 |

## **3. 배포 절차 설명서**

### **3.1 배포 시점 정책**

| **항목** | **정책** | **근거** |
| --- | --- | --- |
| **배포 시간대** | 수요일 새벽 3시~ 4시 | 사용자가 비교적 없는 새벽 시간에 빅뱅 배포 |
| **배포 빈도** | 주 1~2회 | MVP 단계 |
| **긴급 배포** | 크리티컬 버그 발생 시 즉시 | 사전 공지 후 진행 |

**왜 03:00 이후인가?**

- DAU 100명 기준 03시 이후 예상 접속자 : 3명
- 5분 다운타임이 영향을 미치는 사용자 최소화

### **3.2 담당자 역할 정의**

| **역할** | **담당자** | **책임** |
| --- | --- | --- |
| **배포 실행자** | 인프라 담당 (1명) | SSH 접속, 배포 스크립트 실행, 서비스 재시작 |
| **배포 검증자** | 백엔드/프론트 담당 (1명) | 배포 후 기능 테스트, 헬스체크 확인 |
| **롤백 판단자** | 인프라 담당 (1명) | 장애 발생 시 롤백 여부 결정 |

### **3.3 단계별 배포 절차**

### **1단계 : 사전 준비 (배포 D-1 ~ 당일)**

| **단계** | **작업** | **담당** | **소요 시간** |
| --- | --- | --- | --- |
| 1-1 | develop → main 브랜치 PR 생성 | 개발자 | - |
| 1-2 | 코드 리뷰 완료 | 팀원 | - |
| 1-3 | main 브랜치 머지 | 개발자 | - |
| 1-4 | 로컬 빌드 및 테스트 | 개발자 | 10분 |
| 1-5 | 빌드 산출물 준비 (JAR, build 폴더) | 개발자 | 5분 |

### **2단계 : 배포 실행**

| 단계 | 작업 | 명령어 | 소요 시간 |
| --- | --- | --- | --- |
| 2-1 | EC2 SSH 접속 | `ssh -i key.pem ubuntu@<IP>` | 30초 |
| 2-2 | 배포 파일 업로드 | `scp app_new.jar build_new/ ai-server_new/ ubuntu@<IP>:/home/ubuntu/` | 1분 |
| 2-3 | **배포 스크립트 실행** | `./deploy.sh` | 3분 |
| 2-4 | 헬스체크 자동 실행 | (deploy.sh 내부에서 자동 실행) | 1~2분 |

**예상 다운타임: 약 3~5분**

### **3단계: 사후 확인**

| 단계 | 작업 | 확인 방법 | 소요 시간 |
| --- | --- | --- | --- |
| 3-1 | 서비스 상태 확인 | `sudo systemctl status backend aiservice` | 30초 |
| 3-2 | 프론트 페이지 확인 | 브라우저에서 주요 페이지 접속 | 1분 |
| 3-3 | 주요 기능 테스트 | 로그인, 물품 등록, 검색 테스트 | 2분 |
| 3-4 | 로그 확인 | `journalctl -u backend -f` | 1분 |

### 

### 3.4 배포 체크리스트

| 단계 | 체크 항목 | 확인 |
| --- | --- | --- |
| **사전** | main 브랜치 머지 완료 | ☐ |
|  | 로컬 빌드 성공 | ☐ |
|  | 로컬 테스트 통과 | ☐ |
|  | 빌드 산출물 준비 (JAR, build/) | ☐ |
|  | 팀원 배포 공지 완료 | ☐ |
| **실행** | EC2 SSH 접속 성공 | ☐ |
|  | 배포 파일 업로드 완료 | ☐ |
|  | deploy.sh 실행 완료 | ☐ |
|  | 헬스체크 통과 (자동) | ☐ |
| **사후** | 프론트 페이지 정상 로딩 | ☐ |
|  | 주요 기능 테스트 통과 | ☐ |
|  | 에러 로그 없음 확인 | ☐ |

### **3.5 예상 소요 시간 및 다운타임**

| **구분** | **시간** |
| --- | --- |
| 사전 준비 | 15분 |
| 배포 실행 | 5분 |
| 사후 확인 | 5분 |
| **총 소요 시간** | **약 25분** |
| **다운타임** | **약 3~5분** |

### 3.6 배포 스크립트

배포 과정의 휴먼 에러를 줄이기 위해 스크립트를 작성했습니다.

| 스크립트 | 용도 | 설명 |
| --- | --- | --- |
| `deploy.sh` | 배포 실행 | 백업 → 서비스 중지 → 파일 교체 → 서비스 시작 → 헬스체크 |
| `health_check.sh` | 헬스체크 | Spring Boot 웜업 대기, 반복 체크 (최대 150초) |
| `rollback.sh` | 롤백 | 백업 버전으로 복원 |

### deploy.sh

```bash
#!/bin/bash

# 배포 스크립트 v1.0
# 사용법: ./deploy.sh

set -e  # 에러 발생 시 스크립트 중단

echo "=========================================="
echo "🚀 배포 시작: $(date)"
echo "=========================================="

# 변수 설정
BACKUP_DATE=$(date +%Y%m%d_%H%M%S)
APP_DIR="/home/ubuntu"
WEB_DIR="/var/www/html"
AI_DIR="/home/ubuntu/ai-server"

# 1. 백업
echo "[1/7] 📦 현재 버전 백업 중..."
cp -r $APP_DIR/app.jar $APP_DIR/app_backup_$BACKUP_DATE.jar 2>/dev/null || echo "JAR 백업 스킵 (파일 없음)"
cp -r $AI_DIR $APP_DIR/ai-server_backup_$BACKUP_DATE 2>/dev/null || echo "AI 서버 백업 스킵"

echo "[2/7] 💾 DB 백업 중..."
mysqldump -u dev_user -p'password' moa_db > $APP_DIR/db_backup_$BACKUP_DATE.sql

# 2. 서비스 중지
echo "[3/7] ⏹️ 서비스 중지 중..."
sudo systemctl stop backend || echo "backend 이미 중지됨"
sudo systemctl stop aiservice || echo "aiservice 이미 중지됨"

# 3. 파일 배포 (로컬에서 scp로 업로드된 파일 이동)
echo "[4/7] 📂 파일 배포 중..."
if [ -f "$APP_DIR/app_new.jar" ]; then
    mv $APP_DIR/app_new.jar $APP_DIR/app.jar
    echo "  - Backend JAR 배포 완료"
fi

if [ -d "$APP_DIR/build_new" ]; then
    rm -rf $WEB_DIR/*
    cp -r $APP_DIR/build_new/* $WEB_DIR/
    rm -rf $APP_DIR/build_new
    echo "  - Frontend 빌드 배포 완료"
fi

if [ -d "$APP_DIR/ai-server_new" ]; then
    rm -rf $AI_DIR
    mv $APP_DIR/ai-server_new $AI_DIR
    echo "  - AI 서버 배포 완료"
fi

# 4. 서비스 시작
echo "[5/7] ▶️ 서비스 시작 중..."
sudo systemctl start backend
sudo systemctl start aiservice

# 5. 헬스체크 (Spring Boot 웜업 대기)
echo "[6/7] 🏥 헬스체크 중 (Spring Boot 웜업 대기)..."
./health_check.sh

# 6. 완료
echo "[7/7] ✅ 배포 완료: $(date)"
echo "=========================================="
```

### health_check.sh

Spring Boot는 JVM 기반이므로 서비스 시작 후 **웜업 시간**이 필요합니다. 단순히 `systemctl start` 직후 curl을 한 번만 날리면, 아직 서비스가 준비되지 않아 실패할 수 있습니다.

SpringBoot 워밍업 시간

| 단계 | 소요 시간 | 설명 |
| --- | --- | --- |
| JVM 시작 | 5~10초 | 클래스 로딩 |
| Spring Context 초기화 | 10~30초 | Bean 생성, DI |
| DB 커넥션 풀 생성 | 5~10초 | 커넥션 확보 |
| JIT 컴파일 웜업 | 10~30초 | 첫 요청 처리 시 최적화 |
| **총 웜업 시간** | **30초~1분+** | 환경에 따라 다름 |

따라서 **5초 간격으로 최대 30회(150초) 반복 체크**하여 서비스가 완전히 준비될 때까지 대기합니다.

```bash
#!/bin/bash

# 헬스체크 스크립트
# Spring Boot 웜업 시간을 고려하여 반복 체크

set -e

# 설정
MAX_RETRY=30          # 최대 재시도 횟수
RETRY_INTERVAL=5      # 재시도 간격 (초)
BACKEND_URL="http://localhost:8080/api/health"
AI_URL="http://localhost:5000/ai/ping"

echo "🏥 헬스체크 시작..."
echo "  - 최대 대기 시간: $((MAX_RETRY * RETRY_INTERVAL))초"

# Backend 헬스체크
echo ""
echo "📡 Backend 헬스체크 중..."
for i in $(seq 1 $MAX_RETRY); do
    HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" $BACKEND_URL 2>/dev/null || echo "000")
    
    if [ "$HTTP_STATUS" = "200" ]; then
        echo "  ✅ Backend 정상 (시도: $i회, 응답: $HTTP_STATUS)"
        break
    else
        echo "  ⏳ Backend 대기 중... (시도: $i/$MAX_RETRY, 응답: $HTTP_STATUS)"
        if [ $i -eq $MAX_RETRY ]; then
            echo "  ❌ Backend 헬스체크 실패!"
            exit 1
        fi
        sleep $RETRY_INTERVAL
    fi
done

# AI Server 헬스체크
echo ""
echo "🤖 AI Server 헬스체크 중..."
for i in $(seq 1 $MAX_RETRY); do
    HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" $AI_URL 2>/dev/null || echo "000")
    
    if [ "$HTTP_STATUS" = "200" ]; then
        echo "  ✅ AI Server 정상 (시도: $i회, 응답: $HTTP_STATUS)"
        break
    else
        echo "  ⏳ AI Server 대기 중... (시도: $i/$MAX_RETRY, 응답: $HTTP_STATUS)"
        if [ $i -eq $MAX_RETRY ]; then
            echo "  ❌ AI Server 헬스체크 실패!"
            exit 1
        fi
        sleep $RETRY_INTERVAL
    fi
done

# 최종 확인
echo ""
echo "=========================================="
echo "🎉 모든 서비스 헬스체크 통과!"
echo "=========================================="
```

### rollback.sh

```bash

# 롤백 스크립트
# 사용법: ./rollback.sh [백업날짜]
# 예시: ./rollback.sh 20250107_030000

set -e

BACKUP_DATE=$1
APP_DIR="/home/ubuntu"

if [ -z "$BACKUP_DATE" ]; then
    echo "❌ 사용법: ./rollback.sh [백업날짜]"
    echo "   예시: ./rollback.sh 20250107_030000"
    echo ""
    echo "📂 사용 가능한 백업 목록:"
    ls -la $APP_DIR | grep backup
    exit 1
fi

echo "=========================================="
echo "🔄 롤백 시작: $(date)"
echo "   백업 버전: $BACKUP_DATE"
echo "=========================================="

# 1. 서비스 중지
echo "[1/4] ⏹️ 서비스 중지 중..."
sudo systemctl stop backend || true
sudo systemctl stop aiservice || true

# 2. 백업 파일 복원
echo "[2/4] 📦 백업 파일 복원 중..."
if [ -f "$APP_DIR/app_backup_$BACKUP_DATE.jar" ]; then
    cp $APP_DIR/app_backup_$BACKUP_DATE.jar $APP_DIR/app.jar
    echo "  - Backend JAR 복원 완료"
else
    echo "  ⚠️ Backend 백업 파일 없음"
fi

if [ -d "$APP_DIR/ai-server_backup_$BACKUP_DATE" ]; then
    rm -rf $APP_DIR/ai-server
    cp -r $APP_DIR/ai-server_backup_$BACKUP_DATE $APP_DIR/ai-server
    echo "  - AI 서버 복원 완료"
else
    echo "  ⚠️ AI 서버 백업 파일 없음"
fi

# 3. 서비스 시작
echo "[3/4] ▶️ 서비스 시작 중..."
sudo systemctl start backend
sudo systemctl start aiservice

# 4. 헬스체크
echo "[4/4] 🏥 헬스체크 중..."
./health_check.sh

echo "=========================================="
echo "✅ 롤백 완료: $(date)"
echo "=========================================="
```

### 3.7 롤백 절차

배포 후 장애 발생 시 롤백 스크립트를 실행합니다.

```bash
# 사용 가능한 백업 목록 확인
ls -la /home/ubuntu | grep backup

# 롤백 실행
./rollback.sh 20250107_030000
```

**롤백 소요 시간: 약 2~3분** (헬스체크 포함)

---

## 4. 한계 분석

### 4.1 배포 방식의 한계

| 한계 | 설명 | 영향 |
| --- | --- | --- |
| **배포 중 서비스 중단** | 서비스 중지 → 파일 교체 → 재시작 과정에서 다운타임 발생 | 3~5분간 사용자 접속 불가 |
| **휴먼 에러 가능성** | 스크립트로 자동화했으나, 파일 업로드 등 수작업 존재 | 배포 실패 또는 장애 발생 |
| **롤백 복잡성** | 백업 버전 확인 후 수동 롤백 필요 | 롤백에 추가 시간 소요 |
| **배포 표준화 미흡** | 스크립트로 개선했으나, CI/CD 대비 제한적 | 재현성, 유지보수성 저하 |

### 4.2 아키텍처의 한계

| 한계 | 설명 | 영향 |
| --- | --- | --- |
| **AI 리소스 경합** | 이미지 분석 시 CPU/RAM 급증 | 동시 업로드 시 전체 서버 느려짐 |
| **단일 장애점 (SPOF)** | 인스턴스 장애 시 전체 서비스 중단 | 복구 전까지 서비스 불가 |
| **스케일 불가** | 트래픽 급증 시 수평 확장 불가 | 스파이크 트래픽(50명 초과) 시 장애 |
| **DB 보안 취약** | Public Subnet에 DB 노출 | 보안 사고 위험 |

---

## 5. 향후 개선 방향

MVP 운영 중 문제가 발생하거나 서비스가 성장하면 다음과 같이 개선할 예정입니다.

### 5.1 단기 개선 (서비스 성장 시)

| 개선 사항 | 트리거 조건 | 기대 효과 |
| --- | --- | --- |
| **AI 서버 GCP 분리** | AI 리소스 경합으로 장애 발생 시 | 메인 서버 안정성 확보, GCP $300 크레딧 활용 |
| **DB Private Subnet 이동** | 보안 감사 또는 데이터 증가 시 | 보안 강화, DB 독립 관리 |

### 5.2 중장기 개선 (서비스 안정화 후)

| 개선 사항 | 기대 효과 |
| --- | --- |
| **CI/CD 파이프라인 구축** | 휴먼 에러 제거, 배포 자동화 |
| **무중단 배포**  | 다운타임 제로 |
| **컨테이너화**  | 환경 일관성 |
| **3-Tier Architecture** | 보안 강화, 장애 격리 |

---

## 6.요약

| 항목 | 선택 | 근거 |
| --- | --- | --- |
| 배포 방식 | Big Bang 수작업 배포 | 2주 내 MVP 출시, 인프라 구축 시간 최소화 |
| 서버 구성 | 단일 인스턴스 (FE + BE + DB + AI) | 관리 포인트 최소화, 빠른 출시 |
| 클라우드 | AWS | 레퍼런스 풍부, 팀 경험, 확장성 |
| 인스턴스 | t4g.large (ARM, Graviton2) | 월 4만원, x86 대비 20% 비용 절감, ARM 호환성 확보 |
| 다운타임 허용 | 3~5분 | DAU 100명 규모, 심야 배포로 영향 최소화 |
| 배포 자동화 | 스크립트 (deploy.sh, health_check.sh) | 휴먼 에러 감소, CI/CD 전 단계 |
| 향후 개선 | AI 서버 GCP 분리 검토 | 리소스 경합 문제 발생 시 |