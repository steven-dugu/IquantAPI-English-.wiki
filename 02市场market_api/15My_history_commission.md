# My history commission

* Request Description: Get my history commissioned real-time data

* Request address: /api/trade/iqtexHistoryOrderList

* Request Type: POST

* Request parameters:

  | Name | Type | Requirements | Description |
  | :--- | :--- | :--- | :--- |
  |start|number|non-fixed|page load|
  |limit|Number|Non-fixed|How many data per page|
  |currencyId|Number|Non-fixed|pass the corresponding currencyId (currency pair Id) according to user requirements|

* Return value description:

  | Name | Type | Description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|string|corresponding code|
  |msg| string | prompt information|
  |pageNumber|integer|current page count|
  |pageSize|integer|number per page|
  |startIndex|integer|start index|
  |totalPage|Integer|Total Pages|
  |totalCount|integer|total number of records|
  |closing|string|currency rate|
  |addTime|13 bit timestamp|delegation time|
  |orderId|integer|order number|
  |price|Bigdecimal type of decimal value|price|
  |num|string|quantity|
  |tradeNum|Bigdecimal type of decimal value|Number of transactions |
  |pairNames|String|Delegated currency pair name|
  |type|string|delegation type (buy) |
  |currencyId|integer|trusted currency pair ID|
  |pairName|string|trusted currency pair name|
  |navigatePages|Integer|Navigation Page Numbers|
  |navigatepageNums|Array|All Navigation Page Numbers|

* Example:

```
#request
  POST https://api.5iquant.org/api/trade/iqtexHistoryOrderList
  #Request.Body
  {
    -- public parameters --
    "start": "1",
    "limit": "10",
    "currencyId": "83"
  }
```
```
#response
{
  "success": true,
  "ret": "200",
  "msg": "Querywassuccessful",
  "data":{
    "pageNumber": 1,
    "pageSize": 10,
    "startIndex": 0,
    "totalPage": 0,
    "totalCount": 0,
    "data":[
        {
          "addTime": 1532595786579,
          "closing": "100%",
          "currencyId": 103,
          "num": "1.85",
          "orderId": 916595,
          "pairName": "LTC/USDT",
          "pairNames": "LTC_USDT",
          "price": "1.85225",
          "tradeNum": "1.85",
          "type": "buy"
          }
      ],
    "navigatePages": 5,
    "navigatepageNums":[]
    }
  }
```
