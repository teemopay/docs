---
title: Balance Inquiry
description: Balance Inquiry
---

### Request URL

| method | url                       |
| ------ | ------------------------- |
| POST   | /api/pay/merchant/balance |


### Headers
| Header Parameter | Description       |
|------------------|-------------------|
| timestamp        | Request timestamp |
| nonce            | Random value      |
| country          | KR                |
| appCode         | Application ID    |


### Request Parameters

| Field | Type   | Required | Length | Description |
| ----- | ------ | -------- | ------ | ----------- |
| sign  | String | yes      |        | Signature   |


```json title="Request Example"
{
  "sign": "YOUR_SIGN"
}
```

### Response Parameters

| Field        | Type   | Required | Length | Description      |
| ------------ | ------ | -------- | ------ | ---------------- |
| totalAmount  | String | Yes      |        | Total amount     |
| frozenAmount | String | Yes      |        | Frozen amount    |
| availAmount  | String | Yes      |        | Available amount |

```json title="Response Example"
{
    "code": 200,
    "data": {
        "totalAmount": "12000.00",
        "frozenAmount": "2000.00",
        "availAmount": "10000.00"
    },
    "msg": "success",
    "traceId": "0801113131dd4951a36d19022a31b303.94.17423567008990449"
}
```

### Error Codes

| Error Code | Error Message | Handling |
| --- | --- | --- |
| 412 | Please try again later | Please try again later. |
| 414 | * | Update the relevant parameter. |
| 416 | Application not found | The appCode is invalid. Update it and retry. |
| 417 | Merchant account not found | Merchant account not found. Please contact us. |
| 500 | Business Error | Please contact us. |

```json title="Error Response Example"
{
    "code": 416,
    "data": null,
    "msg": "Application not found",
    "traceId": "0801113131dd4951a36d19022a31b303.94.17423567008990449"
}
```
