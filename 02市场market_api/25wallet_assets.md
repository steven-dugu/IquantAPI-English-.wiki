# wallet assets

* Request Description: Get Wallet Assets

* Request address: /api/assets/walletCurrencyUser

* Request Type: POST

* Request parameters:

  | Name | Type | Requirements | Description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | Name | Type | Description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|string|corresponding code|
  |msg| string | prompt information|
  |CNY|Bigdecimal type of decimal value|total valuation equivalent to RMB|
  |USD|Bigdecimal type of decimal value | Total valuation in US dollars |
  |num|Bigdecimal type of decimal value|total valuation equivalent to BTC|
  |aId|Integer|Currency Id|
  |assetId|Integer|Currency Pair Id|
  |assetLogo|string|currency icon|
  |assetName|string|currency name|
  |frozenNum|Bigdecimal type decimal value|freeze number|
  |num|Bigdecimal type of decimal value|quantity|

* Example:

```
# request
POST https://api.5iquant.org/api/assets/walletCurrencyUser
#Request.Body
{
  -- public parameters --
}
```
```
# response
{
    "data": {
        "caculateTotalAsset": {
            "CNY": "0E-8",
            "USD": "0E-8",
            "num": "0.0728000000000000"
        },
        "data": [
            {
                "aId": 25801,
                "assetId": 28,
                "assetLogo": "https://5iquant-web.oss-cn-hangzhou.aliyuncs.com/iqtex_coin/btc.png",
                "assetName": "BTC",
                "rrozenNum": "0E-8",
                "num": "0E-8"
            }
        ]
    },
    "msg": "Query was successful",
    "ret": "200",
    "success": true
}
```
