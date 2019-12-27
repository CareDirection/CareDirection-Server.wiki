> 승희

## 회원 가입

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | /users/signup | 회원 가입 |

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
    "user_email" : "0603yang",
    "user_pw" : "1234"
}
```

### 응답 바디

#### 회원 가입 성공

```json
{
    "status": 201,
    "message": "회원 가입 성공"
}
```
#### 회원 가입 실패 - PW 형식 오류

```json
{
    "status": 403,
    "message": "잘못된 password 형식 입니다."
}
```
#### 회원 가입 실패

```json
{
    "status": 409,
    "message": "중복된 id 입니다."
}
```

#### DB 에러

```json
{
    "status": 600,
    "message": "데이터베이스 에러"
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
