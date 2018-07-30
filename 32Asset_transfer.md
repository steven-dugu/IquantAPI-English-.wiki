#Asset transfer

* Request Description: Asset Transfer

* Request address: /api/assets/transfer/asset

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | from|Integer|Non-fixed | Transfer start wallet, value 1, 2, 3, 1 for my wallet assets, 2 for currency trading account assets, 3 for C2C trading account assets |
  | to|Integer|Non-Fixed|Transfer Termination Wallet, values ​​1, 2, 3, 1 for my wallet assets, 2 for currency trading account assets, 3 for C2C trading account assets |
  | assetId|integer|non-fixed | ID of the transfer currency|
  | num|integer|non-fixed|transfer quantity|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|string|corresponding code|
  |msg| string | prompt information|

* Example:

```
# request
POST https://api.5iquant.org/api/assets/transfer/asset
#Request.Body
{
  -- public parameters --
  "from": "1",
  "to": "2",
  "assetId": "2",
  "num": "11",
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
