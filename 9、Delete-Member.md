# 一、APP interface

### 1、Create Member

**a、Function Description**

`Delete member.`

**b、Interface URL**

`DELETE /api/v1/member/`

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

`DELETE /api/v1/member/`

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
