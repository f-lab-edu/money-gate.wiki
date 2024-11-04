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
Soft Delete 방식을 취하므로 데이터는 보존됩니다.  
**Request**  
`POST /newsfeed/{newsFeedKey}/undo-like?userId={userId}`

**Response**  
200
```json
{
    "status": "ok"
}
```
