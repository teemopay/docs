---
title: 代付回调
description: 商户接受一个代付结果的回调
---

### 回调地址

| method | url                |
| ------ | ------------------ |
| POST   | 商户提供的回调地址 |

### 头部信息（header）

| header参数 | 入参参数描述 |
|----------|--------|
| timestamp | 请求时间戳  |
| nonce    | 随机值    |
| country  | MX     |
| appCode  | 应用编码   |

### 回调参数

| 参数              | 类型   | 必需 | 长度 | 描述                                             |
|-----------------| ------ | ---- | ---- |------------------------------------------------|
| merchantOrderNo | String | yes  | 32   | 商户订单号                                          |
| tradeNo         | String | yes  |      | 平台订单号                                          |
| amount          | String | yes  |      | 交易金额                                           |
| serviceAmount   | String | yes   |     | 服务费用  eg:18.02                                 |
| status          | Int | yes  |      | 代付状态,2:成功 3:失败 4:退款                            |
| errorCode       | number | yes  |      | 订单失败状态错误码                                      |
| errorMessage    | String | yes  |      | 订单失败错误信息，详见下方说明                                |
| completeTime    | String | yes  |     | 完成时间 当前国家时区 yyyy-MM-dd HH:mm:ss格式  |
| sign            | String | yes  |      | 签名                                             |

```json title=成功回调示例
{
    "merchantOrderNo": "OrderNoExample",
    "tradeNo": "TF2501010001MX0000000000000000",
    "amount": "1000.00",
    "serviceAmount": "10.50",
    "status": 2,
    "errorCode": null,
    "errorMessage": null,
    "completeTime": "2025-05-01 00:00:00",
    "sign": "TEEMO_SIGN"
    
}
```

```json title=失败回调示例
{
    "merchantOrderNo": "OrderNoExample",
    "tradeNo": "TF2501010001MX0000000000000000",
    "amount": null,
    "serviceAmount": null,
    "status": 3,
    "errorCode": 9999,
    "errorMessage": "Others",
    "completeTime": "2025-05-01 00:00:00",
    "sign": "TEEMO_SIGN"
    
}
```

```json title=退款回调示例
{
    "merchantOrderNo": "OrderNoExample",
    "tradeNo": "TF2501010001MX0000000000000000",
    "amount": "1000.00",
    "serviceAmount": "10.50",
    "status": 4,
    "errorCode": 1000,
    "errorMessage": "The account does not exist or is restricted",
    "completeTime": "2025-05-01 00:00:00",
    "sign": "TEEMO_SIGN"
    
}
```

> errorCode 说明：

| errorCode | errorMessage                                                                          | 补充说明                          |
| --------- |---------------------------------------------------------------------------------------|--------------------------------|
| 1000      | The account does not exist or is restricted                                           | 建议让用户改卡                        |
| 1001      | Return                                                                                | 已退款，建议收到回调后，发起时间在 24 小时内可以重新放款 |
| 1002      | Channel server fluctuations                                                           | 通道波动，建议 10 分钟后重试               |
| 1004 | Wallet limit exceeded, kindly contact user to upgrade or restore limit.               | 收款账户超过日/月/年限额                  |
| 1005 | Transaction amount exceeds limit, kindly retry within allowed range.                  | 请求金额超限                         |
| 1007 | Abnormal user account , kindly contact user to verify account and retry.              | 用户信息错误                         |
| 1010 | Unstable network, kindly retry later. | 网络不稳定或通道波动，可重新提交 |
| 1011 | Parameter validation error, kindly verify and retry.                                  | 上传技术参数有误，未按文档要求                |
| 1012 | Temporary bank service disruption. Please retry in 2 hours. | 银行系统波动，建议2小时后重试，每小时重试1次 |
| 1013 | Account limit exceeded. Please contact the user to change card or restore limit before retrying. | 收款账户超过限额，原账户将被禁用24小时，期间不可重新提交。建议联系用户更换银行卡，或待账户限额恢复后重新提交。 |
| 1014 | Configuration error. Please contact the Operations team for assistance. | 配置异常，建议联系运营人员核实相关配置 |
| 1016 | Recipient account error. Please contact the user to verify the account details or account type before retrying. | 收款账户信息异常或账户类型不匹配，请联系用户核实相关信息后重新提交。 |
| 1017 | Account number error. Please verify the account details or change to another card (preferably CLABE) and retry. The account is disabled for 24 hours. | 账户信息异常，建议核实账户信息或更换银行卡（优先选择 CLABE 账户）。原账户将禁用24小时，期间不可重新提交。 |
| 9999 | Others | 未知异常，暂时无法明确具体失败原因，建议稍后重新提交 |

### 回调返回

| 参数    | 类型   | 必需 | 长度 | 描述                            |
| ------- | ------ | ---- | ---- | ------------------------------- |
| SUCCESS | String | yes  |      | 必须返回"SUCCESS"否则会重复回调 |

```text title=回调示例
SUCCESS
```
