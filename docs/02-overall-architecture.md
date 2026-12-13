# 02. 总体架构设计

Airdb Payment 采用 **“双域对称（Pay-In 全球收单 + Pay-Out 代付财资）、六层正交解耦、敏感凭据零信任物理隔离”** 的总体架构。核心交易与账本数据面推荐使用 **Rust** 构建（零 GC 尾延迟、强类型状态机与 `i128` 算术溢出编译期保护），强一致事务存储采用 **PostgreSQL（核心状态机与 Outbox）+ 专用不可篡改复式账本分区**。

---

## 1. 总体分层与双域对称拓扑

```mermaid
flowchart TB
    subgraph ClientLayer["1. 客户端与商户接入层 (Omnichannel Access)"]
        SDK["统一收银台 SDK (Web Hosted Fields / iOS / Android)\n直传卡号进 Vault · 原生拉起 Apple Pay / 3DS2 / 钱包 / 多链二维码"]
        MAPI["商户服务端 API & 管理控制台\nREST / gRPC · Idempotency-Key · 双向签名 Webhook"]
    end

    subgraph EdgeSecurity["边界接入、固定单 IP 收敛与文件隔离区 (Ferry / AGW + File Gateway)"]
        GW["双端 /32 单 IP 白名单收敛 (L4 防火墙 + PROXY Protocol + L7 路由绑定)\n高规格金融认证 (双向 mTLS · 国密 TLCP · eIDAS · IPsec 专线)\npay-file-gateway (安全 SFTP 主力 + 遗留 FTP/FTPS 专线隔离与完整性守卫)"]
    end

    subgraph CoreEngine["2. 意图编排、风控与智能路由层 (Orchestration & Risk Core)"]
        INT["Pay-In 收单编排器\nPaymentIntent & PaymentAttempt 状态机"]
        POUT["Pay-Out 出款与分账编排器\nPayoutOrder · Split · Refund · Dispute"]
        RISK["30ms 实时风控与合规决策引擎\n设备指纹 · Velocity · 动态 3DS2 SCA · AML/KYT 预审"]
        RTR["多维智能路由引擎 (Smart Router)\n本地收单优先 · 成本/成功率 Thompson 采样 · 软拒付级联切换"]
    end

    subgraph IsolatedVaults["3. 零信任高敏隔离区 (Isolated Security Zones)"]
        PCIVAULT["pay-vault (PCI-DSS v4.0 CDE 隔离区)\n信封加密存储 PAN · Network Token (VTS/MDES) · 出站代理脱敏解引用"]
        WEB3SIGN["chain-signer & xpub 派生器\n在线仅持只读 xpub 派生地址 · 离线 MPC/HSM 批量归集与出款签名"]
    end

    subgraph RailConnectors["4. 五大全球支付轨道连接器层 (Stateless Rail Connectors)"]
        R_CARD["轨道一：国际/本地银行卡\nVisa · MC · UnionPay · Amex · JCB"]
        R_BANK["轨道二：全球银行与 RTP\nSWIFT ISO20022 · SEPA · ACH · Pix · UPI · FPS · vIBAN"]
        R_WALLET["轨道三：移动与数字钱包\nApple/Google Pay · Alipay+ · 微信支付 · PayPal · BNPL"]
        R_ECNY["轨道四：数字人民币 (e-CNY)\n2.0 运营机构直连/聚合 · 子钱包快付 · 元管家智能合约"]
        R_CRYPTO["轨道五：加密货币与稳定币\nUSDC/USDT (Solana/L2/Tron/ETH) · BTC Lightning · On/Off-Ramp"]
    end

    subgraph FinancialCore["5 & 6. 复式清结算账本、FX 财资与三方对账底座 (Financial Core)"]
        FX["多币种锁汇与头寸引擎 (FX & Treasury)\n实时汇率聚合 · FxQuote 锁汇 · 同币种轧差 Netting"]
        LEDGER["不可篡改复式记账账本 (Immutable Double-Entry Ledger)\ni128 最小原子单位 · Pending/Posted 双账期 · 借贷必平"]
        RECON["自动化三方对账与差错引擎 (T+0 流式 + T+1 批式)\n订单 <-> 内部账本 <-> 渠道清算单/链上区块 · 长短款工单"]
    end

    SDK & MAPI --> GW --> INT & POUT
    INT & POUT --> RISK --> RTR
    RTR --> R_CARD & R_BANK & R_WALLET & R_ECNY & R_CRYPTO
    R_CARD <--> PCIVAULT
    R_CRYPTO <--> WEB3SIGN
    INT & POUT <--> FX
    INT & POUT ==> LEDGER
    R_CARD & R_BANK & R_WALLET & R_ECNY & R_CRYPTO -. "异步 Webhook / 清算文件 / 区块确认" .-> RECON
    RECON <==> LEDGER
```

