> 승희

## 라이프사이클 설문조사 추가하기

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | /survey/lifecycle| user 라이프사이클 설문조사 등록 |

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```
#### 요청 바디 값 설명
| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| user_survey_item_value1 |  첫번 째 질문에 대한 응답  | String |  (다중선택 가능 항목) 여러개 일 경우 구분자 `,` ex) "질병1,질병2,질병3", 없을 경우 "없음"   |
| user_survey_item_value2 |  두번 째 질문에 대한 응답  | String |  (다중선택 가능 항목) 여러개 일 경우 구분자 `,` ex) "질병1,질병2,질병3", 없을 경우 "없음"   |
| user_survey_item_value3 |  세번 째 질문에 대한 응답  | String |  ex) 네 or 아니오  |
| user_survey_item_value4 |  네번 째 질문에 대한 응답  | String |  ex) 네 or 아니오  |
| user_survey_item_value5 |  다섯 째 질문에 대한 응답  | String |  답변 항목 '그대로'(띄어쓰기 포함) ex) 7회 이상  |
| user_survey_item_value6 |  여섯 째 질문에 대한 응답  | String |  답변 항목 '그대로'(띄어쓰기 포함) ex) 7회 이상  |
| user_survey_item_value7 |  일곱 째 질문에 대한 응답  | String |  답변 항목 '그대로'(띄어쓰기 포함) ex) 7회 이상  |

### 요청 바디
```json
{
    "user_survey_item_value1": "질병1,질병2,질병3",
    "user_survey_item_value2": "없음",
    "user_survey_item_value3": "네",
    "user_survey_item_value4": "아니오",
    "user_survey_item_value5": "7회 이상",
    "user_survey_item_value6": "7회 이상",
    "user_survey_item_value7": "2회 이하"
}
```

### 응답 바디

#### 개인정보 설문조사 성공

```json
{
    "status": 201,
    "message": "설문조사 성공"
}
```

#### 사용자 설문조사 실패 - 유효하지 않은 token일 경우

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
