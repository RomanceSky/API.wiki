# 一、APP interface

### 1、Create Member

**a、Function Description**

`Create a member.`

**b、Interface URL**

`POST  /api/v1/pos/create_member/ HTTP/1.1`

**c、Request Parameters**
```        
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

`POST /api/v1/pos/create_member/ HTTP/1.1`

**Headers**

```
Content-Type: application/json
Authorization: Authorization_token
```

**JSON**
```
{
    "MemberLists": {
      "MemberInfo": {
        "MemberID": "166",
        "Salutation": "Mr",
        "Name": "Carson Ngoo Chan",
        "NRIC": "12345678",
        "Email": "carson@sd.com",
        "Gender": "M",
        "DOB": "1987-03-01T00:00:00",
        "MobileNo": "12345678",
        "NotifyPost": "false",
        "NotifySMS": "false",
        "FirstName": "Carson",
        "LastName": "Ngoo Chan",
        "InterestGroupLists": {
          "InterestGroup": [
            { "-Name": "Dancing" },
            { "-Name": "Shopping" }
          ]
        },
        "JoinDate": "2017-08-03T12:43:46"
      }
    },
    "CardLists": {
      "CardInfo": {
        "CardNo": "12345678",
        "MemberID": "166",
        "PrintedName": "Carson Ngoo",
        "MembershipTypeCode": "Elemember Rewards",
        "MembershipStatusCode": "ACTIVE",
        "IssueDate": "2017-08-03T00:00:00",
        "EffectiveDate": "2018-03-28T00:00:00",
        "ExpiryDate": "2019-03-27T00:00:00",
        "Printed": "false",
        "RenewedDate": "2018-03-28T00:00:00",
        "PointsBAL": "0.0000",
        "TotalPointsBAL": "0.0000",
        "HoldingPoints": "0",
        "MembershipDiscount": "0.0000",
        "TierCode": "Member",
        "IsSupplementary": "false",
        "isBurnSupplementaryCard": "false",
        "PtsHoldingDays": "0",
        "CurrentNetSpent": "0.0000",
        "Passcode": "123",
        "StoredValueBalance": "0.0000",
        "Currency": "SGD",
        "PointsToNextTier": "0",
        "NettToNextTier": "0",
        "LuckyDrawConversionPtsUsageType": "CURRENT",
        "CurrentRCNettSpent": "0.0000",
        "CMCEarnedPoints": "0.0000",
        "CRCEarnedPoints": "0.0000",
        "CurrentTierNett": "0",
        "CurrentTierAmt": "0",
        "BringFwdTierNett": "0",
        "BringFwdTierAmt": "0"
      }
    },
     }
}

```
**Response**

```
Content-Type: application/json
{
    "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS",
    "RequestTime": "20180524123841",
    "ResponseTime": "20180524123841"
}



```
