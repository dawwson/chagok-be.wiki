<br>

# 1. 개요

- 이 문서는 `차곡 가계부(Chagok)` 의 `REST API` 사용법을 안내합니다.
- 로그인 성공시 `Set-Cookie` 헤더로 `JWT`가 발급됩니다. 
- 회원가입과 로그인을 제외한 모든 요청에는 `Cookie` 헤더로 `JWT`를 포함합니다.
- 모든 엔드포인트에서 요청 파라미터, 경로변수, 본문에 대한 유효성 검사를 진행합니다. 유효하지 않은 데이터일 경우 `400 Bad Request` 로 반환합니다.
- HTTP 요청에 대한 모든 응답 형식은 `JSON` 입니다.
- 날짜/시간 데이터는 모두 `UTC` 기준 `ISO string` 으로 주고 받습니다.
- `tx`는 `transaction` 을 의미합니다.

<br>

# 2. 주요 상태 코드

| HTTP Status Code | 상태 | Description |
| :---: | --- | --- |
| 200<br>OK | 성공 | 서버가 클라이언트의 요청을 성공적으로 수행하였음을 의미합니다. |
| 201<br>Created | 성공 | 서버가 클라이언트의 요청을 성공적으로 수행 후 리소스가 생성되었음을 의미합니다. |
| 204<br>No Content | 성공 | 서버가 클라이언트의 요청을 성공적으로 수행했지만, 추가로 반환할 데이터가 없음을 의미합니다. |
| 400<br>Bad Request | 실패 | 서버가 클라이언트 오류(잘못된 요청 구문 등)를 감지해 요청을 처리할 수 없거나, 하지 않는다는 것을 의미합니다. |
| 401<br>Unauthorized | 실패 | 클라이언트 오류 상태 응답 코드는 해당 리소스에 유효한 인증 자격 증명이 없기 때문에 요청이 수행되지 않았음을 나타냅니다. |
| 403<br>Forbidden | 실패 | 서버에 요청이 전달되었지만, 권한 때문에 거절되었음을 의미합니다. |
| 404<br>Not Found | 실패 | 서버가 요청받은 리소스를 찾을 수 없다는 것을 의미합니다. |
| 409<br>Conflict | 실패 | 서버의 현재 상태와 요청이 충돌했음을 나타냅니다. 이미 존재하는 자원에 대해 다시 생성하고자 할 때 발생할 수 있습니다.  |
| 500<br>Internal Server Error | 실패 | 요청을 처리하는 과정에서 서버가 예상하지 못한 상황에 놓였다는 것을 나타냅니다. |

<br>

# 3. 응답 형식

## 성공 응답

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| data | JSON \| JSON [ ] | 데이터 | X |

### 예시
```http
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8

{
  "data": {
    "id": 11,
    "txType": "expense",
    "txMethod": "credit card",
    "amount": 6800,
    "categoryId": 1,
    "date": "2024-09-30T04:22:17.531Z",
    "description": "커피",
    "isExcluded": true,
    "createdAt": "2024-09-30T08:13:35.780Z"
  }
}
```

<br>

## 실패 응답
| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| path | string | 에러 발생 경로 | O |
| errorCode | string | 에러 코드 | O |
| detail | string | 에러 세부 내용 | O |
| timestamp | string | 에러 발생 시간 (ISO String) | O |

### 예시
```http!
HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8

{
  "path": "POST /txs",
  "errorCode": "MISSING_PARAMETER",
  "detail": "필수 파라미터가 지정되지 않았습니다.",
  "timestamp": "2024-09-30T08:24:26.516Z"
}
```

<br>

