> 승희 `issue #31`

## 나의성분진단(성분상세)

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   |  /nutrients/graph/detail | 나의 성분 진단(성분 상세 페이지) - 그래프, 개인 맞춤설명 |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```

#### 성분 그래프 정보 가져오기 성공

```json
{
    "status": 200,
    "message": "성분 그래프 정보 가져오기 성공",
    "data" : [{
            "nutrient_name": "비타민A",
            "my_change_value_description": "상한 섭취량 조정 3000ug -> 2000ug\n하한 섭취량 조절 1400ug -> 400ug",
            "my_current_value_percent": 28,
            "description": "시력과 면역력 강화에 도움을 주는 성분으로 결핍 시 안구건조증 등이 발생할 수 있습니다. \n\n비타민 A와 흡연은 상성이 좋지 않아요! 흡연자가 비타민 A를 지속적으로 복용했을 시 폐암 발생률이 28%까지 증가했다는 연구결과도 있답니다. 물론 비타민을 줄이는 것보다는 금연을 하는 것이 우리 몸에는 더 좋겠죠? \n\n치킨,피자,아메리카노,불백,사탕,식빵,아이스크림"
            },
            {
            "nutrient_name": "비타민B",
            "my_change_value_description": "상한 섭취량 조정 3000ug -> 2000ug",
            "my_current_value_percent": 88,
            "description": "비타민 A와 흡연은 상성이 좋지 않아요! 흡연자가 비타민 A를 지속적으로 복용했을 시 폐암 발생률이 28%까지 는 연구결과도 있답니다. 물론 비타민을 줄이는 것보다는 금연을 하는 것이 우리 몸에는 더 좋겠죠? \n\n치킨,피자,아메리카노,불백,사탕,식빵,아이스크림"
            },
            {
            "nutrient_name": "비타민C",
            "my_change_value_description": "null권장 섭취량 조정 1.2 -> 1.4",
            "my_current_value_percent": 55,
            "description": "안구 건강, 심혈관 질환 예방에 도움을 주는 성분으로 결핍 시 구내염, 노화 등이 발생할 수 있습니다. (상한량이 존재하지 않음) \n\n비타민 A와 흡연은 상성이 좋지 않아요! 흡연자가 비타민 A를 지속적으로 복용했을 시 폐암 발생률이 28%까지 증가했는 연구결과도 있답니다. 물론 비타민을 줄이는 것보다는 금연을 하는 것이 우리 몸에는 더 좋겠죠? \n\n치킨,피자,아메리카노,불백,사탕,식빵,아이스크림"
            }]
}
```

#### 성분 그래프 정보 가져오기 실패 - 유효하지 않은 token일 경우

```json
{
    "status": 403,
    "message": "유효하지 않은 token 입니다."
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
