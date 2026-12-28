---
title: 创建代付
description: 商户请求创建一个代付订单
---

### 请求地址

| method | url                       |
|--------|---------------------------|
| POST   | /api/pay/payout/create/v1 |

### 头部信息（header）

| header参数  | 入参参数描述 |
|-----------|--------|
| timestamp | 请求时间戳  |
| nonce     | 随机值    |
| country   | MX     |
| appCode  | app编号  |

### 注意事项

1. 代付订单有成功转为失败的场景，普遍原因为收款账号格式正确但不存在或者收款账号状态异常。该场景一般在创建订单的五分钟内完成两次回调。此类情况会先回调商户成功状态，再回调商户退款状态，商户必须正确处理该逻辑。
2. 当账户类型为借记卡时bankAccount长度必须是16位；且bankAccount前6位请参考银行列表中银行编码对应的bin列表。若银行列表bin列表为空，平台将不校验bankAccount。
3. 当账户类型为CLABE时bankAccount长度必须是18位；且bankAccount前3位和bankCode的后3位必须保持一致，若银行列表不存在bankCode，平台将不校验bankAccount。

### 请求参数

| 字段              | 类型     | 必需  | 最大长度 | 描述                                                  |
|-----------------|--------|-----|------|-----------------------------------------------------|
| merchantOrderNo | String | yes | 32   | 商户订单号                                               |
| amount          | String | yes | 20   | 代付金额(比索)                                            |
| bankCode        | String | yes | 50   | 银行编码                                                |
| bankName        | String | yes | 50   | 银行名称                                                |
| accountType     | Int    | yes |      | 账户类型 3:借记卡 40:CLABE                     |
| bankAccount     | String | yes | 50   | 收款账号  【请参考注意事项】                                                 |
| realName        | String | yes | 40   | 用户姓名。不得包含特殊字符，建议使用全大写，长度不少于 2 个字母；无需严格校验，但需符合正常姓名格式。 |
| idCardNumber    | String | yes | 50   | 收款人 ID 号码                                           |
| callbackUrl     | String | no  | 200  | 代付回调地址，若不传, 则以商户配置为准                                |
| sign            | String | yes |      | 签名                                                  |

```json title=请求示例
{
  "bankAccount": "123456789987654321",
  "realName": "TeemoPay",
  "bankCode": "40002",
  "amount": "1000.00",
  "phone": "3000000000",
  "accountType": 40,
  "idCardNumber": "GAPG00000000000000",
  "sign": "YOUR_SIGN",
  "bankName": "BANAMEX",
  "callbackUrl": "https://www.callbackexample.com",
  "merchantOrderNo": "OrderNoExample"
}
```

### 返回参数

| 参数              | 类型     | 必需  | 长度 | 描述                      |
|-----------------|--------|-----|----|-------------------------|
| merchantOrderNo | String | yes | 32 | 商户订单号                   |
| tradeNo         | String | yes |    | 平台订单号                   |
| status          | Int    | yes |    | `0` 受理中（等同于pending，非终态。创建订单请求已接收，进入风控审批等待审核）<br>`1` 支付中（pending，非终态。订单已进入出款链路处理）<br>`3` 失败（failed，终态。订单创建校验 / 前置审批失败，可按需重新发起代付） |
| amount          | String | yes |    | 交易金额                    |

```json title=成功示例
{
  "msg": "success",
  "traceId": "747bbf80261844ed85b809212aab0d81.85.17422898158610298",
  "code": 200,
  "data": {
    "amount": "1000.00",
    "merchantOrderNo": "OrderNoExample",
    "status": 1,
    "tradeNo": "TF2501010001MX0000000000000000"
  }
}
```

### 网关异常错误码

| 异常码 | 异常信息 | 处理方案 |
| --- | --- | --- |
| 401 | Header country error | 请将请求头 `country` 设为大写的 `MX`。 |
| 401 | Header appCode not found | 请在请求头中填写应用编号。网关优先读取 `appCode`，为空时读取 `app_code`。 |
| 401 | Header appCode is invalid, Expected length: 16 characters. Example: A2501030001MX001 | 请核对应用编号。长度须为 16 个字符，以 `A` 开头并包含国家代码 `MX`。 |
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
| 421 | This payout method is not supported | `accountType` 仅支持 `3`（借记卡）和 `40`（CLABE）。 |
| 425 | Insufficient merchant balance | 请补足商户可用余额。<br/>余额足以支付代付金额和手续费后，可以重试。 |
| 426 | merchant order duplicate | 该应用下已存在相同的商户订单号。 |
| 427 | The callback notification address for collection must not be empty. | 请填写 `callbackUrl`，或为当前应用配置代付回调地址。 |
| 430 | The card number length is incorrect. | CLABE 的 `bankAccount` 必须为 18 位数字。 |
| 432 | The account does not exist or is restricted | 请核对收款账户。原收款账户禁用 24 小时，期间不可向该账户重新提交代付。<br/>修改 `bankAccount` 后可以<span style="color: red;">重试</span>。 |
| 462 | This request failed due to blacklist blocking | 请联系我们核实黑名单拦截原因。 |
| 473 | Merchant joint verification error:The payout switch is not open | 代付功能未开启，请联系我们开通。<br/>配置生效后再重试。 |
| 473 | Merchant joint verification error:The order amount has exceeded the limit | 订单金额超出单笔代付限额，请联系我们调整限额。<br/>新限额生效后再重试。 |
| 473 | Merchant joint verification error:The merchant has not configured the corresponding payment method fee rate. | 当前代付方式或费率未配置，请联系我们完成配置。<br/>配置生效后再重试。 |
| 473 | Merchant joint verification error:Transactions on the current account are restricted, please try again tomorrow. | 该收款账户已达当日交易笔数上限<br/>修改 `bankAccount` 后可以<span style="color: red;">重试</span>。如需使用原收款账户，请等到次日限额重置后再提交。 |
| 481 | The bank account length is incorrect.（The card number is fixed at 16 digits.） | 借记卡的 `bankAccount` 必须为 16 位卡号。 |

```json title=返回示例
{
  "code": 425,
  "data": null,
  "msg": "Insufficient merchant balance",
  "traceId": "747bbf80261844ed85b809212aab0d81.85.17422898158610298"
}
```
