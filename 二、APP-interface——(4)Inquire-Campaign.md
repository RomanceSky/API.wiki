# 一、APP interface

### 1、Create Member

**a、Function Description**

`Inquire campaign list.`

**b、Interface URL**

`GET /api/v1/campaign/ HTTP/1.1`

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

`GET /api/v1/campaign/ HTTP/1.1`

`Headers`
```
Content-Type: application/json
Authorization: Authorization_token
```

`JSON`
```
{
    "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS",
    "campaign_list": [{
	“id”: “1”,
            "name": "campaign_name2",
            "description": "",
            "type": 0,  # 0: Discount_per,1: Discount_amount,2: Cash Voucher,3: Product Voucher
            "discount_amount": 10,
            "discount_per": 0.86,
            "start_time": "2018-06-06T10:08:05.234324Z",
            "end_time": "2018-06-06T10:08:05.234324Z",
            "product_id": "1",
            "size": "0",  # 0: medium,1: large
	“limit_level”: 1,
	“age_min”: 20,
	“age_max”: 28,
	“gender”: 0,  # 0:female,1:male
	“company”: “company_name”,
	“receipients”: “students”,
	“promo”: “Discount: Enjoy X% off”,
	“call_to_action”: “with every $Y spent”,
	“conditions_to_set”: “every mon”,
	“Terms & Conditions”: “”
   }]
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
