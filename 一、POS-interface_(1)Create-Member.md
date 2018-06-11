# 一、APP interface

### 1、Create Member

**a、Function Description**

`Create a member.`

**b、Interface URL**

`POST  /api/v1/pos/create_member/ HTTP/1.1`

**c、Request parameter description**
paramas   description

**attributes**
```
attributes          type     description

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
