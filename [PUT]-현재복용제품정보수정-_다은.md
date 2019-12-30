> `issue 17` 다은

## 현재복용제품정보수정 

| 메소드 | 경로             | 짧은 설명      |
| ------ | ---------------- | -------------- |
| PUT    | /product/{product_idx}/dose | 현재복용제품정보수정  |

#### 요청 쿼리
| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| product_idx |  제품의 인덱스  | String |  NON-NULL   |

#### 요청 값 설명
| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| dose_daily_quantity |  1일 예상 복용량  | String |  NON-NULL   |
| dose_start_date |  복용 시작일  | String |  "yyyy-MM-dd", NON-NULL   |
| dose_alarm |  복용예상 시간  | String |  "0000-00-00 hh:mm", NON-NULL   |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```

### 요청 바디
- 시작예정일 String 값, 형식은 "yyyy-MM-dd"
```json
{
    "dose_daily_quantity" : 50,
    "dose_start_date" : "2019-12-31",
    "dose_alarm" : "0000-00-00 18:00:00"
}
```

#### 현재복용제품정보수정  성공
```json
{
    "status": 200,
    "message": "현재복용제품정보수정  성공",
    "data" : {
           "dose_daily_quantity" : 50,
           "dose_start_date" : "2019-12-31",
           "dose_alarm" : "0000-00-00 18:00:00"
    }
}
```

#### 현재복용제품정보수정  실패
* 수정하려는 제품이 등록되어있지 않았을 경우

```json
{
    "status": 400,
    "message": "현재복용제품정보수정 실패"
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
