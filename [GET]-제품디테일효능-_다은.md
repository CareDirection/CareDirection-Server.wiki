> `issue 21` 다은

## 제품디테일효능

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |  /product/{product_idx}/efficacy | 제품디테일효능(제품에 들어있는 기능성분의 효능 정보)    |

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
| efficacy_name |  효능 이름  | String |  NON-NULL  |

#### 제품디테일효능 성공 

```json
{
    "status": 200,
    "message": "제품 디테일 효능 성공",
    "data": [
        {
            "efficacy_name": "효능D"
        },
        {
            "efficacy_name": "효능C"
        },
        {
            "efficacy_name": "효능B"
        },
        {
            "efficacy_name": "효능E"
        },
        {
            "efficacy_name": "효능A"
        }
    ]
}
```

#### 제품디테일효능 실패 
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