# 4. 에러 코드
| Error Code | HTTP Status Code | Message |
| :---: | :---: | --- |
| `MISSING_PARAMETER` | `400` | 필수 파라미터가 지정되지 않았습니다. |
| `BUDGET_YEAR_OUT_OF_RANGE` | `400` | "year"의 타입/범위를 확인해주세요. |
| `BUDGET_MONTH_OUT_OF_RANGE` | `400` | "month"의 타입/범위를 확인해주세요. |
| `BUDGET_INVALID_BUDGETS` | `400` | "budgets"의 타입을 확인해주세요. |
| `BUDGET_BUDGETS_OUT_OF_RANGE` | `400` | "amount"의 타입/범위를 확인해주세요. |
| `BUDGET_TOTAL_AMOUNT_OUT_OF_RANGE` | `400` | "budgets"의 길이를 확인해주세요. |
| `BUDGET_TOTAL_AMOUNT_OUT_OF_RANGE` | `400` | 총 예산의 범위를 벗어났습니다. |
| `CATEGORY_INVALID_ID` | `400` | "categoryId"의 타입을 확인해주세요. |
| `STAT_INVALID_VIEW` | `400` | "view"의 타입을 확인해주세요. |
| `TX_INVALID_TX_TYPE` | `400` | "txType"의 타입을 확인해주세요. |
| `TX_INVALID_TX_METHOD` | `400` | "txMethod"의 타입을 확인해주세요. |
| `TX_INVALID_AMOUNT` | `400` | "amount"의 타입을 확인해주세요. |
| `TX_INVALID_DATE` | `400` | "date"의 타입을 확인해주세요. |
| `TX_INVALID_DESCRIPTION` | `400` | "description"의 타입을 확인해주세요. |
| `TX_INVALID_IS_EXCLUDED` | `400` | "isExcluded"의 타입을 확인해주세요. |
| `TX_AMOUNT_OUT_OF_RANGE` | `400` | "amount"의 범위를 확인해주세요. |
| `TX_DESCRIPTION_OUT_OF_LENGTH` | `400` | "description"의 길이를 확인해주세요. |
| `TX_INVALID_START_DATE` | `400` | "startDate"의 타입을 확인해주세요. |
| `TX_INVALID_END_DATE` | `400` | "endDate"의 타입를 확인해주세요. |
| `USER_INVALID_EMAIL` | `400` | "email"이 이메일 형식인지 확인해주세요. |
| `USER_INVALID_PASSWORD` | `400` | "password"의 타입을 확인해주세요. |
| `USER_INVALID_NICKNAME` | `400` | "nickname"의 타입을 확인해주세요. |
| `USER_NICKNAME_OUT_OF_RANGE` | `400` | "nickname"의 길이를 확인해주세요. |
| `AUTH_INVALID_TOKEN` | `401` | 유효하지 않은 토큰입니다. |
| `USER_EMAIL_DO_NOT_EXIST` | `401` | 존재하지 않는 이메일입니다. |
| `USER_PASSWORD_IS_WRONG` | `401` | 비밀번호가 일치하지 않습니다. |
| `BUDGET_FORBIDDEN` | `403` | 예산에 대한 권한이 없습니다. |
| `TX_FORBIDDEN` | `403` | 트랜잭션에 대한 권한이 없습니다. |
| `USER_NOT_FOUND` | `404` | 존재하지 않는 사용자입니다. |
| `EXPENSE_NOT_FOUND` | `404` | 지출이 존재하지 않습니다. |
| `CATEGORY_NOT_FOUND` | `404` | 카테고리가 존재하지 않습니다. |
| `USER_EMAIL_IS_DUPLICATED` | `409` | 사용할 수 없는 이메일입니다. |
| `BUDGET_IS_DUPLICATED` | `409` | 이미 예산이 등록되었습니다. |

<br>

# 5. API 목록

> ✅ 완료  
> 🚧 작업 중  

| Method | URL | Description | Authorization | Completed |
| :---: | --- | --- | :---: | :---: |
| `POST` | `/auth/sign-up` | 회원가입 | X | ✅ |
| `POST` | `/auth/sign-in` | 로그인 | X | ✅ |
| `POST` | `/auth/sign-out` | 로그아웃 | O | ✅ |
| `POST` | `/auth/delete-account` | 회원탈퇴 | O | ✅ |
| `GET` | `/users` | 사용자 조회 | O | ✅ |
| `PATCH` | `/users/profile` | 사용자 프로필 수정 | O | ✅ |
| `PATCH` | `/users/password` | 사용자 비밀번호 수정 | O | ✅ |
| `GET` | `/categories` | 카테고리 목록 조회 | O | ✅ |
| `POST` | `/budgets/` | 예산 생성 | O | ✅ |
| `PUT` | `/budgets/{id}` | 예산 수정 | O | ✅ |
| `GET` | `/budgets/{year}/{month}` | 예산 조회 | O | ✅ |
| `GET` | `/budgets/{year}/{month}/recommendation` | 예산 추천 | O | ✅ |
| `POST` | `/txs` | 내역 생성 | O | ✅ |
| `PUT` | `/txs/{id}` | 내역 수정 | O | ✅ |
| `GET` | `/txs` | 내역 목록 조회 | O | ✅ |
| `GET` | `/txs/sum` | 내역 합계 조회 | O | ✅ |
| `GET` | `/txs/{id}` | 내역 상세 조회 | O | ✅ |
| `DELETE` | `/txs/{id}` | 내역 삭제 | O | ✅ |
| `GET` | `/stats/expense/{year}/{month}` | 지출 통계 | O | ✅ |

