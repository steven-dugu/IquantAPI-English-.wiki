# Get login information access/_token

* Request address: /oauth/token

* Request Type: POST

* Request parameters:

  | Name | Type | Requirements | Description |
  | :--- | :--- | :--- | :--- |
  | client_id| string | fixed | api-client|
  | client_secret| string | fixed | api|
  | grant_type| string | fixed | password|
  | scope| string | fixed | read write|
  | username|string|non-fixed|user account information (mostly mailbox and mobile phone number)|
  | password | string | non-fixed | user password (6-20 digits) |

* Return value description:

  | Name | Type | Description |
  | :--- | :--- | :--- |
  |access_token|String|Requested User Login Information Token|
  |token_type|String|Type of login information obtained by the user|
  |scope| string | The parameter returned by the user when requesting the token is returned |

* Example:

```
# request
POST https://api.5iquant.org/oauth/token
#Request.Body
{
  "client_id": "api-client"
  "client_secret":"api"
  "grant_type": "password"
  "scope read": "write"
  "username": "user account"
  "password": "user password"
}
```
```
# response
{
  "access_token": "9f6c7ad2-b329-4840-acb7-e6e206ebb0ce",
    "token_type": "bearer",
    "scope": "read write"
}
```
