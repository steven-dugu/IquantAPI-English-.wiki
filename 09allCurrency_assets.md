# allCurrency_assets

* Request Description: Get currency information

* Request address: /api/assets/allCurrency

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | success| Boolean | Request success or failure |
  | ret| String | response code |
  | msg| String | prompt information |
  | confirmBlockCount | Number | Verify Block Quantity |
  |currencyAllMoney|Bigdecimal|total market value|
  |currencyAllNum|Bigdecimal|Total number of coins|
  |currencyDigitNum|Number|Number intercepts several decimal places|
  |currencyUrl|String|link address of this currency|
  |marketFlag|Integer|whether it is market 1 is 0 no|
  |marketId|Integer||
  |marketLogo|Integer|currency icon|
  |marketName|String|currency English logo|
  |marketStatus|Integer|Opening the coin|
  |marketSymbol|String||
  |maxWithdraw|Bigdecimal ||
  |minChange|Bigdecimal ||
  |minNum|Bigdecimal ||
  |order|Integer||
  |rootFlag|Integer||
  |rootInterface|String|Bottom interface|
  |rootWalletId|String|root wallet ID|
  |rootWalletSite|String|root wallet address|
  |rpcPwd|String|rpc password|
  |rpcUrl|String|rpc path|
  |rpcUser|String|rpc account (username)|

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
