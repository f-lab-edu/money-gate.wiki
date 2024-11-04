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


