# myOrders

* Request Description: Get current commissioned real-time data

* Request address: /api/trade/myOrders/${path}

* Request Type: POST

* Stitching parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |${path}|String Type|Non-Fixed|Currency Pair Name (ETH_BTC)|

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String| prompt information|
  |orderId|Integer|order number|
  |price|Bigdecimal |price|
  |num|Bigdecimal |quantity|
  |tradeNum|Bigdecimal |Number of transactions |
  |type|String|delegation type (buy) |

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
