> `issue #19` 다은

## 제품디테일 

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | -------- |
| GET   |  /product/{product_idx}/info | 제품디테일 정보 전달  |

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
| main_nutrient_name|  제품 메인 성분  | String |  NON-NULL  |
| image_key |  제품 이미지  | String |  이미지 url 전송, NON-NULL  |
| product_company_name |   회사명   |  String   |  NON-NULL   |
| product_name |  제품명  |  String      |  NON-NULL   |
| product_package_type |  포장 타입. 정인이 포인지 |  String      |  NON-NULL   |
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
| product_additives  |  첨가물  | String       |  NON-NULL   |
| product_cautions  |  주의사항  | String       |  NON-NULL  |

#### 성공
```json
{
    "status": 200,
    "message": "제품 상세 정보 가져오기 성공",
    "data": [
        {
            "count_price": {
                "product_quantity_count": 30,
                "product_quantity_price": 10000
            }
        },
        {
            "count_price": {
                "product_quantity_count": 60,
                "product_quantity_price": 20000
            }
        },
        {
            "common_data": {
                "main_nutrient_name": "다은",
                "image_key": "https://care-direction.s3.ap-northeast-2.amazonaws.com/product/origin/HappyFace.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVNA3U6Q4VJ2GYAIX%2F20191231%2Fap-northeast-2%2Fs3%2Faws4_request&X-Amz-Date=20191231T124229Z&X-Amz-Expires=3000&X-Amz-Signature=89fb900f14ed21372d85e2c11acaa7a4452c01952ef202110016aa0f4531c57c&X-Amz-SignedHeaders=host",
                "product_company_name": "d",
                "product_name": "뉴트리디데이 프리미엄 오메가 3 골드 1100",
                "product_package_type": 0,
                "product_standard1": "함량",
                "product_standard2": "흡수율",
                "product_standard3": "인증마크",
                "product_standard1_value": "1100mg",
                "product_standard2_value": "EE",
                "product_standard3_value": "O",
                "product_features_name" : "-알레스카 자연산 대구\n-첨단 분자 종류\n-글루텐,유제품,계란,땅콩 없음",
                "product_daily_dose" : "1일 1회,1회 1정 섭취",
                "product_detail_name" : "열량\n-열량(지방)\n...."
                "product_detail_value" : "13kcal\n 11kcal\n 10kcal..."
                "product_additives" : "젤라틴(생선/캡슐원료)\n글리세린(식물성/캡슐원료)",
                "product_cautions" : "-절대 권장량을 초과하여 섭취하지 마십시오\n-아래의 경우에 해당할 시에는 의사와.."
            }
        }
    ]
}
```
#### 실패
* 유효하지 않은 token일 경우

```json
{
    “status”: 401,
    “message”: “유효하지 않은 token 입니다.”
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
