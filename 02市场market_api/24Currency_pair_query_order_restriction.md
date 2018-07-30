# Currency pair query order restriction

* Request Description: Get the current currency pair query order limit real-time data

* Request address: /api/trade/tradePair/${path}

* Request Type: GET

* Stitching parameters:

   | Name | Type | Requirements | Description |
   | :--- | :--- | :--- | :--- |
   |${path}|String Type|Non-Fixed|Currency Pair Name (ETH_BTC)|

* Return value description:

   | Name | Type | Description |
   | :--- | :--- | :--- |
   |success|Boolean|Request success or not|
   |ret|string|corresponding code|
   |msg| string | prompt information|
   |minTradeNum|Bigdecimal type decimal value|minimum order quantity|
   |minTradeCap|Bigdecimal type decimal value|minimum order amount|
   |currencyDigitalNum|integer|order maximum number of decimal places|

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
