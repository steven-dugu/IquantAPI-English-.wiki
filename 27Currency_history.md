#Currency history

* Request Description: Currency History

* Request address: /api/assets/historyFilling

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | currencyId|Integer|Non-fixed|Currency Id|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | success| Boolean | Request success or failure |
  | ret| string | corresponding code |
  | msg| string | prompt information |
  |pageNumber|integer|current page count|
  |pageSize|integer|number per page|
  |startIndex|integer|start index|
  |totalPage|Integer|Total Pages|
  |totalCount|integer|total number of records|
  |addTime|integer|time|
  |num|integer|quantity|
  |assetsName|string|currency name|
  |txId|string|transaction hash|
  |url|string|charge address|
  |status|integer|status '0 is the node confirmation 1 is the coin-successful success 2 is the recharge 3-digit recharge success 4 auditing 5 coin-receiving',|

* Example:

```
# request
  POST https://api.5iquant.org/api/assets/historyFilling
  #Request.Body
  {
    ----Public parameters----
    "currencyId": "2"
  }
```
```
# response
{
  "success": true,
  "ret": "200",
  "msg": "Query was successful",
  "data":{
         "pageNumber": 1,
         "pageSize": 10,
         "startIndex": 0,
         "totalPage": 0,
         "totalCount": 0,
         "data":[
        {
        "addTime": 1514193649,
        "num": "1000.0",
        "assetsName": "IQT",
        "txId": "0xb9c880d3bde7d8e370fff9cb86121fb789954b63c28b08775bd87c80448feddc",
        "url": "0xdd0383bee4be92b855a1c6ce6792cdd330a640ff",
        "status": 3
        }
       ],
         "navigatePages": 5,
         "navigatepageNums":[]
  }
}
```
