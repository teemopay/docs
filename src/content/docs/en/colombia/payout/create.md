---
title: Create Payout
description: Merchant requests to create a payout order
---

### Request URL

| method | url                       |
| ------ | ------------------------- |
| POST   | /api/pay/payout/create/v1 |

### Header Information

| Header Parameter | Description       |
|-----------------|-------------------|
| timestamp       | Request timestamp |
| nonce          | Random value      |
| country        | Country code (CO) |
| appCode       | App number        |

### Request Parameters

| Field           | Type   | Required | Length | Description                                                                                                                                                        |
| --------------- | ------ |----------|--------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| merchantOrderNo | String | yes      | 32     | Merchant order number                                                                                                                                              |
| amount          | String | yes      | 20     | Payout amount (in pesos). Only integers are supported.                                                                                                                                           |
| bankCode        | String | yes      | 50     | Bank code                                                                                                                                                          |
| bankName        | String | yes      | 50     | Bank name                                                                                                                                                          |
| accountType     | Int    | yes      |        | Account type 201-AHORRO(Savings) 202-CORRIENTE(Checking) 203- TRANSFIYA (Transfer Service)  204 - BREB  For details, please see the account types in the bank list |
| bankAccount     | String | yes      | 50     | Recipient account number.<br/>When accountType is 204(BREB), pass one of the following values:<br/>PHONE: Mobile number (no prefix), numeric only, fixed 10 digits (must start with '3')<br/>EMAIL: Email address, standard email format, 6-255 characters<br/>DOCUMENT: Personal ID, numeric only, 6-12 digits<br/>NIT: Tax ID (Corporate), numeric only, 9-10 digits<br/>ALIAS: Alphanumeric identifier, must start with '@', followed by 3-30 alphanumeric characters |
| realName        | String | yes      | 255     | Customer name                                                                                                                                                      |
| idCardNumber    | String | yes      | 50     | Recipient ID number                                                                                                                                                |
| idType          | String | yes      | 32     | CC(6-10 digits; Citizen ID), CE(6-10 digits), NIT(9 digits; Tax ID), PA(9 digits; Passport)                                                                        |
| callbackUrl     | String | no       | 200    | Payout callback URL, if not provided, merchant configuration will be used                                                                                          |
| sign            | String | yes      |        | Signature                                                                                                                                                          |

```json title="Request Example"
{
                "merchantOrderNo": "OrderNoExample",
                "realName": "TeemoPay",
                "bankCode": "1",
                "bankName": "BCP",
                "accountType": 101,
                "bankAccount": "1234567890123456",
                "amount": "100000",
                "callbackUrl": "https://www.callbackexample.com",
                "sign": "YOUR_SIGN",
                "idType": "DNI",
                "phone": "3000000000",
                "idCardNumber": "12345678"
}
```

### Response Parameters

| Parameter       | Type   | Required | Length | Description                                    |
| --------------- | ------ | -------- | ------ | ---------------------------------------------- |
| merchantOrderNo | String | yes      | 32     | Merchant order number                          |
| tradeNo        | String | yes      |        | Platform order number                          |
| status         | Int    | yes      |        | `0` Init (non-final status. The order creation request has been received and is awaiting risk review and approval)<br>`1` Pending (pending, non-final status. The order has entered the payout processing flow)<br>`3` Failed (final status. Order creation validation or preliminary approval failed. The payout can be re-initiated as needed) |
| amount         | String | yes      |        | Transaction amount                             |

```json title="Response Example"
{
    "code": 200,
    "data": {
        "merchantOrderNo": "OrderNoExample",
        "tradeNo": "TF2501010001CO0000000000000000",
        "amount": "100",
        "status": 1
    },
    "msg": "success",
    "success": true
}
```
