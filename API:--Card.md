# 一、APP interface

### 1、Create Member Card

**a、Function Description**

`Create a membership card when creating a member`

**b、Interface URL**

`POST /api/v1/card/`

**c、Request Parameters**
```        
Parameter              	                        Description
ret	                                        Response status code
msg	                                        Response message
member                                          ForeignKey(Member)
card_no                                         Member card number Member
printed_name                                    The name of the member card
membership_type_code                            Member type code
membership_status_code                          Member status code
membership_photo                                Member photo
issue_date                                      Issue date
effective_date                                  Effective Date
expiry_date                                     Expiry Date
printed                                         printed
printed_date                                    Printed Date
renewed_date                                    Renewed Date
tmp_effective_date                              Tmp Effective Date
tmp_expiry_date                                 Tmp Expiry Date
tmp_membership_status_code                      Tmp Membership Status Code
points_bal                                      Points Bal
total_points_bal                                Total_Points Bal
holding_points                                  Holding Points
remarks                                         Remarks
membership_discount                             Membership Discount
tier_code                                       Tier Code
tier_anniversary_start_date                     Tier Anniversary Start Date
tier_anniversary_end_date                       Tier Anniversary End Date
loyalty_message                                 Loyalty Message
dollar_to_points_ratio                          Dollar to Points Ratio
is_supplementary                                Is Supplementary
is_burn_supplementary                           Is Burn Supplementary
relation_id                                     Relation Id
primary_card_no                                 Primary Card No
primary_relation_id                             Primary Relation Id
primary_card_expiry_date                        Primary Card Expiry Date
primary_card_effective_date                     Primary Card Effective Date
pts_holding_days                                Pts Holding Days
current_net_spent                               Current Net Spent
pass_code                                       Pass Code
stored_value_balance                            Stored Value Balance
currency                                        Currency
last_visited_date                               Last Visited Date
last_visited_outlet                             Last Visited Outlet
points_to_next_tier                             Points To Next Tier
nett_to_next_tier                               Nett To Next Tier
lucky_draw_conversion_pts_usage_type            Lucky Draw Conversion Pts Usage Type
lucky_draw_conversion_rate                      Lucky Draw Conversion Rate
spent_quota_increasement                        Spent Quota Increasement
spent_quota_increasement_expired_on             Spent Quota Increasement Expired On
pickup_date                                     Pickup Date
pickup_by                                       Pickup By
current_rcnett_spent                            current_rcnett_spent
cmc_earned_points                               cmc_earned_points
crc_earned_points                               crc_earned_points
current_tier_nett                               current_tier_nett
current_tier_amt                                current_tier_amt
bring_fwd_tier_nett                             bring_fwd_tier_nett
bring_fwd_tier_amt                              bring_fwd_tier_amt
bring_fwd_tier_expiry                           bring_fwd_tier_expiry
bring_fwd_tier_start_date                       bring_fwd_tier_start_date
extended_tier_anniversary_end_date              extended_tier_anniversary_end_date

```


**d、Response parameter description**
```
Parameter               Type	                Description
ret	                int                     Response status code
msg	                string                  Response message
member                ForeignKey(Member)
card_no                                         Member card number Member
printed_name                                    The name of the member card
membership_type_code                            Member type code
membership_status_code                          Member status code
membership_photo                                Member photo
issue_date                                      Issue date
effective_date                                  Effective Date
expiry_date                                     Expiry Date
printed                                         printed
printed_date                                    Printed Date
renewed_date                                    Renewed Date
tmp_effective_date                              Tmp Effective Date
tmp_expiry_date                                 Tmp Expiry Date
tmp_membership_status_code                      Tmp Membership Status Code
points_bal                                      Points Bal
total_points_bal                                Total_Points Bal
holding_points                                  Holding Points
remarks                                         Remarks
membership_discount                             Membership Discount
tier_code                                       Tier Code
tier_anniversary_start_date                     Tier Anniversary Start Date
tier_anniversary_end_date                       Tier Anniversary End Date
loyalty_message                                 Loyalty Message
dollar_to_points_ratio                          Dollar to Points Ratio
is_supplementary                                Is Supplementary
is_burn_supplementary                           Is Burn Supplementary
relation_id                                     Relation Id
primary_card_no                                 Primary Card No
primary_relation_id                             Primary Relation Id
primary_card_expiry_date                        Primary Card Expiry Date
primary_card_effective_date                     Primary Card Effective Date
pts_holding_days                                Pts Holding Days
current_net_spent                               Current Net Spent
pass_code                                       Pass Code
stored_value_balance                            Stored Value Balance
currency                                        Currency
last_visited_date                               Last Visited Date
last_visited_outlet                             Last Visited Outlet
points_to_next_tier                             Points To Next Tier
nett_to_next_tier                               Nett To Next Tier
lucky_draw_conversion_pts_usage_type            Lucky Draw Conversion Pts Usage Type
lucky_draw_conversion_rate                      Lucky Draw Conversion Rate
spent_quota_increasement                        Spent Quota Increasement
spent_quota_increasement_expired_on             Spent Quota Increasement Expired On
pickup_date                                     Pickup Date
pickup_by                                       Pickup By
current_rcnett_spent                            current_rcnett_spent
cmc_earned_points                               cmc_earned_points
crc_earned_points                               crc_earned_points
current_tier_nett                               current_tier_nett
current_tier_amt                                current_tier_amt
bring_fwd_tier_nett                             bring_fwd_tier_nett
bring_fwd_tier_amt                              bring_fwd_tier_amt
bring_fwd_tier_expiry                           bring_fwd_tier_expiry
bring_fwd_tier_start_date                       bring_fwd_tier_start_date
extended_tier_anniversary_end_date              extended_tier_anniversary_end_date

```

**e、Example**

**Request**

`POST /api/v1/card/`

`Headers`
```
Content-Type: application/json
Authorization: Authorization_token
```
`JSON`
```
{
        "member_id": FK,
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
```

**Response**

`JSON`

```

{
    "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS",
    "CardInfo": [{
        "id": 19,
        "member": [
            {
                "id": 14,
                "card": 19,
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
                "mobile_no": "199998888312ss121",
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
                "join_date": "2018-06-12T13:41:54.336614Z",
                "username": null,
                "password": "232323231",
                "membership": null,
                "role": null,
                "interestGroups": []
            },
            {
                "id": 20,
                "card": 19,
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
                "mobile_no": "121212121121",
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
                "join_date": "2018-06-12T13:59:00.941772Z",
                "username": null,
                "password": "232323231",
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
       }
    ]
}
```