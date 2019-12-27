> `issue #23` 다은

## 성분학습 성분리스트

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |  /learning/nutrients | 성분학습_성분학습리스트(6가지)    |

### 요청 헤더

```json
NONE
```

### 요청 쿼리

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |


### 응답 바디

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| nutrient_name |  영양소 이름  | String |     |

#### 성공

```json
{
    "status": 200,
    "message": "성분학습리스트 성공",
    "data": {
        "nutrient_name": "홍삼"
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
