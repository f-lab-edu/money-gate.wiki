# NewsFeed 조회
**Request**  
`GET /newsfeed?size=5&nextCursor={nextCursor}`

**Response**
```json
{
    "content": [
        {
            "key": "b642c274-cf8a-40ae-9a3f-cd70eb2a47c8",
            "mentorEmail": "joonhee@abc.com",
            "body": "hello",
            "createdAt": "2024-11-04T14:20:36"
        },
        {
            "key": "f3a2d85b-75f9-49c8-bf1a-8e9a4b5290d7",
            "mentorEmail": "sara@abc.com",
            "body": "good morning",
            "createdAt": "2024-11-04T13:15:20"
        },
        {
            "key": "c8a65df1-82b9-4a79-aabb-7d5a6f6d194a",
            "mentorEmail": "mark@abc.com",
            "body": "new update available",
            "createdAt": "2024-11-04T12:40:45"
        },
        {
            "key": "d0a6f293-5a7e-47b9-9fc2-79e6f7d094b5",
            "mentorEmail": "emily@abc.com",
            "body": "check out the latest feature",
            "createdAt": "2024-11-04T11:25:30"
        },
        {
            "key": "a98c374b-1234-44f0-8ba6-c7a5f6d2bc49",
            "mentorEmail": "james@abc.com",
            "body": "hello everyone",
            "createdAt": "2024-11-04T10:05:15"
        }
    ],
    "nextCursor": "5"
}
```
Offset으로 컨텐츠를 조회합니다. 다음 컨텐츠가 없는경우 nextCursor는 null입니다.  
처음 조회하는경우 nextCursor는 null 로 조회합니다.

# NewsFeed 생성
**Request**  
`POST /newsfeed`

Body
```json
{
  "mentorId": 13,
  "body": "본문입력"
}
```

**Response**  
200
```json
{
  "ae4623ae-8091-4d66-94c8-3a15bf201fbc"
}
```

# NewsFeed 수정
**Request**  
`PUT /newsfeed/{newsFeedKey}`

Body
```json
{
  "mentorId": 13,
  "body": "수정할 본문입력"
}
```

**Response**  
200
```json
{
  "ae4623ae-8091-4d66-94c8-3a15bf201fbc"
}
```

# NewsFeed 삭제
Soft Delete 방식을 취하므로 데이터는 보존됩니다.

**Request**  
`DELETE /newsfeed/{newsFeedKey}`

**Response**  
200
```json
{
  "ae4623ae-8091-4d66-94c8-3a15bf201fbc"
}
```

