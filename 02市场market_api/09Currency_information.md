# Currency information

* Request Description: Get currency information

* Request address: /api/assets/allCurrency

* Request Type: POST

* Request parameters:

  | Name | Type | Requirements | Description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | Name | Type | Description |
  | :--- | :--- | :--- |
  | success| Boolean | Request success or failure |
  | ret| string | response code |
  | msg| string | prompt information |
  | confirmBlockCount | Number | Verify Block Quantity |
  |currencyAllMoney|Bigdecimal type of decimal value|total market value|
  |currencyAllNum|Bigdecimal type of decimal value|Total number of coins|
  |currencyDigitNum|Number|Number intercepts several decimal places|
  |currencyUrl|string|link address of this currency|
  |marketFlag|integer|whether it is market 1 is 0 no|
  |marketId|integer||
  |marketLogo|integer|currency icon|
  |marketName|string|currency English logo|
  |marketStatus|Integer|Opening the coin|
  |marketSymbol|string||
  |maxWithdraw|Bigdecimal type of decimal value||
  |minChange|Bigdecimal type decimal value||
  |minNum|Bigdecimal type of decimal value||
  |order|integer||
  |rootFlag|integer||
  |rootInterface|String|Bottom interface|
  |rootWalletId|String|root wallet ID|
  |rootWalletSite|string|root wallet address|
  |rpcPwd|string|rpc password|
  |rpcUrl|string|rpc path|
  |rpcUser|string|rpc account (username)|

* Example:

```
# request
POST https://api.5iquant.org/api/assets/allCurrency
#Request.Body
{
  -- public parameters --
}
```
```
# response
{
    "data": [
        {
            "confirmBlockCount": 2,
            "currencyAllMoney": 0.0,
            "currencyAllNum": 0.0,
            "currencyDigitNum": 8,
            "currencyUrl": "",
            "marketFlag": 1,
            "marketId": 28,
            "marketLogo": "https://5iquant-web.oss-cn-hangzhou.aliyuncs.com/iqtex_coin/btc.png",
            "marketName": "bitcoin",
            "marketStatus": 1,
            "marketSymbol": "BTC",
            "maxWithdraw": 0.0,
            "minChange": 0.1,
            "minNum": 0.001,
            "order": 1,
            "rootFlag": 1,
            "rootInterface": "",
            "rootWalletId": "",
            "rootWalletSite": "",
            "rpcPwd": "Bitcoin4iquant",
            "rpcUrl": "http://172.31.82.87:8332",
            "rpcUser": "iquant"
        }
    ],
    "msg": "Query was successful",
    "ret": "200",
    "success": true
}
```
