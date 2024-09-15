# Chart
### 경제 지표 요청(인플레이션, 선행지표)  
Request  
`GET /chart/{chartName}?period=6m`

Response
```json
{
  "type": "LEADING_INDICATOR",
  "content": [
    {
      "announcedAt": "2024-09-06T10:39:41+0000",
      "actual": 1.2,
      "consensus": 1.2,
      "last": 1.1
    }
  ]
}
```
# NewsFeed
### 게시글 읽어오기  
Request  
`GET /feed?size=10cursor=`

Response  
```json
{
  "content": [
    {
      "feedId": "2c59a6da-5f76-4f85-b71b-b08347a59d40"
      "userKey": "9ca494be-bb8b-4878-ba18-56185b8c96fc"
      "profileImage": "url",
      "nickName":"nickName",
      "likeCount":0,
      "text":"text",
      "createdAt": "2024-09-06T10:39:41+0000"
    }
  ],
  "nextCursor": "e8742001-416d-492b-aa23-5921b7277552"
}
```

### 게시글 생성  
Request  
POST /feed  

body
```json
{
  "content": {
    "text": "long text"
  }
}
```

Response  
```json
{
  "id": "2c59a6da-5f76-4f85-b71b-b08347a59d40"
}
```

### 게시글 수정
Request  
PUT /feed/{feedId}  

body
```json
{
  "content": {
    "text": "long text"
  }
}
```

Response  
```json
{
  "id": "2c59a6da-5f76-4f85-b71b-b08347a59d40"
}
```

### 게시글 삭제
Request  
DELETE /feed/{feedId}  

Response  

### 댓글 읽어오기  
Request  
GET /feed/{feedId}/comment

Response  
```json
{
  "content": [
    {
      "userKey": "2c59a6da-5f76-4f85-b71b-b08347a59d40"
      "profileImage": "url",
      "nickName":"nickName",
      "text":"text",
      "createdAt": "2024-09-06T10:39:41+0000"
    }
  ],
  "nextCursor": "e8742001-416d-492b-aa23-5921b7277552"
}
```

### 댓글 생성  
Request  
POST /feed/{feedId}/comment  

body
```json
{
  "content": {
    "text": "long text"
  }
}
```

Response  
```json
{
  "id": "2c59a6da-5f76-4f85-b71b-b08347a59d40"
}
```

### 댓글 삭제  
Request  
DELETE /feed/{feedId}/comment/{commentId}  

Response


### 댓글 수정    
Request  
PUT /feed/{feedId}/comment/{commentId}  

body
```json
{
  "content": {
    "text": "long text"
  }
}
```

Response  
```json
{
  "id": "2c59a6da-5f76-4f85-b71b-b08347a59d40"
}
```

