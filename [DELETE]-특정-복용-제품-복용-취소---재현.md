> 재현

## 특정 복용 제품 복용 취소하기 - 재현

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| DELETE   | /product/{product_idx}/dose/check| 복용 취소하기    |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```

### 요청 바디
```json
{
    "dose_history_time": "2019.12.31"
}
```
#### 요청 바디 값 설명
| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| dose_history_time |  복용 취소할 제품 복용 등록 일자  | String |     |

### 응답 바디

#### 복용 취소하기 성공

```json
{
    "status": 200,
    "message": "복용 취소 성공"
}
```

#### 복용 취소하기 실패 - 유효하지 않은 token일 경우

```json
{
    "status": 403,
    "message": "유효하지 않은 token 입니다."
}
```

#### 복용 취소하기 실패 - 잘못된 product_idx일 경우

```json
{
    "status": 403,
    "message": "잘못된 product_idx 입니다."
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
