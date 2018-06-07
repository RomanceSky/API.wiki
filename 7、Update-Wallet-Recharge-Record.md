# 一、APP interface

### 7、Update Wallet Recharge Record

**a、Function Description**

`Update Wallet Recharge Record after login`


**b、Interface URL**

`PUT /api/v0.1/app/recharge_record/HTTP/1.1`


**c、Request parameter description**

```
parameter                description
recharge_money          recharge money
```
**d、Response parameter description**

```
parameter        description
ReturnStatus	Response status code
ReturnMessage	Response message
recharge_money  recharge money
```
**e、Example**

**Request**

`PUT /api/v0.1/app/recharge_record/HTTP/1.1`

```
Headers

'Accept': 'application/json'
'Authorization': Token {token}

{   
    "recharge_money": "11",   
}
```
**Response**

```
Content-Type: application/json
{
    "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS"
    "recharge_money": "13",   
        
}



```
