# My current assets

* Request Description: Get real-time data of current assets

* Request address: /api/trade/myAssets/${path}

* Request Type: POST

* Stitching parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |${path}|String |Non-Fixed|Currency Pair Name (ETH_BTC)|

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String| prompt information|
  |AssetBalance|Bigdecimal |quantity|
  |AssetFrozon|Bigdecimal |freeze quantity|
  |name|String|currency name|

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
