# Latest Deal

* Request Description: Get my latest transaction real-time data

* Request address: /api/trade/theLastDeal/${path}

* Request Type: GET

* Stitching parameters:

  | Name | Type | Requirements | Description |
  | :--- | :--- | :--- | :--- |
  | ${path}| String | Non-Fixed | Currency Pair Name (ETH_BTC) |

* Return value description:

  | Name | Type | Description |
  | :--- | :--- | :--- |
  | success | Boolean | Request success or failure |
  | ret | string | response code |
  | msg | String | Tips |
  |addTime|string|transaction time|
  |money|Bigdecimal type of decimal value|amount|
  |price|Bigdecimal type of decimal value|price|
  |num|Bigdecimal type of decimal value|quantity|
  |type|string|type buy (buy) sell (sell)|

  * Example:

```
# request
  GET https://api.5iquant.org/api/trade/theLastDeal/${path}
```
```
# response
{
  "success": true,
  "ret": "200",
  "msg":"",
  "data":[
    {
      "addTime": "12:19:00",
      "money": "0.0000585",
      "price": "1.5E-5",
      "num": "3.9",
      "type": "buy"
    }
  ]
```
