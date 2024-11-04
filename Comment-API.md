# Comment 생성
**Request**  
`POST /newsfeed/{newsFeedKey}/comment`

Body
```json
{
  "userId": 17,
  "body": "댓글입력"
}
```

**Response**  
200
```json
22
```

# Comment 수정
**Request**  
`PUT /comment/{commentId}`

Body
```json
{
  "userId": 17,
  "body": "댓글수정"
}
```

**Response**  
200
```json
22
```

# Comment 삭제
Soft Delete 방식을 취하므로 데이터는 보존됩니다.

**Request**  
`DELETE /comment/{commentId}`

**Response**  
200
```json
22
```

