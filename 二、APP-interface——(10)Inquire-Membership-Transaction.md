# 一、APP interface

### 1、Create Member

**a、Function Description**

`Inquire Membership Transaction info .`

**b、Interface URL**

`GET /api/v1/transaction/?card_id=166/`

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

`GET /api/v1/transaction/?card_id=166/`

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
	"TransactionLists": [{
		"transact_date": "2018-01-11T00:00:00.000",
		"transact_time": "16:15:21",
		"method": "take-out",
		"receipt_no": "CS-01NP1801110011",
		"product_name": "Green tea",
		"qty": "2",
		"price": "212.3"
	}]
}


```
