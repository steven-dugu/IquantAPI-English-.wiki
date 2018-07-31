# WithdrawAsset

* Request Description: To withdraw coins

* Request address: /api/assets/withdrawAsset

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |address|String|yes|coin address|
  |currencyId|Integer|yes|Currency Pair Id|
  |num|Bigdecimal |yes|amount|
  |actualNum|Bigdecimal |yes|actual amount|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String | prompt information|

* Example:

```
# request
   POST https://api.5iquant.org/api/assets/withdrawAsset
   #Request.Body
   {
     -- public parameters --
     "address":"alsjhfksahlfhdskafh",
     "currencyId": "83",
     "num": "1111111",
     "actualNum":"111111"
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
