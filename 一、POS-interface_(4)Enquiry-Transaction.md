# 一、APP interface

### 1、Create Member

**a、Function Description**

`Check transaction information .`

**b、Interface URL**

`GET  /api/v1/pos/enquiry_transaction/ HTTP/1.1`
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

`GET /api/v1/pos/enquiry_transaction/HTTP/1.1`

`Headers`

```
Content-Type: application/json
Authorization: Authorization_token
```


**Response**

`JSON`

```

{
    "ReturnStatus": "1",
    "ReturnMessage": "SUCCESS",
    "RequestTime": "20180524123828",
    "ResponseTime": "20180524123828",
    "TotalTransactionCounts": "20",
    "TransactionLists": {
      "TransactionHistoryInfo": {
        "card_no": "12345678",
        "auto_id": "122984",
        "is_grace_transact": "false",
        "cycle_type": "GRACE",
        "transact_date": "2018-01-11T00:00:00.000",
        "original_date": "2018-01-11T00:00:00.000",
        "transact_time": "16:15:21",
        "transact_type": "SALES",
        "transact_outlet_code": "TP",
        "transact_outlet_name": "Elemen @ Thomson Plaza",
        "receipt_no": "CS-01NP1801110011",
        "item_code": null,
        "spending_amt": "212.3",
        "points": "38.6",
        "nett_spent": "193",
        "cashier_id": "C0001",
        "pos_id": "POS0001",
        "void_by": "C0001",
        "void_on": "2018-01-11T16:17:55.000",
        "sales_related_transaction_list": {
          "sales_related_transact_info": [
            {
              "auto_id": "122985",
              "transact_date": "2018-01-11T00:00:00.000",
              "transact_type": "VOUCHER REDEMPTION",
              "transact_outlet_code": "Elemen @ Thomson Plaza",
              "receipt_no": "CS-01NP1801110011",
              "item_code": "WELCOME153260",
              "spending_amt": "0",
              "points": "0",
              "remark": ",201801110000000007691122",
              "nett_spent": "0",
              "cashier_id": "C0001",
              "pos_id": "POS0001",
              "void_on": "2018-01-11T16:17:55.000"
            },
            {
              "auto_id": "122986",
              "transact_date": "2018-01-11T00:00:00.000",
              "transact_type": "REBATE REDEMPTION",
              "transact_outlet_code": "Elemen @ Thomson Plaza",
              "receipt_no": "CS-01NP1801110011",
              "item_code": "WELCOME153260",
              "spending_amt": "0",
              "points": "-15",
              "remark": ",201801110000000007691122",
              "nett_spent": "0",
              "cashier_id": "C0001",
              "pos_id": "POS0001",
              "void_on": "2018-01-11T16:17:55.000"
            }
          ]
        },
        "lucky_draw_chances": "0",
        "sva_amount": "0",
        "sv_bal": "0"
      }
    }
}




```
