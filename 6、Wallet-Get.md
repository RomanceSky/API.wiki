# 一、APP interface

### 6、Wallet List

**a、Function Description**

`List wallet information after login`


**b、Interface URL**

`GET /api/v0.1/app/wallet/list/HTTP/1.1`


**c、Request parameter description**

```
parameter                description
name                    membership's name	                   
```
**d、Response parameter description**

```
parameter        description
ReturnStatus	Response status code
ReturnMessage	Response message
name              membership's name	
balance           balance
```
**e、Example**

**Request**

`GET  /api/v0.1/app/wallet/list/HTTP/1.1`

```
Headers

'Accept': 'application/json'

```
**Response**

```
Content-Type: application/json
{
    "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS"
    "name": "charolim",
    "balance": 0,
}



```