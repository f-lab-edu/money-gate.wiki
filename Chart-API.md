# Chart
### 경제 지표 조회(인플레이션, 선행지표)  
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

## Response 200
```json
{
  "type": "CORE_CPI",
  "content": [
    {
      "compareActualToForecastStatus": "UP",
      "actual": 1.2,
      "actualFormatted": "1.2%",
      "forecast": 1.0,
      "forecastFormatted": "1.0%",
      "previous": 1.1,
      "previousFormatted": "1.1%",
      "announcedAt": "2024-09-06T10:39:41+0000",
    }
  ]
}
```

| property | type | 설명 |
|-----------------|----------------------------------------------------------|---|
| type        | String | EconomyChartType (Inflation Indicator, Leading Indicator의 차트 타입들)|
| compareActualToForecastStatus | String | 실제지수와 예측지수를 비교한 상태(Consensus) ; UP, DOWN, NEUTRAL |       
| actual | Double | 실제지수 |
| actualFormatted | String | 실제지수 표기 |
| forecast | Double | 예측지수 |
| forecastFormatted | String | 예측지수 표기|
| previous | Double | 과거지수 |
| previousFormatted | String | 과거지수 표기 |
| announcedAt | String | 발표일 ISO8601 Date Time Format|
