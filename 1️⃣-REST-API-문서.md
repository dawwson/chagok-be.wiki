# 1. 개요

- 이 문서는 `Budget Keeper` 의 `REST API` 사용법을 안내합니다.
- 로그인 성공시 `Set-Cookie` 헤더로 `JWT`가 발급됩니다. 
- 회원가입과 로그인을 제외한 모든 요청에는 `Cookie` 헤더로 `JWT`를 포함합니다.
- 모든 엔드포인트에서 요청 파라미터, 경로변수, 본문에 대한 유효성 검사를 진행합니다. 유효하지 않은 데이터일 경우 `400 Bad Request` 로 반환합니다.

<br>

# 2. 주요 상태 코드

| HTTP Status Code | 상태 | Description |
| :---: | --- | --- |
| 200<br>OK | 성공 | 서버가 클라이언트의 요청을 성공적으로 수행하였음을 의미합니다. |
| 201<br>Created | 성공 | 서버가 클라이언트의 요청을 성공적으로 수행 후 리소스가 생성되었음을 의미합니다. |
| 400<br>Bad Request | 실패 | 서버가 클라이언트 오류(잘못된 요청 구문 등)를 감지해 요청을 처리할 수 없거나, 하지 않는다는 것을 의미합니다. |
| 401<br>Unauthorized | 실패 | 클라이언트 오류 상태 응답 코드는 해당 리소스에 유효한 인증 자격 증명이 없기 때문에 요청이 수행되지 않았음을 나타냅니다. |
| 404<br>Not Found | 실패 | 서버가 요청받은 리소스를 찾을 수 없다는 것을 의미합니다.(보안상의 문제로 리소스에 대한 권한이 없을 때도 사용합니다.) |
| 409<br>Conflict | 실패 | 서버의 현재 상태와 요청이 충돌했음을 나타냅니다. 이미 존재하는 자원에 대해 다시 생성하고자 할 때 발생할 수 있습니다.  |
| 500<br>Internal Server Error | 실패 | 요청을 처리하는 과정에서 서버가 예상하지 못한 상황에 놓였다는 것을 나타냅니다. |

<br>

# 3. 응답 형식

- 모든 응답 형식은 `JSON`입니다.

## 성공 응답

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| data | JSON or JSON[ ] | 처리된 자원 데이터 | X |

## 실패 응답
| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| path | string | 에러 발생 경로 | O |
| errorCode | string | 에러 코드 | O |
| detail | number | 에러 설명 | O |
| timestamp | string | 에러 발생 시간 | O |

<br>

# 4. API 목록
| Method | URL | Description | Authorization | Completed |
| :---: | --- | --- | :---: | :---: |
| `POST` | `/auth/sign-up` | 회원가입 | X | ✅ |
| `POST` | `/auth/sign-in` | 로그인 | X | ✅ |
| `GET` | `/categories` | 카테고리 목록 조회 | O | ✅ |
| `PUT` | `/budgets/{year}/{month}` | 월별 예산 설정 | O | ✅ |
| `GET` | `/budgets/{year}/{month}/recommendation` | 월별 예산 추천 | O | ✅ |
| `POST` | `/expenses` | 지출 생성 | O | ✅ |
| `PATCH` | `/expenses/{id}` | 지출 수정 | O | ✅ |
| `GET` | `/expenses/{id}` | 지출 상세 조회 | O | ✅ |
| `GET` | `/expenses` | 지출 목록 조회 | O | ✅ |
| `DELETE` | `/expenses/{id}` | 지출 삭제 | O | ✅ |
| `GET` | `/expenses/statistics` | 지출 통계 | O | ✅ |

<br>

# 5. 사용자 API

## 회원가입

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

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | string | 생성된 사용자 고유 식별자(UUID) | O |
| email | string | 생성된 사용자 이메일 | O |

### 응답 예제

- 성공

```bash
HTTP/1.1 201 Created
Content-Type: application/json

{
  "data": {
    "id": "68e6bfa3-64f6-424f-9bcd-afa7ead060ce",
    "email": "test@gmail.com",
  }
}
```

- 실패 - 이미 존재하는 이메일

```bash
HTTP/1.1 409 Conflict
Content-Type: application/json

{
  "path": "POST /auth/sign-up",
  "errorCode": "USER_EMAIL_IS_DUPLICATED",
  "detail": "사용할 수 없는 이메일입니다.",
  "timestamp": "2024-08-12T07:26:31.064Z"
}
```

## 로그인

- 이메일과 비밀번호로 로그인한다. 성공시 `Set-Cookie` 헤더에 `JWT`가 저장된다.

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
| email | string | 로그인 된 사용자 이메일 | O |

### 응답 예제

