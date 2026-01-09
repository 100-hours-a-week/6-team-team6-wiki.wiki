# 빌리지 Backend Wiki

### [서비스 바로가기]()
[Backend Repository](https://github.com/100-hours-a-week/6-team-team6-be)

<br />

## 목차
> - [ERD](#ERD)
> - [테이블 정의서](#테이블-정의)
> - [트러블 슈팅](#트러블-슈팅)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

## ERD
> [ERD 이미지 또는 링크 삽입](https://www.erdcloud.com/d/QGeurKrvAhDgt6PxZ)

<br />

## 테이블 정의서

<details>
<summary> user </summary>
<br />

* 사용자 인증 정보를 담고 있는 테이블
<br />

### 필드 정의
|필드 이름|데이터 타입|길이|null 여부|기본값|설명|
|-------|--------|---|--------|----|---|
|id  | bigint | | NOT NULL| | 테이블 PK, auto_increase 값|
|login_id|varchar|50|NOT NULL| | 로그인할 때 사용하는 아이디 값|
|password|varchar|100|NOT NULL| | 로그인할 때 사용하는 비밀번호의 인코딩 값|
|avatar_url|varchar|250|NOT NULL| | 사용자의 프로필 이미지의 url|
|created_at|datetime| |NOT NULL| | 계정 생성 일자|
|updated_at|datetime| |NOT NULL| | 계정 프로필 변경 일자|
|deleted_at|datetime| |NULL|NULL|계정 탈퇴 일자|

### 제약 조건
|제약 조건 이름|유형|필드 이름|설명|
|-----------|---|------|---|
|pk-user|Primary Key| id | 기본 키|
|unique-login_id|UNIQUE| login_id| 로그인 아이디는 중복 불가|

### 인덱스
|인덱스 이름| 필드 이름 | 인덱싱 이유|
|--|--|
|idx-login_id|login_id|로그인 시 로그인 아이디로 사용자의 정보를 조회함|

### 관계
|참조 테이블| 참조 필드 | 관계 유형|참조 작업|
|--|--|--|--|
|membership|id | 일대다 | ON DELETE CASCADE |

</details>

---

<details>
<summary> group </summary>
<br />

* 그룹에 대한 정보를 담고 있는 테이블
<br />

### 필드 정의
|필드 이름|데이터 타입|길이|null 여부|기본값|설명|
|-------|--------|---|--------|----|---|
|id|bigint| | NOT NULL | | 기본 PK, auto-increase|
|cover_image_url| varchar | 250 | NOT NULL | | 그룹 커버 이미지의 url 값 |
|name | varchar | 30 | NOT NULL | | 그룹의 이름 |
|member_count | smallint | | NOT NULL | | 이 그룹에 소속된 그룹원의 수 |
|deleted_at | datetime | | NULL | NULL | 그룹의 비활성화 시각 |

### 제약 조건
|제약 조건 이름|유형|필드 이름|설명|
|--|--|--|--|
|pk-group|Primary Key| id | 기본 키|

### 인덱스
|인덱스 이름| 필드 이름 | 인덱싱 이유|
|--|--|
|idx-name-id|(name, id)|그룹을 조회할 때 이름의 사전식 정렬 기준으로 조회함|

### 관계
|참조 테이블| 참조 필드 | 관계 유형|참조 작업|
|--|--|--|--|
|membership|id|일대다|ON DELETE CASCADE|
|invitation|id|일대일|ON DELETE CASCADE|



* group이 member_count를 들고 있는 이유 : 그룹에 속한 '인원 수'에 대한 책임은 그룹에게 있다고 판단
  * 그룹 엔티티는 그룹에 대한 정합성 검증 책임을 가짐 -> 그룹의 인원 수 검증 또한 그룹이 해야 함.
  * 가입/탈퇴에서 membership 과의 정합성은 어떻게 처리? -> group과 membership 은 같은 도메인 컨텍스트에 속함 -> 트랜잭션 처리를 통해 원자성 문제 해결이 가능함 
  * 강한 일관성을 가져야함 -> 락을 통해 동시성 제어가 필요 -> 가입과 탈퇴는 요청 빈도가 높지 않을 것으로 판단 -> 낙관적 락을 통해 동시성 제어
* 현재 정책에는 없지만 추후 추가 기능에서 '그룹원'을 조회해야한다면? : 어느 그룹에 누가 속해있는지에 대한 판단은 membership에게 있음 -> group이 member list를 들고 있을 필요 없음

</details>

---

<details>
<summary> membership </summary>
<br />

* 그룹에 소속되어 있는 사용자의 정보를 알기 위한 테이블이다.
* 한 명의 사용자가 같은 그룹에 재가입해도 다르게 식별된다.
* (group, user)에 대해서 active된 membership은 0개 혹은 1개만을 만족한다.

<br />

### 필드 정의
|필드 이름|데이터 타입|길이|null 여부|기본값|설명|
|-------|--------|---|--------|----|---|
| id | bigint | | NOT NULL | | PK, auto-increase|
|user_id|bigint| | NOT NULL | | FK, user 테이블의 id |
|group_id|bigint| | NOT NULL | |FK, group 테이블의 id |
|nickname|varchar|20|NOT NULL| | 그룹에서 사용하는 닉네임 |
|left_at|datetime| | NULL | null | 그룹에서 탈퇴한 시각 |
|created_at|datetime| | NOT NULL | | 그룹 가입 시각 |
|updated_at|datetime| | NOT NULL | | 프로필 업데이트 시각 |

### 제약 조건
|제약 조건 이름|유형|필드 이름|설명|
|--|--|--|--|
|pk-membership_id|PK|id|기본 키|
|fk-user_id|FK|user_id|외래 키|
|fk-group_id|FK|group_id|외래 키|
|unique-group_id-user_id-left_at|UNIQUE|(group_id, user_id, left_at)|유니크 값|


### 인덱스
|인덱스 이름| 필드 이름 | 인덱싱 이유|
|---|--|--|
|idx-user_id-group_id-left_at|(user_id, group_id, left_at) | 아래에 첨부|

인덱스 순서 이유 
* 멤버십은 대부분 그룹에 사용자가 속해있냐를 확인함 -> where 조건으로 group_id = :group and user_id = :user 임 -> 동등한 조건 레벨이기에 순서는 크게 상관 없다라고 판단
* left_at이 들어간 이유: 서비스 정책 상 같은 사용자가 같은 그룹에 재가입이 허용됨 -> 그러나 재가입을 해도 다른 그룹원으로 식별됨(한 사용자는 동일한 그룹에 대해 유일하게 소속될 수 있음) -> 이 때문에 (group_id, user_id)가 UNIQUE가 아님 -> 현재 활성화된 멤버십을 식별하기 위해 조건으로 left_at이 null인 조건을 찾아야함. 이 조건이 쿼리에 포함되기에 left_at도 인덱스 요소로 추가

### 관계
|참조 테이블| 참조 필드 | 관계 유형|참조 작업|
|--|--|--|--|
|post|id|일대다|ON DELETE CASCADE|
|chatroom|id|일대다|ON DELETE CASCADE|
|keyword_subscription|id|일대다| ON DELETE CASCADE|

</details>


---

<details>
<summary> invitation </summary>
<br />

* 그룹에 외부인을 가입시키기 위한 초대장의 데이터를 저장하는 테이블이다.
* token으로 초대장에 대한 유효성을 검증한다.
<br />

### 필드 정의
|필드 이름|데이터 타입|길이|null 여부|기본값|설명|
|-------|--------|---|--------|----|---|
|id|bigint| | NOT NULL | | PK, auto-increase|
|group_id|bigint | |NOT NULL | | FK, group의 id 값|
|token|varchar(100)| | NOT NULL | | 무작위 난수 값 |
|created_at|datetime| | NOT NULL | | 초대장 생성 시각 |
|deleted_at|datetime| | NULL | null | 초대장 파기 시각 |

### 제약 조건
|제약 조건 이름|유형|필드 이름|설명|
|--|--|--|--|
|pk-invitation_id|PK|id|기본 키|
|fk-group_id|FK|group_id|외래 키|
|unique-token|UNIQUE|token|유니크 값|

### 인덱스
|인덱스 이름| 필드 이름 | 인덱싱 이유|
|--|--|
|idx-token|token|그룹에 가입을 하는 사용자는 token 값을 통해 유효 검증을 하고 그룹에 가입함|

### 관계
|참조 테이블| 참조 필드 | 관계 유형|참조 작업|
|--|--|--|--|

* group과 일대일 관계인데 별개의 엔티티로 분리한 이유 : 확장성 고려
  * 서비스는 프라이빗 그룹 별 기능을 제공 -> 현재는 그룹 별로 정적 링크를 통해 가입이 가능 -> 가입에 대한 보안 기능이 추가될 확률이 높음 -> 이는 곧 group과 일대다 관계로 변할 확률이 높고, 토큰에 대한 유효 기간이나 일회성 사용 여부에 대한 필드가 추가될 가능성이 큼.
  * 확장성을 고려해서 저런 그룹 초대 관련한 필드를 group이 들고 있으면 group이 가지는 책임이 과해진다고 판단하여 그룹 초대의 책임을 가지는 invitation 엔티티로 분리

</details>

---

<details>
<summary> post </summary>
<br />

* 게시글에 대한 정보를 담는 테이블이다.
* 게시글은 그룹에 귀속되어 있다.

<br />

### 필드 정의
|필드 이름|데이터 타입|길이|null 여부|기본값|설명|
|-------|--------|---|--------|----|---|
|id|bigint| | NOT NULL| | PK, auto-increase|
|seller_id|bigint| | NOT NULL | FK, membership의 id 값|
|title | varchar|50|NOT NULL | 게시글의 제목 |
|content | varchar|2000| NOT NULL | 게시글의 본문 내용|
|rental_fee|decimal| | NOT NULL | 0 | 원화 기준의 대여 금액, 추후 외화 도입 시 금액의 소수점 문제 방지를 위해 decimal 타입 선택 |
|fee_unit|varchar|10|NOT NULL | '시간' | '시간'과 '일' 중 필수 선택, 대여의 단위가 됨 |
|rental_status|varchar|10|NOT NULL | '대여 가능' | '대여 가능'과 '대여 중' 중 필수 선택, 현재 이 물품이 대여 중인지에 대한 여부 필드|
|image_count | tinyint | NOT NULL | | 게시글에 업로드한 이미지의 개수 |
|created_at | datetime| NOT NULL | | 게시글 생성 시각 |
|updated_at | datetime| NOT NULL | | 게시글 수정 시각 |
|deleted_at | datetime| NULL | null | 게시글 삭제 시각|

### 제약 조건
|제약 조건 이름|유형|필드 이름|설명|
|--|--|--|--|
|pk-post_id|PK|id|기본 키|
|fk-seller_id|FK|seller_id|외래 키|

### 인덱스
|인덱스 이름| 필드 이름 | 인덱싱 이유|
|--|--|

인덱스 미정 : 게시글에 대한 조회는 '사용자 기준 작성한 게시글'과 '그룹 기준 등록된 게시글' 기능이 있음.
'그룹 기준 등록된 게시글'을 고려했을 때, 현재 엔티티는 seller인 membership만 들고있는데 membership 에 인덱스를 걸면 이 엔티티에서 참조하는 group에 대해 인덱스처럼 사용되려면 어떻게 처리해야하는지 고민 필요.

### 관계
|참조 테이블| 참조 필드 | 관계 유형|참조 작업|
|--|--|--|--|
|post-image|id|일대다|ON DELETE CASCADE|
|chatroom|id|일대다|ON DELETE CASCADE|

* 대여 관련 도메인을 엔티티로 따로 뺴도 되지 않냐? 
  * 그 부분도 고려를 했지만 현재는 대여 관련된 정책이 작고 당장은 변화가 없을 것으로 생각해 일단은 post에서 담당하는 것으로 결정

</details>

---

<details>
<summary> post_image </summary>
<br />

* 게시글에 등록되는 이미지들의 url을 저장하기 위한 테이블이다.
* sort_order를 통해 게시글에 등록된 여러 장의 이미지의 순서를 보장한다.

<br />

### 필드 정의
|필드 이름|데이터 타입|길이|null 여부|기본값|설명|
|-------|--------|---|--------|----|---|
|id|bigint| | NOT NULL | | PK, auto-increase|
|post_id|bigint| | NOT NULL | FK, post의 id 값|
|image_url|varchar|250|NOT NULL | | 이미지의 url 값|
|sort_order|tinyint| | NOT NULL | | 이미지의 순서를 정렬하기 위한 숫자 값|
|created_at|datetime| | NOT NULL | | 이미지 생성 시각|
|updated_at|datetime| | NOT NULL | | 이미지 수정 시각|
|deleted_at|datetime| | NULL | null | 이미시 삭제 시각|

### 제약 조건
|제약 조건 이름|유형|필드 이름|설명|
|--|--|--|--|
|pk-post_image_id|PK|id|기본 키|
|fk-post_id|FK|post_id|외래 키|


### 인덱스
|인덱스 이름| 필드 이름 | 인덱싱 이유|
|--|--|
|idx-post_id-sort_order-deleted_at| (post_id, sort_order, deleted_at) | 이미지는 게시글 기준으로 조회되고 순서대로 조회되어야해서 post_id와 sort_order를 복합인덱스로 두었음. 그러면서 삭제된 값은 레인지 조회에서 삭제시키기 위해 deleted_at도 인덱스 값으로 넣음|

* null 값에 대한 인덱스도 유효하지 되는지 확인해봐야함.
* (post_id, sort_order)로 인덱스를 만들고 쿼리 조건에서 where deleted_at is NULL 의 방법과 비교 필요

### 관계
|참조 테이블| 참조 필드 | 관계 유형|참조 작업|
|--|--|--|--|

</details>

---

<details>
<summary> chatroom </summary>
<br />

* 게시글에 대해 1대1로 채팅을 할 때 그 채팅을 귀속하는 채팅방에 대한 테이블이다.

<br />

### 필드 정의
|필드 이름|데이터 타입|길이|null 여부|기본값|설명|
|-------|--------|---|--------|----|---|
|id|bigint| | NOT NULL | | PK, auto-increase|
|post_id|bigint| | NOT NULL | | FK, post의 id 값|
|buyer_id|bigint| | NOT NULL | | FK, membership의 id 값|
|last_message_id|bigint|NULL|null|해당 채팅방에서 이루어진 마지막 채팅의 id 값|
|seller_last_read_message_id|bigint|NULL|null|판매자가 마지막으로 읽은 채팅의 id 값|
|seller_last_read_at|datetime|NULL|null|판매자가 마지막으로 채팅을 읽은 시각|
|buyer_last_read_message_id|bigint|NULL|null|구매자가 마지막으로 읽은 채팅의 id 값|
|buyer_last_at|datetime|NULL|null|구매자가 마지막으로 채팅을 읽은 시각|
|status|varchar|10|NOT NULL|'ACTIVE'|'ACTIVE'와 'FROZEN' 중 필수 선택,  'ACTIVE'는 읽기 쓰기 모두 가능, 'FROZEN'은 읽기만 가능|

### 제약 조건
|제약 조건 이름|유형|필드 이름|설명|
|--|--|--|--|
|pk-chatroom_id|PK|id|기본 키|
|fk-post_id|FK|post_id|외래 키|
|fk-buyer_id|FK|buyer_id|외래 키|

### 인덱스
|인덱스 이름| 필드 이름 | 인덱싱 이유|
|--|--|
|idx-buyer_id-last_message_id-post_id | (buyer_id, last_message_id, post_id) | 아래에 설명 첨부 |

### 관계
|참조 테이블| 참조 필드 | 관계 유형|참조 작업|
|--|--|--|--|
|chat_message|id|일대다|ON DELETE CASCADE|

chatroom에 group_id를 FK로 넣을 필요 없는 이유
1. 채팅방을 조회할 때 post.title과 image를 사용함. 이를 위해 어차피 post를 조회하기 때문에 post가 들고 있는 group을 join하는 건 큰 부담이 아님
2. 그룹 기준으로 채팅방을 조회하는 api가 없음. 만약 생긴다해도 요청 빈도와 비율을 파악하고 성능 상 개선 지표를 보고 넣는 것 고려.

사용자 기준 채팅방 조회 api가 있음에도 chatroom에서 user_id를 가지지 않아도 되는 이유
1. user 로 membership을 찾는게 많다보니 membership.user_id에 인덱스를 건 상태 -> membership.user_id = :userId 의 조건을 찾는건 부담 없음.

chatroom에 (buyer_id, last_message_id, post_id) 인덱스 추가 이유
1. 채팅방 목록 조회는 (seller_id = :membership) or (buyer_id = :membership) 이어서, buyer_id가 복합인덱스의 첫번째 값으로 옴
2. 두 번째 인덱스 요소가 last_message_id인 이유는 chatroom의 목록은 최근 메시지의 순으로 정렬됨. message_id는 ULID로 시간 순 정렬이 되는 값임.
3. 채팅은 쓰기 작업이 많은 기능임. -> last_message_id가 자주 변할텐데 괜찮냐? -> 변경이 되어도 레코드는 1 row만 변경됨. 인덱스 Update가 크지 않음.
  사실 예상은 이렇게 했지만 실제 성능 테스트를 통해 정확한 지표를 봐야 확고한 판단이 될 것 같음.
4. post_id를 3번째 인덱스 값으로 가지는 이유는 post 기준 채팅방 조회 api에서도 기본적으로 본인의 채팅을 조회하는 것이 베이스임. 또한 정렬 기준도 동일함 -> 여기다가 마지막 인덱스 요소로 post_id를 넣게 되면 모든 채팅방 목록 조회 api에서 하나의 인덱스로 조회가 가능하여 이점이 큼.

* 추가 고려해야 할 부분: seller_id는 인덱스가 없다보니 본인이 seller인 채팅방 조회에서는 어떻게 처리되는가? post -> membership 인덱스 가지고 membership -> user 인덱스를 가진다면 이 엔티티에서 seller_id를 갖는 비정규화를 굳이 안해도 될만큼 충분한 성능이 나오는가에 대한 확인 필요

</details>

---

<details>
<summary> chat_message </summary>
<br />

* 채팅방에서 이루어지는 각 메시지들을 저장하는 테이블이다.

<br />

### 필드 정의
|필드 이름|데이터 타입|길이|null 여부|기본값|설명|
|-------|--------|---|--------|----|---|
|id|bigint| | NOT NULL | | PK, ULID, 채팅은 시간 순 정렬이 필요해서 정렬 기준을 위해 정렬이 가능한 id값인 ULID 사용|
|sender_id|bigint| | NOT NULL | |채팅방의 판매자와 구매자 중 어느 사용자가 보냈는지 파악하기 위한 값|
|chatroom_id|bigint| | NOT NULL | | FK, chatroom의 id 값|
|content|varchar|500|NOT NULL | |메시지의 내용|
|created_at|datetime| | NOT NULL | | 메시지 보낸 시각|

### 제약 조건
|제약 조건 이름|유형|필드 이름|설명|
|--|--|--|--|
|pk-id|PK|id|기본 키|
|unique-created_at-id|UNIQUE|(created_at, id)|유니크 값|

### 인덱스
|인덱스 이름| 필드 이름 | 인덱싱 이유|
|--|--|
|idx-chatroom_id-created_at-id|(chatroom_id, created_at, id)|한 채팅방의 채팅 내역을 시간 순으로 정렬하기 위함. 다만 고려할 건 created_at과 id 중 무엇을 우선되는 인덱스(정렬 순서)로 사용할 것인지에 대한 고민 필요

### 관계
|참조 테이블| 참조 필드 | 관계 유형|참조 작업|
|--|--|--|--|

</details>

---

<details>
<summary> keyword_subscription </summary>
<br />

* 사용자가 키워드 알림을 위해 등록하는 키워드의 정보를 담는 테이블이다. 
* 그룹 내에서 키워드를 포함하는 물품이 등록되면 알림을 주기 위한 데이터들이다.

<br />

### 필드 정의
|필드 이름|데이터 타입|길이|null 여부|기본값|설명|
|-------|--------|---|--------|----|---|
|id|bigint| | NOT NULL | PK, auto-increase|
|membership_id|bigint| | NOT NULL | FK, membership의 id 값, 키워드 등록할 그룹원 정보|
|keyword|varchar|30|NOT NULL| | 등록한 키워드 값|
|created_at|datetime| | NOT NULL | | 키워드 등록 시각|
|deleted_at|datetime| | NULL | null | 삭제 시각|

### 제약 조건
|제약 조건 이름|유형|필드 이름|설명|
|--|--|--|--|
|pk-keyword_subscription_id|PK|id|기본 키|
|fk-membership_id|FK|membership_id|외래 키|
|unique-keyword|UNIQUE|keyword|유니크 키|

### 인덱스
|인덱스 이름| 필드 이름 | 인덱싱 이유|
|--|--|
|idx-membership_id-created_at-id|(membership_id, created_at, id) |그룹원 별로 등록한 키워드를 조회할 때 필요, 또한 키워드의 조회 기준은 등록한 키워드 순|

### 관계
|참조 테이블| 참조 필드 | 관계 유형|참조 작업|
|--|--|--|--|

</details>

---

<details>
<summary> notification </summary>
<br />

* 알림 센터에 보내지는 알림들에 대한 데이터를 모아놓은 테이블이다.
* type에 따라서 알림의 퍼블리셔가 다르다. 각 type에 맞게 알림을 띄우기 위한 정보를 담는 데이터이다.
<br />

### 필드 정의
|필드 이름|데이터 타입|길이|null 여부|기본값|설명|
|-------|--------|---|--------|----|---|
|id|bigint | | NOT NULL | PK, auto-increase|
|user_id|bigint| | NOT NULL | FK, user의 id 값, 어느 사용자에게 알림이 갔는지 알기위한 필드|
|post_id|bigint| | NOT NULL | FK, post의 id 값, 게시글 등록 알림에서 어떤 게시글인지|
|chatroom_id|bigint| | NOT NULL | FK, chatroom의 id 값, 채팅 시작 알림에서 어떤 채팅방인지|
|type|varchar|10| | NOT NULL | | 채팅방 생성 알림이라면 'CHATROOM', 키워드 알림이라면 'KEYWORD'|
|group_name|varchar|30| NOT NULL | | 그룹 이름의 스냅샷|
|title|varchar|50|NOT NULL | |'[키워드] 물품 등록' 혹은 채팅 상대의 닉네임 스냅샷을 저장|
|description|varchar|50|NOT NULL | | post의 제목 스냅샷 혹은 '새로운 채팅이 시작되었습니다.' 값 저장|
|image_url_snapshot|varchar(500)|NULL|null| 키워드라면 물품의 첫 이미지 url 스냅샷, 채팅이라면 Null|
|created_at|datetime| | NOT NULL | | 알림 생성 시각|
|deleted_at|datetime| | NULL | null | 알림 삭제 시각|
|read_at|datetime| | NULL | null | 알림을 읽은 시각|

### 제약 조건
|제약 조건 이름|유형|필드 이름|설명|
|--|--|--|--|
|pk-notificiation_id|PK|id|기본 키|
|fk-user_id|FK|user_id|외래 키|
|fk-post_id|FK|post_id|외래 키|
|fk-chatrom_id|FK|chatroom_id|외래 키|
|check-only-one-target|CHECK|(post_id, chatroom_id)|(post_id <> chatroom_id)|
|unique-user_id-post_id-chatroom_id|UNIQUE|(user_id, post_id, chatroom_id)| 유저는 같은 등록 게시글에 대해서 혹은 같은 채팅방에 대해서 한 번의 알림만 허용|

### 인덱스
|인덱스 이름| 필드 이름 | 인덱싱 이유|
|--|--|--|
|idx-user_id-deleted_at-created_at-id|(user_id, delete_at, created_at, id)| 알림은 사용자 기준으로 조회됨. 삭제된 알림은 조회될 필요 없고 시간 역순으로 정렬하기에 인덱스 요소를 이렇게 구성. 생성 시간이 동일할 수 있으니 이럴 때는 id 값 기준 비교를 위해 id도 인덱스 요소로 추가|

### 관계
|참조 테이블| 참조 필드 | 관계 유형|참조 작업|
|--|--|--|--|

* 속성들을 스냅샷 형태로 저장하는 이유
  * 타입에 따라 들어가야 하는 내용이 변하다 보니 유연하게 대응하기 위함
  * 알림이란 건 한 시점에서 발생한 이벤트에 대해 사용자에게 알리는 것이라고 생각 -> 게시글의 제목이 이후에 변경되어도 알림에는 알림이 발생한 첫 상황을 전달해주는게 맞다라고 판단 -> post를 참조해서 해당 값들을 가져오는 것보다 이벤트가 발생한 시점의 필요한 속성들을 notification 엔티티에 스냅샷 형태로 저장하기로 결정

</details>

### 3. 커밋 메시지 컨벤션
> 예시 
<br>

** 커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **  

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case
    - start-case
    - pascal-case
    - upper-case
    - lower-case
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --
build | 
chore | 
content | 
docs | 
feat | 
fix | 
refactor | 
style | 
test | 
deploy | 

#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: 기능 요약 (#이슈번호)

기능에 대한 간단한 설명 추가

</code></pre>

### 4. 추가 규칙
> 예시 <br>
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>
<!-- notionvc: template-id-placeholder -->

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)


<br />

## API
[API 문서](https://docs.google.com/spreadsheets/d/1sBJMenTLogZoTrjTurKXGQEnARMtK6AhTycmQVYFhDg/edit?gid=1878554884#gid=1878554884)
1. [API 인증 흐름](API 인증 흐름 링크)
2. [API 응답 규격](응답 규격 링크)
3. [에러 메세지 목록](에러 목록 링크)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig |  |  |
| Checkstyle |  |  |
| JaCoCo |  |  |
| Java Test Fixtures |  |  |
| SonarQube |  |  |