## [GET] 제품의 기준 필터 제공

> 혁 - `Issue #8`

| 메소드 | 경로             | 짧은 설명             |
| ------ | ---------------- | --------------------- |
| GET    | /standard/filter | 제품의 기준 필터 제공 |



### 요청 헤더

```json
Content-Type: application/json
```



### 요청 Query

| key         | 설명        | 타입 | 비고     |
| ----------- | ----------- | ---- | -------- |
| product_idx | 제품 인덱스 | Int  | NON-NULL |



### 응답 바디

| key                   | 설명        | 타입        | 비고     |
| --------------------- | ----------- | ----------- | -------- |
| filter_standard       | 제품 기준   | String      |          |
| filter_standard_items | 필터 항목들 | StringArray | 배열임 ! |

#### 성공

```json
{
    "status": 200,
    "message": "조회 성공",
    "data": [
        {
            "filter_standard": "함량",
            "filter_standard_items": [
                "1000mg ~ 1500mg",
                "1500mg ~ 2000mg",
                "2000mg ~ 2500mg"
            ]
        },
        {
            "filter_standard": "흡수율",
            "filter_standard_items": [
                "ee",
                "rtg"
            ]
        },
        {
            "filter_standard": "인증마크",
            "filter_standard_items": [
                "o",
                "x"
            ]
        }
    ]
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