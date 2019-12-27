> 재현

## child 사용자(개인정보) 추가하기

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | /users/child | child user 추가    |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```

### 요청 바디
- 여자일 때 childuser_gender = 0  
- 남자일 때 childuser_gender = 1
```json
{
    "childuser_name": "엄마",
    "childuser_gender": "0",
    "childuser_birth": "1996"
}
```

### 응답 바디

#### child 사용자 추가 성공

```json
{
    "status": 201,
    "message": "child 사용자 추가 성공",
    "data": {
        "childuser_idx": "14"
    }
}
```
#### child 사용자 추가 실패 - 유효하지 않은 token일 경우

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
