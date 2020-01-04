> `issue 16` 다은

## 현재복용제품추가

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | /product/{product_idx}/dose | 현재 복용제품 신규 등록하기   |

### 요청 쿼리

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| product_idx  |   복용제품으로 등록하려는 제품 idx    | Int |  NOT-NULL   |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkeCI6IjMifQ.-KEfwDT3c7yMpSO3ujWo_oZLa2cEHyKriDts_2BEvfg"
```

### 요청 바디
- 시작예정일 String 값, 형식은 "yyyy-MM-dd"
```json
{
    "dose_daily_quantity" : 20,
    "dose_start_date" : "2019-12-30",
    "dose_alarm" : "0000-00-00 17:30:00"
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
#### 현재복용제품추가 실패
* 이미 제품이 등록되어 있을 경우
```json
{
    "status": 403,
    "message": "duplicated"
}
```

* 입력값이 null value 인 경우

```json
{
    "status": 400,
    "message": "입력값에 Null Value",
    "data": null
}
```

* INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```
------
