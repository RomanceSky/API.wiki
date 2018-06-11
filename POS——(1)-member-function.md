# 一、POS interface

### 1、Create Member

**a、Function Description**

`Create a member.`

**b、Interface URL**

`POST  /api/v1/pos/create_member/ HTTP/1.1`

**c、Request parameter description**

**Attributes**

Attribute| Type     | Description
-------- | -------- | ---
Salutation     | string     | Mr   | 
Name     |  string  | Carson Ngoo Chan  | 
NRIC     |     | Member NRIC   | 
Passport| 	Member  Passport| 	12345678
Email	| Member Email	| carson@sd.com
Gender	| Member Gender| 	M
DOB	| Member birthday	| 1987-03-01T00:00:00
MobileNo| 	Member Mobile Number	| 12345678
InterestGroupLists	| Member InterestGroupLists| FK
NotifyPost	Member NotifyPost(default=false)	false
NotifySMS	Member NotifySMS(default=false)	false
FirstName	Member FirstName	Carson
LastName	Member LastName	Ngoo Chan
CardNo	Member's membership card number	12345678
PrintedName	
Membership card owner name	Carson Ngoo
MembershipTypeCode	MembershipTypeCode	Elemember Rewards
MembershipStatusCode	MembershipStatusCode	ACTIVE
IssueDate	IssueDate	2017-08-03T00:00:00
EffectiveDate	EffectiveDate	2017-08-03T00:00:00
ExpiryDate	ExpiryDate	2017-08-03T00:00:00
Printed	Printed	false
PrintedDate		PrintedDate	2017-08-03T00:00:00
RenewedDate	RenewedDate	2018-03-28T00:00:00
PointsBAL	Points balance	0.0000
TotalPointsBAL	Total Points balance	0.0000
HoldingPoints	Holding Points	0
MembershipDiscount	Membership Discount	0.0000
Remarks	Remarks	
TierCode	Member Tier Code	Member
IsSupplementary	IsSupplementary	false
isBurnSupplementaryCard	isBurnSupplementaryCard	false
PtsHoldingDays	Points Holding Days	0
CurrentNetSpent	
Current net consumption	0.0000
Passcode	Passcode	123
StoredValueBalance	Stored Value Balance	0.0000
Currency	Currency	SGD
PointsToNextTier	Points To Next Tier	0
NettToNextTier	Nett To Next Tier	0
LuckyDrawConversionPtsUsageType	LuckyDrawConversionPtsUsageType	CURRENT
CurrentRCNettSpent	CurrentRCNettSpent	0.0000
CMCEarnedPoints	CMCEarnedPoints	0.0000
CRCEarnedPoints	CRCEarnedPoints	0.0000
CurrentTierNett	CurrentTierNett	0
CurrentTierAmt	CurrentTierAmt	0
BringFwdTierNett	BringFwdTierNett	0
BringFwdTierAmt	BringFwdTierAmt	0
MembershipMovementHistory	Membership Movement History	<MembershipMovementHistory>
<Movement MembershipType="Elemember Rewards"         CardNo="12345678" MovementType=""   From="Member"        To="Member" ChangedOn="2017-08-03T12:44:45" TierAnniversaryStartDate="" TierAnniversaryEndDate="" OldTierAnniversaryStartDate="" OldTierAnniversaryEndDate="" />
</MembershipMovementHistory>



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


