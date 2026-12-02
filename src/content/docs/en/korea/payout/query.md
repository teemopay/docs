---
title: Payout Query
description: Query a payout order
---

### Request URL

| method | url                      |
| ------ | ------------------------ |
| POST   | /api/pay/payout/query/v1 |

###  Headers

| Header Parameter | Description       |
| ---------------- |-------------------|
| timestamp        | Request timestamp |
| nonce            | Random value      |
| country          | Country code (KR) |
| appCode         | Application ID    |

### Request Parameters

| Field           | Type   | Required | Length | Description           |
| --------------- | ------ | -------- | ------ | --------------------- |
| merchantOrderNo | String | yes      | 32     | Merchant order number |
| sign            | String | yes      | -      | Signature             |


```json title="Request Example"
{
  "merchantOrderNo": "OrderNoExample",
  "sign": "YOUR_SIGN"
}
```

### Response Parameters


| Field | Type | Required | Length | Description |
|-----------------|--------|-----|-----|----------------------------------------------------------------------------------------|
| merchantOrderNo | String | yes | 32  | Merchant Order Number                                                                  |
| tradeNo         | String | yes |     | Platform Order Number                                                                  |
| amount          | String | yes |     | Disbursement Amount                                                                    |
| status          | Int    | yes |     | `0` Init (equivalent to pending, non-final status. The order creation request has been received and is awaiting risk review and approval)<br>`1` Pending (pending, non-final status. The order has entered the payout processing flow)<br>`2` Successful (success, final status. The payout has been completed)<br>`3` Failed (failed, final status. Order creation validation or preliminary approval failed. The payout can be re-initiated as needed)<br>`4` Refunded (refunded, final status. The order has been fully refunded) |
| serviceAmount   | String | yes |     | Service Fee = Fixed Service Amount + Transaction Amount × Service Rate                 |
| immService      | String | yes |     | Fixed Service Amount                                                                   |
| serviceRate     | String | yes |     | Service Rate                                                                           |
| voucherUrl      | String | yes |     | Voucher address                                                                        |
| errorCode       | number | yes |     | Error Code for Failed Order Status                                                     |
| errorMessage    | String | yes |     | Error Message for Failed Order                                                         |
| completeTime    | String | yes |     | Completion Time (in the current country's time zone, formatted as yyyy-MM-dd HH:mm:ss) |


```json title="Response Example"
{
  "code": 200,
  "data": {
    "merchantOrderNo": "OrderNoExample",
    "tradeNo": "TF2501010001KR0000000000000000",
    "amount": "1000.00",
    "status": 2,
    "serviceAmount": "15.00",
    "immService": "5.00",
    "serviceRate": "0.010",
    "errorCode": null,
    "errorMessage": null,
    "completeTime": "2025-05-01 00:00:00"
  },
  "msg": "success",
  "traceId": "747bbf80261844ed85b809212aab0d81.85.17422898158610298"
}
```

### Error Codes

| Error Code | Error Message | Handling |
| --- | --- | --- |
| 412 | Please try again later | Please try again later. |
| 414 | * | Update the relevant parameter. |
| 416 | Application not found | The appCode is invalid. Update it and retry. |
| 417 | Merchant account not found | Merchant account not found. Please contact us. |
| 418 | Merchant account is closed | The merchant account is closed. Please contact us. |
| 434 | Merchant order not exist | Check the submitted merchant order number. |
| 500 | Business Error | Please contact us. |

```json title="Error Response Example"
{
    "code": 416,
    "data": null,
    "msg": "Application not found",
    "traceId": "0801113131dd4951a36d19022a31b303.94.17423567008990449"
}
```
