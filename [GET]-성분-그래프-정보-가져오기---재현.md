> 재현

## 성분 그래프 정보 가져오기

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |  /nutrients/graph | 성분 그래프 가져오기(11가지 성능)    |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```

#### 성분 그래프 정보 가져오기 성공

**진오랑 데이터 다시한번 얘기해보기**
```json
{
    "status": 200,
    "message": "성분 그래프 정보 가져오기 성공",
    "data" : {
      "standard": {
        "max_dose": 80,
        "recommend_dose": 30
      },
      "nutrient": [
            {
            "nutrient_name": "비타민A",
            "nutrient_": 40
            },
            {
            "nutrient_name": "비타민D",
            "nutrient_": 70
            }
      ]
    }
}
```

#### 성분 그래프 정보 가져오기 실패 - 유효하지 않은 token일 경우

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
