# Current deal

* Request Description: Get current transaction real-time data

* Request address: /api/trade/myTrades/${path}

* Request Type: POST

* Stitching parameters:

  | Name | Type | Requirements | Description |
  | :--- | :--- | :--- | :--- |
  |${path}|String Type|Non-Fixed|Currency Pair Name (ETH_BTC)|

* Request parameters:

  | Name | Type | Requirements | Description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | Name | Type | Description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|string|corresponding code|
  |msg| string | prompt information|
  |addTime|string|transaction time|
  |money|Bigdecimal type of decimal value|amount|
  |price|Bigdecimal type of decimal value|price|
  |num|Bigdecimal type of decimal value|quantity|
  |type|string|delegation type (buy) |
  |pairName|string|currency pair|

  *Example:

```
# request
  POST https://api.5iquant.org/api/trade/myTrades/${path}
  #Request.Body
  {
    -- public parameters --
  }
```
```
# response
{
  "success": true,
  "ret": "200",
  "msg": "Querywassuccessful",
  "data":[
  {
    "addTime": "2018-06-13 12:19:00",
    "money": "0.03812158",
    "price": "1.61E-5",
    "num": "2367.8",
    "type": "buy",
    "pairName": "IQT/BTC"
  }
      ]
```
