# 一、APP interface

### 1、Create Member

**a、Function Description**

`Create a member.`

**b、Interface URL**

`POST  /api/v1/pos/create_member/ HTTP/1.1`

**c、Request Parameters**
```        
Parameter	                        Description
IndividualPosition                  The member's individual  position
Membership_id                       Foreign Key(Membership.id)
Salutation	 	                    Nickname of member（e.g Mr）
Name	 	                        Name of member
NRIC	 	                        Member id number
Passport	                        Member's passport number
Email	 	                        Member's Email(e.g carson@sd.com)
Gender		                        Member of the gender（default=M）
DOB	                                Date of birth                    
MobileNo	                        Member phone number
InterestGroupLis                    FK(InterestGroup) The foreign bond is associated with the InterestGroup
JoinDate	                        Membership registration date and membership card generation date
NotifyPost                          Email notification(default=false)
NotifySMS	                        SMS notification(default=false)
FirstName	                        Member's first name
LastName	                        Member's last name
CardNo	                            Member card number Member
PrintedName                         The name of the member on the membership card
IssueDate	                        IssueDate
EffectiveDate	                    EffectiveDate
ExpiryDate	                        ExpiryDate
Printed	                            Select print or not（default=false）
PrintedDate		                    PrintedDate
RenewedDate	                        RenewedDate
PointsBAL                           Points balance
TotalPointsBAL                      Total Points balance
HoldingPoints	                    Holding Points
MembershipDiscount	                Membership Discount
Remarks	                            Remarks
TierCode	                        Member Tier Code
IsSupplementary	                    IsSupplementary(default=false)
isBurnSupplementary                 isBurnSupplementaryCard(default=false)
PtsHoldingDays                  	Points Holding Days
CurrentNetSpent                     Current net consumption
Passcode	                        Passcode
StoredValueBalance	                Stored Value Balance
Currency	                       	SGD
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
MembershipMovementHistory	        Membership Movement History
```
**d、Response parameter description	**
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