<br>
<br>
<br>

# 인증 API

<br>

## ✅ 회원가입

- 새로운 사용자를 등록합니다.

### 요청 URL & 헤더
```
POST /auth/sign-up
Content-Type: application/json
```

### 요청 본문

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| email | string | 이메일 | O |
| password | string | 비밀번호 | O |
| nickname | string | 닉네임<br>- 2자 이상 | O |

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | string | 생성된 사용자 고유 식별자(UUID) | O |
| email | string | 생성된 사용자 이메일 | O |
| nickname | string | 생성된 사용자 닉네임 | O |

### 응답 예시

- 성공

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "data": {
    "id": "68e6bfa3-64f6-424f-9bcd-afa7ead060ce",
    "email": "test@email.com",
    "nickname": "es",
  }
}
```

- 실패 : 이미 사용 중인 이메일

```http
HTTP/1.1 409 Conflict
Content-Type: application/json

{
  "path": "POST /auth/sign-up",
  "errorCode": "USER_EMAIL_IS_DUPLICATED",
  "detail": "사용할 수 없는 이메일입니다.",
  "timestamp": "2024-08-12T07:26:31.064Z"
}
```

<br>

## ✅ 로그인

- 이메일과 비밀번호로 로그인한다. 성공시 `Set-Cookie` 헤더에 `JWT`가 저장됩니다.

### 요청 URL & 헤더

```
POST /auth/sign-in
Content-Type: application/json
```

### 요청 본문

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| email | string | 이메일 | O |
| password | string | 비밀번호 | O |

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | string | 로그인 된 사용자 고유 식별자(UUID) | O |
| nickname | string | 로그인 된 사용자 닉네임 | O |

### 응답 예시

- 성공

```http
HTTP/1.1 200 OK
Content-Type: application/json
Set-Cookie: accessToken={JWT}

{
  "data": {
    "id": "25421807-0d5d-456d-83b9-86573fb8e570",
    "nickname": "es"
  }
}
```

- 실패 : 존재하지 않는 이메일

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
  "path": "POST /auth/sign-in",
  "errorCode": "USER_EMAIL_DO_NOT_EXIST",
  "detail": "존재하지 않는 이메일입니다.",
  "timestamp": "2024-08-12T07:28:01.816Z"
}
```

- 실패 : 비밀번호 불일치

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
  "path": "POST /auth/sign-in",
  "errorCode": "USER_PASSWORD_IS_WRONG",
  "detail": "비밀번호가 일치하지 않습니다.",
  "timestamp": "2024-08-12T07:28:38.296Z"
}
```

<br>

## ✅ 로그아웃

- cookie를 만료시켜 로그아웃 처리합니다.

### 요청 URL & 헤더

```
POST /auth/sign-out
Cookie: accessToken={JWT}
```

### 응답 예시

- 성공
```http
HTTP/1.1 204 No Content
Set-Cookie: accessToken=; Path=/; Expires=Thu, 01 Jan 1970 00:00:00 GMT
```

<br>

## ✅ 회원 탈퇴

- 사용자를 임시 삭제하고 로그아웃 처리합니다.

### 요청 URL & 헤더

```
POST /auth/delete-account
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 본문

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| email | string | 이메일 | O |

### 응답 예시

- 성공

```http
HTTP/1.1 204 No Content
Set-Cookie: accessToken=; Path=/; Expires=Thu, 01 Jan 1970 00:00:00 GMT
```

- 실패 : 이메일 불일치

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
  "path": "POST /auth/delete-account",
  "errorCode": "USER_EMAIL_DO_NOT_EXIST",
  "detail": "존재하지 않는 이메일입니다.",
  "timestamp": "2024-11-19T09:04:11.357Z"
}
```

<br>
<br>
<br>

# 사용자 API

<br>

## ✅ 사용자 조회 

- 요청을 보낸 사용자의 정보를 조회한다.

### 요청 URL & 헤더

```
GET /users
Cookie: accessToken={JWT}
```

### 응답 본문

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | string | 사용자 고유 식별자(uuid) | O |
| email | string | 사용자 이메일 | O |
| nickname | string | 사용자 닉네임 | O |


### 응답 예시

- 성공

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "id": "f131cfc0-0fb0-4208-804b-1b0f7b8aac38",
    "email": "test1@email.com",
    "nickname": "es"
  }
}
```

