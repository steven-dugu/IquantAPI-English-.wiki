# Deposit

* Request Description: Coin

* Request address: /api/assets/deposit

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | currencyId|Integer|Non-fixed|Currency Id|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | success| Boolean | Request success or failure |
  | ret| string | corresponding code |
  | msg| string | prompt information |
  | num| The decimal value of the Bigdecimal type | Quantity |
  |chongzhiUrl|String|Recharge URL|
  |logo|string|logo|
  |currencyId|Integer|Currency ID|

* Example:

```
# request
  POST https://api.5iquant.org/api/assets/deposit
  #Request.Body
  {
    ----Public parameters----
    "currencyId": "2"
  }
```
```
# response
{
  "success": true,
  "ret": "200",
  "msg": "Successfully deposit",
  "data":{
          "num": "0E-8",
          "chongzhiUrl": "14FLc8DkH628YAt9toHMHDeGbZpdayxMf4",
          "logo": "https://5iquant-web.oss-cn-hangzhou.aliyuncs.com/iqtex_coin/btc.png",
          "currencyId": 28
  }
}
```
