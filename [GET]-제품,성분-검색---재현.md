> 재현

## 제품,성분 검색

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |  /search/?query| 성분, 기능 성분 검색    |

### 요청 쿼리

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| query  |   검색할 단어    | String |  NOT-NULL   |

### 응답 바디

#### 제품검색 성공 - 검색 결과 O

```json
{
    "status": 200,
    "message": "성분 검색 성공",
    "data" : [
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
```
#### 성분 검색 성공 - 검색 결과 O
```json
{
    "status": 200,
    "message": "성분 검색 성공",
    "data" : {
      "tab_list" : [
          {
          "tab_name": "오메가3"
          },
          {
          "tab_name": "종합비타민"
          },
          {
          "tab_name": "홍삼"
          },
          {
          "tab_name": "로얄젤리"
          }
      ],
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
