# iqtexHistoryOrderList

* Request Description: Get my history commissioned real-time data

* Request address: /api/trade/iqtexHistoryOrderList

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |start|Number|non-fixed|page load|
  |limit|Number|Non-fixed|How many data per page|
  |currencyId|Number|Non-fixed|pass the corresponding currencyId (currency pair Id) according to user requirements|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String| prompt information|
  |pageNumber|Integer|current page count|
  |pageSize|Integer|number per page|
  |startIndex|Integer|start index|
  |totalPage|Integer|Total Pages|
  |totalCount|Integer|total number of records|
  |closing|String|currency rate|
  |addTime|Long|delegation time|
  |orderId|Integer|order number|
  |price|Bigdecimal |price|
  |num|String|quantity|
  |tradeNum|Bigdecimal |Number of transactions |
  |pairNames|String|Delegated currency pair name|
  |type|String|delegation type (buy) |
  |currencyId|Integer|trusted currency pair ID|
  |pairName|String|trusted currency pair name|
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
