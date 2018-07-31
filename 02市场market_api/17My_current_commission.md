# My current commission

* Request Description: Get my current commissioned real-time data

* Request address: /api/trade/iqtexCurrentOrderList

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |start|integer|no|page load,The default value is 0|
  |limit|Integer|no|How many data per pageThe default value is 10|
  |currencyId|integer|no|pass the corresponding currencyId (currency pair Id) according to user requirements,The default value is 0|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|string|corresponding code|
  |msg| string | prompt information|
  |pageNumber|integer|current page count|
  |pageSize|integer|number per page|
  |startIndex|integer|start index|
  |totalPage|Integer|Total Pages|
  |totalCount|integer|total number of records|
  |closing|String|Bid rate|
  |addTime|13 bit timestamp|delegation time|
  |orderId|integer|order number|
  |price|Bigdecimal type of decimal value|price|
  |num|string|quantity|
  |pairNames|String|Delegated currency pair name|
  |type|string|delegation type (buy) |
  |currencyId|integer|trusted currency pair ID|
  |pairName|string|trusted currency pair name|
  |navigatePages|Integer|Navigation Page Numbers|
  |navigatepageNums|Array|All Navigation Page Numbers|

* Example:

```
# request
  POST https://api.5iquant.org/api/trade/iqtexCurrentOrderList
  #Request.Body
  {
    -- public parameters --
    "start": "1",
    "limit": "10",
    "currencyId": "83"
  }
```
```
# response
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
        "closing": "0%",
        "addTime": 1526697940860,
        "orderId": 68866,
        "price": "1.0E-5",
        "num": "90.0",
        "pairNames": "BTM_BTC",
        "type": "buy",
        "currencyId": 83,
        "pairName": "BTM/BTC"
      }
      ],
    "navigatePages": 5,
    "navigatepageNums":[]
    }
  }
```
