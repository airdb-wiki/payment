# 05. 全球银行网络、实时支付（RTP）与开放银行架构

在 B2B 大额跨境贸易、SaaS 企业年框采购以及巴西、印度、东南亚、欧洲等非信用卡主导市场，**账户对账户直连（Account-to-Account, A2A）与银行清算网络**是成本最低（手续费往往仅为信用卡的 1/5 ~ 1/10）、大额限额最高的核心支付支柱。

---

## 1. 全球银行支付的三大交互范式

银行轨道与银行卡有本质区别，设计上必须按**资金发起方向与清算时效**切分为三类标准子模型：

| 范式类别 | 全球代表网络 | 资金方向与确认时效 | 核心风险特征与工程重点 |
| :--- | :--- | :--- | :--- |
| **A. 贷记推送（Credit Push / 电汇与虚拟户来账）** | **SWIFT ISO 20022**、**SEPA Credit Transfer (SCT)**、美国 **Fedwire**、日本**银行振込（Zengin）**、中国**大小额（HVPS/BEPS）** | 付款人从自家网银主动汇出；同行/实时网秒到，跨行/跨境 `T+0 ~ T+3` | 无恶意拒付风险，但**极易出现客户汇错金额、漏填附言导致无法认领** —— 必须靠**一客一专属虚拟收款子账号（vIBAN / VAN）**解决！ |
| **B. 实时账户直付（RTP / Instant A2A）** | 巴西 **Pix**、印度 **UPI**、香港 **FPS（转数快）**、新加坡 **PayNow**、英国 **Faster Payments**、欧洲 **SEPA Instant**、美国 **FedNow**、泰国 **PromptPay** | 扫码、手机号/税号别名或 Open Banking 唤起网银 App 确认；**`7×24` 5~10 秒级终局清算** | 接近现金终局性、手续费极低、转化率高；需重点处理**银行维护窗口探测**与二维码过期后晚到款自动退回 |
| **C. 授权借记拉取（Direct Debit / Pull）** | 美国 **ACH Direct Debit (Nacha)**、欧洲 **SEPA Direct Debit (SDD Core / B2B)**、英国 **Bacs**、澳洲 **BECS** | 客户签署电子扣款授权书（Mandate），商户主动发起扣款；**无实时余额校验，`T+2 ~ T+5` 才知是否退票** | **存在“假成功”与长周期退票（Return / Bounce）风险**！例如 ACH `R01`（余额不足）在 2~4 个工作日后才退回，SDD Core 消费者可在 8 周内无理由申请退回 —— 账本必须实施**清算观察期冻结（Settlement Hold）**！ |

---

## 2. 破解 B2B 电汇对账顽疾：全球虚拟收款子账户（vIBAN / VAN）架构

传统跨境 B2B 收款让所有买家往同一个公司公户汇款并要求在附言（Remittance Info）填写订单号，线上实测有 **15%~25%** 的汇款因中转行截断附言、财务手敲错字母或合并多单打款而沦为“不明来账”，被迫人工发水单核销。

Airdb Payment 通过对接全球持牌清结算合作行（如欧美英港新本地清算行），为每个客户（或每张大额账单）动态分配唯一可路由的**本地虚拟子账号（Virtual IBAN / Virtual Account Number）**：

```mermaid
flowchart LR
    BUYER["德国采购商网银\n本地 SEPA Instant 汇出 EUR"] -->|"收款 IBAN:\nDE89...00010482 (专属 vIBAN)"| BANK["欧洲合作清算行\n主资金池物理账户"]
    BANK -->|"实时来账 Webhook / ISO 20022 camt.054\n含付款人 IBAN · 姓名 · UETR · 实收金额"| MATCH["vIBAN 自动核销引擎"]
    MATCH -->|"1. 校验付款人同行同名/AML 白名单\n2. 精准匹配待付账单或充入客户预存款余额"| LEDGER["复式账本入账\n毫秒级自动发货/开票"]
```

