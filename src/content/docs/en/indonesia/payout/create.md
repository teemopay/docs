---
title: Create a payout order
description: Create a payout order
---

### Request URL

| Method | URL                         |
| ------ | --------------------------- |
| POST   | `/api/pay/payout/create/v1` |


### Headers

| Header Parameter | Description       |
| --------------- | ----------------- |
| timestamp       | Request timestamp |
| nonce           | Random string     |
| country         | Country ID        |
| appCode        | Application code  |



### Request Parameters


| Field           | Type   | Required | Length | Description                                                                  |
| --------------- | ------ | -------- | ------ | ---------------------------------------------------------------------------- |
| merchantOrderNo | String | yes      | 32     | Merchant order number                                                        |
| amount          | String | yes      | 20     | Payout amount (in IDR), integer only                                         |
| bankCode        | String | yes      | 50     | Bank code                                                                    |
| bankName        | String | yes      | 50     | Bank name                                                                    |
| accountType     | Int    | yes      |        | 501: BankTransfer                                                            |
| bankAccount     | String | yes      | 255    | Beneficiary account number                                                   |
| realName        | String | yes      | 255    | Account holder's name                                                        |
| phone           | String | yes      | 10-13  | Phone number starting with "08", 10 to 13 digits                             |
| email           | String | yes      | 64     | User email address                                                           |
| callbackUrl     | String | no       | 200    | Callback URL for payout result; if not provided, defaults to merchant config |
| sign            | String | yes      |        | Signature                                                                    |



```json
{
  "merchantOrderNo": "OrderNoExample",
  "realName": "TeemoPay",
  "bankCode": "1",
  "bankName": "BANK",
  "accountType": 101,
  "bankAccount": "1234567890123456",
  "amount": "100000",
  "callbackUrl": "https://www.callbackexample.com",
  "sign": "YOUR_SIGN",
  "idType": "DNI",
  "phone": "081234567890",
  "idCardNumber": "12345678"
}
```

### Response Parameters


| Field           | Type   | Required | Length | Description                                           |
| --------------- | ------ | -------- | ------ | ----------------------------------------------------- |
| merchantOrderNo | String | yes      | 32     | Merchant order number                                 |
| tradeNo         | String | yes      |        | Platform order number                                 |
| status          | Int    | yes      |        | `0` Init (non-final status. The order creation request has been received and is awaiting risk review and approval)<br>`1` Pending (pending, non-final status. The order has entered the payout processing flow)<br>`3` Failed (final status. Order creation validation or preliminary approval failed. The payout can be re-initiated as needed) |
| amount          | String | yes      |        | Transaction amount                                    |


```json
{
  "code": 200,
  "data": {
    "merchantOrderNo": "OrderNoExample",
    "tradeNo": "TF2501010001ID0000000000000000",
    "amount": "100",
    "status": 1
  },
  "msg": "success",
  "success": true
}
```

### Gateway Error Codes

| Error Code | Error Message | Solution |
| --- | --- | --- |
| 401 | Header country error | Set the `country` header to `ID` in uppercase. |
| 401 | Header appCode not found | Provide the application code in the `appCode` header. The gateway reads `app_code` if `appCode` is blank. |
| 401 | Header appCode is invalid, Expected length: 16 characters. Example: A2501030001ID001 | Check that the application code starts with `A`, is 16 characters long and contains `ID`. |
| 401 | Header timestamp not found | Check for a missing or nonnumeric `timestamp` header. Use the current Unix timestamp in milliseconds. |
| 401 | Header nonce not found | Supply a random `nonce` in the request headers and use the same value when signing. |
| 401 | Nonce verify fail | Check whether this application has used the same `nonce` in the past 5 minutes. Use a fresh value for each request. |
| 401 | app not set merchant public key | Check the application code and confirm that the merchant public key is configured for that application. |
| 401 | sign verification failed | Check the signed parameters, the `nonce` header and the application’s keys against the [signing rules](/en/guides/authentication/). |
| 413 | json parse error | Check that the request body is a valid JSON object. |
| 414 | sign is required | Include a nonempty `sign` field in the JSON request body. |
| 415 | body empty | Include the payout parameters in the request body. |
| 416 | gateway maintaining | The payment gateway is under maintenance for this region. Check the platform’s service notices. |

### Common Business Errors

| Error Code | Error Message | Solution |
| --- | --- | --- |
| 412 | Business Error. Please contact the team for assistance. | A business error occurred. Please contact us.<br/>We recommend retrying the request. |
| 414 | Request parameter validation failed | Check `msg` in the response for details. Provide any missing required parameters or correct the invalid values. |
| 417 | Merchant account not found | Check the application code and ask support to verify the associated merchant account. |
| 425 | Insufficient merchant balance | Top up your merchant balance.<br/>You can retry once the available balance covers the payout amount and fees. |
| 426 | merchant order duplicate | This application already has a payout with this merchant order number. |
| 427 | The callback notification address for collection must not be empty. | Provide `callbackUrl` or configure a payout callback URL for this application. |
| 432 | The account does not exist or is restricted | Check the recipient account. The original account is disabled for 24 hours. Do not resubmit the payout to that account during this period.<br/>You can <span style="color: red;">retry</span> after updating `bankAccount`. |
| 462 | This request failed due to blacklist blocking | Contact support to find out why the request was blocked. |
| 473 | Merchant joint verification error:The payout switch is not open | Payouts are disabled. Contact support to enable them.<br/>Retry once the change takes effect. |
| 473 | Merchant joint verification error:The order amount has exceeded the limit | The payout amount is outside the allowed range. Contact support to adjust the per-transaction limits.<br/>Retry once the new limits take effect. |
| 473 | Merchant joint verification error:The merchant has not configured the corresponding payment method fee rate. | The payout method or fee rate has not been configured. Contact support to set it up.<br/>Retry once the configuration takes effect. |
| 473 | Merchant joint verification error:Transactions on the current account are restricted, please try again tomorrow. | This recipient account has reached its daily transaction limit.<br/>You can <span style="color: red;">retry</span> after changing `bankAccount`. To use the same recipient account, wait until the limit resets tomorrow. |

```json title="Error Response Example"
{
    "code": 425,
    "data": null,
    "msg": "Insufficient merchant balance",
    "traceId": "747bbf80261844ed85b809212aab0d81.85.17422898158610298"
}
```
