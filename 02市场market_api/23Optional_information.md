# Optional information

* Request Description: Get real-time data of optional information

* Request address: /api/market/optional

* Request Type: POST

* Request parameters:

  | Name | Type | Requirements | Description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | Name | Type | Description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|string|corresponding code|
  |msg| string | prompt information|
  |latestPrice|Bigdecimal type of decimal value|Latest transaction price|
  |change24Hour|Bigdecimal type of decimal value | 24H up and down |
  |low24Hour|Bigdecimal type decimal value|24H minimum|
  |buyFee|Bigdecimal type decimal value|Buy entry fee|
  |minBuyFee|Bigdecimal type decimal value|minimum purchase fee|
  |latestPriceUSD|Bigdecimal type decimal value|Dollar latest price|
  |latestPriceCNY|Bigdecimal type decimal value|RMB latest price|
  |currencyNames|string|currency pairs apply|
  |high24Hour|Bigdecimal type decimal value|24H highest|
  |currencyName|string|currency pair|
  |volume24Hour|Bigdecimal type of decimal value|24H volume|
  |minSellFee|Bigdecimal type decimal value|minimum sell fee|
  |currencyId|integer|currency pair ID|
  |sellFee|Bigdecimal type of decimal value|selling fee|
  |volumeCoin24Hour|Bigdecimal type decimal value|24H currency turnover|

* Example:

```
# request
  POST https://api.5iquant.org/api/market/optional
  #Request.Body
  {
    -- public parameters --
  }
```
```
# response
{
    "data": [
        {
            "buyFee": "0.2",
            "change24Hour": "0.0",
            "currencyId": 40,
            "currencyName": "OMG/BTC",
            "currencyNames": "OMG_BTC",
            "high24Hour": "1.989697",
            "latestPrice": "1.989697",
            "latestPriceCNY": "111185.741199379401",
            "latestPriceUSD": "16384.21963741",
            "low24Hour": "1.989697",
            "minBuyFee": "0.0",
            "minSellFee": "0.0",
            "sellFee": "0.2",
            "volume24Hour": "0.7",
            "volumeCoin24Hour": "1.3927879"
        }
    ],
    "msg": "Query succeeded",
    "ret": "200",
    "success": true
}
```
