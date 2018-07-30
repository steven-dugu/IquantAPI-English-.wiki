# Increase the coin address

* Request Description: Increase the coin address

* Request address: /api/assets/addNewWithdrawAddress

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |name|string|non-fixed|address tag|
  |address|string|non-fixed|coin address|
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