---

## 2. Pay-In 与 Pay-Out 双域职责边界

如同边缘网络网关必须严格拆分入站（Ingress）与出站（Egress），支付平台也将资金流向相反的两大业务域彻底解耦，共用底层账本与合规引擎：

| 维度 | 方向 A：Pay-In 全球收单域（资金流入平台/商户） | 方向 B：Pay-Out 代付、退款与财资域（资金流出平台/商户） |
| :--- | :--- | :--- |
| **核心业务对象** | `PaymentIntent`、`PaymentAttempt`、`SetupIntent`（绑卡授权）、`VirtualAccount`（vIBAN 来账） | `PayoutOrder`（供应商/创作者提现）、`SplitRule`（平台分账）、`Refund`（原路/替补退货）、`TreasuryTransfer`（头寸调拨） |
| **风险防控重心** | **防盗刷、防拒付、防黑钱流入**：卡测试（Card Testing）限频、3DS2 责任转移、假充值/双花/区块重组防御、链上黑产资金（KYT）拦截 | **防透支、防重复打款、防制裁违规流出**：商户可用已清算余额（`Posted Available`）强锁扣减、大额出款双人复核（Maker-Checker）、收款人 AML/OFAC 筛查与 FATF Travel Rule |
| **路由优化目标** | **最大化授权通过率 + 优先本地本币收单降交换费**；软拒付毫秒级自动切备选收单行 | **最小化跨境汇损与通道费 + 满足到账时效 SLA**（如优先走本地 RTP / SEPA Instant / 低 Gas 链上 USDC，兜底走 SWIFT `OUR`/`SHA`） |
| **异常终态处置** | 超时主动查单推进、晚到重复付款（Late/Double Payment）自动转挂账或原路退回 | 银行退汇（Return/Bounce）自动冲正回滚商户冻结余额，严禁网络超时盲目重发代付指令 |

---

## 3. 核心工程模块拆分（Workspace 模块规划）

为杜绝单体巨石代码库中“改一个钱包接口意外污染核心账本”的风险，系统按职责划分为无环依赖的 10 个核心服务/模块：

