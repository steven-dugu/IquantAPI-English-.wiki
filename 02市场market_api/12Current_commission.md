# Current commission

* Request Description: Get current commissioned real-time data

* Request address: /api/trade/myOrders/${path}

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
  |orderId|integer|order number|
  |price|Bigdecimal type of decimal value|price|
  |num|Bigdecimal type of decimal value|quantity|
  |tradeNum|Bigdecimal type of decimal value|Number of transactions |
  |type|string|delegation type (buy) |

* Example:

```
# request
  POST https://api.5iquant.org/api/trade/myOrders/${path}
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
      "num": "0.418",
      "orderId": 903059,
      "price": "0.258770",
      "tradeNum": "0.0",
      "type": "buy"
    }
      ]
```
