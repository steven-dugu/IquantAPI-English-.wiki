# Asset transfer record

* Request Description: Get my current commissioned real-time data

* Request address: /api/assets/userTransfer

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |page|Integer|Non-fixed|Pages|
  |size|Integer|Non-fixed|How many data per page|
  |fromAccount|integer|non-fixed|transfer asset type (1-wallet, 2-coin, 3-C2C)|
  |toAccount|Integer|Non-fixed|Transfer asset type (1-wallet, 2-coin, 3-C2C)|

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
  |navigatePages|Integer|Navigation Page Numbers|
  |navigatepageNums|Array|All Navigation Page Numbers|
  |addTime|13-bit timestamp|add time|
  |num|integer|quantity|
  |from|integer|1-wallet, 2-coin, 3-C2C|
  |id|integer|transfer number ID|
  |to|Integer|Go to that wallet 1-wallet, 2-coin, 3-C2C|
  |currencyId|Integer|Currency ID|
  |userId|integer|user ID|

* Example:

```
# request
  POST https://api.5iquant.org/api/assets/userTransfer
  #Request.Body
  {
    -- public parameters --
    "page": "1",
    "size": "2",
    "fromAccount": "3",
    "toAccount": "1"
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
        "addTime": 1529395263414,
        "num": 10,
        "from": "2",
        "id": 88,
        "to": "3",
        "currencyId": "BTC",
        "userId": "yx@126.com"
      }
      ],
    "navigatePages": 5,
    "navigatepageNums":[]
    }
  }
```
