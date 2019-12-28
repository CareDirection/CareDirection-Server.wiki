## [GET] 아티클 리스트

> 혁 - `Issue #4`

| 메소드 | 경로     | 짧은 설명     |
| ------ | -------- | ------------- |
| GET    | /article | 아티클 리스트 |



### 요청 헤더

```json
Content-Type: application/json
```



### 응답 바디

| key             | 설명             | 타입   | 비고 |
| --------------- | ---------------- | ------ | ---- |
| article_idx     | 아티클 인덱스    | Int    |      |
| article_title   | 아티클 제목      | String |      |
| article_content | 아티클 짧은 내용 | String |      |
| image_location   | 이미지 url      | String |      |

#### 성공

```json
{ 
    "status":200,
    "message":"아티클 리스트 가져오기 성공",
    "data":[ 
        { 
            "article_idx":0,
            "article_title":"title",
            "article_content":"content",
            "image_location":"imageUrl"
        },
        { 
            "article_idx":1,
            "article_title":"title",
            "article_content":"content",
            "image_location":"imageUrl"
        }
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