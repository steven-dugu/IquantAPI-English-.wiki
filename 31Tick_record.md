#Tick record

* Request Description: Credit Record

* Request address: /api/assets/withdraw

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String | prompt information|
  |addressId|Integer|bag address id|
  |num|Bigdecimal |Available amount|
  |qianbaoAddress|String|Wallet Address|
  |qianbaoName|String|Wallet name|
  |usedQuota|String|Today's number of coins is equivalent to BTC|

* Example:

```
# request
   POST https://api.5iquant.org/api/assets/withdraw
   #Request.Body
   {
     -- public parameters --
   }
```
```
# response
{
     "data": {
         "addressId": "",
         "num": "0.0",
         "qianbaoAddress": "",
         "qianbaoName": "",
         "usedQuota": ""
     },
     "msg": "Withdraw succeeded",
     "ret": "200",
     "success": true
}
```
