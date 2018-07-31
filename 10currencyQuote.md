# currencyQuote

* Request Description: Get the real-time information of the market currency pair quotes. Before calling the market currency, you need to access the currency in the market table to obtain the currencyId (currency pair ID).

* Request address: /api/trade/currencyQuote

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | currencyId| Number | yes | Pass the corresponding currencyId based on user requirements |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String | prompt information|
  |latestPrice|Bigdecimal |Latest transaction price|
  |change24Hour|Bigdecimal | 24 hours up and down |
  |high24Hour|Bigdecimal |highest price within 24 hours|
  |low24Hour|Bigdecimal | Lowest price within 24 hours |
  |volume24Hour|Bigdecimal |24 hours volume|
  |currencyIdentity|Bigdecimal |currency pair name|
  |latestPriceUSD|Bigdecimal | The latest price in USD within 24 hours |
  |currencyId|Integer|currency pair Id|
  |volumeCoin24Hour|Bigdecimal |currency turnover within 24 hours|
  |latestPriceCNY|Bigdecimal |The latest transaction price of RMB within 24 hours|

* Example:

```
# request
POST https://api.5iquant.org/api/trade/currencyQuote
#Request.Body
{
  -- public parameters --
  "currencyId": "83"
}
```
```
# response
{
  "success": true,
  "ret": "200",
  "msg": "success"
  "data": {
    "latestPrice": "1.61E-5",
    "change24Hour": "0.0",
    "high24Hour": "1.61E-5",
    "low24Hour": "1.61E-5",
    "volume24Hour": "2367.8",
    "currencyIdentity": "IQT/BTC",
    "latestPriceUSD": "0.10195067399999999",
    "currencyId": 34,
    "volumeCoin24Hour": "0.03812158",
    "latestPriceCNY": "0.6624647424235399"
  }
}
```
