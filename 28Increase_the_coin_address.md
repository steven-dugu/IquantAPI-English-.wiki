# Increase the coin address

* Request Description: Increase the coin address

* Request address: /api/assets/addNewWithdrawAddress

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |name|string|yes|address tag|
  |address|string|yes|coin address|
  |currencyId|Integer|yes|Currency Pair Id|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|string|corresponding code|
  |msg| string | prompt information|

* Example:

```
# request
   POST https://api.5iquant.org/api/assets/addNewWithdrawAddress
   #Request.Body
   {
     -- public parameters --
     "name": "e",
     "address":"alsjhfksahlfhdskafh",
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
