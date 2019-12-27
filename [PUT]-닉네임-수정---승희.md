> 승희

## 닉네임 수정하기

| 메소드 | 경로             | 짧은 설명      |
| ------ | ---------------- | -------------- |
| PUT    | /users/nickname | 닉네임 수정 |

### 요청 헤더

```json
Application: token
```

#### 요청 값 설명
| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| user_name |  user의 닉네임  | String |     |

### 요청 바디

```json
{
    "user_name" : "송이버섯"
}
```

### 응답 바디

#### 회원 정보 수정 성공

```json
{
    "status": 200,
    "message": "회원 정보 수정 성공",
}
```

#### 회원 정보 수정 실패

```json
{
    "status": 400,
    "message": "회원 정보 수정 실패",
}
```

#### 인증 실패

```json
{
    "status": 401,
    "message": "인증 실패" // 본인이 주장하는 사용자와 같은 사용자인지 확인
}
```

#### 다른 회원 정보 수정 시도

```json
{
    "status": 403,
    "message": "인가 실패" // 해당클라이언트에게 허가된 작업 X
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