<br>

## ✅ 사용자 프로필 수정

- 요청을 보낸 사용자의 프로필 정보를 수정한다.

### 요청 URL & 헤더

```
PATCH /users/profile
Content-Type: application/json
Cookie: accessToken={JWT}
```

### 요청 본문

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| nickname | string | 수정할 사용자 닉네임<br>- 2자 이상 | O |

### 응답 본문
| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | string | 사용자 고유 식별자(UUID) | O |
| email | string | 사용자 이메일 | O |
| nickname | string | 사용자 닉네임 | O |

### 응답 예시

```http
HTTP/1.1 200 OK
Content-Type: application/json


{
  "data": {
    "id": "f131cfc0-0fb0-4208-804b-1b0f7b8aac38",
    "email": "test1@email.com",
    "nickname": "es"
  }
}
```

<br>

## ✅ 사용자 비밀번호 수정

- 요청을 보낸 사용자의 비밀번호를 수정한다.

### 요청 URL & 헤더

```
PATCH /auth/password
Content-Type: application/json
Cookie: accessToken={JWT}
```

### 요청 본문

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| oldPassword | string | 이전 비밀번호 | O |
| newPassword | string | 수정할 비밀번호 | O |


### 응답 예시

- 성공

```http
HTTP/1.1 204 No Content
```

- 실패 : 이전 비밀번호 불일치

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
  "path": "PATCH /users/password",
  "errorCode": "USER_PASSWORD_IS_WRONG",
  "detail": "비밀번호가 일치하지 않습니다.",
  "timestamp": "2024-11-19T09:11:12.479Z"
}
```

<br>
<br>
<br>



# 카테고리 API

<br>

## ✅ 카테고리 목록 조회

- 서비스에서 제공하는 기본 카테고리와 사용자 지정 카테고리를 포함하여 모든 카테고리 목록을 조회합니다.

### 요청 URL & 헤더

```
GET /categories
Cookie: accessToken={JWT}
```

### 응답 본문(data: JSON Array)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | number | 카테고리 고유 식별자 | O |
| name | string | 카테고리 이름 | O |
| type | string<br>("income" 또는 "expense") | 카테고리 타입 | O |

### 응답 예시

- 성공

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": [
    {
      "id": 1,
      "name": "salary",
      "type": "income"
    },
    {
      "id": 2,
      "name": "business",
      "type": "income"
    },
    {...}
  ]
}
```

<br>

# 예산 API

<br>

## ✅ 예산 생성

- 새로운 월별 예산을 생성합니다.
- `amount`를 `0`으로 설정한 카테고리의 예산도 모두 포함하여 요청합니다.
- 해당 연도/월에 이미 예산이 있는 경우 실패 응답을 반환합니다.

### 요청 URL & 헤더

```
POST /budgets
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 본문

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| year | number | 생성할 예산 연도 (YYYY)<br>- 2000 ≦ `year` ≦ 현재 연도 + 1 | O |
| month | number | 생성할 예산 월 (M~MM)<br>- 1 ≦ `month` ≦ 12 | O |
| budgets | Budget[ ] | 생성할 카테고리별 예산 | O |

- Budget

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| categoryId | number | 카테고리 고유 식별자 | O |
| amount | number | 카테고리에 할당할 예산의 금액 (단위: 원)<br>- 0 ≦ `amount` ≦ 1,000,000,000 | O |

### 응답 본문 (data: JSON)
| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | number | 생성된 예산 고유 식별자 | O |
| year | number | 생성된 예산 연도 (YYYY)<br>- 2000 ≦ `year` ≦ 현재 연도 + 1 | O |
| month | number | 생성된 예산 월 (M~MM)<br>- 1 ≦ `month` ≦ 12 | O |
| totalAmount | number | 생성된 예산 총 금액 (단위: 원)<br>- 0 ≦ `totalAmount` ≦ 100,000,000,000 | O |
| budgets | Budget[] | 생성된 카테고리별 예산 | O |

- Budget

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| categoryId | number | 카테고리 고유 식별자 | O |
| amount | number | 카테고리에 할당된 예산의 금액 (단위: 원)<br>- 0 ≦ `amount` ≦ 1,000,000,000 | O |

### 응답 예시

- 성공

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "data": {
    "id": 29,
    "year": 2024,
    "month": 10,
    "totalAmount": 870000,
    "budgets": [
      {
        "categoryId": 5,
        "amount": 300000
      },
      {...}
    ]
  }
}
```

