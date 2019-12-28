# [GET] 효능 리스트

> 혁 - `Issue #13`

| 메소드 | 경로      | 짧은 설명   |
| ------ | --------- | ----------- |
| GET    | /efficacy | 효능 리스트 |



### 요청 헤더

```json
Content-Type: application/json
```



### 응답 바디

| key           | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| efficacy_idx  | 효능 인덱스 | Int    |      |
| efficacy_name | 효능 이름   | String |      |

#### 성공

```json
{ 
    "status":200,
    "message":"효능 리스트 가져오기 성공",
    "data":[ 
        { 
            "efficacy_idx":0,
            "efficacy_name":"간건강"
        },
        { 
            "efficacy_idx":1,
            "efficacy_name":"피로회복"
        },
        { 
            "efficacy_idx":2,
            "efficacy_name":"눈건강"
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