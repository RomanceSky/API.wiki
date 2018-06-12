# 一、APP interface

### 1、Create Member

**a、Function Description**

`Inquire Member's e-wallet amount distribution.`

**b、Interface URL**

`GET /api/v1/wallet_amt_dis/?min=100&max=300`

**c、Request Parameters**
```        
Parameter	                        Description
```

**d、Response parameter description**
```
Parameter  Type	     Description
ret	   int      Response status code
msg	   string   Response message

```

**e、Example**

**Request**

`GET /api/v1/wallet_amt_dis/?min=100&max=300`

`Headers`
```
Content-Type: application/json
Authorization: Authorization_token
```

**Response**

`JSON`

```
{
    "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS",
    "amount": 1000 
}
```
