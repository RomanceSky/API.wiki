# 一、APP interface

### 1、Create Member

**a、Function Description**

`Check card information .`

**b、Interface URL**

`GET  /api/v1/pos/enquiry_card/ HTTP/1.1`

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
    "MemberLists": {
      "MemberInfo": {
        "member_id": "166",
        "salutation": "Mr",
        "name": "Carson Ngoo Chan",
        "nric": "12345678",
        "passport": "12121",
        "email": "carson@sd.com",
        "gender": "M",
        "dob": "1987-03-01T00:00:00",
        "mobile_no": "12345678",
        "interest_group_list": [{FK}],
        "join_date": "2017-08-03T12:43:46",
        "notify_post": false,
        "notify_SMS": false,
        "first_name": "Li",
        "last_name": "Bing",
          }
    },
    "CardLists": {
      "CardInfo": {
        "card_no": "12345678",
        "member_id": "166",
        "printed_name": "Carson Ngoo",
        "membership_type_code": "Elemember Rewards",
        "membership_status_code": "ACTIVE",
        "issue_date": "2017-08-03T00:00:00",
        "effective_date": "2018-03-28T00:00:00",
        "expiry_date": "2019-03-27T00:00:00",
        "printed": false,
        "printed_date":  "2018-04-27T00:00:00",
        "renewed_date": "2018-03-28T00:00:00",
        "points_bal": "0.0000",
        "total_points_bal": "0.0000",
        "holding_points": "0",
        "membership_discount": "0.0000",
        "remarks": "remarks",
        "tier_code": "Member",
        "is_supplementary": false,
        "is_burn_supplementary": false,
        "pts_holding_days": "0",
        "current_net_spent": "0.0000",
        "pass_code": "123",
        "stored_value_balance": "0.0000",
        "currency": "currency",
        "points_to_next_tier": "0",
        "nett_to_next_tier": "0",
        "lucky_draw_conversion_pts_usage_type": "CURRENT",
        "lucky_draw_conversion_rate": "",
        "current_rcnett_spent": "0.0000",
        "cmc_earned_points": "0.0000",
        "crc_earned_points": "0.0000",
        "current_tier_nett": "0",
        "current_tier_amt": "0",
        "bring_fwd_tier_nett": "0",
        "bring_fwd_tier_amt": "0"
      }
    },
     }
}

```
**Response**

`JSON`

```

    "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS",
    "RequestTime": "20180524123827",
    "ResponseTime": "20180524123828",
    "CardInfo": {
      "card_no": "12345678",
      "member_id": "166",
      "printed_name": "Carson Ngoo",
      "membership_type_code": "Elemember Rewards",
      "membership_status_code": "ACTIVE",
      "issue_date": "2017-08-03T00:00:00",
      "effective_date": "2018-03-28T00:00:00",
      "expiry_date": "2019-03-27T00:00:00",
      "printed": "false",
      "printed_date": "2018-03-28T00:00:00",
      "renewed_date": "2018-03-28T00:00:00",
      "points_bal": "0.0000",
      "total_points_bal": "0.0000",
      "holding_points": "0.0000",
      "membership_discount": "0.0000",
      "remarks": "remarks",
      "tier_code": "tier_code",
      "RewardCycleLists": {
        "RewardCycleInfo": {
          "-Type": "Current",
          "-Value": "0.0000",
          "-ExpiringDate": "2019-04-27T00:00:00",
          "-CycleEndDate": "2019-03-27T00:00:00"
        }
      },
      "is_supplementary": "false",
      "is_burn_supplementary": "false",
      "relation_id": "ED80DFDD-CA3C-448C-87EE-B659B9E8C336",
      "pts_holding_days": "0",
      "current_net_spent": "0.0000",
      "pass_code": "",
      "stored_value_balance": "0.0000",
      "currency": "currencysgd",
      "last_visited_date": "2019-03-27T00:00:00",
      "points_to_next_tier": "0",
      "nett_to_next_tier": "0",
      "lucky_draw_conversion_pts_usage_type": "CURRENT",
      "spent_quota_increasement": "0.0000",
      "pick_up_date": "2017-08-03T12:43:46",
      "current_rcnett_spent": "0",
      "cmc_earned_points": "0.0000",
      "crc_earned_points": "0",
      "current_tier_nett": "0",
      "current_tier_amt": "0",
      "bring_fwd_tier_nett": "0",
      "bring_fwd_tier_amt": "0"
    },
    "MemberInfo": {
      "member_id": "166",
      "salutation": "Mr",
      "name": "Carson Ngoo Chan",
      "nric": "12345678",
      "email": "masked_carson@sd.com",
      "gender": "M",
      "dob": "1987-03-01T00:00:00",
      "mobile_no": "masked_12345678",
      "join_date": "2017-08-03T12:43:46"
    },
    "MembershipInfo": {
      "total_spending": "14818.7",
      "total_points": "2773.87",
      "total_visits": "20",
      "total_cycl_visits": "0",
      "total_cycle_spending": "0",
      "total_cycle_points": "0",
      "total_bal_points": "0",
      "current_month_spending": "0",
      "current_month_1spending": "0",
      "current_month_2spending": "14434.3",
      "total_nett_spending": "13869.35",
      "total_cycle_nett_spending": "0",
      "current_month_nett_spending": "0",
      "current_month_1nett_spending": "0",
      "current_month_2nett_spending": "13490"
    },
    "total_active_voucher_count": "0",
    "receipt_message": ""
}




```
