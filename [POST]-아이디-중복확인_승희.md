> 승희 `issue27`
## 아이디 중복 확인

| 메소드 | 경로             | 짧은 설명      |
| ------ | ---------------- | -------------- |
| POST    | /users/id	 | 아이디 중복 확인 |

### 요청 헤더

```json
NONE
```
#### 요청 값 설명
| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| user_email | user의 아이디 값  | String |     |

### 요청 바디

```json
{
    "user_email" : "0603yang"
}
```

### 응답 바디

#### 아이디 중복확인 성공

```json
{
    "status": 200,
    "message": "사용 가능한 ID 입니다."
}
```

#### 아이디 중복확인 실패

```JSon
{
    "status": 409,
    "message": "중복된 ID 입니다."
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
