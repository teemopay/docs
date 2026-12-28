---
title: Create Payin Order
description: Merchant requests to create a payment order
---

### Request URL

| method | url                        |
|--------|----------------------------|
| POST   | /api/pay/payment/create/v1 |

### Headers

| Header Parameter | Description       |
|------------------|-------------------|
| timestamp        | Request timestamp |
| nonce            | Random value      |
| country          | Country code (CO) |
| appCode         | Application ID    |

## Supported Payment Types (paymentType)

| Payment Method Name  | PaymentType |
|----------------------|-------------|
| PSE                  | 201         |
| WALLET（NEQUI_PSE）   | 202         |
| CHECKOUT             | 204         |
| EFECTY               | 205         |
| TRANSFIYA            | 209         |
| MOVII (MOVIL_PSE)    | 210         |
| DALE (DALE_PSE)      | 211         |
| BREB_KEY             | 212         |
| NEQUI_PUSH           | 213         |
| BREB_QR              | 214         |
| DAVIPLATA_PUSH       | 215         |


## 场景

What is Bre-B?
Bre-B is Colombia's next-generation interoperable real-time payment system. The process involves the user copying a
unique payment key generated on the checkout page and pasting it into their banking app to complete the transfer.

Important Considerations:
Manual Input: Since users manually enter the payment amount within their banking app, the actual amount paid may differ
from the initial order amount.
Reconciliation: The system will send a callback notification based on the actual funds received. It is essential to use
the final amount provided in the callback for reconciliation purposes.

Official Simulator (Generating your own Bre-B Key): You can access the official simulator to understand how to register
and generate keys here: 👉 https://www.banrep.gov.co/es/bre-b/simuladores-curso#registro

### Request Parameters ([See specific payment method examples here](./request_response))

| Field           | Type   | Required | Length | Description                                                                                                                                                                                  |
|-----------------|--------|----------|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| merchantOrderNo | String | yes      | 32     | Merchant order number                                                                                                                                                                        |
| paymentType     | Int    | yes      |        | Payment types, see list above                                                                                                                                                                |
| amount          | String | yes      | 20     | Payin amount, integer only, in COP                                                                                                                                                           |
| expirationTime  | Long   | no       |        | Expiration timestamp                                                                                                                                                                         |
| realName        | String | yes      | 255     | User's full name                                                                                                                                                                             |
| email           | String | yes      | 50     | User's email (must match a valid regex format)                                                                                                                                               |
| phone           | String | yes      | 10     | Phone number, exactly 10 digits, starting with 3 and without a country code. For payment methods 202 and 213, this mobile number must be the user's wallet account. |
| idCardNumber    | String | No       | 50     | ID Number: CC (10 digits), CE (6-10 digits), NIT (9 digits). <br/> Mandatory when the paymentType is 201 (PSE) or 202 (WALLET).                                                              |
| idType          | String | No       | 32     | Id Type: CC (6-10 digits; ID Card), CE (6-10 digits), NIT (9 digits; Tax Identification Number), PA (9 digits; Passport). <br/> Mandatory when the paymentType is 201 (PSE) or 202 (WALLET). |
| bankCode        | String | Conditionally required | 50 | Bank code. Required when `paymentType` is 201 (PSE). See the payout bank list for supported values. |
| sign            | String | yes      |        | Signature                                                                                                                                                                                    |
| callbackUrl     | String | no       | 200    | Callback URL                                                                                                                                                                                 |

```json title="Request Example"
{
  "merchantOrderNo": "OrderNoExample",
  "realName": "TeemoPay",
  "amount": "30000.00",
  "callbackUrl": "https://www.callbackexample.com",
  "paymentType": 201,
  "email": "TeemoPay@example.com",
  "phone": "3000000000",
  "bankCode": "1040",
  "idType" : "CC",
  "idCardNumber" : "123456789",
  "sign": "YOUR_SIGN",
  "expirationTime": 1718409600000
}
```

### Response Parameters 

| Field           | Type       | Required | Length | Description                                          |
|-----------------|------------|----------|--------|------------------------------------------------------|
| merchantOrderNo | String     | yes      | 32     | Merchant order number                                |
| tradeNo         | String     | yes      | 32     | Platform order number                                |
| amount          | String     | yes      | 32     | Transaction amount                                   |
| paymentType     | Int        | yes      | 3      | Payment type                                         |
| paymentInfo     | String     | yes      | 32     | Main payment information, e.g., payment link or code |
| additionalInfo  | JSONObject | no       |        | Extended information                                 |
| status          | Int        | yes      |        | Payment status: 1 = Success, 3 = Failure             |
| errorMsg        | String     | no       |        | Error message (returned only in case of failure)     |

```json title="Response Example"
{
  "code": 200,
  "data": {
    "merchantOrderNo": "OrderNoExample",
    "amount": "30000.00",
    "tradeNo": "TS2501010001CO0000000000000000",
    "paymentType": 201,
    "paymentInfo": "https://mock/pse/",
    "additionalInfo": {},
    "status": 1,
    "errorMsg": null
  },
  "msg": "success",
  "traceId": "30c38418a758434dba4da32fe73b5fd2.106.17833191761712117"
}
```

### Error Codes

| Error Code | Error Message | Solution |
| --- | --- | --- |
| 412 | Business Error. Please contact the team for assistance. | A business error occurred. Please contact us.<br/>We recommend retrying the request. |
