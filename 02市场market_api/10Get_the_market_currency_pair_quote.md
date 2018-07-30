# Get the market currency pair quote

* Request Description: Get the real-time information of the market currency pair quotes. Before calling the market currency, you need to access the currency in the market table to obtain the currencyId (currency pair ID).

* Request address: /api/trade/currencyQuote

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | currencyId| Number | Non-fixed | Pass the corresponding currencyId based on user requirements |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|string|corresponding code|
  |msg| string | prompt information|
  |latestPrice|Bigdecimal type of decimal value|Latest transaction price|
  |change24Hour|Bigdecimal type of decimal value | 24 hours up and down |
  |high24Hour|Bigdecimal type decimal value|highest price within 24 hours|
  |low24Hour|Bigdecimal type decimal value | Lowest price within 24 hours |
  |volume24Hour|Bigdecimal type decimal value|24 hours volume|
  |currencyIdentity|Bigdecimal type decimal value|currency pair name|
  |latestPriceUSD|Bigdecimal type decimal value | The latest price in USD within 24 hours |
  |currencyId|integer|currency pair Id|
  |volumeCoin24Hour|Bigdecimal type decimal value|currency turnover within 24 hours|
  |latestPriceCNY|Bigdecimal type of decimal value|The latest transaction price of RMB within 24 hours|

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
