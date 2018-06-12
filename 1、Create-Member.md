______# 一、APP interface______

______### 1、Create Member______

**a、Function Description**

`Create a member to log in `


**b、Interface URL**

`POST  /api/v0.1/app/member/HTTP/1.1`


**c、Request parameter description**

```
parameter        description
mobileno          phone
password          password
```
**d、Response parameter description**

```
parameter        description
ReturnStatus	Response status code
ReturnMessage	Response message
```
**e、Example**

**Request**

`POST /api/v0.1/app/member/ HTTP/1.1`

```
Headers

Content-Type: application/json

Body
{
        "mobileno":18773646263,
	"password":"lll123123",
}
```
**Response**

```
Content-Type: application/json
{
    "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS",
}

```


