# 一、APP interface

### 1、Create Member Card

**a、Function Description**

`Create a member card`

**b、Interface URL**

`POST /api/v1/card/`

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

`POST /api/v1/card/`

`Headers`
```
Content-Type: application/json
Authorization: Authorization_token
```

**Response**

`JSON`

```
[
    {
        "id": 2,
        "member": [
            {
                "id": 1,
                "card": 2,
                "last_login": null,
                "individual_position": null,
                "salutation": null,
                "name": null,
                "nric": null,
                "passport": null,
                "email": null,
                "gender": null,
                "dob": null,
                "nationality": null,
                "block": null,
                "level": null,
                "unit": null,
                "street": null,
                "building": null,
                "postal_code": null,
                "country": null,
                "address1": null,
                "address2": null,
                "address3": null,
                "contact_no": null,
                "mobile_no": "18727736767",
                "fax_no": null,
                "referrer_code": null,
                "facebook_id": null,
                "facebook_name": null,
                "facebook_photo_link": null,
                "facebook_token": null,
                "facebook_token_expiry": null,
                "full_photo_name": null,
                "base64_photo_string": null,
                "photo_link": null,
                "race_code": null,
                "notify_post": null,
                "notify_sms": null,
                "first_name": null,
                "last_name": null,
                "join_date": "2018-06-12T11:03:02.238230Z",
                "username": null,
                "password": "12121",
                "membership": null,
                "role": null,
                "interestGroups": []
            }
        ],
        "card_no": null,
        "printed_name": null,
        "membership_type_code": null,
        "membership_status_code": null,
        "membership_photo": null,
        "issue_date": null,
        "effective_date": null,
        "expiry_date": null,
        "printed": null,
        "printed_date": null,
        "renewed_date": null,
        "tmp_effective_date": null,
        "tmp_expiry_date": null,
        "tmp_membership_status_code": null,
        "points_bal": null,
        "total_points_bal": null,
        "holding_points": null,
        "remarks": null,
        "membership_discount": null,
        "tier_code": null,
        "tier_anniversary_start_date": null,
        "tier_anniversary_end_date": null,
        "loyalty_message": null,
        "dollar_to_points_ratio": null,
        "is_supplementary": null,
        "is_burn_supplementary": null,
        "relation_id": null,
        "primary_card_no": null,
        "primary_relation_id": null,
        "primary_card_expiry_date": null,
        "primary_card_effective_date": null,
        "pts_holding_days": null,
        "current_net_spent": null,
        "pass_code": null,
        "stored_value_balance": null,
        "currency": null,
        "last_visited_date": null,
        "last_visited_outlet": null,
        "points_to_next_tier": null,
        "nett_to_next_tier": null,
        "lucky_draw_conversion_pts_usage_type": null,
        "lucky_draw_conversion_rate": null,
        "spent_quota_increasement": null,
        "spent_quota_increasement_expired_on": null,
        "pickup_date": null,
        "pickup_by": null,
        "current_rcnett_spent": null,
        "cmc_earned_points": null,
        "crc_earned_points": null,
        "current_tier_nett": null,
        "current_tier_amt": null,
        "bring_fwd_tier_nett": null,
        "bring_fwd_tier_amt": null,
        "bring_fwd_tier_expiry": null,
        "bring_fwd_tier_start_date": null,
        "extended_tier_anniversary_end_date": null
    },
{
        "id": 3,
        "member": [],
        "card_no": null,
        "printed_name": null,
        "membership_type_code": null,
        "membership_status_code": null,
        "membership_photo": null,
        "issue_date": null,
        "effective_date": null,
        "expiry_date": null,
        "printed": null,
        "printed_date": null,
        "renewed_date": null,
        "tmp_effective_date": null,
        "tmp_expiry_date": null,
        "tmp_membership_status_code": null,
        "points_bal": null,
        "total_points_bal": null,
        "holding_points": null,
        "remarks": null,
        "membership_discount": null,
        "tier_code": null,
        "tier_anniversary_start_date": null,
        "tier_anniversary_end_date": null,
        "loyalty_message": null,
        "dollar_to_points_ratio": null,
        "is_supplementary": null,
        "is_burn_supplementary": null,
        "relation_id": null,
        "primary_card_no": null,
        "primary_relation_id": null,
        "primary_card_expiry_date": null,
        "primary_card_effective_date": null,
        "pts_holding_days": null,
        "current_net_spent": null,
        "pass_code": null,
        "stored_value_balance": null,
        "currency": null,
        "last_visited_date": null,
        "last_visited_outlet": null,
        "points_to_next_tier": null,
        "nett_to_next_tier": null,
        "lucky_draw_conversion_pts_usage_type": null,
        "lucky_draw_conversion_rate": null,
        "spent_quota_increasement": null,
        "spent_quota_increasement_expired_on": null,
        "pickup_date": null,
        "pickup_by": null,
        "current_rcnett_spent": null,
        "cmc_earned_points": null,
        "crc_earned_points": null,
        "current_tier_nett": null,
        "current_tier_amt": null,
        "bring_fwd_tier_nett": null,
        "bring_fwd_tier_amt": null,
        "bring_fwd_tier_expiry": null,
        "bring_fwd_tier_start_date": null,
        "extended_tier_anniversary_end_date": null
    }
]
```
