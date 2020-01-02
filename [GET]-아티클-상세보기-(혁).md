## [GET] 아티클 상세보기

> 혁 - `Issue #5`

| 메소드 | 경로                   | 짧은 설명       |
| ------ | ---------------------- | --------------- |
| GET    | /article/{article_idx} | 아티클 상세보기 |



### 요청 헤더

```json
Content-Type: application/json
```



### 요청 쿼리

| key         | 설명          | 타입 | 비고     |
| ----------- | ------------- | ---- | -------- |
| article_idx | 아티클 인덱스 | Int  | NON-NULL |



### 응답 바디  
| key             | 설명             | 타입        | 비고 |
| --------------- | ---------------- | ----------- | ---- |
| image_key  | 이미지 Url       | String      |      |
| article_title   | 아티클 제목      |    String   |      |
| article_content | 아티클 내용      |   String    |      |  
| article_date | 아티클 게시 날짜      |   String    |   2020-01-01   |  
| sub_contents    | 아티클 하위 내용 | SubContents |      |

* SubContents

| key                 | 설명           | 타입   | 비고 |
| ------------------- | -------------- | ------ | ---- |
| image_key      | 이미지 Url     | String |      |
| sub_article_title   | 하위 내용 제목 | String |      |
| sub_article_content | 하위 내용      | String |      |

#### 성공

```json
{ 
    "status":200,
    "message":"아티클 리스트 가져오기 성공",
    "data":{ 
        "image_key":"http://www.asdfjlksdajf.com",
        "article_title":"title",
        "article_content":"content",
        "article_date":"2020.02.02"
        "sub_contents":[ 
            { 
                "sub_article_title":"sub_title",
                "sub_article_content":"sub_content",
                "image_key":"http://www.asdfjlksdajf.com"
            },
            { 
                "sub_article_title":"sub_title",
                "sub_article_content":"sub_content",
                "image_key":"http://www.asdfjlksdajf.com"
            }
        ]
    }
}
```

#### 실패

* 입력값에 Null Value

```json
{
    "status": 400,
    "message": "입력 값에 null이 존재합니다.",
    "data": null
}
```

* 서버 내부 에러

```json
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```

------