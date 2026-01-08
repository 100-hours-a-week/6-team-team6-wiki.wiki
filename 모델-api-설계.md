

## 목차

[1. API 엔드포인트 목록 및 기능](#api-엔드포인트-목록-및-기능) <br>
[2. API 입출력 명세와 호출 및 응답](#api-입출력-명세-/-호출-및-응답) <br>
[3. API 역할 및 연동 관계](#api-역할-및-연동-관계) <br>
<br>


## API 엔드포인트 목록 및 기능

| 엔드포인트 | Method | 기능 | 추가된 버전 | 비고 |
|----|----|------|----|--------|
| `/api/ai/generate` | POST | 사용자가 업로드한 이미지로 게시글의 제목, 내용 생성 (+시세 추천) | MVP(v1) *v2 수정 | v2에 시세 추천 기능 추가될 예정 |
| `/api/ai/recommend` | GET | 사용자/물품 기반 게시글 추천 | v3 | 쿼리 파라미터로 사용자/물품 구분해서 사용 |
| `/api/ai/validate` | POST | 거래 금지 물품 게시글 검증 | v3 | |
| `/internal/ai/sync-embedding` | POST | 게시글 벡터 DB 저장/업데이트(수정 시) | v2 |
| `/internal/ai/delete-embedding` | DELETE | 게시글 벡터 DB 삭제 | v2 |
| `/internal/ai/vectorize-log` | POST | 사용자 로그 벡터 DB 저장 | v3 |



<br>

## API 입출력 명세 / 호출 및 응답

### 1. 게시글 제목, 내용 생성, 물품 시세 추천 API
- 엔드포인트: `/api/ai/generate` <br>

### 흐름
> 1. 요청 파라미터의 이미지를 VLM에 던져서 제목, 내용, 물품 한줄 요약 도출
> 2. 물품 한줄 요약을 임베딩 모델에 던져서 벡터화
> 3. 2번의 벡터를 기준으로 벡터DB에서 유사 물품들의 price 가져옴
> 4. price의 평균을 구해서 제목 내용과 함께 recommended_price로 백엔드에 반환

- 터무니없는 가격에 올려둔 상품이 있을 시 평균에 문제 생길 수 있음
- 해결 방안: 이상치 제거 or 평균값이 아닌 다른 값 기반으로 시세 추천

## 인터페이스 설계
> 0. 사용자: 이미지 업로드 후 AI 자동 생성 버튼 클릭
> 1. Main Backend → AI Orchestrator (FastAPI): 이미지 전송
> 2. AI Orchestrator → Model 1 (RunPod): 분석 요청 (GPU 과금 시작 → 종료)
> 3. AI Orchestrator → Embedding Model (AWS CPU Environment): 임베딩 요청
> 4. AI Orchestrator → VectorDB (AWS): 유사 시세 쿼리 및 평균 계산 (CPU 기반 처리)
> 5. AI Orchestrator → Main Backend: {title, content, recommended_price} JSON 반환

* 임베딩 모델은 가벼워서 AWS Rambda나 AI Orchestrator (fast api)서버에 올려도 될 듯.



### 요청
```
{
  "images": [
    "https://storage.rental.com/temp/user_upload_01.jpg",
    "https://storage.rental.com/temp/user_upload_02.jpg"
  ]
}
```

- 파라미터 <br>

| 필드 | 타입 | 필수여부 | 설명 |
|----|--------|--------|----|
| images|Array[String]|yes|분석할 이미지 URL |
<br>

### 응답 (v2 기준)
```
{
  "title": "캠핑용 폴딩 체어 세트",
  "content": "작년에 구매한 깨끗한 캠핑 의자입니다. 보관 가방 포함되어 있어요.",
  "recommended_price": 5000
}
```
(recommended_price는 등록 페이지의 default 단위 기준으로 추천할 예정)


<br>

### 2. 사용자/물품 기반 게시글 추천 API
- 엔드포인트: `/api/ai/recommend` <br>
- 기능 <br>
- - 사용자 기반: 사용자의 행동을 기반으로 현재 사용자가 관심있는 게시글을 추천
- - 물품 기반: 사용자가 현재 보고있는 물품과 유사한 물품의 게시글을 추찬

### 인터페이스 설계
> 1. Main Backend → AI Orchestrator: api 호출
> 2. AI Orchestrator → VectorDB: 기준 벡터 조회 및 유사도 검색
> 3. AI Orchestrator→ Main Backend: JSON 형식의 post_id 리스트 반환

* 검색 시 본인이 올린 게시글은 제외 (백터DB 내 user_id 파라미터로 필터)
* 현재 사용자가 있는 그룹에 대해서만 조회 (벡터DB 내 파라미터로 필터)
* 몇 개를 검색해 가져올지 논의 필요.
* (물품 추천은 8개로 한정되니 제외) 사용자 기반 추천은 if 재호출 시 중복에 대한 고려 필요. (아마 안하게될듯)

### 요청

사용자 로그 기반: `/api/ai/recommend?type=USER&target_id=user_99&limit=2` <br>
유사한 물품 기반: `/api/ai/recommend?type=ITEM&target_id=post_123&limit=4`


- 파라미터 <br>

| 필드 | 타입 | 필수여부 | 설명 |
|----|--------|--------|----|
| type|String|Y| `USER(사용자 로그 기반)` or `ITEM(유사한 물품 기반)`|
| target_id|String|Y| `user_id` or `post_id`|
| limit|Integer|N| 추천 결과 개수 (기본값 8: 물품 기반은 무조건 8개라서.)|
<br>

### 응답
```
{
  "recommendations": [
    {"post_id": "post_101", "score": 0.98},
    {"post_id": "post_205", "score": 0.92}
  ]
}
```
* score는 가장 유사한 것이 무엇인지를 보기 위해.

<br>

### 3. 게시글 검증
- 엔드포인트: `/api/ai/validate` <br>
> 게시글 등록 페이지에서 등록 버튼을 눌렀을 때 최종 검증을 거치는 단계

### 인터페이스 설계
> 0. 사용자가 게시글 작성 후 등록하기 버튼 클릭
> 1. Main Backend → AI Orchestrator (FastAPI): 이미지, 제목+내용 전송
> 2. AI Orchestrator → Model 2 (RunPod): 게시글 검증
> 3. AI Orchestrator → Main Backend: 게시글 검증 결과, 사유, 경고 코드(미정) 반환


### 요청
```
{
  "images": ["https://storage.rental.com/items/knife_01.jpg"]
  "title": "집에서 쓰던 캠핑용 나이프 대여합니다",
  "content": "날이 아주 잘 서있어서 고기 썰기 좋습니다. 아이들은 주의하세요.",
}
```

- 파라미터 <br>

| 필드 | 타입 | 필수여부 | 설명 |
|----|--------|--------|----|
| images|Array[String]|Y| 업로드된 이미지 리스트 |
| title|String|Y| 게시글 제목 |
| content|String|Y| 게시글 본문 |
<br>

### 응답
```
{
  "is_safe": false,
  "reason": "이미지 분석 결과 무기류(칼)가 감지되어 등록이 제한됩니다.",
  "policy_code": "PROHIBITED_ITEM_WEAPON"
}
```

<br>

### 4. 벡터 DB 저장/업데이트
- 엔드포인트: `/internal/ai/sync-embedding` <br>
> 게시글 등록/수정 시 임베딩을 추출해 Vector DB에 저장

### 인터페이스 설계
** v3에서는 게시글 검증과 함께 들어가는 것을 목표 **
v2
> 0. 사용자가 게시글 작성 완료
(전부 비동기 처리)
> 1. Main Backend → AI Orchestrator (FastAPI): 데이터 전송
> 2. AI Orchestrator → **Model 1** (RunPod): 게시글 정보 기반 분석 요청 (GPU 과금 시작 → 종료) => 요약 추출 키워드 (item_summary) 반환.
> 3. AI Orchestrator: item_summary + 게시글 제목 통합문장 생성
> 4. AI Orchestrator → Embedding Model (AWS CPU Environment): 임베딩 요청
> 5. AI Orchestrator → VectorDB (AWS): user_id, group, post_id, post_vector, price, item_summary 저장
> 6. AI Orchestrator → Main Backend: status 반환 (200)

v3
> 0. 사용자가 게시글 작성 후 등록하기 버튼 클릭
> 1. Main Backend → AI Orchestrator (FastAPI): 데이터 전송
> 2. AI Orchestrator → **Model 2** (RunPod): 게시글 정보 기반 게시글 검증 및 분석 요청 (GPU 과금 시작 → 종료) => 검증 결과, 사유, 경고코드, 요약 추출 키워드(item_summary) 반환.
> 3. AI Orchestrator → Main Backend: 게시글 검증 결과, 사유, 경고 코드(미정) 반환
if. 검증 결과 true라면 200 반환 후 아래의 과정 **비동기처리**
(비동기)
> 4. AI Orchestrator: item_summary + 게시글 제목 통합문장 생성
> 5. AI Orchestrator → Embedding Model (AWS CPU Environment): 임베딩 요청
> 6. AI Orchestrator → VectorDB (AWS): user_id, group, post_id, post_vector, price, item_summary 저장

=> v3기준 묶어서 처리해도 괜찮음. (모델 2번 부를거 1번만 부르게 됨)
=> 게시글 검증 결과는 바로 백엔드로 반환, 벡터DB 저장 과정은 AI Orchestrator 내 함수로 비동기처리



### 요청
작성자 유저 아이디, 그룹 정보, 게시글 정보(이미지, 제목+내용, 대여료) 전송

```
{
  "user_id": "user_123",
  "group": "group_ktb",
  //"action": "CREATE",
  "post_id": "post_777",
  "image_url": "https://storage.rental.com/items/chair_777.jpg",
  "text_content": "캠핑용 폴딩 체어 세트. 작년에 구매한 깨끗한 캠핑 의자입니다.",
  "price": 5000
}
```

- 파라미터 <br>

| 필드 | 타입 | 필수여부 | 설명 |
|----|--------|--------|----|
| user_id|String|Y| 사용자 고유 ID|
| group|String|Y| 게시글이 작성된 그룹|
| post_id|String|Y| 게시글 고유 ID|
| ~~action~~|String|Y| `CREATE` or `UPDATE`|
| image_url|String|Y| 게시글 정보: 대표 이미지 URL|
| text_content|String|Y| 게시글 정보: 제목+내용 텍스트|
| price | Integer|Y| 대여비 |
<br>

### 응답
- v2기준
```
{
  "status": "success"
}
```

- v3기준
```
{
  "is_safe": false,
  "reason": "이미지 분석 결과 무기류(칼)가 감지되어 등록이 제한됩니다.",
  "policy_code": "PROHIBITED_ITEM_WEAPON"
}
```

```
{
  "is_safe": true
}
```

<br>

### 5. 벡터 DB 삭제
- 엔드포인트: `/internal/ai/delete-embedding` <br>
> 게시글 삭제 시 해당 데이터 Vector DB 삭제


### 요청

```
{
  "post_id": "post_777"
}
```

- 파라미터 <br>

| 필드 | 타입 | 필수여부 | 설명 |
|----|--------|--------|----|
| post_id|String| Y |삭제할 게시글 고유 ID|
<br>

### 응답
```
{
  "status": "deleted",
  "post_id": "post_101"
}
```

<br>

### 6. 사용자 로그 벡터화
- 엔드포인트: `/internal/ai/vectorize-log` <br>
> 유저의 행동(게시글 클릭/검색어 입력) 로그를 벡터화해 취향 데이터를 업데이트


### 요청

```
{
  "user_id": "user_123",
  "action_type": "CLICK",
  "post_id": "post_777",
  "search_query": "캠핑 의자"
}
```

- 파라미터 <br>

| 필드 | 타입 | 필수여부 | 설명 |
|----|--------|--------|----|
| user_id|String|Y| 사용자 고유 ID|
| action_type|String|Y| `CLICK`, `SEARCH`|
| post_id|String|N| 상호작용한 게시글 ID|
| search_query|String|N| 검색한 문장|
<br>

### 응답
```
{
  "status": "updated",
  "user_id": "user_77",
  "last_synced": "2026-01-06T03:00:00Z"
}
```

<br>

## API 역할 및 연동 관계

#### 게시글 생성 (POST /api/ai/generate)
> flow: FRONT → BACK → AI(1번 서버) → BACK → FRONT

사용자가 게시글 생성 페이지에서 사진을 업로드하고 'AI 자동 작성' 버튼을 누르면 AI가 제목과 본문을 작성 (+시세를 제안)함.

#### 게시글 검증 (POST /api/ai/validate)
> flow: FRONT → BACK → AI(2번 서버) → BACK → FRONT

사용자가 게시글 생성 페이지에서 게시글 관련 내용을 모두 작성한 후 '등록' 버튼을 누르면, 서버가 유해한 컨텐츠 여부를 판단해 승인 or 반려 코드를 보냄

#### 벡터 동기화 (POST /internal/ai/sync-embedding) - **비동기 처리**
> flow: BACK → AI(1번 서버) → Vector DB

검증이 통과되어 **일반 DB(MySQL)**에 저장된 후, 백엔드에서 비동기로 해당 API를 호출. <br>
서버가 뽑은 벡터를 Vector DB에 넣습니다. 수정 시에도 동일하게 작동합니다.

#### 추천 서비스 (GET /api/ai/recommend)
> flow: FRONT → BACK → Vector DB → BACK(MySQL 조회) → FRONT

백엔드가 Vector DB에서 유사한 post_id 목록을 가져온 뒤, MySQL에서 실제 글 정보(제목, 이미지 주소 등)를 합쳐서 사용자에게 보여줌.

#### 로그 수집 (POST /internal/ai/vectorize-log) - **비동기 처리**
> flow: FRONT → BACK → AI(서버 A) → Vector DB

사용자의 행동에 따른 이벤트를 AI가 벡터화해 유저의 취향 프로필을 업데이트함.