### 虚拟户异常来账四大自动化策略
1. **一客一固定户（Customer-Level Wallet vIBAN）**：适合高频采购 B2B 客户，任何时候往该专属德国 `DE` IBAN、美国 `ABA+Account` 或香港本地账户打款，通过 AML 筛查后自动计入该客户专属多币种预付余额，下单直接秒扣。
2. **一单一临时户（Invoice-Level Ephemeral vIBAN）**：针对单笔大额订单分配带有效期的专属账号：
   - **实收 == 应付（或差额落在中间行手续费容差内，如 SWIFT `SHA` 扣了 `15~25 USD` 中转行费）**：若商户配置了 `absorb_correspondent_fee = true`（容差上限如 `30 USD`），自动将中转行扣费记入商户通道费用科目并全额核销订单！
   - **部分打款（Partial Wire）**：转入该订单 `PendingPartial` 挂账子户，立即通知买家补齐尾款（或由商户后台一键确认按实收交割）。
   - **非白名单第三方代付命中 AML 预警**：来账自动锁入银行监管待退池（`ComplianceHold`），严禁入账发货，经合规审核后原路退汇。

---

## 3. 拉取式借记（US ACH & SEPA Direct Debit）电子授权与退票风控

针对欧美企业大额 SaaS 订阅（避免信用卡 2.9% 高费率，ACH 单笔封顶往往仅几美元）：

### 3.1 电子授权书（Mandate）合规存档与验真
- **账户所有权秒级核验**：优先通过 **Open Banking AIS（美国 Plaid / Financial Connections、欧洲 PSD2 AIS）** 让用户登录网银完成实时账户所有权与实时余额核验（把传统 ACH `R01` 余额不足与 `R03` 账号不存在退票率降低 **70%+**）；兜底支持双笔随机小额打款验证（Micro-deposits）。
- **不可篡改 Mandate 档案**：完整持久化授权编号（SEPA `UMR` Unique Mandate Reference）、签署时间戳、客户 IP、User-Agent、授权条款文本哈希与电子签名快照，每次发起 SDD / ACH 扣款必须在报文中携带该 `mandate_id`。

### 3.2 延迟清算状态机与 R-Transactions 退票冲正
- **严禁把“提交成功”当作“到账可用”**：发起 ACH / SDD 扣款当天，银行仅返回“批次已受理”，此时 `PaymentIntent` 处于 `Processing`（或按商户风险等级标记为受限预授信），复式账本记入 **`MerchantPendingReceivable`（在途不可提现余额）**。
- **退票（Return / Reversal）自动化处理**：
  - 当 `T+2 ~ T+5` 收到 Nacha Return 文件或 SEPA `pacs.004` 退票报文时：
    - `R01 / AM04`（余额不足）：支持按合规规则在发薪日窗口最多择机重扣 1~2 次；
    - `R02 / R03 / MD01 / MS02`（账户已销户、无有效授权、客户拒绝）：**永久作废该 Mandate**，冲正 `Pending` 账本，若商户已提前发货则生成负余额追偿单与 Webhook `payment_intent.payment_failed`。

---

## 4. 新兴市场本地实时网络（Pix / UPI / FPS / PayNow）与 ISO 20022 原生底座

1. **统一原生 ISO 20022 数据字典**：
   - 全球清算网（SWIFT CBPR+、SEPA、FedNow、FPS、HVPS 二代）已全面收敛至 **ISO 20022 XML/JSON** 标准。`pay-connectors` 内置统一的 `pacs.008`（客户贷记转账）、`pacs.004`（退汇）、`camt.053`（日终银行电子对账单）与 `camt.054`（实时借贷记通知）强类型解析器，用 **`UETR`（36 位通用端到端交易追踪号）** 贯穿从发起行、中间行到收款行的全链路状态查询（SWIFT GPI 级追踪）。
2. **本地热门 RTP 专属适配**：
   - **巴西 Pix**：强制采集并校验巴西税号（个人 `CPF` 11 位 / 企业 `CNPJ` 14 位模 11 校验位），生成动态 `EMVCo BR Code` 二维码与 `Pix Copia e Cola` 粘贴码，支持 `7×24` 秒级回调与 `MED` 欺诈退回机制；
   - **印度 UPI**：支持 `Intent Flow`（移动端直接唤起 Google Pay India / PhonePe / Paytm）与 `Collect Flow`（输入 `user@bank` VPA 虚拟支付地址推送收款请求），并兼容 RBI 周期扣款 `UPI AutoPay` 预通知规范；
   - **香港 FPS（转数快）与新加坡 PayNow**：对接动态 `SGQR` / `HKQR` 标准 EMV 二维码，内嵌订单唯一参考号实现 100% 零差错实时销账。

延伸阅读：[09. 跨境多币种财资、锁汇引擎与全球代付](09-fx-treasury-and-payouts.md) · [五大支付轨道能力矩阵](reference/rail-capability-matrix.md)。
