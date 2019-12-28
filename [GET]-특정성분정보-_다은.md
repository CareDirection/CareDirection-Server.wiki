> `issue #24` 다은

## 특정성분정보 

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |   /learning/nutrients/{nutrient_idx} |  6가지 성분 중 하나 클릭하면 성분에 대한 이미지와 코멘트   |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```

### 요청 쿼리

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| nutrient_idx  |   영양소 인덱스    | Int |  NON-NULL   |


### 응답 바디

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| nutrient_common_comment |  성분 기본 설명  | String |     |
| nutrient_image |  성분 기본 이미지  | String |     |

#### 성공
- nutrient_image value는 url 형태로 제공
```json
{
    "status": 200,
    "message": "특정성분정보 가져오기 성공",
    "data": {
        "nutrient_common_comment": "홍삼을 먹으면 힘이나고 개발을 잘하고...",
        "nutrient_image ": "https://[bucket name].s3-[aws-region].amazonaws.com"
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

* 입력값에 Null Value

```json
{
    "status": 400,
    "message": "입력값에 Null Value",
    "data": null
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