- 성공

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Set-Cookie: accessToken={JWT}

{
  "data": {
    "id": "25421807-0d5d-456d-83b9-86573fb8e570",
    "email": "test@gmail.com"
  }
}
```

- 실패 - 존재하지 않는 이메일

```bash
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
  "path": "POST /auth/sign-in",
  "errorCode": "USER_EMAIL_DO_NOT_EXIST",
  "detail": "존재하지 않는 이메일입니다.",
  "timestamp": "2024-08-12T07:28:01.816Z"
}
```

- 실패 - 비밀번호 틀림

```bash
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
  "path": "POST /auth/sign-in",
  "errorCode": "USER_PASSWORD_IS_WRONG",
  "detail": "비밀번호가 일치하지 않습니다.",
  "timestamp": "2024-08-12T07:28:38.296Z"
}
```

# 6. 카테고리 API
## 카테고리 목록 조회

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

### 응답 예제

- 성공

```bash
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": [
    {
      "id": 1,
      "name": "식비"
    },
    {
      "id": 2,
      "name": "교통"
    }
  ]
}
```

# 7. 예산 API

## 월별 예산 설정

- 설정한 월별 예산이 없으면 새로 생성하고, 있으면 일괄 업데이트 합니다.
- 설정하지 않은 카테고리에 대해서는 `amount: 0`으로 설정되어 응답에 포함됩니다.

### 요청 URL & 헤더

```
PUT /budgets/{year}/{month}
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 경로 변수

| Name | Description | Required |
| --- | --- | :---: |
| year | 예산 연도(YYYY) | O |
| month | 예산 월(MM) | O |

### 요청 본문

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| budgetsByCategory | BudgetsByCategory[ ] | 카테고리별 예산 | O |
- BudgetsByCategory

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| categoryId | number | 카테고리 고유 식별자 | O |
| amount | number | 카테고리에 할당된 예산(단위: 원) | O |

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | number | 설정된 예산 고유 식별자 | O |
| year | string | 설정된 예산 연도(YYYY) | O |
| month | string | 설정된 예산 월(MM) | O |
| budgetsByCategory | BudgetsByCategory[ ] | 카테고리별 예산 | O |

- BudgetsByCategory

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| categoryId | number | 카테고리 고유 식별자 | O |
| amount | number | 카테고리에 할당된 예산(단위: 원) | O |

### 응답 예제

- 성공

```bash
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "id": 1,
    "year": "2023",
    "month": "06",
    "budgetsByCategory": [
      {
	"categoryId": 1,
	"amount": 380000
      },
      {
	"categoryId": 2,
	"amount": 380000
      },
      {
	"categoryId": 3,
	"amount": 0
      }
    ]
  }
}
```

## 월별 예산 추천

- 카테고리 별 예산을 자동 생성하여 반환합니다.
- 모든 카테고리에 대한 예산이 반환됩니다.

### 요청 URL & 헤더

```
GET /budgets/{year}/{month}/recommendation
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 파라미터

| Name | Description | Required |
| --- | --- | :---: |
| year | 추천받을 예산 연도(YYYY) | O |
| month | 추천받을 예산 월(MM) | O |

### 요청 파라미터

| Name | Description | Required |
| --- | --- | :---: |
| totalAmount | 총 예산 금액(단위: 원) | O |

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| year | string | 추천할 예산 연도 | O |
| month | string | 추천할 예산 월 | O |
| budgetsByCategory | BudgetsByCategory[ ] | 카테고리별 추천 예산 | O |
- BudgetsByCategory

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| categoryId | number | 카테고리 고유 식별자 | O |
| amount | number | 카테고리에 할당된 예산(단위: 원) | O |

### 응답 예제

- 성공

```bash
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "year": "2023",
    "month": "12",
    "budgetsByCategory": [
      {
	"categoryId": 1,
	"amount": 380000
      },
      {
	"categoryId": 2,
	"amount": 380000
      }
    ]
  }
}
```

# 8. 지출 API

## 지출 생성

- 카테고리를 지정하여 지출 내역을 생성합니다.

### 요청 URL & 헤더

```
POST /expenses
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 본문

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| categoryId | number | 생성할 지출 카테고리 고유 식별자 | O |
| content | string | 생성할 지출 내용 | O |
| amount | number | 생성할 지출 금액(단위: 원) | O |
| expenseDate | string | 생성할 지출 일시(ISO string) | O |

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | number | 생성된 지출 고유 식별자 | O |
| categoryId | number | 생성된 지출 카테고리 고유 식별자 | O |
| content | string | 생성된 지출 지출 내용 | O |
| amount | number | 생성된 지출 금액 | O |
| expenseDate | string | 생성된 지출 일시(ISO string) | O |
| isExcluded | boolean | 생성된 지출 합계 제외 여부 | O |
| createdAt | string | 생성된 지출 생성 시간(ISO string) | O |

