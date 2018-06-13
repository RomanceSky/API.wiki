_# 一、APP interface_

_### 1、Create Member_

_**a、Function Description**_

`Create Points Bonus Rule.`

**b、Interface URL**

`POST  /api/v1/points_bonus_rule/ HTTP/1.1`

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
`JSON`

```
{
	"content": "Birthday awards",
	"remarks": "",
	"type": 0,  # 0: new product,1: purchase reward,2: festival,3: complete information
	"bonus": 10,
	"start_time": "2018-06-06T10:08:05.234324Z",
	"end_time": "2018-12-06T10:08:05.234324Z",
	"product_id": 1,
	"branch_id": 1 
}

```

**Response**

`JSON`

```
{
	"ReturnStatus": "1",
	"ReturnMessage": "SUCCESS"
}

```
