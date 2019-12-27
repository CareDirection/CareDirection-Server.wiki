> 재현

## child 사용자 삭제하기

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| DELETE   | /users/child/${childuser_idx} | child user 삭제    |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```
### 요청 쿼리

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| childuser_idx  |   child user의 인덱스    | Int |  NOT-NULL   |

### 응답 바디

#### child 사용자 삭제 성공

- 재발급 된 token 발행 (클라에서 token 교체)

```json
{
    "status": 200,
    "message": "child 사용자 삭제 성공"
}
```
#### child 사용자 추가 실패 - 유효하지 않은 token일 경우

```json
{
    "status": 403,
    "message": "유효하지 않은 token 입니다."
}
```

#### child 사용자 추가 실패 - 유효한 childuser_idx가 아닐 경우, parent user와 child user 관계가 맞지 않을 경우

```json
{
    "status": 403,
    "message": "잘못된 요청입니다."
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
