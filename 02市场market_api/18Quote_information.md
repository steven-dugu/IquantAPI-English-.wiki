# Quote information

* Request Description: Get quote information

* Request address: /api/market/getQuote

* Request Type: POST

* Request parameters:

  |Name|Type|Requirements|Description|
  | :--- | :--- | :--- | :--- |

* Return value description:

  | Name | Type | Description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|string|corresponding code|
  |msg| string | prompt information|
  |name|string|currency name|
  |latestPrice|Bigdecimal type of decimal value|Latest transaction price|
  |change24Hour|Bigdecimal type of decimal value | 24H up and down |
  |low24Hour|Bigdecimal type decimal value|24H minimum|
  |buyFee|Bigdecimal type decimal value|Buy entry fee|
  |minBuyFee|Bigdecimal type decimal value|minimum purchase fee|
  |latestPriceUSD|Bigdecimal type decimal value|Dollar latest price|
  |latestPriceCNY|Bigdecimal type decimal value|RMB latest price|
  |currencyNames|string|currency pairs apply|
  |high24Hour|Bigdecimal type decimal value|24H highest|
  |currencyName|string|currency pair|
  |volume24Hour|Bigdecimal type of decimal value|24H volume|
  |minSellFee|Bigdecimal type decimal value|minimum sell fee|
  |currencyId|integer|currency pair ID|
  |sellFee|Bigdecimal type of decimal value|selling fee|
  |volumeCoin24Hour|Bigdecimal type decimal value|24H currency turnover|

* Example:

