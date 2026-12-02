---
title: Payout Callback
description: Receive a payout result callback
---


### Callback URL

| method | url                            |
| ------ | ------------------------------ |
| POST   | Merchant provided callback URL |

### Header

| Header Parameter | Description       |
| ---------------- |-------------------|
| timestamp        | Request timestamp |
| nonce            | Random value      |
| country          | KR                |
| appCode          | Application ID    |

### Callback Parameters


| Parameter       | Type   | Required | Length | Description                                                                           |
| --------------- | ------ | -------- | ------ | ------------------------------------------------------------------------------------- |
| merchantOrderNo | String | Yes      | 32     | Merchant's order number                                                               |
| tradeNo         | String | Yes      |        | Platform's order number                                                               |
| amount          | String | Yes      |        | Transaction amount                                                                    |
| serviceAmount   | String | Yes      |        | Service fee (e.g., 18.02)                                                             |
| status | Int | Yes |  | Payout status: 2 = Success, 3 = Failure, 4 = Refund |
| errorCode       | Number | Yes      |        | Error code for failed transaction                                                     |
| errorMessage    | String | Yes      |        | Error message (see table below)                                                       |
| completeTime    | String | Yes      |        | Completion time in local time zone, format: yyyy-MM-dd HH:mm:ss  |
| sign            | String | Yes      |        | Signature                                                                             |



```json title="Success Callback Example"
{
    "merchantOrderNo": "OrderNoExample",
    "tradeNo": "TF2501010001KR0000000000000000",
    "amount": "1000.00",
    "serviceAmount": "10.50",
    "status": 2,
    "errorCode": null,
    "errorMessage": null,
    "completeTime": "2025-05-01 00:00:00",
    "sign": "TEEMO_SIGN"

}
```


```json title="Failure Callback Example"
{
    "merchantOrderNo": "OrderNoExample",
    "tradeNo": "TF2501010001KR0000000000000000",
    "amount": null,
    "serviceAmount": null,
    "status": 3,
    "errorCode": 9999,
    "errorMessage": "Others",
    "completeTime": "2025-05-01 00:00:00",
    "sign": "TEEMO_SIGN"

}
```

```json title="Refund Callback Example"
{
    "merchantOrderNo": "OrderNoExample",
    "tradeNo": "TF2501010001KR0000000000000000",
    "amount": "1000.00",
    "serviceAmount": "10.50",
    "status": 4,
    "errorCode": 1000,
    "errorMessage": "The account does not exist or is restricted",
    "completeTime": "2025-05-01 00:00:00",
    "sign": "TEEMO_SIGN"

}
```

### Error Message Description

| errorCode | errorMessage | Notes |
| --- | --- | --- |
| 1000 | The account does not exist or is restricted | Ask the user to use a different bank account. |
| 1001 | Return | The payment has been refunded. After receiving the callback, the payout may be retried within 24 hours of the original request. |
| 1002 | Channel server fluctuations | The channel is unstable. Retry after 10 minutes. |
| 1004 | Wallet limit exceeded, kindly contact user to upgrade or restore limit. | The recipient account has exceeded its daily, monthly, or yearly limit. |
| 1005 | Transaction amount exceeds limit, kindly retry within allowed range. | The requested amount exceeds the limit. |
| 1007 | Abnormal user account , kindly contact user to verify account and retry. | The user information is incorrect. |
| 1010 | Unstable network, kindly retry later. | The channel is unstable. |
| 1011 | Parameter validation error, kindly verify and retry. | The submitted parameters do not meet the documentation requirements. |
| 1012 | Payment method error, kindly select the right way and try again. | Incorrect payment method. Distinguish between wallet accounts and bank accounts. |
| 1016 | Refund by the recipient or the recipient's bank，kindly contact user to verify account | The bank rejected the payment. Ask the user to update their account details and retry. |
| 9999 | Others | Unknown error. |

### Callback Response

| Parameter | Type   | Required | Length | Description                                   |
| --------- | ------ | -------- | ------ | --------------------------------------------- |
| SUCCESS   | String | Yes      |        | Must return `"SUCCESS"`, otherwise will retry |

```text title= Callback Response
SUCCESS
```
