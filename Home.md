API

Errors
HTTP status codes are listed below.

Status Code	Descriptions
2xx	Success
4xx	Bad request sent to server
5xx	Server side error


Status Code	Descriptions
200	Success: The request was successfully completed.
201	Created: The request was a success and one or more resources have been created.
400	Bad Request: The request cannot be performed. Usually because of malformed parameter or missing parameter
401	Unauthorized (Invalid AuthToken): Request was rejected because of invalid AuthToken.
403	Forbidden: The user does not have enough permission or possibly not a user of the respective organization to access the resource.
404	URL Not Found: The URL you’ve sent is wrong. It’s possible that the resource you’ve requested has been moved to another URL.
405	Method Not Allowed: The requested resource does not support the HTTP method used. For example, requesting List of all customers API with PUT as the HTTP method.
406	Not Acceptable: The requested response type is not supported by the client.
500	Server Error: OVRS server encountered an error which prevents it from fulfilling the request. Although this rarely happens, we recommend you to contact us at Support if you receive this error.

Login


Logging In

Method : POST	Address : /login
Arguments

Argument	Requirement
Username	Required
Password	Required
Request Example

URL and Header
$ curl http://ovrsystem.com/api/v1/login/
-H "Content-Type : application/json"
-H "X-Request-With : XMLHttpRequest"
Request Body
{
  "username" : "username",
  "password" : "password"
}
Response Example

JSON Response
{
  "msg": "User Found Successfully",
  "User": {
    "ID": 999,
    "Email": "info@ovrsystem.com",
    "Mobile_Phone": "+00-000-000-000",
    "First_Name": "TEST",
    "Last_Name": "TEST"
    }
}

