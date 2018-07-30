#User total assets

* Request Description: Get the total assets of the user

* Request address: /api/assets/totalCurrencyUser

* Request Type: POST

* Request parameters:

  | Name | Type | Requirements | Description|
  | :--- | :--- | :--- | :--- |

* Return value description:

  | Name | Type | Description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|string|corresponding code|
  |msg| string | prompt information|
  |coin|object|coin asset|
  |coinAssets|Bigdecimal type of decimal value|equivalent to BTC quantity|
  |coinCNY|Bigdecimal type of decimal value|shared RMB assets|
  |coinUSD|Bigdecimal type of decimal value|combined dollar assets|
  |otc|object|otc assets|
  |otcAssets|Bigdecimal type of decimal value | equivalent BTC quantity|
  |wallet|Objects | Wallet Assets |
  |walletAssets|Bigdecimal type of decimal value | equivalent BTC quantity|

* Example:

```
# request
POST https://api.5iquant.org/api/assets/totalCurrencyUser
#Request.Body
{
  -- public parameters --
}
```
```
# response
{
    "data": {
        "coin": {
            "coinAssets": 9999671.24174778,
            "coinCNY": "0E-8",
            "coinUSD": "0E-8"
        },
        "otc": {
            "otcAssets": 0E-8,
            "otcCNY": "0E-8",
            "otcUSD": "0E-8"
        },
        "wallet": {
            "walletAssets": 0.07280000,
            "walletCNY": "0E-8",
            "walletUSD": "0E-8"
        }
    },
    "msg": "Query was successful",
    "ret": "200",
    "success": true
}
```