```
# request
POST https://api.5iquant.org/api/market/getQuote
#Request.Body
{
  -- public parameters --
}
```
```
# response

  | 名字| 类型| 描述|
  | :--- | :--- | :--- |
  |success|布尔值|请求成功与否|
  |ret|字符串|相应码|
  |msg| 字符串 |提示信息|
  |name|字符串|币种名|
  |latestPrice|Bigdecimal类型的小数值|最新成交价格|
  |change24Hour|Bigdecimal类型的小数值|24H涨跌幅|
  |low24Hour|Bigdecimal类型的小数值|24H最低|
  |buyFee|Bigdecimal类型的小数值|买入手续费|
  |minBuyFee|Bigdecimal类型的小数值|最低买入手续费|
  |latestPriceUSD|Bigdecimal类型的小数值|美元最新价|
  |latestPriceCNY|Bigdecimal类型的小数值|人民币最新价|
  |currencyNames|字符串|币种对适用|
  |high24Hour|Bigdecimal类型的小数值|24H最高|
  |currencyName|字符串|币种对|
  |volume24Hour|Bigdecimal类型的小数值|24H成交量|
  |minSellFee|Bigdecimal类型的小数值|最小卖出手续费|
  |currencyId|整数|货币对ID|
  |sellFee|Bigdecimal类型的小数值|卖出手续费|
  |volumeCoin24Hour|Bigdecimal类型的小数值|24H货币成交额|

* Example:

```
# request
POST https://api.5iquant.org/api/market/getQuote
#Request.Body
{
  -- public parameters --
}
```
```
# response
{
    "data": {
        "marketList": [
            {
                "name": "CNT",
                "pair2List": [
                    {
                        "buyFee": "0.2",
                        "change24Hour": "0.0",
                        "currencyId": 133,
                        "currencyName": "XAS/CNT",
                        "currencyNames": "XAS_CNT",
                        "high24Hour": "2.84",
                        "latestPrice": "2.84",
                        "latestPriceCNY": "0.00",
                        "latestPriceUSD": "0.00",
                        "low24Hour": "2.84",
                        "minBuyFee": "0.0",
                        "minSellFee": "0.0",
                        "sellFee": "0.2",
                        "volume24Hour": "802.25",
                        "volumeCoin24Hour": "2278.39"
                    }
                ],
                "pairList": [
                    {
                        "buyFee": "0.2",
                        "change24Hour": "0.0",
                        "currencyId": 126,
                        "currencyName": "BTC/CNT",
                        "currencyNames": "BTC_CNT",
                        "high24Hour": "49682.43",
                        "latestPrice": "49682.43",
                        "latestPriceCNY": "0.00",
                        "latestPriceUSD": "0.00",
                        "low24Hour": "49682.43",
                        "minBuyFee": "0.0",
                        "minSellFee": "0.0",
                        "sellFee": "0.2",
                        "volume24Hour": "0.1662",
                        "volumeCoin24Hour": "8257.219866"
                    }
                ]
            },
            {
                "name": "BTC",
                "pair2List": [
                    {
                        "buyFee": "0.2",
                        "change24Hour": "0.0",
                        "currencyId": 157,
                        "currencyName": "DAGT/BTC",
                        "currencyNames": "DAGT_BTC",
                        "high24Hour": "1.9E-5",
                        "latestPrice": "1.9E-5",
                        "latestPriceCNY": "0.000000",
                        "latestPriceUSD": "0.000000",
                        "low24Hour": "1.9E-5",
                        "minBuyFee": "0.0",
                        "minSellFee": "0.0",
                        "sellFee": "0.2",
                        "volume24Hour": "9851.0",
                        "volumeCoin24Hour": "0.187169"
                    }
                ],
                "pairList": [
                    {
                        "buyFee": "0.2",
                        "change24Hour": "62.02036291977996",
                        "currencyId": 36,
                        "currencyName": "ETH/BTC",
                        "currencyNames": "ETH_BTC",
                        "high24Hour": "1.738395",
                        "latestPrice": "0.986623",
                        "latestPriceCNY": "0.000000",
                        "latestPriceUSD": "0.000000",
                        "low24Hour": "0.19164",
                        "minBuyFee": "0.0",
                        "minSellFee": "0.0",
                        "sellFee": "0.2",
                        "volume24Hour": "3151.087000000008",
                        "volumeCoin24Hour": "3034.04522628"
                    }
                ]
            },
            {
                "name": "ETH",
                "pair2List": [
                    {
                        "buyFee": "0.2",
                        "change24Hour": "0.0",
                        "currencyId": 115,
                        "currencyName": "ZRX/ETH",
                        "currencyNames": "ZRX_ETH",
                        "high24Hour": "0.002518",
                        "latestPrice": "0.002518",
                        "latestPriceCNY": "0.000000",
                        "latestPriceUSD": "0.000000",
                        "low24Hour": "0.002518",
                        "minBuyFee": "0.0",
                        "minSellFee": "0.0",
                        "sellFee": "0.2",
                        "volume24Hour": "216.4",
                        "volumeCoin24Hour": "0.5448952"
                    }
                ],
                "pairList": [
                    {
                        "buyFee": "0.2",
                        "change24Hour": "0.0",
                        "currencyId": 108,
                        "currencyName": "OMG/ETH",
                        "currencyNames": "OMG_ETH",
                        "high24Hour": "0.01529",
                        "latestPrice": "0.01529",
                        "latestPriceCNY": "0.00000",
                        "latestPriceUSD": "0.00000",
                        "low24Hour": "0.01529",
                        "minBuyFee": "0.0",
                        "minSellFee": "0.0",
                        "sellFee": "0.2",
                        "volume24Hour": "48.96",
                        "volumeCoin24Hour": "0.7485984"
                    }
                ]
            },
            {
                "name": "USDT",
                "pair2List": [
                    {
                        "buyFee": "0.2",
                        "change24Hour": "0.0",
                        "currencyId": 97,
                        "currencyName": "VEN/USDT",
                        "currencyNames": "VEN_USDT",
                        "high24Hour": "1.64",
                        "latestPrice": "1.64",
                        "latestPriceCNY": "0.00",
                        "latestPriceUSD": "0.00",
                        "low24Hour": "1.64",
                        "minBuyFee": "0.0",
                        "minSellFee": "0.0",
                        "sellFee": "0.2",
                        "volume24Hour": "594.78",
                        "volumeCoin24Hour": "975.4392"
                    }
                ],
                "pairList": [
                    {
                        "buyFee": "0.2",
                        "change24Hour": "0.0",
                        "currencyId": 52,
                        "currencyName": "BTC/USDT",
                        "currencyNames": "BTC_USDT",
                        "high24Hour": "7355.75688",
                        "latestPrice": "7355.75688",
                        "latestPriceCNY": "0.00000",
                        "latestPriceUSD": "0.00000",
                        "low24Hour": "7355.75688",
                        "minBuyFee": "0.0",
                        "minSellFee": "0.0",
                        "sellFee": "0.2",
                        "volume24Hour": "0.5792",
                        "volumeCoin24Hour": "4260.4543849"
                    }
                ]
            }
        ]
    },
    "msg": "Query was successful",
    "ret": "200",
    "success": true
}
```
