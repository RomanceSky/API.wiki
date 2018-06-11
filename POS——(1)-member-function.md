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
NotifyPost| 	Member NotifyPost(default=false)| 	false
NotifySMS| 	Member NotifySMS(default=false)| 	false
FirstName| 	Member FirstName| 	Carson
LastName| 	Member LastName| 	Ngoo Chan
CardNo| 	Member's membership card number| 	12345678
PrintedName	|        | 
Membership | card owner name	| Carson Ngoo
MembershipTypeCode| 	MembershipTypeCode	| Elemember Rewards
MembershipStatusCode| 	MembershipStatusCode| 	ACTIVE
IssueDate	| IssueDate| 	2017-08-03T00:00:00
EffectiveDate	| EffectiveDate	| -08-03T00:00:00
ExpiryDate	| 	| -08-03T00:00:00
Printed| Printed	| 
PrintedDate	| PrintedDate| 2017-08-03T00:00:00
RenewedDate| RenewedDate| 2018-03-28T00:00:00
PointsBAL| Points balance| 0.0000
TotalPointsBAL| Total Points balance| 0.0000
HoldingPoints| Holding Points| 0
MembershipDiscount	|  Discount	| 
Remarks| Remarks	| 
TierCode| Member Tier Code	| 
IsSupplementary| IsSupplementary| false
isBurnSupplementaryCard	| 	| 
PtsHoldingDays	|  Holding Days	| 
CurrentNetSpent	|     | 
Current |  consumption| 0.0000
Passcode| Passcode| 123
StoredValueBalance| Stored Value Balance| 0.0000
Currency| Currency|SGD
PointsToNextTier|Points To Next Tier|0
NettToNextTier|Nett To Next Tier|0
LuckyDrawConversionPtsUsageType|LuckyDrawConversionPtsUsageType	|
CurrentRCNettSpent|CurrentRCNettSpent|0.0000
CMCEarnedPoints	|	|
CRCEarnedPoints|CRCEarnedPoints|	0.0000
CurrentTierNett	|CurrentTierNett	|0
CurrentTierAmt|	CurrentTierAmt|	0
BringFwdTierNett	|BringFwdTierNett|	0
BringFwdTierAmt|	BringFwdTierAmt	0
MembershipMovementHistory|	Membership Movement History|	<MembershipMovementHistory>
Movement |  |外键



**e、Example**

**Request**

```
POST /api/v1/pos/create_member/ HTTP/1.1
Content-Type: application/json
Authorization: Authorization_token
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
    "MembershipMovementHistory": {
      "Movement": {
        "-MembershipType": "Elemember Rewards",
        "-CardNo": "12345678",
        "-From": "Member",
        "-To": "Member",
        "-ChangedOn": "2017-08-03T12:44:45"
      }
    }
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


