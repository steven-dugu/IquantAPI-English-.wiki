# Withdrawal

* Request Description: Withdrawal

* Request address: /api/trade/iqtexCancelOrder

* Request Type: POST

* Request parameters:

   | Name | Type | Requirements | Description |
   | :--- | :--- | :--- | :--- |
   |orderId|integer|non-fixed|order number of order to be revoked|

* Return value description:

   | Name | Type | Description |
   | :--- | :--- | :--- |
   |success|Boolean|Request success or not|
   |ret|string|corresponding code|
   |msg| string | prompt information|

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
