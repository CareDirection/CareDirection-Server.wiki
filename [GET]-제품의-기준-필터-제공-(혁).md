## [GET] 제품의 기준 필터 제공

> 혁 - `Issue #8`

| 메소드 | 경로                                   | 짧은 설명             |
| ------ | -------------------------------------- | --------------------- |
| GET    | /product/{product_idx}/standard/filter | *아직 확정 아님* 제품의 기준 필터 제공 |



### 요청 헤더

```json
Content-Type: application/json
```



### 요청 Path

| key         | 설명        | 타입 | 비고     |
| ----------- | ----------- | ---- | -------- |
| product_idx | 제품 인덱스 | Int  | NON-NULL |



### 응답 바디

| key  | 설명 | 타입 | 비고 |
| ---- | ---- | ---- | ---- |
|      |      |      |      |
|      |      |      |      |

#### 성공

```json
{
    "status": 200,
    "message": "",
    "data": {
        "": ""
    }
}
```

#### 실패

* 입력값에 Null Value

```json
{
    "status": 400,
    "message": "입력 값에 null이 존재합니다.",
    "data": null
}
```

* 서버 내부 에러

```json
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```

------