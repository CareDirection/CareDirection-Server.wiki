> `issue 22` 다은

## 최저가정보 

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |  /products/{product_idx}/lowprice | 최저가정보   |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```

### 요청 쿼리
| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| product_idx  |   제품 인덱스    | Int |  NON-NULL   |


#### 최저가정보 성공 

```json
{
    "status": 200,
    "message": "최저가정보 성공",
    "low_price" : "16750"
}
```

#### 최저가정보 실패 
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
