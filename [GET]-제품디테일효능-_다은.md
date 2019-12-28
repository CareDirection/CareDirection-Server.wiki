> `issue 21` 다은

## 제품디테일효능

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |  /product/{product_idx}/efficacy | 제품디테일효능(제품에 들어있는 기능성분의 효능 정보)    |


### 응답 바디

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
