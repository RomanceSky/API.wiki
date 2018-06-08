# 一、APP interface

### 5、List Member

**a、Function Description**

`List member information after login`


**b、Interface URL**

**GET** `/api/v0.1/app/member/list/HTTP/1.1`


**c、Request parameter description**

**GET** `/api/v0.1/app/member/list/HTTP/1.1`

```
Headers:

'Accept': 'application/json'
'Content-Type': 'application/json'
```
**d、Response parameter description**

```
parameter                    description
ReturnStatus	        Response status code
RequestTime	        Response time
ResponseTime            Response time
Salutation	        Salutation
Name	                Name
NRIC                    NRIC
Email	                Email
Gender	                Gender
DOB                     DOB
Nationality	        Nationality
Block                   Block
Level                   Level
Unit	                Unit
Street	                Street
Building                Building
PostalCode	        PostalCode
Country	                Country
Address1                Address2
Address2	        Address2
Address3	        Address3
ResponseTime            Response time
ContactNo	        ContactNo
MobileNo	        MobileNo
FaxNo                   FaxNo
ReferrerCode	        ReferrerCode        
FacebookID	        FacebookID       
FacebookName            FacebookName         
FacebookPhotoLink       FacebookPhotoLink
FacebookToken           FacebookToken
FacebookTokenExpiry     FacebookTokenExpiry      
FullPhotoName	        FullPhotoName      
Base64PhotoString	Base64PhotoString            
PhotoLink               PhotoLink
InterestGroupLists
    name      name       
Country	                Country
NotifyPost              NotifyPost
NotifySMS               NotifySMS
FirstName               FirstName
LastName                LastName
JoinDate                JoinDate
CardLists
    CardInfo
        CardNo	              CardNo
        MemberID	     MemberID        
        PrintedName          PrintedName        
        MembershipTypeCode   MembershipTypeCode	       
        MembershipStatusCode MembershipStatusCode	                
        MembershipPhoto      MembershipPhoto              
        IssueDate	     IssueDate
        EffectiveDate	     EffectiveDate      
        ExpiryDate           ExpiryDate    
        Printed	             Printed
        RenewedDate          RenewedDate       
    tmpMembershipStatusCode tmpMembershipStatusCode               
        PointsBAL	     PointsBAL    
        TotalPointsBAL	     TotalPointsBAL   
        HoldingPoints        HoldingPoints
        Remarks	             Remarks  
    MembershipDiscount      MembershipDiscount        
        TierCode             TierCode          
        LoyaltyMessage	     LoyaltyMessage        
    DollarToPointsRatio	DollarToPointsRatio        
        IsSupplementary      IsSupplementary     
    isBurnSupplementaryCard  isBurnSupplementaryCard      
        PrimaryCardNo        PrimaryCardNo        
        PrimaryRelationID    PrimaryRelationID	  
   PrimaryCardExpiryDate     PrimaryCardExpiryDate
   PrimaryCardEffectiveDate  PrimaryCardEffectiveDate        
       PtsHoldingDays        PtsHoldingDays
        Passcode             Password related to bank card for paypal
        StoredValueBalance   StoredValueBalance      
        Currency	        SGD      
        LastVisitedDate	     LastVisitedDate         
        LastVisitedOutlet    LastVisitedOutlet         
        PointsToNextTier     PointsToNextTier      
        NettToNextTier	     NettToNextTier       
LuckyDrawConversionPtsUsageType  LuckyDrawConversionPtsUsageType         
LuckyDrawConversionRate          LuckyDrawConversionRate          
SpentQuotaIncreasementExpiredOn  SpentQuotaIncreasementExpiredOn                     
SpentQuotaIncreasement           SpentQuotaIncreasement
        PickupDate               PickupDate            
        CurrentRCNettSpent	 CurrentRCNettSpent      
        CMCEarnedPoints	         CMCEarnedPoints   
        CRCEarnedPoints          CRCEarnedPoints        
        CurrentTierNett          CurrentTierNett
        CurrentTierAmt	         CurrentTierAmt 
        BringFwdTierNett         BringFwdTierNett         
        BringFwdTierAmt          BringFwdTierAmt  
        BringFwdTierExpiry	 BringFwdTierExpiry     
        BringFwdTierStartDate    BringFwdTierStartDate    
ExtendedTierAnniversaryEndDate    ExtendedTierAnniversaryEndDate    
        CurrentTierAmt	         CurrentTierAmt 
MembershipMovementHistory
    MembershipType   MembershipType
    CardNo           CardNo
    MovementType     MovementType
    From             From
    To               To
    ChangedOn        ChangedOn
TierAnniversaryStartDate TierAnniversaryStartDate
TierAnniversaryEndDate   TierAnniversaryEndDate
OldTierAnniversaryStartDate  OldTierAnniversaryStartDate
OldTierAnniversaryEndDate  OldTierAnniversaryEndDate
Membership
   level              the level of membership             

```
**e、Example**

**Request**

`GET  /api/v0.1/app/membership/login/HTTP/1.1`

```
Headers

'Accept': 'application/json'
'Authorization': Token {token}

```
**Response**

```
Content-Type: application/json
{
    "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS"
    "MemberLists": {
        "MemberInfo": {
	    "id": "11",
            "username": "Sky",
            "password": "lll123456",
            "Salutation": "KK",
            "Name": "memberno1",
            "NRIC": "12345678",
            "Email": "1171029932@qq.com",
            "Gender": "M",  # 1: M, 2: F
	    "DOB": "1987-03-01T00:00:00",
            "MobileNo": "18773452783",
            "InterestGroupLists": [{
		"id":  "11",
		"name":  "Dancing",
            }
	    ],
           "nationality": "China",
           "level": 1,
           "ContactNo": 18737477373,
           "JoinDate": "1987-03-01T00:00:00",
           "company": "天河公司",
           "NotifyPost": false,
           "NotifySMS": false,
           "FirstName": "Li",
           "LastName": "Carson",
           "Printed": false,
           "Points": 10,
           "order_count": 1,
           "lastupdatetime": "2018-05-24T12:38:48",
           "postcode": "postcode333",
           "block": "天河区",
           "street": "兴华街道",
           "building": "天和苑楼",
           "unit": "01号单元",
           "address1": "天河区兴华街道天和苑楼01号单元405号",
           "address2": "天河区兴华街道天和苑楼02号单元406号",
           "address1": "天河区兴华街道天和苑楼03号单元407号",
          
           "role": {
               "id": 2,
               "name": "Admin",# 1: Admin, 2: Pos, 3: Membership, 4: Anonymous
            } 
           "membership": {
               "id": 2,
               "level": 0,# 0: Black, 1: Gold            
            } 
        }
     }
}



```

RaceCode     unknown
PrintedDate  xsi
tmpEffectiveDate xsi
TierAnniversaryStartDate xsi
TierAnniversaryEndDate xsi
RelationID	    unkown
