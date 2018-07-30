# Query all accounts of users

* Request Description: Query all accounts of users

* Request address: /api/assets/findAccount

* Request Type: POST

* Request parameters:

  | Name | Type | Requirements | Description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | Name | Type | Description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|string|corresponding code|
  |msg| string | prompt information|
  |accountBranchName|string|branch name|
  |accountName|String|Bank / WeChat / Alipay|
  |accountNumber|String|Bank Card Number / Micro Signal / Alipay Account |
  |accountType|Integer|Account Type 1 - Bank Card, 2 - Alipay, 3- WeChat |
  |id|integer||
  |qrUrl|String|WeChat/Alipa Collection Code|
  |status|integer||
  |updateTime|13-bit timestamp||
  |userId|integer|userId|
  |userName|string|user name|

* Example:

```
# request
POST https://api.5iquant.org/api/assets/findAccount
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
            "accountBranchName": "Bank",
            "accountName": "bank",
            "accountNumber": "123456789546",
            "accountType": 1,
            "id": 182,
            "qrUrl": "",
            "status": 1,
            "updateTime": 1532510282028,
            "userId": 342360,
            "userName": "王"
        }
    ],
    "msg": "Query succeeded",
    "ret": "200",
    "success": true
}
```
