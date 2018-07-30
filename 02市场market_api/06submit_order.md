#submitOrder

* Request Description: Order

* Request address: /api/trade/submitOrder

* Request Type: POST

* Request parameters:

   | Name | Type | Requirements | Description |
   | :--- | :--- | :--- | :--- |
   | price|string|non-fixed| transaction price|
   | num|string|non-fixed| number of transactions|
   | type|string|non-fixed | transaction type buy (buy) sell (sell)|
   | currencyId|integer|non-fixed|currency ID|

* Return value description:

   | Name | Type | Description |
   | :--- | :--- | :--- |
   |success|Boolean|Request success or not|
   |ret|string|corresponding code|
   |msg| string | prompt information|

* Example:

```
# request
POST https://api.5iquant.org/api/trade/submitOrder
#Request.Body
{
   -- public parameters --
   "currencyId": "83",
   "num": "2",
   "price": "200",
   "type": "buy",
}
```
```
# response
{
   "success": true,
   "ret": "200",
   "msg": "submitOrderSucceeded",
   "data": {}
}
```
