> `issue 22` 다은

## 최저가정보 

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |  /product/{product_idx}/lowprice | 최저가정보   |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```
### 요청 바디
```json
{
     "product_quantity": 30
}    
```

### 요청 쿼리
| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| product_idx  |   제품 인덱스    | Int |  NON-NULL   |

### 응답 바디

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| link |  최저가 제품 바로가기  | String |  NON-NULL   |
| image |  이미지 | String |  NON-NULL   |
| lprice |  최저가격 | String |   NON-NULL  |
| mallName |  몰 이름 | String |  NON-NULL   |
| dailyPrice |  1일 가격 | String |   NON-NULL  |

#### 최저가정보 성공 

```json
{
    "status": 200,
    "message": "최저가정보 성공",
    data: [
         {
            "link" : 'https://search.shopping.naver.com/gate.nhn?id=21487093530',
            "image" : 'https://shopping-phinf.pstatic.net/main_2148709/21487093530.jpg',
            "lprice" : '16360',
            "mallName" : '위메프',
            "dailyPrice" : '545',
         }
         {
            "link" : 'https://search.shopping.naver.com/gate.nhn?id=21487093530',
            "image" : 'https://shopping-phinf.pstatic.net/main_2148709/21487093530.jpg',
            "lprice" : '16360',
            "mallName" : '위메프',
            "dailyPrice" : '545',
         }
         {
            "link" : 'https://search.shopping.naver.com/gate.nhn?id=21487093530',
            "image" : 'https://shopping-phinf.pstatic.net/main_2148709/21487093530.jpg',
            "lprice" : '16360',
            "mallName" : '위메프',
            "dailyPrice" : '545',
         }
}
```

#### 최저가정보 실패 
* 유효하지 않은 token일 경우

```json
{
    “status”: 401,
    “message”: “유효하지 않은 token 입니다.”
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
