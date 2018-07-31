# iqtexCancelOrder

* Request Description: Withdrawal

* Request address: /api/trade/iqtexCancelOrder

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |orderId|Integer|yes|order number of order to be revoked|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String | prompt information|

* Example:

```
# request
POST https://api.5iquant.org/api/trade/iqtexCancelOrder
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
   "msg": "Undo successfully",
   "data": {}
}
```
