# Airdb Payment

> **Airdb Payment**：面向全球化业务的**多轨统一支付编排（Multi-Rail Orchestration）、不可篡改复式清结算账本（Double-Entry Ledger）、跨境锁汇财资（FX Treasury）与全栈合规风控（PCI / AML / KYT）**基础设施架构体系。

通过同一套强幂等 `PaymentIntent` 与 `PayoutOrder` 核心契约，原生打通**国际与本地银行卡、全球银行账户与实时清算网（RTP / vIBAN）、移动超级钱包、数字人民币（e-CNY）以及加密货币/合规稳定币**五大支付轨道，并在边界层专门解决金融对接中普遍存在的**双端 L4/L7 精确 `/32` 单 IP 白名单（禁网段）、出/入站双向 mTLS 与银行私有/畸形自签证书钉死（零 `insecure_skip_verify`）、高规格报文二次签名（国密 TLCP / eIDAS / HSM）以及安全 `SFTP` 与老银行遗留 `FTP` 账单隔离治理**等硬核工程壁垒。

---

## 按业务方向快速进入

### 方向 A：Pay-In 全球多轨收单域（让全球客户顺畅付进来）
覆盖五大支付轨道接入、PCI-DSS v4.0 卡号隔离保险箱、动态 3DS2 免密豁免、专属虚拟银行户 `vIBAN` 自动核销、数字人民币子钱包/智能合约以及在线零私钥稳定币收款。

- **动手与验收**：[端到端走通首笔多轨收款](docs/guides/quickstart.md) → [幂等防重扣与 Webhook 验签验收](docs/guides/idempotency-and-webhooks.md)
- **五大轨道架构**：[04 国际银行卡与 3DS2](docs/04-card-acquiring-pci-and-3ds2.md) · [05 全球银行网与 RTP/vIBAN](docs/05-bank-rails-rtp-and-open-banking.md) · [06 移动支付与数字钱包](docs/06-mobile-wallets-and-superapps.md) · [07 数字人民币 e-CNY](docs/07-ecny-digital-rmb-architecture.md) · [08 加密货币与稳定币](docs/08-crypto-and-stablecoin-rails.md)
- **查阅与排障**：[五大轨道能力与精度矩阵](docs/reference/rail-capability-matrix.md) · [统一拒付状态码字典](docs/reference/decline-and-reason-codes.md) · [收单与渠道链路排障手册](docs/runbook-payin-and-channel-troubleshooting.md)

### 方向 B：Pay-Out 全球代付、分账与跨境财资域（把资金合规高效发出去）
覆盖三币种分离定价、15 分钟锁汇报价单 `FxQuote`、内部多币种头寸轧差（Netting）、平台电商多方实时/担保分账（Split）与全球最优路径下发。

- **动手与验收**：[多币种定价、最小货币单位与锁汇验收](docs/guides/multi-currency-and-fx.md)
- **核心架构**：[09 跨境多币种财资、锁汇引擎与全球代付分账](docs/09-fx-treasury-and-payouts.md)

### 公共金融底座：网络边界、复式账本、三方对账与全栈风控合规
双域共用的金融固定单 IP 边界与文件隔离网关（`SFTP` 主力 + 遗留 `FTP` 安全加固）、唯一资金真相源（`i128` 最小原子整数复式记账）、`T+0/T+1` 自动化三方勾稽平账、30ms 交易反欺诈、商户 KYB / 法币 AML 及链上 KYT / Travel Rule 防线。

- **验收与评审**：[双向 mTLS 与自签证书接入](docs/guides/channel-mtls-and-self-signed-certs.md) → [日终三方对账与长短款演练](docs/guides/reconciliation-acceptance.md) → [KYB、AML 与链上 KYT 边界评审](docs/guides/kyc-aml-and-kyt-review.md) → [按症状故障分诊](docs/guides/triage.md)
- **核心架构与排障**：[13 单 IP 白名单、金融认证与 SFTP/FTP 网关](docs/13-network-ip-whitelist-auth-and-file-gateway.md) · [10 复式记账账本与三方对账](docs/10-double-entry-ledger-and-reconciliation.md) · [11 反欺诈、AML 与链上 KYT](docs/11-risk-antifraud-aml-and-compliance.md) · [12 可观测性与可靠 Webhook](docs/12-observability-webhooks-and-ops.md) · [账本与对账差错排障手册](docs/runbook-ledger-and-reconciliation.md)

---

## 五大全球支付轨道覆盖全景

