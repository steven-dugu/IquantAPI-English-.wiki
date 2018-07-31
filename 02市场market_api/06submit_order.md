#submitOrder

* Request Description: Order

* Request address: /api/trade/submitOrder

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | price|String|yes| transaction price|
  | num|String|yes| number of transactions|、
  | type|String|yes | transaction type buy (buy) sell (sell)|
  | currencyId|Integer|yes|currency ID|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|、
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
