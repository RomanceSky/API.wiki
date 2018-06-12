# 一、APP interface

### 1、Create Member Card

**a、Function Description**

`Create a member card.`

**b、Interface URL**

`POST  /api/v1/create_member_card/ HTTP/1.1`

**c、Request Parameters**
```        
Parameter	                                        Description
card_no(foreign key(card.id))	                Member card number Member
member_id                                       FK(Member)
printed_name                                    The name of the member on the membership card
membership_type_code	                        MembershipTypeCode
membership_status_code	                        MembershipStatusCode
membership_photo                                MembershipPhoto
issue_date	                                    IssueDate
effective_date	                                EffectiveDate
expiry_date	                                    ExpiryDate
printed	                                        Select print or not（default=false）
printed_date		                            PrintedDate
renewed_date	                                RenewedDate
tmp_effective_date                              tmpEffectiveDate
tmp_expiry_date                                 tmpExpiryDate
tmp_membership_status_code                      tmpMembershipStatusCode
points_bal                                      Points balance
total_points_bal                                Total Points balance
holding_points	                                Holding Points
membership_discount	                            Membership Discount
remarks	                                        Remarks
membership_discount                             MembershipDiscount
tier_code	                                    Member Tier Code
tier_anniversary_start_date                     TierAnniversaryStartDate
tier_anniversary_end_date                       TierAnniversaryEndDate
loyalty_message                                 LoyaltyMessage
dollar_to_points_ratio                          DollarToPointsRatio
is_supplementary	                            IsSupplementary(default=false)
is_burn_supplementary                           IsBurnSupplementaryCard(default=false)
relation_id                                     RelationID
primary_card_no                                 PrimaryCardNo
primary_relation_id                             PrimaryRelationID
primary_card_expiry_date                        PrimaryCardExpiryDate
primary_card_effective_date                     PrimaryCardEffectiveDate
pts_holding_days                  	            Points Holding Days
current_net_spent                               Current net consumption
pass_code	                                    Passcode
stored_value_balance	                        Stored Value Balance
currency	                       	            Currency
last_visited_date                               LastVisitedDate
last_visited_outlet                             LastVisitedOutlet
points_to_next_tier	                            Points To Next Tier
nett_to_next_tier	                            Nett To Next Tier
lucky_draw_conversion_pts_usage_type	        LuckyDrawConversionPtsUsageType
lucky_draw_conversion_rate                      LuckyDrawConversionRate
spent_quota_increasement                        SpentQuotaIncreasement
spent_quota_increasement_expired_on             SpentQuotaIncreasementExpiredOn
pickup_date                                     PickupDate
pickup_by                                       PickupBy
current_rcnett_spent	                        CurrentRCNettSpent
cmc_earned_points	                            CMCEarnedPoints
crc_earned_points	                            CRCEarnedPoints
current_tier_nett	                            CurrentTierNett
current_tier_amt	                            CurrentTierAmt
bring_fwd_tier_nett	                            BringFwdTierNett
bring_fwd_tier_amt	                            BringFwdTierAmt
bring_fwd_tier_expiry                           BringFwdTierExpiry
bring_fwd_tier_start_date                       BringFwdTierStartDate
extended_tier_anniversary_end_date              ExtendedTierAnniversaryEndDate

memberid(FK——Member)
    salutation	 	                Nickname of member（e.g Mr）
    name	 	                        Name of member
    nric	 	                        Member id number
    passport	                        Member's passport number
    email	 	                        Member's Email(e.g carson@sd.com)
    gender		                        Member of the gender（default=M）
    dob                                 Date of birth
    mobile_no	                        Member phone number
    interest_group_list                 FK(InterestGroup) The foreign bond is associated with the InterestGroup
    join_date	                        Membership registration date and membership card generation date
    notify_post                         Email notification(default=false)
    notify_SMS	                        SMS notification(default=false)
    first_name	                        Member's first name
    last_name	                        Member's last name

```
**d、Response parameter description**
```
Parameter  Type	     Description
ret	   int      Response status code
msg	   string   Response message

```

**e、Example**

**Request**

`POST /api/v1/pos/create_member/ HTTP/1.1`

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
        "MemberID": "166",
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
        "CardNo": "12345678",
        "MemberID": "166",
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
{
    "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS",
    "RequestTime": "20180524123841",
    "ResponseTime": "20180524123841"
}



```