| 轨道编号 | 支付轨道 | 核心覆盖网络与产品形态 | 关键架构亮点 |
| :---: | :--- | :--- | :--- |
| **轨道一** | **国际与本地银行卡** | Visa · Mastercard · UnionPay（银联境内/国际）· Amex · JCB · Discover · 本地借记卡网 | `pay-vault` PCI CDE 物理隔离（主干 0 PAN）、VTS/MDES 网络令牌化、动态 3DS2 SCA 免密豁免、CIT/MIT 订阅串联与本地本币收单智能路由 |
| **轨道二** | **全球银行账户与 RTP** | SWIFT ISO 20022 (`pacs.008`/`camt.053`) · SEPA Instant/SDD · 美国 ACH/FedNow · 英国 FPS · 巴西 Pix · 印度 UPI · 香港转数快 · 新加坡 PayNow | 一客/一单一专属虚拟收款子账号（**vIBAN / VAN**）解决电汇对账顽疾、Open Banking 实时验户、拉取借记 Mandate 与 `R01` 退票观察期冻结 |
| **轨道三** | **移动支付与数字钱包** | Apple Pay · Google Pay · 支付宝（境内 & **Alipay+** 全球钱包网）· 微信支付 · PayPal · GrabPay · GCash · PayPay · Klarna BNPL | Apple/Google Pay 自有证书解包直通多收单行路由、全终端自适应 `NextAction`、异步通知 + 阶梯主动查单 + 显式关单实现 **0 掉单** |
| **轨道四** | **数字人民币（e-CNY）** | 2.0 层指定运营机构对公母钱包双活直连 / 持牌聚合 · 主被扫 · App 子钱包推送 · NFC 硬钱包 | 央行 `M0` 实时终局清算、国密 SM2/SM3/SM4 安全隔离、可控匿名隐私保护、子钱包免跳转秒付与 **“元管家”智能合约预付资金定向履约分账** |
| **轨道五** | **加密货币与稳定币** | **USDC · USDT · PYUSD · EURC**（Base / Arbitrum / Optimism / Solana / Tron / Ethereum）· **BTC**（主网 & Lightning 闪电网络）· ETH | **在线服务器 0 私钥**（BIP-84 `xpub` 与 EVM `CREATE2` 反事实收款合约免预充 Gas 批量归集）、双源 RPC 防区块重组（Reorg）、少付补差与链上 KYT 污染物理隔离池 + 持牌法币 `T+0` 兑付 |

---

## 文档分类目录

### 1. 实操与验收指南（Guides）

| 文档 | 核心内容 |
| :--- | :--- |
| [沙箱入门：端到端走通首笔多轨收款与账本核验](docs/guides/quickstart.md) | 演练幂等创建 `PaymentIntent`、不同轨道 `NextAction` 分支、Webhook 消费与复式账本借贷核验 |
| [幂等防重扣与异步 Webhook 验收](docs/guides/idempotency-and-webhooks.md) | 验证并发撞击防双扣、参数篡改拒绝、HMAC 时间戳防重放验签与乱序/重复通知收敛 |
| [多币种定价、最小货币单位与锁汇结算验收](docs/guides/multi-currency-and-fx.md) | 核验 `0/2/3/6~18` 位精度整数无损运算、15 分钟 `FxQuote` 锁汇保护与分账 1 分钱余数守恒 |
| [日终三方对账与长短款差错验收演练](docs/guides/reconciliation-acceptance.md) | 用五类合成清算样本验证跨日时差挂账、长款自动退回、P0 短款提现熔断与手续费调尾 |
| [商户 KYB、反洗钱（AML）与链上 KYT 边界评审](docs/guides/kyc-aml-and-kyt-review.md) | 审查 UBO 穿透、制裁筛查、拆分洗钱监测、链上黑产资金物理隔离与可控匿名隐私边界 |
| [银行双向 mTLS 与自签证书接入、指纹钉死与轮换指南](docs/guides/channel-mtls-and-self-signed-certs.md) | 解决老银行缺 SAN / `CA:TRUE` 裸自签证书报错（分通道 `SPKI SHA-256` 钉死）、入站回调三重锁死与双槽位零停机换证 |
| [故障分诊：从业务症状直达排障手册](docs/guides/triage.md) | 按线上报错或账务异常症状快速分流至对应轨道设计、参考字典与排障 Runbook |

### 2. 参考手册与排障指南（Reference & Runbooks）

| 类别 | 文档 | 核心内容 |
| :--- | :--- | :--- |
| 参考手册 | [全球五大支付轨道能力与清算特征参考矩阵](docs/reference/rail-capability-matrix.md) | 横向对比各轨道确认时效、结算周期、退款/拒付风险、推荐账本观察期与多币种原子精度表 |
| 参考手册 | [核心领域模型、金额精度与状态机参考手册](docs/reference/payment-models-and-state-machines.md) | `Money(i128)`、`PaymentIntent`、`PaymentAttempt`、`Refund`、`Dispute` 与 `PayoutOrder` 字段及状态迁移契约 |
| 参考手册 | [统一状态码与渠道拒付分类参考手册](docs/reference/decline-and-reason-codes.md) | `PAY_CARD_*` / `BNK_*` / `WLT_*` / `ECNY_*` / `CRY_*` 字典及 `auto_cascade` vs `hard_stop` 防罚金重试铁律 |
| 排障手册 | [全球收单与五大轨道链路排障手册](docs/runbook-payin-and-channel-troubleshooting.md) | 60 秒黄金分诊四步法、3DS2/MIT 拒付、vIBAN 挂账、钱包掉单、e-CNY 国密验签与链上转错链/少付处置 |
| 排障手册 | [复式账本、清结算与长短款差错排障手册](docs/runbook-ledger-and-reconciliation.md) | 日终对账不平四步定责、长短款标准调账分录 SOP、在途余额未释放与分账负余额追偿处置 |

