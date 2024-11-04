# Chart
### 경제 지표 요청(인플레이션, 선행지표)  
## Request  
`GET /chart/{chartName}`

### Inflation Indicator
| {chartName}            | 설명 |
|-----------------|----------------------------------------------------------|
| /cb-consumer        | 미국 CB 소비자 신뢰지수|
| /pce-price-index      | 미국 개인소비지출 물가지수|       
| /personal-income | 미국 개인소득 |
| /retail-sales   | 미국 소매판매|
| /new-home-sales      | 미국 신규주택판매 |
| /existing-home-sales      | 미국 기존주택판매 |
| /all-car-sales      | 미국 총자동차판매량 |
| /ism-manufacturing-pmi      | 미국 ISM제조업 구매관리자 지수 |
| /manufacturing-pmi      | S&P 미국 제조업 구매관리자지수 |

### Leading Indicator
| {chartName}            | 설명 |
|-----------------|----------------------------------------------------------|
| /core-cpi        | 미국 CB 소비자 신뢰지수|
| /cpi      | 미국 개인소비지출 물가지수|       
| /core-ppi | 미국 개인소득 |
| /retail-sales   | 미국 소매판매|
| /employment-cost-index      | 미국 신규주택판매 |
| /average-hourly-earnings      | 미국 기존주택판매 |

## Response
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