- 실패 : 예산의 총액이 서버에서 정의한 범위를 벗어남

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
	"path": "POST /budgets",
	"errorCode": "BUDGET_TOTAL_AMOUNT_OUT_OF_RANGE",
	"detail": "총 예산의 범위(10,000,000,000)를 초과했습니다.",
	"timestamp": "2024-10-21T06:05:55.260Z"
}
```

- 실패 : categoryId가 지출 카테고리가 아닌 경우

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "path": "POST /budgets",
  "errorCode": "CATEGORY_NOT_FOUND",
  "detail": "카테고리가 존재하지 않습니다.",
  "timestamp": "2024-10-17T06:46:33.725Z"
}
```

- 실패 : 이미 등록된 예산
```http
HTTP/1.1 409 Forbidden
Content-Type: application/json

{
  "path": "POST /budgets",
  "errorCode": "BUDGET_IS_DUPLICATED",
  "detail": "이미 예산이 등록되었습니다.",
  "timestamp": "2024-10-21T05:51:09.302Z"
}
```

<br>

## ✅ 예산 수정

- 예산을 일괄 수정합니다. 
- 모든 카테고리의 예산을 포함하여 요청합니다.

### 요청 URL & 헤더

```
PUT /budgets/{id}
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 경로 변수

| Name | Description | Required |
| --- | --- | :---: |
| id | 예산 고유 식별자 | O |

### 요청 본문

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| budgets | Budget[ ] | 수정할 카테고리별 예산 | O |

- Budget

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| categoryId | number | 카테고리 고유 식별자 | O |
| amount | number | 카테고리에 할당할 예산 금액 (단위: 원)<br>- 0 ≦ `amount` ≦ 1,000,000,000 | O |

### 응답 본문 (data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | number | 수정된 예산 고유 식별자 | O |
| year | number | 수정된 예산 연도(YYYY) | O |
| month | number | 수정된 예산 월(MM) | O |
| totalAmount | number | 수정된 총 예산 금액 (단위: 원)<br>- 0 ＜ `amount` ≦ 100,000,000,000 | O |
| budgets | Budget[ ] | 수정된 카테고리별 예산들 | O |
| updatedAt | string | 예산 수정 날짜 (ISO string) | O |

- Budget

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| categoryId | number | 카테고리 고유 식별자 | O |
| amount | number | 카테고리에 할당된 예산 금액 (단위: 원)<br>- 0 ≦ `amount` ≦ 1,000,000,000) | O |

### 응답 예시

- 성공

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "id": 30,
    "year": 2024,
    "month": 11,
    "totalAmount": 670000,
    "budgets": [
      {
        "categoryId": 5,
        "amount": 100000
      },
      {...}
    ],
    "updatedAt": "2024-10-18T07:14:08.521Z"
  }
}
```

- 실패 : 예산의 총액이 서버에서 정의한 범위를 벗어남
```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "path": "PUT /budgets/40",
  "errorCode": "BUDGET_TOTAL_AMOUNT_OUT_OF_RANGE",
  "detail": "총 예산의 범위(10,000,000,000)를 초과했습니다.",
  "timestamp": "2024-10-21T06:16:20.112Z"
}
```

- 실패 : categoryId가 지출 카테고리가 아닌 경우

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "path": "PUT /budgets/30",
  "errorCode": "CATEGORY_NOT_FOUND",
  "detail": "카테고리가 존재하지 않습니다.",
  "timestamp": "2024-10-18T07:23:56.159Z"
}
```

<br>

## ✅ 예산 조회

- 특정 연도/달의 예산을 조회합니다.
- 예산이 없는 경우 `id`는 `null`, `amount`는 `0`으로 지정하여 보냅니다.

### 요청 URL & 헤더

```
GET /budgets/{year}/{month}
Cookie: accessToken={JWT}
```

### 요청 경로 변수

| Name | Description | Required |
| --- | --- | :---: |
| year | 예산 연도 (YYYY)<br>- 2000 ≦ `year` ≦ 현재 연도 + 1 | O |
| month | 예산 월 (M~MM)<br>- 1 ≦ `month` ≦ 12 | O |

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | number \| null | 예산 고유 식별자 | O |
| year | number | 예산 연도 (YYYY)<br>- 2000 ≦ `year` ≦ 현재 연도 + 1 | O |
| month | number | 예산 월 (M~MM)<br>- 1 ≦ `month` ≦ 12 | O |
| budgets | Budget[ ] | 카테고리별 예산 | O |



- Budget

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| categoryId | number | 카테고리 고유 식별자 | O |
| categoryName | number | 카테고리 이름 | O |
| amount | number | 카테고리에 할당된 예산의 금액 (단위: 원)<br>- 0 ≦ `amount` ≦ 1,000,000,000 | O |



### 응답 예시

- 성공 : 해당 연도/월에 예산이 있는 경우

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "id": 29,
    "year": 2024,
    "month": 10,
    "budgets": [
      {
        "categoryId": 5,
        "categoryName": "food",
        "amount": 300000
      },
      {...}
    ]
  }
}
```

