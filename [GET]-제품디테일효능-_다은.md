> `issue 21` 다은

## 제품디테일효능

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |  /products/{product_idx}/efficacy | 제품디테일효능(제품에 들어있는 기능성분의 효능 정보)    |

### 요청 쿼리
| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| product_idx  |   제품 인덱스    | Int |  NON-NULL   |

### 응답 바디

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| efficacy_name |  효능 이름  | String |  NON-NULL  |

#### 제품디테일효능 성공 

```json
{
    "status": 200,
    "message": "제품디테일효능 성공",
    "data" : 
      {
        "efficacy": [
          "간 회복",
          "피로 회복"
        ]
      }
}
```

#### 제품디테일효능 실패 

#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```
------
