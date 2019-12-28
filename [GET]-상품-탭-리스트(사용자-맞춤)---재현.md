> 재현

## 상품 탭 리스트(사용자 맞춤)

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |  /users/custom/tablist| 상품 탭 리스트   |


### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```

### 응답 바디

#### 상품 탭 리스트 성공 - 검색 결과 O

```json
{
    "status": 200,
    "message": "상품 탭 리스트 성공",
    "data" : [
      {
      "tab_name": "오메가3"
      },
      {
      "tab_name": "종합비타민"
      },
      {
      "tab_name": "홍삼"
      },
      {
      "tab_name": "로얄젤리"
      }
    ]
}
```
#### 상품 탭 리스트 실패 - 유효하지 않은 token일 경우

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
