> 재현

## 특정 복용 제품 복용 등록하기 - 재현

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | /product/{product_idx}/dose/check | 복용 등록하기    |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```

### 응답 바디

#### 특정 제품 복용 등록 성공

```json
{
    "status": 201,
    "message": "복용 등록 성공"
}
```

#### 복용 제품 복용 등록 실패 - 유효하지 않은 token일 경우

```json
{
    "status": 403,
    "message": "유효하지 않은 token 입니다."
}
```

#### 복용 제품 복용 등록 실패 - 잘못된 product_idx일 경우

```json
{
    "status": 403,
    "message": "잘못된 product_idx 입니다."
}
```

#### 복용 제품 복용 등록 실패 - 이미 복용 등록을 한 경우

```json
{
    "status": 403,
    "message": "이미 복용 등록되었습니다."
}
```

#### 복용 제품 복용 등록 실패 - product_idx를 넘기지 않을 경우

```json
{
    "status": 403,
    "message": "필요한 값이 없습니다"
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
