---
title: 创建代付
description: 商户请求创建一个代付订单
---

### 请求地址

| method | url                       |
| ------ | ------------------------- |
| POST   | /api/pay/payout/create/v1 |

### 头部信息（header）

| header 参数 | 入参参数描述 |
|---|---|
| timestamp | 请求时间戳 |
| nonce | 随机值 |
| country | VN |
| appCode | app 编号 |

## 支持账户类型列表（accountType）

| AccountType | 账户类型名称 |
|---:|---|
| 2101 | BANK |
| 2102 | Wallet |

### 请求参数

| 字段 | 类型 | 必需 | 长度 | 描述 |
|---|---|---|---:|---|
| merchantOrderNo | String | yes | 32 | 商户订单号 |
| accountType | Int | yes | | 账户类型，详见[账户类型列表](#支持账户类型列表accounttype) |
| amount | String | yes | 20 | 代付金额；(越南盾)VND,支持整数 |
| bankCode | String | yes | 50 | 银行编码；参考[银行列表](/zh/vietnam/payout/bank) |
| bankName | String | yes | 50 | 银行名称；参考[银行列表](/zh/vietnam/payout/bank) |
| bankAccount | String | yes | 32 | 收款账号：传输用户真实收款账号信息 |
| realName | String | yes | 255 | 用户姓名：传用户的真实姓与名 |
| idCardNumber | String | yes | 32 | 证件号码 |
| idType | Stirng | yes | 32 | 证件类型：BRBANK |
| sign | String | yes | | 签名 |
| email | String | yes | 50 | 收款人邮箱，传用户的真实邮箱 |
| phone | String | yes | 50 | 电话号码：以0开头的10位数字 |
| callbackUrl | String | no | 200 | 回调地址 |

```json title=请求示例
{
  "merchantOrderNo": "PayoutOrderExample",
  "accountType": 2101,
  "amount": "30000",
  "bankCode": "1001",
  "bankName": "ABBANK",
  "bankAccount": "0123456789",
  "realName": "Nguyen Van A",
  "idCardNumber": "001234567890",
  "idType": "BRBANK",
  "sign": "YOUR_SIGN",
  "email": "user@example.com",
  "phone": "0900000000",
  "callbackUrl": "https://www.callbackexample.com"
}
```

### 返回参数

| 参数 | 类型 | 必需 | 长度 | 描述 |
|---|---|---|---|---|
| merchantOrderNo | String | yes | 32 | 商户订单号 |
| tradeNo | String | yes | | 平台订单号 |
| amount | String | yes | | 交易金额 |
| status | Int | yes | | `0` 受理中（等同于pending，非终态。创建订单请求已接收，进入风控审批等待审核）<br>`1` 支付中（pending，非终态。订单已进入出款链路处理）<br>`3` 失败（failed，终态。订单创建校验 / 前置审批失败，可按需重新发起代付） |
| errorCode | number | yes | | 订单失败状态错误码 |
| errorMessage | String | yes | | 订单失败错误信息，详见下方说明 |

```json title=返回示例
{
  "code": 200,
  "data": {
    "merchantOrderNo": "PayoutOrderExample",
    "tradeNo": "TF2501010001VN0000000000000000",
    "amount": "30000",
    "status": 1,
    "errorCode": null,
    "errorMessage": null
  },
  "msg": "success"
}
```

### 网关异常错误码

| 异常码 | 异常信息 | 处理方案 |
| --- | --- | --- |
| 401 | Header country error | 请将请求头 `country` 设为大写的 `VN`。 |
| 401 | Header appCode not found | 请在请求头中填写应用编号。网关优先读取 `appCode`，为空时读取 `app_code`。 |
| 401 | Header appCode is invalid, Expected length: 16 characters. Example: A2501030001VN001 | 请核对应用编号。长度须为 16 个字符，以 `A` 开头并包含国家代码 `VN`。 |
| 401 | Header timestamp not found | 请检查请求头 `timestamp` 是否为空或无法解析为数字，填写当前的毫秒时间戳。 |
| 401 | Header nonce not found | 请在请求头中填写随机字符串 `nonce`，签名时使用相同的值。 |
| 401 | Nonce verify fail | 请检查该应用在 5 分钟内是否重复使用了同一个 `nonce`。每次请求应使用新的随机值。 |
| 401 | app not set merchant public key | 请核对应用编号，并确认该应用已配置商户公钥。 |
| 401 | sign verification failed | 请按[签名规则](/zh/guides/authentication/)核对参与签名的请求参数、请求头 `nonce` 和应用对应的密钥。 |
| 413 | json parse error | 请检查请求体是否为格式正确的 JSON 对象。 |
| 414 | sign is required | 请在 JSON 请求体的 `sign` 字段中填写签名，不能为空。 |
| 415 | body empty | 请求体为空，请在请求体中提交代付参数。 |
| 416 | gateway maintaining | 当前地区的支付网关正在维护，请关注平台通知。 |

### 通用业务异常

| 异常码 | 异常信息 | 处理方案 |
| --- | --- | --- |
| 412 | Business Error. Please contact the team for assistance. | 业务异常，请联系我们。<br/>建议重试。 |
| 414 | 请求参数校验失败 | 请查看响应中的 `msg`，按提示补齐必填参数或修正参数值。 |
| 417 | Merchant account not found | 请核对应用编号，并联系平台确认关联的商户账户。 |
| 425 | Insufficient merchant balance | 请补足商户可用余额。<br/>余额足以支付代付金额和手续费后，可以重试。 |
| 426 | merchant order duplicate | 该应用下已存在相同的商户订单号。 |
| 427 | The callback notification address for collection must not be empty. | 请填写 `callbackUrl`，或为当前应用配置代付回调地址。 |
| 431 | The bank code does not supported. | 银行转账请核对[银行编码](/zh/vietnam/payout/bank/)。钱包代付请核对所选钱包的 `bankCode`。 |
| 432 | The account does not exist or is restricted | 请核对收款账户。原收款账户禁用 24 小时，期间不可向该账户重新提交代付。<br/>修改 `bankAccount` 后可以<span style="color: red;">重试</span>。 |
| 438 | phone number must start with 0 | `phone` 必须为以 `0` 开头的 10 位手机号。 |
| 455 | The account type error. | 请核对 `accountType`。银行转账为 `2101`，电子钱包为 `2102`。 |
| 462 | This request failed due to blacklist blocking | 请联系我们核实黑名单拦截原因。 |
| 473 | Merchant joint verification error:The payout switch is not open | 代付功能未开启，请联系我们开通。<br/>配置生效后再重试。 |
| 473 | Merchant joint verification error:The order amount has exceeded the limit | 订单金额超出单笔代付限额，请联系我们调整限额。<br/>新限额生效后再重试。 |
| 473 | Merchant joint verification error:The merchant has not configured the corresponding payment method fee rate. | 当前代付方式或费率未配置，请联系我们完成配置。<br/>配置生效后再重试。 |
| 473 | Merchant joint verification error:Transactions on the current account are restricted, please try again tomorrow. | 该收款账户已达当日交易笔数上限<br/>修改 `bankAccount` 后可以<span style="color: red;">重试</span>。如需使用原收款账户，请等到次日限额重置后再提交。 |
| 475 | The id card type is error | 请按越南代付[请求参数](#请求参数)核对 `idType` 的取值和大小写。 |
| 476 | The id card number is error | 请确认 `idCardNumber` 由 1 至 32 位英文字母或数字组成。 |

```json title=返回示例
{
  "code": 425,
  "data": null,
  "msg": "Insufficient merchant balance",
  "traceId": "747bbf80261844ed85b809212aab0d81.85.17422898158610298"
}
```
