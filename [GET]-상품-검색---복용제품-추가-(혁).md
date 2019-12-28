## [GET] 상품 검색 - 복용제품 추가 (혁)

> 혁 - `Issue #7`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /product/dose/search | 복용제품 추가시 상품 검색 |



### 요청 헤더

```json
Content-Type: application/json
token: user-token
```



### 요청 쿼리

| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| query | 검색어 | String | NON-NULL |



### 응답 바디

| key                        | 설명                        | 타입    | 비고          |
| -------------------------- | --------------------------- | ------- | ------------- |
| image_location             | 이미지 Url                  | String  |               |
| product_idx                | 제품 인덱스                 | Int     |               |
| product_name               | 제품명                      | String  |               |
| product_company_name       | 제품 회사명                 | String  |               |
| product_is_import          | 해외직구 여부               | Boolean |               |
| product_price              | 가격                        | String  | "36,800원"    |
| product_price_per_unit     | 단위당 가격                 | String  | "(1알 750원)" |
| product_quantity           | 단위 용량                   | String  | "30정 기준"   |
| product_is_already_managed | 이미 관리 되고있는 제품여부 | Boolean |               |

#### 성공

```json
{ 
    "status":200,
    "message":"아티클 리스트 가져오기 성공",
    "data":[ 
        { 
            "image_location":"imageUrl",
            "product_idx":0,
            "product_name":"name",
            "product_company_name":"name",
            "product_is_import":true,
            "product_price":"36,800원",
            "product_price_per_unit":"(1알 750원)",
            "product_quantity":"30정 기준",
            "product_is_already_managed":false
        },
        { 
            "image_location":"imageUrl",
            "product_idx":1,
            "product_name":"name",
            "product_company_name":"name",
            "product_is_import":true,
            "product_price":"36,800원",
            "product_price_per_unit":"(1알 750원)",
            "product_quantity":"30정 기준",
            "product_is_already_managed":true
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