| 模块名称 | 安全隔离等级 | 职责边界 |
| :--- | :---: | :--- |
| `pay-core` | 标准 | `Money(i128, Currency)` 精确算术、全局雪花/ULID 主键、统一状态枚举、标准化 `PAY_*` 错误与拒付分类体系 |
| `pay-vault` | **最高（PCI CDE 独立网络域）** | 仅暴露内部 mTLS 接口：接收前端加密上送的卡号生成 `pm_tok_*`，以及作为卡通道唯一出站正向代理将请求模板中的令牌替换为真实 PAN（**主干业务库 0 PAN**） |
| `pay-chain-indexer` | **高（在线仅 `xpub`，离线 MPC）** | 确定性派生各链订单专属收款地址，多 RPC 节点交叉监听区块确认数、重组（Reorg）回滚、KYT 实时评分与归集触发 |
| `pay-risk` | 高 | 亚 30ms 规则与特征评分引擎、3DS2 免密豁免决策、商户 KYB 状态校验、OFAC/UN 制裁名单检索 |
| `pay-router` | 标准 | 多通道可用性健康滑动窗口、BIN 库与本地收单亲和度评分、费率成本模型与级联重试（Cascading）编排 |
| `pay-connectors` | 标准（纯无状态适配层） | 五大轨道具体通道协议编解码（ISO 8583/JSON/XML/ISO 20022/e-CNY 国密报文验签），出站强制经固定 `/32` 静态 EIP 代理池并发受控出网，严禁直接读写账本数据库 |
| `pay-file-gateway` | **高（DMZ 边界文件隔离区）** | 经固定报备 `/32` 源 IP 统一托管银行/卡组批处理文件交换：主力采用钉死主机公钥的 **`SFTP`**，并对老牌银行遗留 **`FTP / FTPS`** 实施专线/PGP 补偿保护、`PASV` 内网 IP 修正与 `.ok` 哨兵/尾行汇总校验（详见 [RFC 13](13-network-ip-whitelist-auth-and-file-gateway.md)） |
| `pay-fx` | 标准 | 多源汇率报价聚合（ECB/Reuters/做市商银行/合规流动性商）、点差计算、`FxQuote` TTL 锁定与敞口统计 |
| `pay-ledger` | **核心金融级（只追加不可删改）** | 多币种复式记账引擎、科目树（Chart of Accounts）、`Pending`/`Posted` 原子结转、热点商户子账户分片防锁竞争 |
| `pay-recon` | 核心金融级 | 渠道账单拉取解析器（SFTP CSV / SWIFT `camt.053` / 微信支付宝日账单 / 链上快照）、三方逐笔勾稽核销与长短款调账状态机 |
| `pay-webhook` | 标准 | 入站渠道回调验签防重网关 + 出站商户通知可靠投递队列（Transactional Outbox + HMAC-SHA256 签名 + 指数退避 + 死信重放） |

---

## 4. 四条铁律级金融架构不变量（System Invariants）

任何代码提交、通道扩展与运维变更必须无条件满足以下四条不变量：

1. **禁止浮点数与隐式币种转换（Zero-Float Arithmetic）**：
   - 系统内所有金额在内存、JSON API 与数据库存储中一律表示为 **最小原子整数（`i128`）+ ISO 4217 / 资产代码 + 精度 `scale`**（例如 `19.99 USD` 存储为 `amount = 1999, currency = "USD", scale = 2`；`1.5 USDC` 存储为 `amount = 1_500_000, currency = "USDC", scale = 6`）。不同币种直接相加在类型层直接报错，必须经由显式关联 `fx_quote_id` 的换汇分录完成转换。
2. **先落库拿锁，再发外部网络请求（Persist-Before-RPC）**：
   - 向任何收单行、银行清算网或区块链广播交易前，必须在本地事务中先创建处于 `AttemptPending` 状态的唯一 `PaymentAttempt` 记录（携带确定性的渠道外部流水号 `connector_req_id`）；严禁在数据库事务开启期间持有锁去等待外部慢 HTTP 请求。
3. **账本只追加、借贷恒守恒（Append-Only Balanced Ledger）**：
   - 严禁对任何已落盘的账本分录执行 `UPDATE` 或 `DELETE`。退款、退汇、拒付、调账一律通过写入方向相反的**红冲/冲正分录（Reversal Entry）**实现；任一事务批次内各币种借方总额必须严格等于贷方总额。
4. **终态不可逆与幂等单向推进（Monotonic State Transition）**：
   - `PaymentAttempt` 一旦进入终态（`Captured` / `Failed` / `Voided`），任何迟到的乱序通知均不得将其倒退回中间态；若渠道确实在本地判定超时关闭后发生了真实晚到扣款（Late Success），对账与回调网关必须自动将其识别为**异常长款**并触发自动原路退款或独立补单审批流，绝不静默吞没用户资金。

延伸阅读：[03. 统一支付核心模型、幂等防重与智能路由引擎](03-domain-model-idempotency-and-routing.md) · [10. 不可篡改复式记账账本与自动化三方对账架构](10-double-entry-ledger-and-reconciliation.md)。
