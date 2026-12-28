---
title: Create a payout order
description: Create a payout order
---

### Request URL

| method | url                       |
|--------|---------------------------|
| POST   | /api/pay/payout/create/v1 |

### Header Information

| Header Parameter | Parameter Description |
|------------------|-----------------------|
| timestamp        | Request timestamp     |
| nonce            | Random value          |
| country          | Country code (KR)     |
| appCode          | Application ID        |

### Request Parameters

| Field                | Type    | Required | Length | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|----------------------|---------|----------|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| merchantOrderNo      | String  | yes      | 32     | Merchant Order Number                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| amount               | String  | yes      | 20     | Payment Amount (for Disbursement) 【Integer, Unit: KRW (Korean Won)】                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| bankCode             | String  | yes      | 50     | Bank Code 【Refer to the bank code in the bank list】                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| bankName             | String  | yes      | 50     | Bank Name 【Refer to the bank name in the bank list】                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| accountType          | Integer | yes      |        | Account Type </br> 801: BANK_TRANSFER   </br>   802: BANKTRANSFER_KYC </br>   803: WALLET                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| bankAccount          | String  | yes      | 50     | Beneficiary's Bank Account Number                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| realName             | String  | yes      | 40     | User's Real Name. No special characters allowed; uppercase is recommended. Must contain at least 2 letters. Strict verification is not required, but it must conform to normal name format.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| idType               | String  | yes      | 50     | Beneficiary Type: RRN (Individual); CO (Enterprise）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| phone                | String  | yes      | 10-11  | User mobile number, 11 digits starting with 010, or 10 digits starting with 10.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| callbackUrl          | String  | no       | 200    | Disbursement Callback URL. If not provided, the merchant's configured URL will be used.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| userDepositCount     | Integer | no       |        | Total number of the user's historical successful payouts on the merchant side. Non-negative integer, e.g. `0`, `1`, or `5`.<br>1. Counting rules: Count only the user's payout orders that have reached a final successful state on the merchant side. Exclude pending, canceled, failed, refunded, or reversed orders.<br>2. Boundary rules: `0` or omission means the user has no historical successful payouts on the merchant side, or has not completed their first payout.<br>3. Usage: This field is a reference factor for payout risk assessment and routing. The platform also considers its own historical transaction records when making decisions.                                                                                                                                                                                                       |
| userFirstDepositTime | Long    | no       |        | Time of the user's first successful payout on the merchant side. A 13-digit Unix timestamp in milliseconds, using the same format as pay-in `expirationTime`, e.g. `1732929200000`.<br>1. Counting rules: Use the completion/credit time of the user's first successful payout order on the merchant side, rather than the user's registration time or the current payout request time.<br>2. Boundary rules: Omit this field when `userDepositCount` is `0` or there are no historical successful payouts. Supply a valid timestamp no later than the current request time. The platform will disregard this reference value if it is abnormal or inconsistent with the payout count.<br>3. Usage: This field is a reference factor for payout risk assessment and routing. The platform also considers its own historical transaction records when making decisions. |
| sign                 | String  | yes      |        | Signature                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

```json title="Request Example"
{
  "merchantOrderNo": "OrderNoExample",
  "amount": "1000",
  "bankCode": "088",
  "bankName": "Shinhan Bank",
  "accountType": 801,
  "bankAccount": "12345678998765",
  "realName": "TeemoPay",
  "idType": "RRN",
  "callbackUrl": "https://www.callbackexample.com",
  "userDepositCount": 5,
  "userFirstDepositTime": 1732929200000,
  "sign": "YOUR_SIGN"
}
```

### Return Parameters

| Parameter       | Type    | Required | Length | Description                                                                                                                                                                                                                                                                                                                                                              |
|-----------------|---------|----------|--------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| merchantOrderNo | String  | yes      | 32     | Merchant order number                                                                                                                                                                                                                                                                                                                                                    |
| tradeNo         | String  | yes      |        | Platform order number                                                                                                                                                                                                                                                                                                                                                    |
| status          | Integer | yes      |        | `0` Pending Review (equivalent to pending, non-final status. The order creation request has been received and is awaiting risk review and approval)<br>`1` Pending (non-final status. The order has entered the payout processing flow)<br>`3` Failed (final status. Order creation validation or preliminary approval failed. The payout can be re-initiated as needed) |
| amount          | String  | yes      |        | Transaction amount                                                                                                                                                                                                                                                                                                                                                       |

```json title="Success Response Example"
{
  "msg": "success",
  "traceId": "747bbf80261844ed85b809212aab0d81.85.17422898158610298",
  "code": 200,
  "data": {
    "amount": "1000.00",
    "merchantOrderNo": "OrderNoExample",
    "status": 1,
    "tradeNo": "TF2501010001KR0000000000000000"
  }
}
```

### Gateway Error Codes

| Error Code | Error Message | Solution |
| --- | --- | --- |
| 401 | Header country error | Set the `country` header to `KR` in uppercase. |
| 401 | Header appCode not found | Provide the application code in the `appCode` header. The gateway reads `app_code` if `appCode` is blank. |
| 401 | Header appCode is invalid, Expected length: 16 characters. Example: A2501030001KR001 | Check that the application code starts with `A`, is 16 characters long and contains `KR`. |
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
| 455 | The account type error. | Use an `accountType` listed on this page. |
| 462 | This request failed due to blacklist blocking | Contact support to find out why the request was blocked. |
| 473 | Merchant joint verification error:The payout switch is not open | Payouts are disabled. Contact support to enable them.<br/>Retry once the change takes effect. |
| 473 | Merchant joint verification error:The order amount has exceeded the limit | The payout amount is outside the allowed range. Contact support to adjust the per-transaction limits.<br/>Retry once the new limits take effect. |
| 473 | Merchant joint verification error:The merchant has not configured the corresponding payment method fee rate. | The payout method or fee rate has not been configured. Contact support to set it up.<br/>Retry once the configuration takes effect. |
| 473 | Merchant joint verification error:Transactions on the current account are restricted, please try again tomorrow. | This recipient account has reached its daily transaction limit.<br/>You can <span style="color: red;">retry</span> after changing `bankAccount`. To use the same recipient account, wait until the limit resets tomorrow. |
| 475 | The id card type is error | Use `RRN` for individuals and `CO` for businesses in `idType`. |

```json title="Error Response Example"
{
  "code": 425,
  "data": null,
  "msg": "Insufficient merchant balance",
  "traceId": "747bbf80261844ed85b809212aab0d81.85.17422898158610298"
}
```
