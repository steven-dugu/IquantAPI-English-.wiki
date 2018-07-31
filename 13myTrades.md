# myTrades

* Request Description: Get current transaction real-time data

* Request address: /api/trade/myTrades/${path}

* Request Type: POST

* Stitching parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |${path}|String|yes|Currency Pair Name (ETH_BTC)|

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String| prompt information|
  |addTime|String|transaction time|
  |money|Bigdecimal |amount|
  |price|Bigdecimal |price|
  |num|Bigdecimal |quantity|
  |type|String|delegation type (buy) |
  |pairName|String|currency pair|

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
