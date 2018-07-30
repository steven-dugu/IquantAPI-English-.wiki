# public parameter

* Request description: access to iquant all API interfaces need to carry public request parameters

* Request Type: POST Request

* Request parameters:

   | Name | Type | Requirements | Description |
   | :--- | :--- | :--- | :--- |
   | Accept-Language|String|Request Header | Initial value en (English) or zh (Chinese), set language|
   |version|String|Common Parameters|Current API Version Number|
   |access_token|String|Common Parameters|Market API does not need to be carried, asset API and order API must be carried |
