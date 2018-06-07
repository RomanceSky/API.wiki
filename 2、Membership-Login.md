# 一、APP interface

### 2、Membership Login

**a、Function Description**

`query username and password`


**b、Interface URL**

`POST  /api/v0.1/app/membership/login/HTTP/1.1`


**c、Request parameter description**

```
parameter      description
username     the username used for login
password     the password used for login
```
**d、Response parameter description**

```
parameter        description
ReturnStatus	Response status code
ReturnMessage	Response message
```
**e、Example**

**Request**

`POST  /api/v0.1/app/membership/login/HTTP/1.1`

```
Headers

Content-Type: application/json

```
**Response**

```
Content-Type: application/json
{
    "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS",
}

```

