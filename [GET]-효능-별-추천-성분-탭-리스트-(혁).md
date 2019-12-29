## [GET] 효능 별 추천 성분 탭 리스트

> 혁 - `Issue #12`

| 메소드 | 경로                | 짧은 설명                |
| ------ | ------------------- | ------------------------ |
| GET    | /efficacy/{efficacy_idx}/nutrients | 효능 별 추천 성분 정보들 |



### 요청 헤더

```json
Content-Type: application/json
```



### 응답 바디

| key                       | 설명                  | 타입   | 비고 |
| ------------------------- | --------------------- | ------ | ---- |
| nutrient_idx              | 성분 인덱스           | Int    |      |
| nutrient_name             | 성분 이름             | String |      |
| nutrient_efficacy_comment | 효능에 따른 성분 설명 | String |      |
| image_location            | 이미지 Url            | String |  NULLABLE    |

#### 성공

```json
{ 
    "status":200,
    "message":"효능 별 추천 성분 탭 리스트 가져오기 성공",
    "data":[ 
        { 
            "nutrient_idx":0,
            "nutrient_name":"마카",
            "nutrient_efficacy_comment":"마카가 어쩌구저쩌구",
            "image_location":"image Url"
        },
        { 
            "nutrient_idx":1,
            "nutrient_name":"종합 비타민",
            "nutrient_efficacy_comment":"종합 비타민이 어쩌구저쩌구",
            "image_location":"image Url"
        },
        { 
            "nutrient_idx":2,
            "nutrient_name":"홍삼",
            "nutrient_efficacy_comment":"홍삼이 어쩌구저쩌구",
            "image_location":"image Url"
        },
        
        ...
        
    ]
}
```

#### 실패

* 서버 내부 에러

```json
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```

------