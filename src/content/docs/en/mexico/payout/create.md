---
title: Create a payout order
description: Create a payout order
---

### Request URL

| method | url                       |
| ------ | ------------------------- |
| POST   | /api/pay/payout/create/v1 |

### Header Information

| Header Parameter | Parameter Description |
| ---------------- |-----------------------|
| timestamp        | Request timestamp     |
| nonce            | Random value          |
| country          | Country code (MX)     |
| appCode         | Application ID        |

### matters need attention

1. There are scenarios where the batch payment orders may fail to be successfully converted. The common reasons are that the account number for receiving payment is correctly formatted but does not exist or the status of the receiving account is abnormal. This situation typically triggers two callbacks within five minutes after the order is created. Such cases will first notify the merchant of the successful status, and then notify the merchant of the refund status. The merchant must handle this logic correctly.
2. When the account type is a debit card, the length of bankAccount must be 16 characters; and the first 6 digits of bankAccount should refer to the BIN list corresponding to the bank codes in the bank list. If the bin list in the bank list is empty, the platform will not verify bankAccount.
3. When the account type is CLABE, the length of bankAccount must be 18 characters; and the first 3 digits of bankAccount must be the same as the last 3 digits of bankCode. If the bank list does not have bankCode, the platform will not verify bankAccount.

### Request Parameters

| Field           | Type   | Required | Length | Description                                                                   |
| --------------- | ------ | -------- | ------ | ----------------------------------------------------------------------------- |
| merchantOrderNo | String | yes      | 32     | Merchant order number                                                         |
| amount          | String | yes      | 20     | Payout amount (in pesos)                                                      |
| bankCode        | String | yes      | 50     | Bank code                                                                     |
| bankName        | String | yes      | 50     | Bank name                                                                     |
| accountType     | Int    | yes      |        | Account type 3-Debit card 40-CLABE                                            |
| bankAccount     | String | yes      | 50     | Recipient account number                                                      |
| realName        | String | yes      | 40     | Customer name                                                                 |
| idCardNumber    | String | yes      | 50     | Recipient ID number                                                           |
| callbackUrl     | String | no       | 200    | Payout callback URL, if not provided, the merchant configuration will be used |
| sign            | String | yes      |        | Signature                                                                     |

```json title=Request Example
{
  "merchantOrderNo": "OrderNoExample",
  "amount": "100",
  "bankCode": "646",
  "bankName": "STP",
  "accountType": 3,
  "bankAccount": "1234567890",
  "realName": "TeemoPay",
  "idCardNumber": "1234567890",
  "callbackUrl": "https://www.callbackexample.com",
  "sign": "TEEMO_SIGN"
}
```

### Return Parameters

| Parameter       | Type   | Required | Length | Description                         |
| --------------- | ------ | -------- | ------ | ----------------------------------- |
| merchantOrderNo | String | yes      | 32     | Merchant order number               |
| tradeNo         | String | yes      |        | Platform order number               |
| status          | Int    | yes      |        | `0` Init (non-final status. The order creation request has been received and is awaiting risk review and approval)<br>`1` Pending (pending, non-final status. The order has entered the payout processing flow)<br>`3` Failed (final status. Order creation validation or preliminary approval failed. The payout can be re-initiated as needed) |
| amount          | String | yes      |        | Transaction amount                  |

```json title=Return Example
{
  "merchantOrderNo": "OrderNoExample",
  "tradeNo": "TF2501010001MX0000000000000000",
  "status": 1,
  "sign": "YOUR_SIGN"
}
```

### Gateway Error Codes

| Error Code | Error Message | Solution |
| --- | --- | --- |
| 401 | Header country error | Set the `country` header to `MX` in uppercase. |
| 401 | Header appCode not found | Provide the application code in the `appCode` header. The gateway reads `app_code` if `appCode` is blank. |
| 401 | Header appCode is invalid, Expected length: 16 characters. Example: A2501030001MX001 | Check that the application code starts with `A`, is 16 characters long and contains `MX`. |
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
| 421 | This payout method is not supported | Set `accountType` to `3` for a debit card or `40` for CLABE. |
| 425 | Insufficient merchant balance | Top up your merchant balance.<br/>You can retry once the available balance covers the payout amount and fees. |
| 426 | merchant order duplicate | This application already has a payout with this merchant order number. |
| 427 | The callback notification address for collection must not be empty. | Provide `callbackUrl` or configure a payout callback URL for this application. |
| 430 | The card number length is incorrect. | For CLABE, enter exactly 18 digits in `bankAccount`. |
| 432 | The account does not exist or is restricted | Check the recipient account. The original account is disabled for 24 hours. Do not resubmit the payout to that account during this period.<br/>You can <span style="color: red;">retry</span> after updating `bankAccount`. |
| 462 | This request failed due to blacklist blocking | Contact support to find out why the request was blocked. |
| 473 | Merchant joint verification error:The payout switch is not open | Payouts are disabled. Contact support to enable them.<br/>Retry once the change takes effect. |
| 473 | Merchant joint verification error:The order amount has exceeded the limit | The payout amount is outside the allowed range. Contact support to adjust the per-transaction limits.<br/>Retry once the new limits take effect. |
| 473 | Merchant joint verification error:The merchant has not configured the corresponding payment method fee rate. | The payout method or fee rate has not been configured. Contact support to set it up.<br/>Retry once the configuration takes effect. |
| 473 | Merchant joint verification error:Transactions on the current account are restricted, please try again tomorrow. | This recipient account has reached its daily transaction limit.<br/>You can <span style="color: red;">retry</span> after changing `bankAccount`. To use the same recipient account, wait until the limit resets tomorrow. |
| 481 | The bank account length is incorrect.（The card number is fixed at 16 digits.） | For a debit card, enter the 16-digit card number in `bankAccount`. |

```json title="Error Response Example"
{
  "code": 425,
  "data": null,
  "msg": "Insufficient merchant balance",
  "traceId": "747bbf80261844ed85b809212aab0d81.85.17422898158610298"
}
```