- 성공 : 해당 연도/월에 예산이 없는 경우
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "id": null,
    "year": 2024,
    "month": 10,
    "budgets": [
      {
        "categoryId": 5,
        "categoryName": "food",
        "amount": 0
      },
      {...}
    ]
  }
}
```

<br>

## ✅ 예산 추천

- 카테고리별 예산을 자동 생성하여 반환합니다.
- 모든 카테고리에 대한 예산이 반환됩니다.
- 추천받고자 하는 연도/월 직전 6개월 동안의 예산이 없다면 빈 배열로 반환합니다.

### 요청 URL & 헤더

```
GET /budgets/{year}/{month}/recommendation
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 경로 변수

| Name | Description | Required |
| --- | --- | :---: |
| year | 추천받을 예산 연도 (YYYY)<br>- 현재 연도 <= `year` <= 현재 연도 + 1 | O |
| month | 추천받을 예산 월 (M~MM)<br>- 1 <= `month` <= 12 | O |

### 요청 파라미터

| Name | Description | Required |
| --- | --- | :---: |
| totalAmount | 총 예산 금액 (단위: 원)<br>- 0 < `totalAmount` ≦ 10000000000 | O |

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| year | number | 추천할 예산 연도 (YYYY) | O |
| month | number | 추천할 예산 월 (M~MM) | O |
| budgets | Budget[ ] | 카테고리별 추천 예산<br>- 없으면 빈 배열  | O |

- Budget

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| categoryId | number | 카테고리 고유 식별자 | O |
| categoryName | string | 카테고리 이름 | O |
| amount | number | 카테고리에 할당된 예산 (단위: 원) | O |

### 응답 예시

- 성공 : 직전 6개월 동안에 등록된 예산이 없는 경우

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "year": 2024,
    "month": 6,
    "budgets": []
  }
}
```

- 성공 : 직전 6개월 동안에 등록된 예산이 있는 경우

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "year": 2024,
    "month": 11,
    "budgets": [
      {
        "categoryId": 5,
        "categoryName": "food",
        "amount": 280000
      },
      {...}
    ]
  }
}
```

<br>
<br>
<br>

# 내역 API

<br>

## ✅ 내역 생성

- 수입 또는 지출 내역을 생성합니다.

### 요청 URL & 헤더

```
POST /txs
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 본문

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| txType | string | 생성할 내역의 유형<br>- `income`, `expense` | O |
| txMethod | string | 생성할 내역의 거래 방법<br>- `cash`, `debit card`, `credit card`, `bank transfer` | O |
| amount | number | 생성할 내역의 금액 (단위: 원)<br>- 1 ≦ `amount` ≦ 1,000,000,000 | O |
| categoryId | number | 생성할 내역의 카테고리 고유 식별자 | O |
| date | string | 생성할 내역의 날짜 (ISO string) | O |
| description | string | 생성할 내역의 세부 내용<br>- `100`자 이하 | X |
| isExcluded | boolean | 생성할 내역의 합계, 통계 제외 여부 | O |

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | number | 생성된 내역의 고유 식별자 | O |
| txType | string | 생성된 내역의 유형<br>- `income`, `expense` | O |
| txMethod | string | 생성된 내역의 거래 방법<br>- `cash`, `debit card`, `credit card`, `bank transfer` | O |
| amount | number | 생성된 내역의 금액<br>- 1 ≦ `amount` ≦ 1,000,000,000 | O |
| categoryId | number | 생성된 내역의 카테고리 고유 식별자 | O |
| date | string | 생성된 내역의 날짜 (ISO string) | O |
| description | string | 생성된 내역의 세부 내용<br>- 없으면 빈 문자열 | O |
| isExcluded | boolean | 생성된 내역의 합계, 통계 제외 여부 | O |
| createdAt | string | 생성된 내역 생성 날짜 (ISO string) | O |

### 응답 예시

- 성공

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "data": {
    "id": 23,
    "txType": "expense",
    "txMethod": "credit card",
    "amount": 6800,
    "categoryId": 5,
    "date": "2024-10-21T06:09:19.526Z",
    "description": "커피",
    "isExcluded": true,
    "createdAt": "2024-10-21T06:10:13.586Z"
  }
}
```

