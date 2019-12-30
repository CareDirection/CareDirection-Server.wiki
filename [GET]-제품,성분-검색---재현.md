> 재현

## 제품,성분 검색

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |  /search/?query=검색어&filter=product| 제품 검색    |
| GET   |  /search/?query=검색어&filter=nutrient&limit=2| 성분 검색 -> limit을 주면 해당 갯수의 데이터만 return, 없으면 전체리스트 return    |


### 요청 쿼리

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| query  |   검색할 단어    | String |  NOT-NULL   |

### 응답 바디

#### 제품검색 성공 - 검색 결과 O

```json
{
    "status": 200,
    "message": "검색 성공",
    "data": {
        "topData": {
            "product_idx": 6,
            "product_standard1": "함량",
            "product_standard2": "흡수율",
            "product_standard3": "인증마크",
            "product_standard1_value": "1100mg",
            "product_standard2_value": "EE",
            "product_standard3_value": "O"
        },
        "searchList": [
            {
                "product_idx": 6,
                "image_key": "https://care-direction.s3.ap-northeast-2.amazonaws.com/product/origin/HappyFace.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVNA3U6Q4VJ2GYAIX%2F20191230%2Fap-northeast-2%2Fs3%2Faws4_request&X-Amz-Date=20191230T163912Z&X-Amz-Expires=3000&X-Amz-Signature=8bc44eca03f705c3022d93d9a35167851361d839976e0d3411602c5743620c89&X-Amz-SignedHeaders=host",
                "product_name": "하하하",
                "product_company_name": "d",
                "product_is_import": 0,
                "product_quantity_price": 10000,
                "product_quantity_count": 30
            },
            {
                "product_idx": 7,
                "image_key": "https://care-direction.s3.ap-northeast-2.amazonaws.com/product/origin/HappyFace.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVNA3U6Q4VJ2GYAIX%2F20191230%2Fap-northeast-2%2Fs3%2Faws4_request&X-Amz-Date=20191230T163912Z&X-Amz-Expires=3000&X-Amz-Signature=8bc44eca03f705c3022d93d9a35167851361d839976e0d3411602c5743620c89&X-Amz-SignedHeaders=host",
                "product_name": "어쩌구 혁 99퍼센트하",
                "product_company_name": "d",
                "product_is_import": 0,
                "product_quantity_price": 15000,
                "product_quantity_count": 30
            }
        ]
    }
}
```
#### 성분 검색 성공 - 검색 결과 O
```json
{
    "status": 200,
    "message": "검색 성공",
    "data" : {
      "search_data" : [
          {
            "image_key": "http://asdfasdfasdf.com",
            "product_idx": 13,
            "product_name": "뉴트리디데이 프리미엄 오메가3",
            "product_company_name": "케디제약",
            "product_quantity_count": 30,
            "product_quantity_price": 16920,
            "product_daily_price": "(1일 188원)",
            "product_is_import": 1
          },
          {
            "image_key": "http://asdfasdfasdf.com",
            "product_idx": 13,
            "product_name": "뉴트리디데이 프리미엄 오메가3",
            "product_company_name": "케디제약",
            "product_quantity_count": 30,
            "product_quantity_price": 16920,
            "product_daily_price": "(1일 188원)",
            "product_is_import": 1
          },
          {
            "image_key": "http://asdfasdfasdf.com",
            "product_idx": 13,
            "product_name": "뉴트리디데이 프리미엄 오메가3",
            "product_company_name": "케디제약",
            "product_quantity_count": 30,
            "product_quantity_price": 16920,
            "product_daily_price": "(1일 188원)",
            "product_is_import": 1
          }
        ]
    }
}
```
#### 제품,성분 검색 성공 - 검색 결과 X
```json
{
    "status": 204,
    "message": "검색 결과가 없습니다."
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