### 3. 架构设计档案（RFC 01–13）

| 编号 | 所属模块 | 文档 | 核心内容 |
| :---: | :--- | :--- | :--- |
| 01 | 总体选型 | [全球支付标杆拆解与架构取舍矩阵](docs/01-references-and-global-landscape.md) | 横向拆解 Stripe、Adyen、Hyperswitch、TigerBeetle、Airwallex、Circle 与 e-CNY 的架构亮点与融合取舍 |
| 02 | 总体架构 | [总体架构设计](docs/02-overall-architecture.md) | Pay-In / Pay-Out 双域对称拓扑、六层正交分层、10 大工程模块边界与四条铁律级金融不变量 |
| 03 | 核心编排 | [统一支付核心模型、幂等防重与智能路由引擎](docs/03-domain-model-idempotency-and-routing.md) | `Intent`/`Attempt` 双层解耦、5 类 `NextAction`、三层幂等锁与本地收单优先智能路由/级联切换 |
| 04 | 银行卡轨道 | [国际银行卡与信用卡收单架构（PCI Vault、Network Token 与 3DS2）](docs/04-card-acquiring-pci-and-3ds2.md) | `pay-vault` 零 PAN 隔离箱、VTS/MDES 令牌化、动态 3DS2 SCA 豁免、CIT/MIT 周期扣款与预授权/拒付抗辩全周期 |
| 05 | 银行网轨道 | [全球银行网络、实时支付（RTP）与开放银行架构](docs/05-bank-rails-rtp-and-open-banking.md) | SWIFT ISO 20022、专属虚拟收款户 vIBAN 自动核销、ACH/SEPA Direct Debit 退票风控及 Pix/UPI/FPS/PayNow |
| 06 | 移动钱包轨道 | [移动支付、数字钱包与先买后付（BNPL）接入架构](docs/06-mobile-wallets-and-superapps.md) | Apple/Google Pay 硬件令牌解包直通多收单行、支付宝/Alipay+/微信全终端适配、主动查单防掉单与 Klarna BNPL |
| 07 | 数字人民币轨道 | [数字人民币（e-CNY / CBDC）受理与智能合约资金监管架构](docs/07-ecny-digital-rmb-architecture.md) | 2.0 运营机构双活直连与聚合、四类钱包分级与可控匿名、子钱包免跳转快付、双离线对账与“元管家”智能合约托管 |
| 08 | 加密与稳定币轨道 | [加密货币与稳定币支付架构](docs/08-crypto-and-stablecoin-rails.md) | 多链 USDC/USDT 与 BTC Lightning、在线零私钥 `xpub`/`CREATE2` 归集、防区块重组 Reorg、少付补差与法币 Off-Ramp |
| 09 | 财资与出款域 | [跨境多币种财资、锁汇引擎（FX）与全球代付分账（Pay-Out & Split）](docs/09-fx-treasury-and-payouts.md) | 三币种分离、15m `FxQuote` 锁汇、多币种头寸轧差 Netting、电商多方分账 Split 与全球最优路径代付 |
| 10 | 账本与对账 | [不可篡改复式记账账本与自动化三方对账架构](docs/10-double-entry-ledger-and-reconciliation.md) | `i128` 多精度会计科目树、标准复式分录模板、大促热点商户账户无锁分片与 `T+0/T+1` 三方对账引擎 |
| 11 | 风控与合规 | [全栈风控、反欺诈、KYC/KYB、反洗钱（AML）与链上 KYT 合规架构](docs/11-risk-antifraud-aml-and-compliance.md) | 30ms 交易反欺诈与防测卡攻击、UBO 穿透 KYB、AML 三阶段监测、链上 KYT 物理隔离池与 FATF Travel Rule |
| 12 | 观测与高可用 | [可观测性、可靠 Webhook 网关、混沌演练与高可用运维架构](docs/12-observability-webhooks-and-ops.md) | 五码合一穿透追踪、账本试算平衡 P0 红线、Outbox + HMAC 双向 Webhook 网关、魔术测试凭据沙箱与 `RPO=0` 容灾 |
| 13 | 网络边界与文件网关 | [金融网络边界、双端单 IP 白名单、高规格认证与文件传输网关（SFTP / 遗留 FTP 治理）](docs/13-network-ip-whitelist-auth-and-file-gateway.md) | 双端 `/32` 单 IP 收敛、出/入站双向 mTLS 与银行自签证书 `SPKI` 指纹钉死、国密 TLCP/eIDAS/HSM 双签，以及安全 `SFTP` 与遗留 `FTP` 隔离加固 |
