# 一、APP interface

### 1、Create Member

**a、Function Description**

`Create a Voucher.`


**b、Interface URL**

`POST  /api/v1/Voucher/`


**c、Request parameter description**

```
parameter                       description
name                            Coupon name
description                     Coupon content
voucher_code                    Coupon code
obtain_type              the method of how to get coupons（e.g Card exchange points, game grants, and active acquisition）
expiring_date                   Voucher's expiring date
redemption_product_id           Voucher to redeemable product,FK(Product)
```
**d、Response parameter description**

```
parameter        description
ReturnStatus	Response status code
ReturnMessage	Response message
```
**e、Example**

**Request**

`POST /api/v0.1/app/member/ HTTP/1.1`

```
Headers

Content-Type: application/json

Body
{
        "mobileno":18773646263,
	"password":"lll123123",
}
```
**Response**

```
Content-Type: application/json
{
    "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS",
}

```


