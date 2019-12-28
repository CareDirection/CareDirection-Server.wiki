> `issue #36` 다은

## 복용제품등록위한정보 

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |   /products/{product_idx}/dose |  복용제품등록위한정보    |


### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```

### 요청 쿼리

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| product_idx|   제품 인덱스    | Int |  NON-NULL   |


### 응답 바디

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| image_key |  제품 이미지  | String |  NON-NULL   |
| product_name|  제품명  | String |  NON-NULL   |
| product_daily_dose|  권장섭취방법  | String |   NON-NULL  |

#### 복용제품등록위한정보 성공
```json
{
    "status": 200,
    "message": "복용제품등록위한정보  성공",
    "data": {
        "image_key": "http://asdfkljasdfk..askdjfkls",
        "product_name ": "트러플 오메가3",
        "product_daily_dose" : "1일 1회, 1회 1정 섭취"
    }
}
```
#### 복용제품등록위한정보 실패

* 입력값에 Null Value

```json
{
    "status": 400,
    "message": "입력값에 Null Value",
    "data": null
}
```
* 유효하지 않은 token일 경우

```json
{
    "status": 403,
    "message": "유효하지 않은 token 입니다."
}
```

* INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```
------
