> 재현

## 기능 성분 가져오기

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |  /function/nutrients| 기능 성분 가져오기    |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```

### 응답 바디

#### 제품검색 성공 - 검색 결과 O

```json
{
    "status": 200,
    "message": "기능 성분 가져오기 성공",
    "data" : [
      {
        "nutrient_name": "오메가3",
        "efficacy": [
          "간 회복",
          "피로 회복"
        ]
      },
      {
        "nutrient_name": "홍삼",
        "efficacy": [
          "간 회복",
          "피로 회복",
          "폐 회복"
        ]
      }
    ]
}
```

#### 복용 제품 복용 등록 실패 - 유효하지 않은 token일 경우

```json
{
    "status": 403,
    "message": "유효하지 않은 token 입니다."
}
```

#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```
------
