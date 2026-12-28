---
title: Create Payout
description: Merchant requests to create a payout order
---

### Request URL

| method | url                       |
|--------|---------------------------|
| POST   | /api/pay/payout/create/v1 |

### Header Information

| Header Parameter | Description       |
|------------------|-------------------|
| timestamp        | Request timestamp |
| nonce            | Random value      |
| country          | Country code (KH) |
| appCode         | Application ID    |

### Supported Payout Methods (accountType)

| Payout Method    | AccountType |
|------------------|-------------|
| BankTransfer     | 2001        |
| BankTransfer_USD | 2002        |

### Request Parameters

| Field           | Type   | Required | Length | Description                                                                                                                                                                                                               |
|-----------------|--------|----------|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| merchantOrderNo | String | yes      | 32     | Merchant order number                                                                                                                                                                                                     |
| accountType     | Int    | yes      |        | Payout method: 2001-BankTransfer or 2002-BankTransfer_USD                                                                                                                                                                 |
| amount          | String | yes      | 20     | Transaction amount (see [KYC Limits](/en/cambodia/kyc/limits) for transaction limits): when accountType is 2001-BankTransfer, the currency is KHR and only integers are supported; when accountType is 2002-BankTransfer_USD, the currency is USD and up to two decimal places are supported |
| bankCode        | String | yes      | 50     | Bank code                                                                                                                                                                                                                 |
| bankName        | String | yes      | 50     | Bank name                                                                                                                                                                                                                 |
| bankAccount     | String | yes      | 50     | Recipient account information, up to 50 characters                                                                                                                                                                        |
| realName        | String | yes      | 255    | Recipient name                                                                                                                                                                                                            |
| phone           | String | yes      | 50     | Phone number: 8-9 digits without country code;                                                                                                                                                                            |
| email           | String | yes      | 64     | User email address                                                                                                                                                                                                        |
| idCardNumber    | String | yes      | 50     | User's platform identity reference; strictly validated during KYC                                                                                                                                                         |
| idType          | String | no       | 32     | ID type: NONE_KYC 、KYC                                                                                                                                                                                                    |
| callbackUrl     | String | no       | 200    | Payout callback URL; merchant configuration is used when omitted                                                                                                                                                          |
| sign            | String | yes      |        | Signature                                                                                                                                                                                                                 |

```json title="Request Example"
{
  "merchantOrderNo": "OrderNoExample",
  "amount": "10000",
  "bankCode": "0001",
  "bankName": "ABA Bank",
  "accountType": 2002,
  "bankAccount": "BankAccountExample",
  "realName": "TeemoPay",
  "phone": "12345678",
  "email": "TeemoPay@example.com",
  "idCardNumber": "UserReferenceExample",
  "idType": "NONE_KYC",
  "callbackUrl": "https://www.callbackexample.com",
  "sign": "YOUR_SIGN"
}
```

### Response Parameters

| Field           | Type   | Required | Length | Description                                                    |
|-----------------|--------|----------|--------|----------------------------------------------------------------|
| merchantOrderNo | String | yes      | 32     | Merchant order number                                          |
| tradeNo         | String | yes      |        | Platform order number                                          |
| amount          | String | yes      |        | Transaction amount                                             |
| status          | Int    | yes      |        | `0` Init (non-final status. The order creation request has been received and is awaiting risk review and approval)<br>`1` Pending (pending, non-final status. The order has entered the payout processing flow)<br>`3` Failed (final status. Order creation validation or preliminary approval failed. The payout can be re-initiated as needed) |
| errorCode       | number | yes      |        | Order failure status error code                                |
| errorMessage    | String | yes      |        | Order failure error message; see the description below         |
| completeTime    | String | yes      |        | Completion time in local timezone, format: yyyy-MM-dd HH:mm:ss |

```json title="Success Example"
{
  "code": 200,
  "data": {
    "merchantOrderNo": "OrderNoExample",
    "tradeNo": "TF2509080002KH00006005824Example",
    "amount": "10000",
    "status": 1
  },
  "msg": "success",
  "traceId": "b6182161c5124d7bb18a132b3b5eab9e.88.17858360003880005"
}
```

### Gateway Error Codes

| Error Code | Error Message | Solution |
| --- | --- | --- |
| 401 | Header country error | Set the `country` header to `KH` in uppercase. |
| 401 | Header appCode not found | Provide the application code in the `appCode` header. The gateway reads `app_code` if `appCode` is blank. |
| 401 | Header appCode is invalid, Expected length: 16 characters. Example: A2501030001KH001 | Check that the application code starts with `A`, is 16 characters long and contains `KH`. |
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
| 431 | The bank code does not supported. | Check `bankCode` against the list of supported banks. |
| 432 | The account does not exist or is restricted | Check the recipient account. The original account is disabled for 24 hours. Do not resubmit the payout to that account during this period.<br/>You can <span style="color: red;">retry</span> after updating `bankAccount`. |
| 445 | Amount must be an integer | When `accountType` is `2001`, enter a whole number of KHR in `amount`. |
| 455 | The account type error. | Use an `accountType` listed on this page. |
| 462 | This request failed due to blacklist blocking | Contact support to find out why the request was blocked. |
| 473 | Merchant joint verification error:The payout switch is not open | Payouts are disabled. Contact support to enable them.<br/>Retry once the change takes effect. |
| 473 | Merchant joint verification error:The order amount has exceeded the limit | The payout amount is outside the allowed range. Contact support to adjust the per-transaction limits.<br/>Retry once the new limits take effect. |
| 473 | Merchant joint verification error:The merchant has not configured the corresponding payment method fee rate. | The payout method or fee rate has not been configured. Contact support to set it up.<br/>Retry once the configuration takes effect. |
| 473 | Merchant joint verification error:Transactions on the current account are restricted, please try again tomorrow. | This recipient account has reached its daily transaction limit.<br/>You can <span style="color: red;">retry</span> after changing `bankAccount`. To use the same recipient account, wait until the limit resets tomorrow. |
| 475 | The id card type is error | If you provide `idType`, use `KYC` or `NONE_KYC`. |
| 476 | The id card number is error | Use 1–50 letters (A–Z, a–z) or digits in `idCardNumber`. |
| 497 | This user is non‑KYC approved. Transaction amount cannot exceed the non‑KYC limit. | Check that the amount falls within the [transaction limits](/en/cambodia/kyc/limits/) for the payout method and currency. |

```json title="Error Response Example"
{
  "code": 425,
  "data": null,
  "msg": "Insufficient merchant balance",
  "traceId": "747bbf80261844ed85b809212aab0d81.85.17422898158610298"
}
```
