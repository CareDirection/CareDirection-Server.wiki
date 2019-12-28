> `issue #19` 다은

## 제품디테일 

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | -------- |
| GET   |  /products/{product_idx}/info | 제품디테일 정보 전달  |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```


### 요청 쿼리
| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| product_idx  |   제품 인덱스    | Int |  NON-NULL   |

### 응답 바디

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| image_key |  제품 이미지  | String |  이미지 url 전송, NON-NULL  |
| product_company_name |   회사명   |  String   |  NON-NULL   |
| product_name |  제품명  |  String      |  NON-NULL   |
| product_quantity_count |  몇 정인지   |  INT   |  NON-NULL   |
| product_quantity_price  |  가격   | INT    | NON-NULL    |
| product_standard1  |  성분별 케디기준1  |  String      |  효능,NON-NULL  |
| product_standard2  |  성분별 케디기준2  | String       |  NON-NULL   |
| product_standard3  |  성분별 케디기준3  |  String      | NON-NULL    |
| product_standard1_value  |  성분별 케디기준 값1  | String       |  NON-NULL   |
| product_standard2_value  |  성분별 케디기준 값2  | String       |  NON-NULL   |
| product_standard3_value  | 성분별 케디기준 값3   | String       |  NON-NULL   |
| product_features_name  |  제품특징  | String       |  NON-NULL   |
| product_daily_dose  |  섭취방법  | String       |  NON-NULL   |
| product_detail_name  |  성분정보 이름  | String       |  NON-NULL   |
| product_detail_value  |  성분정보 값  | String       |  NON-NULL   |
| product_detail_child_name  |  성분정보 서브이름  | String       |  NON-NULL   |
| product_detail_child_value  |  성분정보 서브값  | String       |  NON-NULL   |
| product_additives  |  첨가물  | String       |  NON-NULL   |
| product_cautions  |  주의사항  | String       |  NON-NULL  |

#### 성공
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
        "product_standard1" : "효능",
        "product_standard2" : "흡수율",
        "product_standard3" : "개별포장",
        "product_standard1_value" : "1100mg",
        "product_standard2_value" : "EE",
        "product_standard3_value" : "O",
        "product_features_name" : "-알레스카 자연산 대구\n-첨단 분자 종류\n-글루텐,유제품,계란,땅콩 없음",
        "product_daily_dose" : "1일 1회,1회 1정 섭취",
        "product_detail_name" : "열량"
        "product_detail_value" : "13kcal"
        "product_detail_child_name" : "-열량(지방)"
        "product_detail_child_value" : "11kcal"
        "product_additives" : "젤라틴(생선/캡슐원료)\n글리세린(식물성/캡슐원료)",
        "product_cautions" : "-절대 권장량을 초과하여 섭취하지 마십시오\n-아래의 경우에 해당할 시에는 의사와.."
    }
}
```
#### 실패
* 유효하지 않은 token일 경우

```json
{
    "status": 403,
    "message": "유효하지 않은 token 입니다."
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
