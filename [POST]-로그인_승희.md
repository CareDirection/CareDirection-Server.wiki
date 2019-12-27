> 승희

## 로그인

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | /users/signin | 로그인    |

### 요청 헤더

```json
NONE
```

#### 요청 값 설명
| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| user_email | user의 아이디 값  | String |     |
| user_pw | user의 비밀번호 값  | String |     |

### 요청 바디

```json
{
    "user_email": "0603yang",
    "user_pw": "1234"
}
```

### 응답 바디

#### 로그인 성공

```json
{
    "status": 200,
    "message": "로그인 성공",
    "data": {
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJEb0lUU09QVCIsInVzZXJfaWR4IjoxfQ.5lCvAqnzYP4-2pFx1KTgLVOxYzBQ6ygZvkx5jKCFM08"
    }
}
```
#### 로그인 실패 - 존재하지 않는 ID

```json
{
    "status": 401,
    "message": "존재하지 않는 ID 입니다."
}
```

#### 로그인 실패 - 잘못된 PW

```json
{
    "status": 401,
    "message": "잘못된 PW 입니다."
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
