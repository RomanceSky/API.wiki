# 一、APP interface

### 1、Create Member

**a、Function Description**

`Insert Transaction information .`

**b、Interface URL**

`GET  /api/v1/pos/insert_sales/ HTTP/1.1`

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

`GET  /api/v1/pos/insert_sales/ HTTP/1.1`

`Headers`

```
Content-Type: application/json
Authorization: Authorization_token
```


**Response**

`JSON`

```
 "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS",
    "RequestTime": "20180524123841",
    "ResponseTime": "20180524123841",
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
      "tier_code": "tier_code",
      "RewardCycleLists": {
        "RewardCycleInfo": {
          "-type": "Current",
          "-value": "0.0000",
          "-expiring_date": "2019-04-27T00:00:00",
          "-cycle_end_date": "2019-03-27T00:00:00"
        }
      },
      "is_supplementary": "false",
      "is_burn_supplementary": "false",
      "relation_id": "ED80DFDD-CA3C-448C-87EE-B659B9E8C336",
      "pts_holding_days": "0",
      "current_net_spent": "0.0000",
      "pass_code": "",
      "stored_value_balance": "0.0000",
      "currency": "SGD",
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
    }
}

```
