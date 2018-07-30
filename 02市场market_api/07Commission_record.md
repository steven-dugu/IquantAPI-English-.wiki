#Commission record

* Request Description: Get real-time data of my delegate record

* Request address: /api/trade/entrustedRecord/${path}

* Request Type: GET

* Stitching parameters:

  | Name | Type | Requirements | Description |
  | :--- | :--- | :--- | :--- |
  |${path}|String|Non-Fixed|Currency Pair Name (ETH_BTC)|

* Return value description:

  | Name | Type | Description |
  | :--- | :--- | :--- |
  | success| Boolean | Request success or failure|
  | ret| string | corresponding code|
  | msg| string | prompt information|
  |addTime|string|transaction time|
  |buyOrderList|Array|Buy|
  |sellOrderList|Array|Sell Order|
  |price|Bigdecimal|price|
  |num|Bigdecimal|quantity|
  |type|string|type buy (buy) sell (sell)|

* Example:

```
# request
  GET https://api.5iquant.org/api/trade/entrustedRecord/${path}
```
```
# response
{
  "success": true,
  "ret": "200",
  "msg":"",
  "data":[
  "buyOrderList": [
      {
        "price": "4.5E-6",
        "num": "20.0",
        "type": "buy"
      }
    ],
    "sellOrderList": [
      {
        "price": "1.68E-5",
        "num": "300.0",
        "type": "sell"
      }
    ]
  ]
```
