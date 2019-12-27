> `issue 16` 다은

## 현재복용제품추가

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | /product/dose | 현재 복용제품 신규 등록하기   |

### 요청 헤더

```json

```

### 요청 바디
```json
{
    "childuser_name": "엄마",
    "childuser_gender": "0",
    "childuser_birth": "1996"
}
```

### 응답 바디

#### 현재복용제품추가 성공


```json
{
    "status": 201,
    "message": "현재복용제품추가 성공",
}
```
#### 현재복용제품추가 실패 - 입력값이 null value 인 경우

```json
{
    "status": 400,
    "message": "입력값에 Null Value",
    "data": null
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
