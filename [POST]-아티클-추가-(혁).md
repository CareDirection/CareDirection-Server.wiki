# [POST] 아티클 추가

> 혁 - `Issue #35`

| 메소드 | 경로     | 짧은 설명   |
| ------ | -------- | ----------- |
| POST   | /article | 아티클 추가 |



### 요청 헤더

```json
Content-Type: multipart/form-data
```



### 요청 바디

| key             | 설명             | 타입   | 비고     |
| --------------- | ---------------- | ------ | -------- |
| article_image   | 아티클 이미지    | Image  | NON-NULL |
| article_title   | 아티클 제목      | String | NON-NULL |
| article_content | 아티클 내용      | String | NON-NULL |
| sub_contents    | 아티클 하위 내용 | String | NON-NULL |

- SubContents

| key                 | 설명             | 타입   | 비고     |
| ------------------- | ---------------- | ------ | -------- |
| image_location      | 하위 내용 이미지 | Image  | Nullable |
| sub_article_title   | 하위 내용 제목   | String | NON-NULL |
| sub_article_content | 하위 내용        | String | NON-NULL |

```json
{ 
    "article_image":Image,
    "article_title":"title",
    "article_content":"content",
    "sub_contents":[ 
        { 
            "sub_article_title":"sub_title",
            "sub_article_content":"sub_content",
            "sub_article_image":Image
        },
        { 
            "sub_article_title":"sub_title",
            "sub_article_content":"sub_content",
            "sub_article_image":Image
        },
        
        ...
        
    ]
}
```



### 응답 바디

#### 성공

```json
{
    "status": 201,
    "message": "article insert success",
    "data": null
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