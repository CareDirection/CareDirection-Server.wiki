> 승희 

## 기능 성분 가져오기

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |  /efficacy/list| 영향받는 효능 리스트 가져오기  |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```
#### 응답 값 설명
| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| data |  효능 이름 리스트  | String |     |

### 응답 바디

#### 영향받는 효능 리스트

```json
{
    "status": 200,
    "message": "내가 영향 받고있는 효능 리스트 조회 성공",
    "data": [
        "효능D",
        "효능C",
        "효능B",
        "효능E"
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
