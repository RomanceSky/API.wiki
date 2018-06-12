# 一、APP interface

### 1、List Product

**a、Function Description**

`Browse product information`


**b、Interface URL**

`GET  /api/v1/product/`


**c、Request parameter description**

```
parameter                       description
CategoryCode                            Coupon name
ItemCode                     Coupon content
Description                    Coupon code
Price              the method of how to get coupons（e.g Card exchange points, game grants, and active acquisition）
DiscountedPrice                   Voucher's expiring date
redemption_product_id           Voucher to redeemable product,FK(Product)
```
**d、Response parameter description**

```
parameter        description
ReturnStatus	Response status code
ReturnMessage	Response message

name                            Coupon name
description                     Coupon content
voucher_code                    Coupon code
obtain_type              the method of how to get coupons（e.g Card exchange points, game grants, and active acquisition）
expiring_date                   Voucher's expiring date
redemption_product_id           Voucher to redeemable product,FK(Product)

```
**e、Example**

**Request**

`POST  /api/v1/Voucher/`

```
**Headers**
```
Content-Type: application/json
Authorization: Authorization_token
```
`JSON`

{
        "name":"Coupon name",
	"description":"A $5 voucher",
        "voucher_code":"C222",
	"obtain_type":0,# 0:points redeem,1:campaign gift,2:pick up
        "expiring_date":"1987-03-01T00:00:00",
        "redemption_product_id":[FK]
}
```
**Response**

`JSON`

```
{
        "name":"Coupon name",
	"description":"A $5 voucher",
        "voucher_code":"C222",
	"obtain_type":0,# 0:points redeem,1:campaign gift,2:pick up
        "expiring_date":"1987-03-01T00:00:00",
        "redemption_product_id":[FK]
}

```


