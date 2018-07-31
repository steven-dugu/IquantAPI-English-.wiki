# Latest Deal

* Request Description: Get my latest transaction real-time data

* Request address: /api/trade/theLastDeal/${path}

* Request Type: GET

* Stitching parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | ${path}| String | yes | Currency Pair Name (ETH_BTC) |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | success | Boolean | Request success or failure |
  | ret | String | response code |
  | msg | String | Tips |
  |addTime|String |transaction time|
  |money|Bigdecimal |amount|
  |price|Bigdecimal |price|
  |num|Bigdecimal |quantity|
  |type|String |type buy (buy) sell (sell)|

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