- 실패 : 존재하지 않는 categoryId

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "path": "POST /txs",
  "errorCode": "CATEGORY_NOT_FOUND",
  "detail": "카테고리가 존재하지 않습니다.",
  "timestamp": "2024-08-12T07:31:09.317Z"
}
```

<br>

## ✅ 내역 수정

- 내역을 수정합니다.

### 요청 URL & 헤더

```
PUT /txs/{id}
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 경로 변수

| Name | Description | Required |
| --- | --- | :---: |
| id | 수정할 내역의 고유 식별자 | O |

### 요청 본문

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| txType | string | 수정할 내역의 유형<br>- `income`, `expense` | O |
| txMethod | string | 수정할 내역의 거래 방법<br>- `cash`, `debit card`, `credit card`, `bank transfer` | O |
| amount | number | 수정할 내역의 금액 (단위: 원)<br>- 1 ≦ `amount` ≦ 1,000,000,000 | O |
| categoryId | number | 수정할 내역의 카테고리 고유 식별자 | O |
| description | string | 수정할 내역의 세부 내용<br>- `100`자 이하 | O |
| isExcluded | boolean | 수정할 내역의 합계, 통계 제외 여부 | O |

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | number | 수정된 내역의 고유 식별자 | O |
| txType | string | 수정된 내역의 유형<br>- `income`, `expense` | O |
| txMethod | string | 수정된 내역의 거래 방법<br>- `cash`, `debit card`, `credit card`, `bank transfer` | O |
| amount | number | 수정된 내역의 금액 (단위: 원)<br>- 1 ≦ `amount` ≦ 1,000,000,000 | O |
| categoryId | number | 수정된 내역의 카테고리 고유 식별자 | O |
| date | string | 수정된 내역의 날짜 (ISO string) | O |
| description | string | 수정된 내역의 세부 내용<br>- 없으면 빈 문자열 | O |
| isExcluded | boolean | 수정된 내역의 합계, 통계 제외 여부 | O |
| updatedAt | string | 수정된 내역의 수정 날짜 (ISO string) | O |

### 응답 예시

- 성공

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "id": 1,
    "categoryId": 6,
    "txType": "expense",
    "txMethod": "credit card",
    "amount": 22000,
    "date": "2024-09-30T04:22:17.531Z",
    "description": "돌돌이",
    "isExcluded": false,
    "updatedAt": "2024-10-05T08:25:55.837Z"
  }
}
```

- 실패 : 존재하지 않거나 접근 권한이 없음

```http
HTTP/1.1 403 Forbidden
Content-Type: application/json

{
  "path": "PUT /txs/13",
  "errorCode": "TX_FORBIDDEN",
  "detail": "트랜잭션에 대한 권한이 없습니다.",
  "timestamp": "2024-10-04T15:15:05.160Z"
}
```

- 실패 : 존재하지 않는 categoryId

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "path": "PUT /txs/1",
  "errorCode": "CATEGORY_NOT_FOUND",
  "detail": "카테고리가 존재하지 않습니다.",
  "timestamp": "2024-10-05T08:32:08.404Z"
}
```

<br>

## ✅ 내역 목록 조회

- 지정한 날짜 구간(경계 포함)의 내역을 모두 조회합니다.
- 🚧 TODO: [ 카테고리, 지출 금액 구간 ] 필터링 🚧

### 요청 URL & 헤더

```
GET /txs
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 파라미터

| Name | Description | Required |
| --- | --- | :---: |
| startDate | 조회 시작 날짜 (ISO string) | O |
| endDate | 조회 종료 날짜 (ISO string) | O |

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | number | 내역 고유 식별자 | O |
| categoryName | string | 카테고리 이름 | O |
| txType | string | 내역 유형<br>- `income`, `expense` | O |
| txMethod | string | 내역 거래 방법<br>- `cash`, `debit card`, `credit card`, `bank transfer` | O |
| amount | number | 내역 금액 (단위: 원) | O |
| date | string | 내역 날짜 (ISO string) | O |

### 응답 예시

- 성공

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": [
    {
      "id": 1,
      "categoryName": "salary",
      "txType": "expense",
      "txMethod": "credit card",
      "amount": 6800,
      "date": "2024-09-30T04:22:17.531Z"
    },
    {...}
  ]
}
```

<br>

