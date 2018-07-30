# Delete the coin address

* Request Description: Delete the coin address

* Request address: /api/assets/deleteWithdrawAddress

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |addressId|integer|non-fixed|wallet address ID|
  |currencyId|Integer|Non-Fixed|Currency Pair Id|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|string|corresponding code|
  |msg| string | prompt information|

* Example:

```
# request
   POST https://api.5iquant.org/api/assets/deleteWithdrawAddress
   #Request.Body
   {
     -- public parameters --
     "addressId": "10",
     "currencyId": "83"
   }
```
```
# response
{
   "success": true,
   "ret": "200",
   "msg": "success"
   "data": {}
}
```
