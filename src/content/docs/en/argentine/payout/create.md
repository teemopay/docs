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
| country          | Country code (AR)     |
| appCode         | Application ID        |

### Request Parameters

| Field           | Type   | Required | Length | Description                                                                                                                                                                  |
| --------------- | ------ | -------- | ------ |------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| merchantOrderNo  | String  | yes      | 32     | Merchant Order No.                                                                                                                                                           |
| amount           | String  | yes      | 20     | Disbursement Amount [Currency: ARS (Argentine Peso)]                                                                                                                         |
| bankCode         | String  | no       | 50     | Bank Code [Refer to the bank code in the bank list]                                                                                                                          |
| bankName         | String  | no       | 50     | Bank Name [Refer to the bank name in the bank list]                                                                                                                          |
| accountType      | Integer | yes      |        | Account Type [901= CVU 902 = CBU]                                                                                                                      |
| bankAccount      | String  | yes      | 50     | Beneficiary's Bank Account [CVU or CBU, 22-digit number]                                                                                                                     |
| idCardNumber     | String  | yes      | 50     | Beneficiary's ID Card Number                                                                                                                                                 |
| realName         | String  | yes      | 40     | User's Full Name. No special characters allowed; uppercase is recommended. Length ≥ 2 letters. Strict verification is not required, but it must comply with normal name formatting. |
| idType           | String  | yes      | 50     | ID Type: DNI (Personal ID Card - 8 digits), CUIL (Social Security Number - 11 digits), CUIT (Tax ID Number - 11 digits), PA (Passport - Maximum 15 digits)                        |
| phone            | String  | no       | 10     | Phone Number                                                                                                                                                                 |
| email            | String  | no       | 64     | Email Address                                                                                                                                                                |
| callbackUrl      | String  | no       | 200    | Disbursement Callback URL. If not provided, the merchant's pre-configured URL will be used.                                                                                  |
| sign             | String  | yes      |        | Signature                                                                                                                                                                    |

```json title=请求示例
{
    "merchantOrderNo": "OrderNoExample",
    "amount": "1000",
    "accountType": 901,
    "bankAccount": "1234567890123456789012",
    "realName": "TeemoPay",
    "idCardNumber": "12345678",
    "idType": "DNI",
    "callbackUrl": "https://www.callbackexample.com",
    "sign": "YOUR_SIGN"
}
```

### Response Parameters

| Parameter       | Type   | Required | Length | Description                         |
| --------------- | ------ | -------- | ------ | ----------------------------------- |
| merchantOrderNo | String | yes      | 32     | Merchant order number               |
| tradeNo         | String | yes      |        | Platform order number               |
| status          | Int    | yes      |        | `0` Init (non-final status. The order creation request has been received and is awaiting risk review and approval)<br>`1` Pending (pending, non-final status. The order has entered the payout processing flow)<br>`3` Failed (final status. Order creation validation or preliminary approval failed. The payout can be re-initiated as needed) |
| amount          | String | yes      |        | Transaction amount                  |

```json title=Response Example
{
  "merchantOrderNo": "OrderNoExample",
  "tradeNo": "TF2501010001AR0000000000000000",
  "status": 1,
  "sign": "TEEMO_SIGN"
}
```

### Gateway Error Codes

| Error Code | Error Message | Solution |
| --- | --- | --- |
| 401 | Header country error | Set the `country` header to `AR` in uppercase. |
| 401 | Header appCode not found | Provide the application code in the `appCode` header. The gateway reads `app_code` if `appCode` is blank. |
| 401 | Header appCode is invalid, Expected length: 16 characters. Example: A2501030001AR001 | Check that the application code starts with `A`, is 16 characters long and contains `AR`. |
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
| 455 | The account type error. | Use an `accountType` listed on this page. |
| 462 | This request failed due to blacklist blocking | Contact support to find out why the request was blocked. |
| 473 | Merchant joint verification error:The payout switch is not open | Payouts are disabled. Contact support to enable them.<br/>Retry once the change takes effect. |
| 473 | Merchant joint verification error:The order amount has exceeded the limit | The payout amount is outside the allowed range. Contact support to adjust the per-transaction limits.<br/>Retry once the new limits take effect. |
| 473 | Merchant joint verification error:The merchant has not configured the corresponding payment method fee rate. | The payout method or fee rate has not been configured. Contact support to set it up.<br/>Retry once the configuration takes effect. |
| 473 | Merchant joint verification error:Transactions on the current account are restricted, please try again tomorrow. | This recipient account has reached its daily transaction limit.<br/>You can <span style="color: red;">retry</span> after changing `bankAccount`. To use the same recipient account, wait until the limit resets tomorrow. |
| 479 | The id type is error (Example: DNI, CUIT, CUIL. It is recommended to use CUIT.) | Check `idType`. Supported values include `DNI`, `CUIL` and `CUIT`. |
| 480 | ID card number error (DNI: must be 7–8 digits in length; CUIL: must be 11 digits in length; CUIT: must be 11 digits in length, with the first digit restricted to 2 or 3) | Check the length and first digit of `idCardNumber` for the selected `idType`. |
| 493 | Invalid bank account:  CVU/CBU must be 22 numeric digits | For CVU or CBU accounts, enter exactly 22 digits in `bankAccount`. |

```json title="Error Response Example"
{
    "code": 425,
    "data": null,
    "msg": "Insufficient merchant balance",
    "traceId": "747bbf80261844ed85b809212aab0d81.85.17422898158610298"
}
```
