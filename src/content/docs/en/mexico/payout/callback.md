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
| country          | MX                |
| appCode          | Application ID    |

### Callback Parameters


| Parameter       | Type   | Required | Length | Description                                                                           |
| --------------- | ------ | -------- | ------ | ------------------------------------------------------------------------------------- |
| merchantOrderNo | String | Yes      | 32     | Merchant's order number                                                               |
| tradeNo         | String | Yes      |        | Platform's order number                                                               |
| amount          | String | Yes      |        | Transaction amount                                                                    |
| serviceAmount   | String | Yes      |        | Service fee (e.g., 18.02)                                                             |
| status          | Int    | Yes      |        | Payout status: 2 = Success, 3 = Failure                                               |
| errorCode       | Number | Yes      |        | Error code for failed transaction                                                     |
| errorMessage    | String | Yes      |        | Error message (see table below)                                                       |
| completeTime    | String | Yes      |        | Completion time in local time zone, format: yyyy-MM-dd HH:mm:ss  |
| sign            | String | Yes      |        | Signature                                                                             |



```json title= Success Callback Example

{
  "merchantOrderNo": "OrderNoExample",
  "tradeNo": "TF2501010001PK0000000000000000",
  "amount": "1000.00",
  "serviceAmount": "25.50",
  "status": 2,
  "errorCode": null,
  "errorMessage": null,
  "completeTime": "2025-05-01 00:00:00",
  "sign": "TEEMO_SIGN"
}
```


```json title= Failure Callback Example
{
  "merchantOrderNo": "OrderNoExample",
  "tradeNo": "TF2501010001PK0000000000000000",
  "amount": null,
  "serviceAmount": null,
  "status": 3,
  "errorCode": 9999,
  "errorMessage": "Others",
  "completeTime": "2025-05-01 00:00:00",
  "sign": "TEEMO_SIGN"
}
```

### Error Message Description

| errorCode | errorMessage | Notes |
| --------- | ------------ | ----- |
| 1010 | Unstable network, kindly retry later. | **[Unlimited retries]** The payment provider's server or the network was unstable. You can resubmit the payout. |
| 1012 | Temporary bank service disruption. Please retry in 2 hours. | **[Limited retries – 2-hour wait]** The bank's system is temporarily unavailable or the bank is experiencing connection issues. We recommend waiting 2 hours before the first retry, then retrying once per hour. **Limit retries to 5 in total.** |
| 1013 | Account limit exceeded. Please contact the user to change card or restore limit before retrying. | **[No retries – account disabled for 24 hours]** The recipient account has exceeded its daily or monthly limit. The original account is **disabled for 24 hours**. Do not resubmit the payout to that account during this period. Ask the user to provide a different bank card or wait until the account limit resets before resubmitting. |
| 1014 | Configuration error. Please contact the Operations team for assistance. | **[Unlimited retries]** This error usually occurs when you retry a payout with incorrect settings. Ask the Operations team to verify the configuration before resubmitting the payout. |
| 1016 | Recipient account error. Please contact the user to verify the account details or account type before retrying. | **[Up to 5 retries]** The recipient account details are incorrect, the account type does not match, or the recipient's bank could not credit the account. Verify the recipient account details before resubmitting the payout. Retry once per hour, **up to 5 times**. |
| 1017 | Account number error. Please verify the account details or change to another card (preferably CLABE) and retry. The account is disabled for 24 hours. | **[No retries – account disabled for 24 hours]** The user's account may be restricted, or the account details may not match the user's verified identity. Verify the account details or use a different bank card. A CLABE account is preferred. The original account is **disabled for 24 hours**. Do not resubmit the payout to that account during this period. |
| 9999 | Others | **[Unlimited retries]** The cause of the failure is still unknown. This usually happens when the payment provider reports a new failure reason or returns an empty response. You can resubmit the payout later. |

### Callback Response

| Parameter | Type   | Required | Length | Description                                   |
| --------- | ------ | -------- | ------ | --------------------------------------------- |
| SUCCESS   | String | Yes      |        | Must return `"SUCCESS"`, otherwise will retry |

```text title= Callback Response
SUCCESS
```
