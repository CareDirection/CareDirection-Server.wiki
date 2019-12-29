> 재현

## 유저 관리 리스트 가져오기

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |  /users/list | 유저 리스트 가져오기  |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```

#### 유저 관리 리스트 가져오기 성공 - child user가 존재할 경우


```json
{
    "status": 200,
    "message": "유저 관리 리스트 가져오기 성공",
    "data": {
        "parent": {
            "user_name": "하이"
        },
        "child": [
            {
                "chiduser_name": "엄마",
                "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjaGlsZHVzZXJfaWR4IjoxLCJpYXQiOjE1Nzc2NTQwNjQsImV4cCI6ODc5Nzc2NTQwNjQsImlzcyI6ImNhcmUtZGlyZWN0aW9uIn0.z-e6y0aVEdz-N6uVCHUfLSlE-iWIj5RLL5IQywHTL-8"
            },
            {
                "chiduser_name": "아빠",
                "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjaGlsZHVzZXJfaWR4IjoxLCJpYXQiOjE1Nzc2NTQwNjQsImV4cCI6ODc5Nzc2NTQwNjQsImlzcyI6ImNhcmUtZGlyZWN0aW9uIn0.z-e6y0aVEdz-N6uVCHUfLSlE-iWIj5RLL5IQywHTL-8"
            }
        ]
    }
}
```

#### 유저 관리 리스트 가져오기 성공 - child user가 존재하지 않을 경우

```json
{
    "status": 204,
    "message": "유저 관리 리스트 가져오기 성공",
    "data" : {
      "parent": {
        "user_name": "이재현"
      }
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
