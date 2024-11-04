# NewsFeedLike 생성
**Request**  
`POST /newsfeed/{newsFeedKey}/like?userId={userId}`

**Response**  
200
```json
{
    "status": "ok"
}
```


# NewsFeedLike 삭제
**Request**  
`POST /newsfeed/{newsFeedKey}/undo-like?userId={userId}`

**Response**  
200
```json
{
    "status": "ok"
}
```
