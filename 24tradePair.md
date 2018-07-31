# Currency tradePair

* Request Description: Get the current currency pair query order limit real-time data

* Request address: /api/trade/tradePair/${path}

* Request Type: GET

* Stitching parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | ${path}| String | yes | Currency Pair Name (ETH_BTC) |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | success| Boolean |Request success or not|
  | ret| String | corresponding code |
  | msg| String | prompt information|
  |minTradeNum|Bigdecimal |minimum order quantity|
  |minTradeCap|Bigdecimal |minimum order amount|
  |currencyDigitalNum|Integer|order maximum number of decimal places|

* Example:

```
# request
   GET https://api.5iquant.org/api/trade/tradePair/${path}
```
```
# response
{
   "success": true,
   "ret": "200",
   "msg":"",
   "data":{
     "minTradeNum": "0.005",
     "minTradeCap":"0.00001",
     "currencyDigitalNum": 6
   }
```
