> 승희

## 개인정보 설문조사 추가하기

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | /users/servey/info | user 개인정보 설문조사 등록 |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```
#### 요청 바디 값 설명
| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| user_name |  user 이름/닉네임  | String |     |
| user_gender |  user 성별  | INT | 여자일 때 0, 남자일 때 1|
| user_birth |  user 출생년도  | String |     |

### 요청 바디
```json
{
    "user_name": "엄마",
    "user_gender": 0,
    "user_birth": "1996"
}
```

### 응답 바디

#### child 사용자 추가 성공

```json
{
    "status": 201,
    "message": "설문조사 성공"
}
```

#### 사용자 설문조사 실패 - 유효하지 않은 token일 경우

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
