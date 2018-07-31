# DeleteWithdrawAddress

* Request Description: Delete the coin address

* Request address: /api/assets/deleteWithdrawAddress

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |addressId|Integer|yes|wallet address ID|
  |currencyId|Integer|yes|Currency Pair Id|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String | prompt information|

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
