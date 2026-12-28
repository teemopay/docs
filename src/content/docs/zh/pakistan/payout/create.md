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
| country   | PK     |
| appCode  | app编号  |

### 请求参数

| 字段              | 类型     | 必需  | 最大长度 | 描述                                                                                                               |
|-----------------|--------|-----|------|------------------------------------------------------------------------------------------------------------------|
| merchantOrderNo | String | yes | 32   | 商户订单号                                                                                                            |
| amount          | String | yes | 20   | 代付金额 巴基斯坦卢比 需传整数                                                                                                 |
| accountType     | Int    | yes |      | 账户类型 </br> 301(BANK) 、</br> 303（EASYPAISA）、</br> 304（JAZZCASH）                     |
| bankCode        | String | yes | 50   | 银行编码 </br> 账户类型(accountType)301取银行列表bankCode、</br> 303固定传EASYPAISA、</br> 304固定传JAZZCASH |
| bankName        | String | yes | 50   | 银行名称 与银行编码字段相同                                                                                                   |
| bankAccount     | String | yes | 50   | 银行/钱包账户                                                                                                          |
| realName        | String | yes | 255  | 客户姓名                                                                                                             |
| idCardNumber    | String | yes | 13   | 证件号   13位数字                                                                                                      |
| idType          | Stirng | yes | 32   | 固定传CERT                                                                                                          |
| phone           | Stirng | yes | 10   | 用户电话  10位数字                                                                                                      |
| email           | Stirng | no  | 64   | 用户邮箱                                                                                                             |
| userIBAN        | Stirng | no  | 64   | 国际银行账号                                                                                                           |
| callbackUrl     | String | no  | 200  | 代付回调地址，（若不传递，取商户后台配置的回调地址）                                                                                       |
| sign            | String | yes |      | 签名                                                                                                               |

```json title=请求示例
{
  "merchantOrderNo": "OrderNoExample",
  "amount": "1000",
  "bankCode": "EASYPAISA",
  "bankName": "EASYPAISA",
  "accountType": "303",
  "bankAccount": "3000000000",
  "realName": "TeemoPay",
  "idCardNumber": "3000000000000",
  "idType": "CERT",
  "phone": "3000000000",
  "callbackUrl": "https://www.callbackexample.com",
  "sign": "YOUR_SIGN"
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
    "amount": "1000",
    "merchantOrderNo": "OrderNoExample",
    "status": 1,
    "tradeNo": "TF2501010001PK0000000000000000"
  }
}
```

### 网关异常错误码

| 异常码 | 异常信息 | 处理方案 |
| --- | --- | --- |
| 401 | Header country error | 请将请求头 `country` 设为大写的 `PK`。 |
| 401 | Header appCode not found | 请在请求头中填写应用编号。网关优先读取 `appCode`，为空时读取 `app_code`。 |
| 401 | Header appCode is invalid, Expected length: 16 characters. Example: A2501030001PK001 | 请核对应用编号。长度须为 16 个字符，以 `A` 开头并包含国家代码 `PK`。 |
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
| 432 | The account does not exist or is restricted | 请核对收款账户。原收款账户禁用 24 小时，期间不可向该账户重新提交代付。<br/>修改 `bankAccount` 后可以<span style="color: red;">重试</span>。 |
| 455 | The account type error. | 请使用本页列出的 `accountType`。 |
| 462 | This request failed due to blacklist blocking | 请联系我们核实黑名单拦截原因。 |
| 469 | The wallet code is not support | 请核对电子钱包的 `bankCode`，支持 `EASYPAISA` 和 `JAZZCASH`。 |
| 470 | The bank name is not support | 钱包代付的 `bankName` 必须与 `bankCode` 完全一致。 |
| 471 | The ID type is not support | 钱包代付的 `idType` 必须为 `CERT`。 |
| 473 | Merchant joint verification error:The payout switch is not open | 代付功能未开启，请联系我们开通。<br/>配置生效后再重试。 |
| 473 | Merchant joint verification error:The order amount has exceeded the limit | 订单金额超出单笔代付限额，请联系我们调整限额。<br/>新限额生效后再重试。 |
| 473 | Merchant joint verification error:The merchant has not configured the corresponding payment method fee rate. | 当前代付方式或费率未配置，请联系我们完成配置。<br/>配置生效后再重试。 |
| 473 | Merchant joint verification error:Transactions on the current account are restricted, please try again tomorrow. | 该收款账户已达当日交易笔数上限<br/>修改 `bankAccount` 后可以<span style="color: red;">重试</span>。如需使用原收款账户，请等到次日限额重置后再提交。 |
| 483 | The bankCode does not meet the requirements. | 请核对 `bankCode`。账户类型 `303` 填 `EASYPAISA`，`304` 填 `JAZZCASH`。 |

```json title=返回示例
{
  "code": 425,
  "data": null,
  "msg": "Insufficient merchant balance",
  "traceId": "747bbf80261844ed85b809212aab0d81.85.17422898158610298"
}
```
