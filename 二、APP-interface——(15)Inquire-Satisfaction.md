# 一、APP interface

### 1、Create Member

**a、Function Description**

`Inquire Satisfaction with the service.`

**b、Interface URL**

`GET /api/v1/get_satisfaction/`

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
    "average_service_satisfaction": 8.8,
    "average_productquality_satisfaction": 8.9
}
```
