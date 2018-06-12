# 一、APP interface

### 1、Create Member

**a、Function Description**

`Check member information and membership card information.`

**b、Interface URL**

`GET  /api/v1/pos/enquiry_member/HTTP/1.1`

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

(1)**Request**

`GET /api/v1/pos/enquiry_member/HTTP/1.1`

**Headers**

```
Content-Type: application/json
Authorization: Authorization_token
```


(2)**Response**

**JSON**

```
{
    "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS",
    "RequestTime": "20180524123827",
    "ResponseTime": "20180524123827",
    "MemberLists": {
      "MemberInfo": {
        "MemberID": "166",
        "salutation": "Mr",
        "name": "Carson Ngoo Chan",
        "nric": "12345678",
        "email": "masked_carson@sd.com",
        "gender": "M",
        "dob": "1987-03-01T00:00:00",
        "mobile_no": "masked_12345678",
        "interest_group_list": [{
		    "id":  "11",
		    "name":  "Dancing",
            }
	    ],

        "DynamicColumnLists": {
          "DynamicColumn": [
            {
              "-name": "Gender",
              "-colvalue": "M"
            },
            {
              "-name": "DateofBirth",
              "-colvalue": "3/1/1987 12:00:00 AM"
            },
            { "-name": "racecode" },
            { "-name": "address1" },
            { "-name": "address2" },
            { "-name": "address3" },
            { "-name": "contact_no" },
            { "-name": "postal_code" },
            {
              "-name": "notify_post",
              "-colvalue": "false"
            },
            {
              "-name": "notify_sms",
              "-colvalue": "false"
            }
          ]
        },
        "DynamicFieldLists": {
          "DynamicField": [
            {
              "-name": "first_name",
              "-colvalue": "Carson"
            },
            {
              "-name": "last_name",
              "-colvalue": "Ngoo Chan"
            }
          ]
        },
        "join_date": "2017-08-03T12:43:46"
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
        "effective_date": "2019-03-27T00:00:00",
        "printed": "false"
      }
    }
}

```
