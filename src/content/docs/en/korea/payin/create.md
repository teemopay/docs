---
title: Create Payin Order
description: Create a payin order
---

### Request URL

| method | url                        |
|--------|----------------------------|
| POST   | /api/pay/payment/create/v1 |

### Headers

| Header Parameter | Description       |
|------------------|-------------------|
| timestamp        | Request timestamp |
| nonce            | Random string     |
| country          | KR                |
| appCode          | Application ID    |

### Supported Payment Types (paymentType)

| Payment Method Name | `paymentType` (request parameter) |
|---------------------|-----------------------------------|
| VA                  | 801                               |
| NIZZPAY             | 805                               |

[//]: # (| KYC VA dynamic      | 802                               |)

[//]: # (| KAKAOPAY            | 803                               |)

[//]: # (| TOSSPAY             | 804                               |)

### Request Parameters

| Field                | Type    | Required | Maximum Length | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|----------------------|---------|----------|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| merchantOrderNo      | String  | yes      | 32             | Merchant Order Number                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| paymentType          | Integer | yes      |                | Payment Method 【801: VA  805: NIZZPAY】                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| realName             | String  | yes      | 64             | User's Real Name 【Letters or Korean characters shall not exceed 20 characters】                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| idCardNumber         | String  | yes      | 64             | User ID. The ID by which a user registers an account on the platform.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ipAddress            | String  | no       | 64             | Payer's client IP address.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| merchantName         | String  | yes      | 64             | Payee name.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| email                | String  | no       | 50             | User email in a valid email format.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| amount               | String  | yes      | 20             | Collection Amount 【Integer, Unit: KRW (Korean Won)】   </br>  <span style="color: red;"> Recommend multiples of 10,000; non-multiples of 10,000 will be blocked or the payment will fail.</span>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| bankCode             | String  | no       | 20             | Bank code identifying the financial institution receiving the transfer or performing authentication. Provide the 3-digit standard code defined by the Korea Financial Telecommunications and Clearings Institute (KFTC), e.g. 004 for Kookmin Bank or 088 for Shinhan Bank.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| bankAccount          | String  | no       | 20             | Account holder's account number, used for real-name authentication (KYC).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| accountHolderNumber  | String  | yes      | 20             | Account Holder Identifier (accountHolderNum): Used to identify and verify the real-name authentication information.Filling Specifications: 1. Individual Users: Provide the first 6 digits of the Resident Identity Number (ResidentID), in the YYMMDD date-of-birth format (e.g.: 950101).   2. Corporate Users: Provide the 10-digit Business Registration Number.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| walletId             | String  | no       | 64             | Wallet ID.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| expirationTime       | Long    | no       |                | Expiration Time 【Maximum 2 hours; defaults to 2 hours if left blank; in millisecond timestamp, e.g.: 1735660800000】                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| phone                | String  | yes      | 11             | User mobile number, exactly 11 digits and starting with 010.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| callbackUrl          | String  | no       | 200            | Collection Callback URL 【If not provided, the callback URL configured in the merchant backend will be used】                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| userDepositCount     | Integer | no       |                | Total number of the user's historical successful deposits on the merchant side. Non-negative integer, e.g. `0`, `1`, or `5`.<br>1. Counting rules: Count only the user's deposit/top-up orders that have reached a final successful state on the merchant side. Exclude pending, canceled, failed, refunded, or reversed orders.<br>2. Boundary rules: `0` or omission means the user has no historical successful deposits on the merchant side, or has not completed their first deposit.<br>3. Usage: This field is a reference factor for pay-in risk assessment and routing. The platform also considers its own historical transaction records when making decisions.                                                                                                                                                                                                |
| userFirstDepositTime | Long    | no       |                | Time of the user's first successful deposit on the merchant side. A 13-digit Unix timestamp in milliseconds, using the same format as pay-in `expirationTime`, e.g. `1732929200000`.<br>1. Counting rules: Use the completion/credit time of the user's first successful deposit order on the merchant side, rather than the user's registration time or the current pay-in request time.<br>2. Boundary rules: Omit this field when `userDepositCount` is `0` or there are no historical successful deposits. Supply a valid timestamp no later than the current request time. The platform will disregard this reference value if it is abnormal or inconsistent with the deposit count.<br>3. Usage: This field is a reference factor for pay-in risk assessment and routing. The platform also considers its own historical transaction records when making decisions. |
| sign                 | String  | yes      |                | Signature                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

[//]: # (| ipAddress | String | no | 64 | Payer's real client IP address. Required for paymentType 803 or 804; do not use a server proxy IP. Each IP is limited to 10 transaction attempts and 3 successful transactions per day. Requests exceeding these limits are rejected; handle the rejection and inform the user. |)

[//]: # (| realName | String | yes | 64 | User's name, using no more than 20 Latin letters or Korean characters. For paymentType 802, the system pre-fills the payee name on the KYC authentication page. |)

[//]: # (| email | String | no | 50 | User email in a valid format. Required for paymentType 803 &#40;KAKAOPAY&#41;. |)

[//]: # (| bankCode | String | no | 20 | Bank Code: This represents the identification of the financial institution that will receive the transfer or perform the authentication. It needs to transmit a 3-digit standard code defined by the Korea Financial Settlement Institute &#40;KFTC&#41; &#40;for example: Kookmin Bank 004, Shinhan Bank 088&#41;. When the payment method is set to 802, the system will trigger specific KYC logic, allowing for the optional input of bankCode. If no identification code is transmitted under this code, the user will need to manually complete the identity information within the H5/App authentication page after the redirection. [Reference for value transmission: kyc bank list] |)

[//]: # (| walletId | String | no | 64 | Wallet ID. Required for paymentType 805. |)

```json title="Regular VA Request Example"
{
  "realName": "TeemoPay",
  "merchantName": "MerchantNameExample",
  "amount": "1000",
  "phone": "01012345678",
  "callbackUrl": "https://www.callbackexample.com",
  "merchantOrderNo": "OrderNoExample",
  "email": "TeemoPay@example.com",
  "paymentType": 801,
  "userDepositCount": 5,
  "userFirstDepositTime": 1732929200000,
  "sign": "YOUR_SIGN"
}
```

```json title="KYC Request Example"
{
  "code": 200,
  "data": {
    "merchantOrderNo": "OrderNoExample",
    "amount": "1000.00",
    "tradeNo": "TS2501010001KR0000000000000000",
    "paymentInfo": "https://test-kr-payin.teemopay.com/TS2509080002KR0000465606537906",
    "paymentType": 802,
    "status": 0,
    "errorMsg": null
  },
  "msg": "success",
  "traceId": "8f63469806b94d79b8cff936faa5e6f5.90.17689640170370051"
}
```

### Response Parameters

| Field           | Type       | Required | Length | Description                                                                                                                                                               |
|-----------------|------------|----------|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| merchantOrderNo | String     | yes      | 32     | Merchant order number                                                                                                                                                     |
| tradeNo         | String     | yes      | 32     | Platform order number                                                                                                                                                     |
| amount          | String     | yes      | 32     | Transaction amount                                                                                                                                                        |
| paymentType     | Int        | yes      | 10     | Payment Method 【801: VA, 805: NIZZPAY】                                                                                                                                    |
| paymentInfo     | String     | yes      | 32     | Main payment information: the actual information used for payment.                                                                                                        |
| additionalInfo  | JSONObject | no       |        | Additional information for auxiliary payment details.                                                                                                                     |
| status          | Int        | yes      |        | Order Status 【1: Payment in Progress; 3: Payment Failed; 0: Pending (returned when creating a KYC VA, indicating that the user has not yet completed KYC authentication)】 |
| errorMsg        | String     | no       |        | Error message returned when payment fails.                                                                                                                                |

### Response Examples

```json title="Response Example"
{
  "msg": "success",
  "traceId": "747bbf80261844ed85b809212aab0d81.85.17422898158610299",
  "code": 200,
  "data": {
    "amount": "1000.00",
    "tradeNo": "TS2501010001KR0000000000000000",
    "additionalInfo": {
      "bankCode": "IBK",
      "bankName": "기업은행",
      "expiredTime": 1761022567000,
      "paymentLink": "https://test-kr-payin.teemopay.com/TS2405220001KR0000430564883184"
    },
    "merchantOrderNo": "OrderNoExample",
    "paymentInfo": "29900000000000",
    "paymentType": 801,
    "status": 1
  }
}
```

[//]: # (### KYC Response Example)

[//]: # ()

[//]: # (```json title="KYC Response Example")

[//]: # ({)

[//]: # (  "code": 200,)

[//]: # (  "data": {)

[//]: # (    "merchantOrderNo": "OrderNoExample",)

[//]: # (    "amount": "1000.00",)

[//]: # (    "tradeNo": "TS2501010001KR0000000000000000",)

[//]: # (    "paymentInfo": "https://test-kr-payin.teemopay.com/TS2509080002KR0000465606537906",)

[//]: # (    "paymentType": 802,)

[//]: # (    "status": 0,)

[//]: # (    "errorMsg": null)

[//]: # (  },)

[//]: # (  "msg": "success",)

[//]: # (  "traceId": "8f63469806b94d79b8cff936faa5e6f5.90.17689640170370051")

[//]: # (})

[//]: # (```)

### Validation Error Codes

| Error Code | Error Message                                                       | Handling                                                                                                           |
|------------|---------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| 412        | Please try again later                                              | Please try again later.                                                                                            |
| 414        | *                                                                   | Update the relevant parameter.                                                                                     |
| 423        | This payment method is not supported                                | The payment method is not supported. Check the documentation; if the method is listed, contact us to configure it. |
| 426        | merchant order duplicate                                            | Use a different merchant order number.                                                                             |
| 427        | The callback notification address for collection must not be empty. | Configure a payin callback URL.                                                                                    |
| 466        | Payment method fee rate not configured.                             | The merchant payin fee rate is not configured correctly. Please contact us.                                        |
| 473        | Merchant joint verification error: *                                | The merchant configuration is invalid. Please contact us.                                                          |
| 500        | Business Error                                                      | Please contact us.                                                                                                 |

```json title="Validation Error Response Example"
{
  "code": 426,
  "data": null,
  "msg": "merchant order duplicate",
  "traceId": "f2b58c9c394d4b1595dd4e448ac741bc.2256.17645844263770017"
}
```

### Channel Error Messages

| errorMsg                                                             | Description                      |
|----------------------------------------------------------------------|----------------------------------|
| Transaction amount exceeds limit, kindly retry within allowed range. | Request amount exceeds the limit |
| Channel request error, technicians will fix ASAP.                    | Channel under maintenance        |
| Unstable network, kindly retry later.                                | Channel network instability      |
| Parameter validation error, kindly verify and retry.                 | Invalid parameters submitted     |

```json title="Channel Error Response Example"
{
  "code": 200,
  "data": {
    "merchantOrderNo": "OrderNoExample",
    "amount": null,
    "tradeNo": "TS2501010001KR0000000000000000",
    "paymentType": 801,
    "paymentInfo": null,
    "additionalInfo": null,
    "status": 3,
    "errorMsg": "Transaction amount exceeds limit, kindly retry within allowed range."
  },
  "msg": "success",
  "traceId": "f2b58c9c394d4b1595dd4e448ac741bc.1248.17645838103706945"
}
```
