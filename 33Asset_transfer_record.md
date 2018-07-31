# Asset transfer record

* Request Description: Get my current commissioned real-time data

* Request address: /api/assets/userTransfer

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |page|Integer|no|Pages|
  |size|Integer|no|How many data per page|
  |fromAccount|Integer|yes|transfer asset type (1-wallet, 2-coin, 3-C2C)|
  |toAccount|Integer|yes|Transfer asset type (1-wallet, 2-coin, 3-C2C)|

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
  |navigatePages|Integer|Navigation Page Numbers|
  |navigatepageNums|Array|All Navigation Page Numbers|
  |addTime|Long|add time|
  |num|Integer|quantity|
  |from|Integer|1-wallet, 2-coin, 3-C2C|
  |id|Integer|transfer number ID|
  |to|Integer|Go to that wallet 1-wallet, 2-coin, 3-C2C|
  |currencyId|Integer|Currency ID|
  |userId|Integer|user ID|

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
