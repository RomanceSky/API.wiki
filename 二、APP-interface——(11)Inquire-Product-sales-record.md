# 一、APP interface

### 1、Create Member

**a、Function Description**

`Inquire Product sales record .`

**b、Interface URL**

`GET /api/v1/transact_details/?starttime=2018-01-01&endtime=2018-12-12&product_name=tea`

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

`GET /api/v1/transact_details/?starttime=2018-01-01&endtime=2018-12-12&product_name=tea`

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
        "product__name": "Green tea",
        "amount": "2",
        "price": "212.3",
        "flavours": "sweet",
        "tea_base": 0,  # 0:FRUIT TEA,1:PREMUM TEA,2:MILK TEA
        "toppings": 0,  # 0:No Pearls,1:AiYu Jelly,2:Golden Bubbles,3:Oreo,4:White Jelly,5:Whipped Cream
        "sweetness": 0,  # 0:less,1:more
        "is_new": true,
        "ice_level": 0,  # 0:NORMAL,1:LESS_ICE,2:NO_ICE 
        "size": 0  # 0:medium,1:large
    }]
}
```