### 응답 예제

- 성공

```bash
HTTP/1.1 201 Created
Content-Type: application/json

{
  "data": {
    "id": 5,
    "categoryId": 1,
    "content": "라면",
    "amount": 5000,
    "expenseDate": "2023-11-16T04:22:17.531Z",
    "isExcluded": false,
    "createdAt": "2023-11-16T12:03:39.190Z"
  }
}
```

- 실패 - 존재하지 않는 categoryId

```bash
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "path": "POST /expenses",
  "errorCode": "CATEGORY_NOT_FOUND",
  "detail": "카테고리가 존재하지 않습니다.",
  "timestamp": "2024-08-12T07:31:09.317Z"
}
```

## 지출 수정

- 특정 지출 내역을 수정합니다.
- 변경하지 않는 프로퍼티는 제외하고 보냅니다.

### 요청 URL & 헤더

```
PATCH /expenses/{id}
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 본문

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| categoryId | number | 수정할 지출 카테고리 고유 식별자 | X |
| content | string | 수정할 지출 내용 | X |
| amount | number | 수정할 지출 금액(단위: 원) | X |
| expenseDate | string | 수정할 지출 일시(ISO string) | X |
| isExcluded | boolean | 수정할 지출 합계 제외 여부 | X |

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | number | 수정된 지출 고유 식별자 | O |
| categoryId | number | 수정된 지출 카테고리 고유 식별자 | O |
| content | string | 수정된 지출 내용 | O |
| amount | number | 수정된 지출 금액 | O |
| expenseDate | string | 수정된 지출 생성 일시 | O |
| updatedAt | string | 수정된 지출 수정 시간(ISO string) | O |

### 응답 예제

- 성공

```bash
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "id": 1,
    "categoryId": 1,
    "content": "떡볶이",
    "amount": 10000,
    "expenseDate": "2023-11-16T04:22:17.531Z",
    "isExcluded": true,
    "updatedAt": "2023-11-16T11:54:23.368Z"
  }
}
```

- 실패 - 존재하지 않는 categoryId

```bash
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "path": "PATCH /expenses/123",
  "errorCode": "CATEGORY_NOT_FOUND",
  "detail": "카테고리가 존재하지 않습니다.",
  "timestamp": "2024-08-12T07:31:09.317Z"
}
```

- 실패 - 리소스가 존재하지 않거나 접근 권한이 없음(보안을 위해 404로 처리합니다.)

```bash
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "path": "PATCH /expenses/123",
  "errorCode": "EXPENSE_NOT_FOUND",
  "detail": "지출이 존재하지 않습니다.",
  "timestamp": "2024-08-12T07:35:59.852Z"
}
```

## 지출 목록 조회

- 총 지출 합계와 카테고리별 지출 합계를 포함하여, 기간별 지출 목록을 조회합니다.
- [ 카테고리, 지출 금액 구간 ] 필터링을 할 수 있습니다.
- 총 지출 합계와 카테고리 별 지출 합계에서 합계 제외 처리한 지출은 제외됩니다. 그러나 지출 목록에서는 포함됩니다.

### 요청 URL & 헤더

```
GET /expenses
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 파라미터

| Name | Description | Required |
| --- | --- | :---: |
| startDate | 조회 시작일(ISO string) | O |
| endDate | 조회 종료일(ISO string) | O |
| categoryId | 조회할 카테고리 ID | X |
| minAmount | 최소 금액(maxAmount를 포함할 경우 반드시 포함) | X |
| maxAmount | 최대 금액(minAmount를 포함할 경우 반드시 포함) | X |

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| totalAmount | number | 총 지출 합계(단위: 원) | O |
| expensesByCategory | ExpenseByCategory [ ] | 카테고리별 지출 합계(없으면 빈 배열) | O |
| expenses | Expense [ ] | 지출 목록(없으면 빈 배열) | O |
- ExpenseByCategory

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| categoryId | number | 카테고리 고유 식별자 | O |
| categoryName | string | 카테고리 이름 | O |
| totalAmount | number | 카테고리 지출 합계(단위: 원) | O |
- Expense

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | number | 지출 고유 식별자 | O |
| content | number | 지출 내용 | O |
| amount | number | 지출 금액(단위: 원) | O |
| expenseDate | string | 지출 일시(ISO string) | O |
| categoryName | string | 카테고리 이름 | O |

### 응답 예제

- 성공

