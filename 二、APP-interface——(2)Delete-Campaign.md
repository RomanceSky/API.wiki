# 一、APP interface

### 1、Create Member

**a、Function Description**

`Delete campaign.`

**b、Interface URL**

`DELETE /api/v1/campaign/ HTTP/1.1`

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

`GET  /api/v1/pos/enquiry_card/ HTTP/1.1`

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
	"ReturnMessage": "SUCCESS"
}

```
