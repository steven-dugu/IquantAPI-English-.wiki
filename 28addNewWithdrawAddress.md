# AddNewWithdrawAddress

* Request Description: Increase the coin address

* Request address: /api/assets/addNewWithdrawAddress

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |name|String|yes|address tag|
  |address|String|yes|coin address|
  |currencyId|Integer|yes|Currency Pair Id|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String| prompt information|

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
