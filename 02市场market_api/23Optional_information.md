# Optional information

* Request Description: Get real-time data of optional information

* Request address: /api/market/optional

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String| prompt information|
  |latestPrice|Bigdecimal |Latest transaction price|
  |change24Hour|Bigdecimal | 24H up and down |
  |low24Hour|Bigdecimal |24H minimum|
  |buyFee|Bigdecimal |Buy entry fee|
  |minBuyFee|Bigdecimal |minimum purchase fee|
  |latestPriceUSD|Bigdecimal |Dollar latest price|
  |latestPriceCNY|Bigdecimal |RMB latest price|
  |currencyNames|String|currency pairs apply|
  |high24Hour|Bigdecimal |24H highest|
  |currencyName|String|currency pair|
  |volume24Hour|Bigdecimal |24H volume|
  |minSellFee|Bigdecimal |minimum sell fee|
  |currencyId|Integer|currency pair ID|
  |sellFee|Bigdecimal |selling fee|
  |volumeCoin24Hour|Bigdecimal |24H currency turnover|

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
