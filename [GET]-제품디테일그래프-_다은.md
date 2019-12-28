> `issue 20` 다은

## 제품디테일그래프 

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |  /products/{product_idx}/graph | 제품디테일그래프   |



#### 제품디테일그래프  성공

**진오랑 데이터 다시한번 얘기해보기**
```json
{
    "status": 200,
    "message": "제품디테일그래프  성공",
    "data" : {
      "standard": {
        "max_dose": 80,
        "recommend_dose": 30
      },
      "nutrient": [
            {
            "nutrient_name": "비타민A",
            "nutrient_": 40
            },
            {
            "nutrient_name": "비타민D",
            "nutrient_": 70
            }
      ]
    }
}
```

#### 성분 그래프 정보 가져오기 실패 

#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```
------
