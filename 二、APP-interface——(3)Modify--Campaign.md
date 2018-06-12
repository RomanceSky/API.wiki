# 一、APP interface

### 1、Create Member

**a、Function Description**

`Modify campaign.`

**b、Interface URL**

`PUT /api/v1/campaign/ HTTP/1.1`

**c、Request Parameters**
```        
Parameter	                        Description
name
description
type
discount_amount
start_time
end_time
product_id
size
limit_level
age_min
age_max
gender
company
```

**d、Response parameter description**
```
Parameter  Type	     Description
ret	   int      Response status code
msg	   string   Response message

```

**e、Example**

**Request**

`PUT /api/v1/campaign/ HTTP/1.1`

`Headers`
```
Content-Type: application/json
Authorization: Authorization_token
```
`JSON`

```
{
	"id": 1,
	"name": "campaign_name",
	"description": "",
	"description": "",
	"type": 0,
	"discount_amount": 12,
	"start_time": "2018-06-06T10:08:05.234324Z",
	"end_time": "2018-11-06T10:08:05.234324Z",
	"product_id": "1",
	"size": "0"  # 0: medium,1: large
	“limit_level”: 1,
	“age_min”: 20,
	“age_max”: 28,
	“gender”: 0,  # 0:female,1:male
	“company”: “company_name”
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
