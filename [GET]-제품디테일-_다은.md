> `issue #19` 다은

## 제품디테일 

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | -------- |
| GET   |  /product/{product_idx}/detail/info | 제품디테일 정보 전달  |

### 요청 헤더

```json
NONE
```

### 요청 쿼리


### 응답 바디



#### 성공
- 제품의 이미지, 회사명, 제품명, 몇 정인지, 가격, 
3가지 기준과 값, 특징, 섭취방법, 성분정보, 첨가물, 주의사항
```json
{
    "status": 200,
    "message": "제품디테일 정보 전달 성공",
    "data": {
        "image_key" : "http://asdfkljasdfk..askdjfkls",
        "product_company_name" : "종근당",
        "product_name" : "트리플 오메가-3",
        "product_quantity_count" : "30",
        "product_quantity_price" : "16750",
        "product_standard1" : "",
        "product_standard2" : "",
        "product_standard3" : "",
        "product_standard1_value" : "",
        "product_standard2_value" : "",
        "product_standard3_value" : "",
        "product_detail_name" : "",

        "product_additives" : "",
        "product_cautions" : ""
    }
}
```
#### 실패

* INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```
------
