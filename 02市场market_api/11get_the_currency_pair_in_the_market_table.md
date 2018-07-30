# Get the currency pair in the market table (obtain the market table)

* Request Description: Get market table data in real time

* Request address: /api/market/list

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | success| Boolean | Request success or failure |
  | ret| string | corresponding code |
  | msg| string | prompt information |
  | data| An array of string types | Get the data of the currency pairs in the market table |

* Example:

```
# request
   POST https://api.5iquant.org/api/market/list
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
     "msg": "",
     "data": [
         "BTC_CNT",
         "ETH_CNT",
         "DASH_CNT",
         "BCH_CNT",
         "QTUM_CNT",
         "SKY_CNT",
     ]
}
```
