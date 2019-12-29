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
    "data" : {
      "parent": {
        "user_name": "이재현"
      },
      "child": [
            {
            "childuser_name": "동생",
            "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"

            },
            {
            "childuser_name": "엄마",
            "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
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
