# 一、APP interface

### 1、Create Member

**a、Function Description**

`Create a member.`

**b、Interface URL**

`POST  /api/v1/pos/create_member/ HTTP/1.1`

**c、Request Parameters**
```        
Parameter	                        Description                 


Parameter	                        Description
salutation	 	                Nickname of member（e.g Mr）
name	 	                        Name of member
NRIC	 	                        Member id number
passport	                        Member's passport number
email	 	                        Member's Email(e.g carson@sd.com)
gender		                        Member of the gender（default=M）
dob                                Date of birth
mobile_no	                        Member phone number
interest_group_list                   FK(InterestGroup) The foreign bond is associated with the InterestGroup
join_date	                        Membership registration date and membership card generation date
notify_post                          Email notification(default=false)
notify_SMS	                        SMS notification(default=false)
first_name	                        Member's first name
last_name	                        Member's last name
card_no(foreign key(card.id))	         Member card number Member
    Parameter	                         Description
    printed_name                         The name of the member on the membership card
    membership_type_code	         MembershipTypeCode
    MembershipStatusCode	         MembershipStatusCode
    IssueDate	                         IssueDate
    EffectiveDate	                 EffectiveDate
    ExpiryDate	                         ExpiryDate
    Printed	                         Select print or not（default=false）
    PrintedDate		                 PrintedDate
    RenewedDate	                         RenewedDate
    PointsBAL                            Points balance
    TotalPointsBAL                       Total Points balance
    HoldingPoints	                 Holding Points
    MembershipDiscount	                 Membership Discount
    Remarks	                         Remarks
    TierCode	                         Member Tier Code
    IsSupplementary	                 IsSupplementary(default=false)
    IsBurnSupplementary                  IsBurnSupplementaryCard(default=false)
    PtsHoldingDays                  	 Points Holding Days
    CurrentNetSpent                      Current net consumption
    Passcode	                         Passcode
    StoredValueBalance	                 Stored Value Balance
    Currency	                       	Currency
    PointsToNextTier	                Points To Next Tier
    NettToNextTier	                    Nett To Next Tier
    LuckyDrawConversionPtsUsageType	    LuckyDrawConversionPtsUsageType
    LuckyDrawConversionRate             LuckyDrawConversionRate
    CurrentRCNettSpent	                CurrentRCNettSpent
    CMCEarnedPoints	                    CMCEarnedPoints
    CRCEarnedPoints	                    CRCEarnedPoints
    CurrentTierNett	                    CurrentTierNett
    CurrentTierAmt	                    CurrentTierAmt
    BringFwdTierNett	                BringFwdTierNett
    BringFwdTierAmt	                    BringFwdTierAmt
```
**d、Response parameter description**
```
Parameter  Type	     Description
ret	   int      Response status code
msg	   string   Response message

```

**e、Example**

**Request**

`PUT /api/v0.1/app/recharge_record/HTTP/1.1`

```
Headers

'Accept': 'application/json'
'Authorization': Token {token}

{   
    "recharge_money": "11",   
}
```
**Response**

```
Content-Type: application/json
{
    "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS"
    "recharge_money": "13",   
        
}



```
