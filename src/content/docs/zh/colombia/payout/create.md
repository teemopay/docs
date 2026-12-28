---
title: 创建代付
description: 商户请求创建一个代付订单
---

### 请求地址

| method | url                       |
| ------ | ------------------------- |
| POST   | /api/pay/payout/create/v1 |

### 头部信息（header）

| header参数                  | 入参参数描述 |
|---------------------------|-------|
| timestamp                 | 请求时间戳 |
| nonce                     | 随机值   |
| country                   | CO    |
| appCode                  | app编号 |

### 请求参数

| 字段            | 类型   | 必需  | 长度  | 描述                                                                               |
| --------------- | ------ |-----|-----|----------------------------------------------------------------------------------|
| merchantOrderNo | String | yes | 32  | 商户订单号                                                                            |
| amount          | String | yes | 20  | 代付金额(比索)     仅支持整数                                                               |
| bankCode        | String | yes | 50  | 银行编码                                                                             |
| bankName        | String | yes | 50  | 银行名称                                                                             |
| accountType     | Int    | yes |     | 账户类型 201-AHORRO(储蓄) 202-CORRIENTE(活期)  203-PHONE(手机号码) 204 - BREB 详情请看银行列表中的账户类型 |
| bankAccount     | String | yes | 50  | 收款账号   accountType为203时传输收款人电话号码,3开头10位数字。<br/>当 accountType 为 204(BREB) 时，按以下类型传值：<br/>PHONE 手机号 (无前缀) 仅限数字，长度固定 10 位 (以 3 开头)<br/>EMAIL 邮箱标准邮件格式，长度 6-255 位<br/>DOCUMENT 个人证件号纯数字，长度 6-12 位<br/>NIT 税号 纯数字，长度 9-10 位<br/>ALIAS 别名 (Alias)以 @ 开头，后接 3-30 位字母数字字符 |
| realName        | String | yes | 255 | 用户姓名 不包含特殊字符，建议全大写                                                               |
| idCardNumber    | String | yes | 50  | 收款人证件号码                                                                          |
| idType          | Stirng | yes | 32  | CC(6-10位数；身份证) ,  CE（6-10位数）, NIT（9位数；税号）, PA（9位数；护照）                            |
| phone           | Stirng | yes | 10  | 用户电话  3开头10位数字                                                                   |
| email           | Stirng | yes  | 64  | 用户邮箱                                                                             |
| callbackUrl     | String | no  | 200 | 代付回调地址，若不传, 则以商户配置为准                                                             |
| sign            | String | yes   |     | 签名                                                                               |

```json title=请求示例
{
    "bankAccount": "3000000000",
    "bankCode": "1507",
    "bankName": "NEQUI",
    "amount": "10000",
    "idType": "CC",
    "accountType": 201,
    "merchantOrderNo": "OrderNoExample",
    "realName": "TeemoPay",
    "phone": "3000000000",
    "idCardNumber": "1234567890",
    "callbackUrl": "https://www.callbackexample.com",
    "email": "TeemoPay@example.com",
    "sign": "YOUR_SIGN"
}
```

### 返回参数

| 参数            | 类型   | 必需 | 长度 | 描述                          |
| --------------- | ------ | ---- | ---- | ----------------------------- |
| merchantOrderNo | String | yes  | 32   | 商户订单号                    |
| tradeNo         | String | yes  |      | 平台订单号                    |
| status          | Int | yes  |      | `0` 受理中（等同于pending，非终态。创建订单请求已接收，进入风控审批等待审核）<br>`1` 支付中（pending，非终态。订单已进入出款链路处理）<br>`3` 失败（failed，终态。订单创建校验 / 前置审批失败，可按需重新发起代付） |
| amount          | String | yes  |      | 交易金额                      |

```json title=成功示例
{
    "msg": "success",
    "traceId": "747bbf80261844ed85b809212aab0d81.85.17422898158610298",
    "code": 200,
    "data": {
        "amount": "10000",
        "merchantOrderNo": "OrderNoExample",
        "status": 1,
        "tradeNo": "TF2501010001CO0000000000000000"
    }
}
```

### 网关异常错误码

| 异常码 | 异常信息 | 处理方案 |
| --- | --- | --- |
| 401 | Header country error | 请将请求头 `country` 设为大写的 `CO`。 |
| 401 | Header appCode not found | 请在请求头中填写应用编号。网关优先读取 `appCode`，为空时读取 `app_code`。 |
| 401 | Header appCode is invalid, Expected length: 16 characters. Example: A2501030001CO001 | 请核对应用编号。长度须为 16 个字符，以 `A` 开头并包含国家代码 `CO`。 |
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
| 438 | account must start with 3 | `accountType` 为 `203` 时，`bankAccount` 必须以 `3` 开头。 |
| 440 | Phone number length error | `accountType` 为 `203` 时，请在 `bankAccount` 中填写 10 位手机号。 |
| 462 | This request failed due to blacklist blocking | 请联系我们核实黑名单拦截原因。 |
| 473 | Merchant joint verification error:The payout switch is not open | 代付功能未开启，请联系我们开通。<br/>配置生效后再重试。 |
| 473 | Merchant joint verification error:The order amount has exceeded the limit | 订单金额超出单笔代付限额，请联系我们调整限额。<br/>新限额生效后再重试。 |
| 473 | Merchant joint verification error:The merchant has not configured the corresponding payment method fee rate. | 当前代付方式或费率未配置，请联系我们完成配置。<br/>配置生效后再重试。 |
| 473 | Merchant joint verification error:Transactions on the current account are restricted, please try again tomorrow. | 该收款账户已达当日交易笔数上限<br/>修改 `bankAccount` 后可以<span style="color: red;">重试</span>。如需使用原收款账户，请等到次日限额重置后再提交。 |
| 475 | The id card type is error | 请核对收款人的 `idType`，使用本页支持的证件类型。 |
| 476 | The id card number is error | 请核对 `idCardNumber` 是否与 `idType` 匹配。CC 和 CE 须为 6 至 10 位数字，PA 仅允许英文字母和数字。 |

```json title=返回示例
{
    "code": 425,
    "data": null,
    "msg": "Insufficient merchant balance",
    "traceId": "747bbf80261844ed85b809212aab0d81.85.17422898158610298"
}
```
