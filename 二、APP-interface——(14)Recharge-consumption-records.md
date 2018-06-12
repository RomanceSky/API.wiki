# 一、APP interface

### 1、Create Member

**a、Function Description**

`Inquire Recharge consumption records.`

**b、Interface URL**

`GET /api/v1/recharge_cons/?start_time=2018-01-01&end_time=2018-02-01`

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

`GET /api/v1/membership/?id=166&name=Chan`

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
    "total_recharge_amount": 1000,
    "total_consumption_amount": 1000
}

```
