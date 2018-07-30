# current assets

* Request Description: Get real-time data of current assets

* Request address: /api/trade/myAssets/${path}

* Request Type: POST

* Stitching parameters:

  | Name | Type | Requirements | Description |
  | :--- | :--- | :--- | :--- |
  |${path}|String Type|Non-Fixed|Currency Pair Name (ETH_BTC)|

* Request parameters:

  | Name | Type | Requirements | Description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | Name | Type | Description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|string|corresponding code|
  |msg| string | prompt information|
  |AssetBalance|Bigdecimal type of decimal value|quantity|
  |AssetFrozon|Bigdecimal type decimal value|freeze quantity|
  |name|string|currency name|

* Example:

```
# request
  POST https://api.5iquant.org/api/trade/myAssets/${path}
  #Request.Body
  {
    -- public parameters --
  }
```
```
# response
{
  "success": true,
  "ret": "200",
  "msg": "Querywassuccessful",
  "data":[
  {
      "AssetBalance": "8888.13115195514",
      "AssetFrozon": "0.008516992",
      "name": "BTC"
  }
      ]
    }
```
