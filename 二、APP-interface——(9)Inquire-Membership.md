# 一、APP interface

### 1、Create Member

**a、Function Description**

`Inquire Membership info .`

**b、Interface URL**

`GET /api/v1/membership/?id=166&name=Chan HTTP/1.1`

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

`GET /api/v1/membership/?id=166&name=Chan HTTP/1.1`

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
    "MemberLists": [{
        "member_id": "166",
        "salutation": "Mr",
        "name": "Carson Ngoo Chan",
        "nric": "12345678",
        "points": "20",
        "level": "1",
        "email": "carson@sd.com",
        "gender": "M",
        "dob": "1987-03-01T00:00:00",
        "mobile_no": "12345678",
        "first_name": "Carson",
        "last_name": "Ngoo Chan",
        "join_date": "2017-08-03T12:43:46"
    }]
}
```
