## [GET] 특정 성분 케디의 기준 목록

> 혁 - `Issue #10`

| 메소드 | 경로      | 짧은 설명        |
| ------ | --------- | ---------------- |
| GET    | /standard | 케디의 기준 정보 |



### 요청 헤더

```json
Content-Type: application/json
```



### 요청 쿼리

| key         | 설명          | 타입 | 비고     |
| ----------- | ------------- | ---- | -------- |
| product_idx  | 제품 인덱스   | Int  | NON-NULL |
| nutriend_idx | 영양소 인덱스 | Int  | NON-NULL |



### 응답 바디

| key                  | 설명        | 타입   | 비고 |
| -------------------- | ----------- | ------ | ---- |
| standard             | 케디의 기준 | String |      |
| standard_value       | 기준 값     | String |      |
| standard_description | 기준 설명   | String |      |

#### 성공

```json
{ 
    "status":200,
    "message":"케디의 기준 리스트 가져오기 성공",
    "data":[ 
        { 
            "standard":"함량",
            "standard_value":"1000mg",
            "standard_description":"오메가3는 ... 함량 ...머시기"
        },
        { 
            "standard":"흡수율",
            "standard_value":"EE",
            "standard_description":"오메가3는 ... EE ...머시기"
        },
        { 
            "standard":"인증마크",
            "standard_value":"O",
            "standard_description":"오메가3는 ... 인증마크 ...머시기"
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