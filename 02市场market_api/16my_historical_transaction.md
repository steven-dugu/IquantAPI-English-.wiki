# My historical transaction

* Request Description: Get real-time data of my historical transactions

* Request address: /api/trade/iqtexHistoryTradeList

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :---| :---| :---| :---|
  | start| number| no| page load,The default value is 0|
  | limit| number| no| How many data per page,The default value is 10|
  | currencyId| number| no| pass the corresponding currencyId (currency pair Id) according to user requirements,The default value is 0
***
|
 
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
  |price|Bigdecimal type of decimal value|price|
  |num|Bigdecimal type of decimal value|quantity|
  |fee|Bigdecimal type of decimal value|handling fee|
  |type|string|type buy (buy) sell (sell)|
  |pairName|string|currency pair name|
  |turnover|Bigdecimal type of decimal value|transaction amount|
  |tradeId|Integer|OrderId|
  |nowTime|13-bit timestamp|transaction time|

* Example:

```
# request
  POST https://api.5iquant.org/api/trade/iqtexHistoryTradeList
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
        "price": "0.08",
        "num": "0.097",
        "fee": "1.552E-5",
        "type": "buy",
        "pairName": "ETH/BTC",
        "turnover": "0.00776000",
        "tradeId": 201902,
        "nowTime": 1528957571344
      }
    ],
    "navigatePages": 5,
    "navigatepageNums":[]
    }
  }
```

***

***

***

***

***