## ✅ 내역 합계 조회

- 지정한 날짜 구간(경계 포함)의 수입/지출 합계를 조회합니다.
- 합계 제외 처리한 내역은 합계에서 제외되지만, 내역 목록 조회 API 응답에는 포함됩니다.

### 요청 URL & 헤더

```
GET /txs/sum
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 파라미터

| Name | Description | Required |
| --- | --- | :---: |
| startDate | 조회 시작 날짜 (ISO string) | O |
| endDate | 조회 종료 날짜 (ISO string) | O |

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| totalIncome | number | 수입 합계 (단위: 원) | O |
| totalExpense | number | 지출 합계 (단위: 원) | O |

### 응답 예시

- 성공

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "totalIncome": 6800,
    "totalExpense": 6800
  }
}
```

<br>


## ✅ 내역 상세 조회

- 특정 내역을 상세 조회합니다.

### 요청 URL & 헤더

```
GET /txs/{id}
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 경로 변수

| Name | Description | Required |
| --- | --- | :---: |
| id | 조회할 내역의 고유 식별자 | O |

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | number | 내역 고유 식별자 | O |
| categoryId | number | 카테고리 고유 식별자 | O |
| txType | string | 내역 유형<br>- `income`, `expense` | O |
| txMethod | string | 내역 거래 방법<br>- `cash`, `debit card`, `credit card`, `bank transfer` | O |
| amount | number | 내역 금액 (단위: 원) | O |
| date | string | 내역 날짜 (ISO string) | O |
| description | string | 내역 세부 내용<br>- 없으면 빈 문자열 | O |
| isExcluded | boolean | 내역 합계, 통계 제외 여부 | O |

### 응답 예시

- 성공

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "id": 1,
    "categoryId": 5,
    "txType": "expense",
    "txMethod": "credit card",
    "amount": 6800,
    "date": "2024-09-30T04:22:17.531Z",
    "description": "커피",
    "isExcluded": false
  }
}
```

- 실패 : 존재하지 않거나 접근 권한이 없음

```http
HTTP/1.1 403 Forbidden
Content-Type: application/json

{
  "path": "GET /txs/13",
  "errorCode": "TX_FORBIDDEN",
  "detail": "트랜잭션에 대한 권한이 없습니다.",
  "timestamp": "2024-10-04T15:15:05.160Z"
}
```

<br>
<br>
<br>

## ✅ 내역 삭제

- 특정 지출 내역을 삭제합니다.

### 요청 URL & 헤더

```
DELETE /txs/{id}
Cookie: accessToken={JWT}
```

### 응답 예시

- 성공

```http
HTTP/1.1 204 No Content
```

- 실패 : 존재하지 않거나 접근 권한이 없음

```http
HTTP/1.1 403 Forbidden
Content-Type: application/json

{
  "path": "DELETE /txs/13",
  "errorCode": "TX_FORBIDDEN",
  "detail": "트랜잭션에 대한 권한이 없습니다.",
  "timestamp": "2024-10-05T09:27:23.412Z"
}
```

<br>
<br>
<br>

# 통계 API

<br>

## ✅ 지출 통계 조회

- 전년도 동월 대비 & 전월 대비 카테고리별 지출 통계를 조회합니다.
- 통계 제외 처리한 내역은 통계에서 제외되지만, 내역 목록 조회 API 응답에는 포함됩니다.

### 요청 URL & 헤더

```
GET /stats/expense/{year}/{month}?view={view}
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 경로 변수

| Name | Description | Required |
| --- | --- | :---: |
| year | 조회할 지출 통계 연도 (YYYY)<br>- 현재 연도 <= `year` <= 현재 연도 + 1 | O |
| month | 조회할 지출 통계 월 (M~MM)<br>- 1 <= `month` <= 12 | O |

### 요청 파라미터
| Name | Description | Required |
| --- | --- | :---: |
| view | 조회할 지출 통계의 유형<br>- `yearly`: 전년도 동월 대비 <br>- `monthly`: 전월 대비 | O |



### 응답 본문(data: JSON Array)
| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| categoryId | number | 카테고리 고유 식별자 | O |
| categoryName | string | 카테고리 이름 | O |
| previous | number | 전년도 동월/전월 카테고리 지출 (단위: 원) | O |
| current | number | 현재 월 카테고리 지출 (단위: 원) | O |

### 응답 예시

- 성공

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": [
    {
      "categoryId": 5,
      "categoryName": "food",
      "previous": 11100,
      "current": 0
    },
    {...}
  ]
}
```