```bash
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "totalAmount": 40000,
    "totalAmountByCategory": [
      {
        "categoryId": 1,
        "name": "식비",
        "totalAmount": 15000
      },
      {
        "categoryId": 2,
        "name": "교통",
        "totalAmount": 10000
      },
      {
        "categoryId": 7,
        "name": "의류",
        "totalAmount": 40000
      }
    ],
    "expenses": [
      {
        "id": 4,
        "content": "바지 샀음",
        "amount": 40000,
        "expenseDate": "2023-11-16T04:22:17.531Z",
        "categoryName": "의류"
      }
    ]
  }
}
```

## 지출 상세 조회

- 특정 지출 내역을 상세 조회합니다.

### 요청 URL & 헤더

```
GET /expenses/{id}
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 요청 경로 변수

| Name | Description | Required |
| --- | --- | :---: |
| id | 조회할 지출 고유 식별자 | O |

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| id | number | 지출 고유 식별자 | O |
| categoryId | number | 카테고리 고유 식별자 | O |
| content | string | 지출 내용 | O |
| amount | number | 지출 금액 | O |
| isExcluded | boolean | 지출 합계 제외 여부 | O |
| createdAt | string | 지출 생성 시간(ISO string) | O |
| updatedAt | string | 지출 수정 시간(ISO string) | O |

### 응답 예제

- 성공

```bash
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "id": 1,
    "categoryId": 1,
    "content": "떡볶이",
    "amount": 10000,
    "expenseDate": "2023-11-16T04:22:17.531Z",
    "isExcluded": true,
    "createdAt": "2023-11-16T09:01:39.091Z",
    "updatedAt": "2023-11-16T17:59:51.475Z"
  }
}
```

- 실패 - 존재하지 않거나 접근 권한이 없음(보안을 위해 404로 처리합니다.)

```bash
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "path": "GET /expenses/123",
  "errorCode": "EXPENSE_NOT_FOUND",
  "detail": "지출이 존재하지 않습니다.",
  "timestamp": "2024-08-12T07:37:13.591Z"
}
```

## 지출 삭제

- 특정 지출 내역을 삭제합니다.

### 요청 URL & 헤더

```
DELETE /expenses/{id}
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 응답 예제

- 성공

```bash
HTTP/1.1 204 No Content
Content-Type: application/json
```

- 실패 - 존재하지 않거나 접근 권한이 없음(보안을 위해 404로 처리합니다.)

```bash
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "path": "DELETE /expenses/123",
  "errorCode": "EXPENSE_NOT_FOUND",
  "detail": "지출이 존재하지 않습니다.",
  "timestamp": "2024-08-12T07:44:05.936Z"
}
```

## 지출 통계

- 지난달/지난주 대비 이번달/이번주 지출 총액, 카테고리 별 소비율 통계를 조회합니다.

### 요청 URL & 헤더

```
GET /expenses/statistics
Cookie: accessToken={JWT}
Content-Type: application/json
```

### 응답 본문(data: JSON)

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| monthlyExpenseByCategory | MonthlyExpenseByCategory[ ] | 지난달/이번달 카테고리별 지출 합계 | O |
| weeklyExpenseByCategory | WeeklyExpenseByCategory[ ] | 지난주/이번주 카테고리별 지출 합계 | O |

- MonthlyExpenseByCategory

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| categoryId | number | 카테고리 고유 식별자 | O |
| categoryName | string | 카테고리 이름 | O |
| lastMonthExpense | number | 해당 카테고리의 지난 달 지출 합계(단위: 원) | O |
| thisMonthExpense | number | 해당 카테고리의 이번 달 지출 합계(단위: 원) | O |

- WeeklyExpenseByCategory

| Name | Type | Description | Required |
| --- | --- | --- | :---: |
| categoryId | number | 카테고리 고유 식별자 | O |
| categoryName | string | 카테고리 이름 | O |
| lastWeekExpense | number | 해당 카테고리의 7일 전 지출 합계(단위: 원) | O |
| thisWeekExpense | number | 해당 카테고리의 오늘 지출 합계(단위: 원) | O |

### 응답 예제

- 성공

```bash
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "monthlyExpenseByCategory": [
      {
	"categoryId": 1,
	"categoryName": "식비",
	"lastMonthExpense": 0,
	"thisMonthExpense": 15000
      },
      {
	"categoryId": 2,
	"categoryName": "교통",
	"lastMonthExpense": 0,
	"thisMonthExpense": 10000
      },
      {...}
    ],
    "weeklyExpenseByCategory": [
      {
	"categoryId": 1,
	"categoryName": "식비",
	"lastWeekExpense": 15000,
	"thisWeekExpense": 0
      },
      {
	"categoryId": 2,
	"categoryName": "교통",
	"lastWeekExpense": 0,
	"thisWeekExpense": 0
      },
      {...}
    ]
  }
}
```