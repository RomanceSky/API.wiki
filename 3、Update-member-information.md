# 一、APP interface

### 3、Update member information

**a、Function Description**

`Add personal information after login`


**b、Interface URL**

`PUT /api/v0.1/app/membership/HTTP/1.1`


**c、Request parameter description**

```
parameter                description
username          the username used for login
password          the password used for login
Salutation		  Member salutation
Name			  Member name
Email			  Member Email
Gender			  Member Gender
DOB		          Member birthday
MobileNo		  Member Mobile Number
InterestGroupLists        Member InterestGroupLists
NotifyPost		  Member NotifyPost(default=false)
NotifySMS 		  Member NotifySMS(default=false)
FirstName		  Member FirstName
LastName		  Member LastName
Printed			  Whether or not to print

```
**d、Response parameter description**

```
parameter        description
ReturnStatus	Response status code
ReturnMessage	Response message
```
**e、Example**

**Request**

`POST  /api/v0.1/app/membership/login/HTTP/1.1`

```
Headers

'Accept': 'application/json'
'Authorization': Token {token}

{   
    "id": "11",
    "username": "Sky",
    "password": "lll123456",
    "Salutation": "KK",
    "Name": "memberno1",
    "NRIC": "12345678",
    "Email": "1171029932@qq.com",
    "Gender": "M",
    "DOB": "1987-03-01T00:00:00",
    "MobileNo": "18773452783",
    "InterestGroupLists"
    "NotifyPost": false,
    "NotifySMS": false,
    "FirstName": "Li",
    "LastName": "Carson",
    "Printed": false,
}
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
    	    "Gender": "M",
	    "DOB": "1987-03-01T00:00:00",
            "MobileNo": "18773452783",
            "InterestGroupLists": [{
		"id":  "11"
		"name":  "Dancing"
            }
	    ],
         }
     }
           "NotifyPost": false,
           "NotifySMS": false,
           "FirstName": "Li",
           "LastName": "Carson",
           "Printed": false,
}



```
