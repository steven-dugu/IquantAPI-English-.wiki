# API call instruction

1. All requests based on the Https protocol should set the request header Content-Type to: 'application/json'.

2. All input and output data are in JSON format.

3. Access the root URL: https://api.5iquant.org

4. Personal information API, transaction API, and asset API related interfaces require login information. The login information data is placed in the public parameter of the HTTP request, and the authorization is the signature result string. Market API related interfaces do not need to obtain login information.

5. Must declare the request header information: Accept-Language: en (English) or zh (Chinese)

6. Access to the market API requires a public request to carry a public request parameter. See the Public Parameters API for details.

7. Request submission frequency: 20 times per IP per IP (for transaction and account API); no restrictions on market API**

## /oauth/token

To log in, you need to log in to [iquant] (https://api.5iquant.org/ or https://ex.5iquant.org) and get access\_token in your ** account.

>access\_token: Mark the login information of the API caller


**Note: access\_token is equivalent to your login information. For your user information and asset security, we will refresh every 12 hours. After access\_token expires, you need to re-acquire your login information.

## Generate token string

The request parameters should contain access \ _token and all parameters need to be signed.

#### 1. Sort all parameters in alphabetical order.


E.g. The relevant parameters of the request are as follows:

POST request:
```
{
  Client_id:api-client
  Client_secret:api
  Grant_type: password
  Scope read:write
  Username: user account
  Password: user password
}
```
get:
```
{
  "access_token": "9f6c7ad2-b329-4840-acb7-e6e206ebb0ce",
  "token_type": "bearer",
  "scope": "read write"
}
```
