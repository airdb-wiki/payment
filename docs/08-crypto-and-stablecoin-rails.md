# 08. 加密货币与稳定币支付架构（多链收单、在线零私钥派生、Reorg 防御与法币兑付）

在全球跨境 B2B 贸易结算、AI/云算力全球开发者订阅、高通胀新兴市场收款及 `7×24` 节假日秒级资金交割场景下，**合规法币稳定币（USDC / USDT / PYUSD / EURC）与主流加密资产（BTC Lightning / ETH）** 提供了绕开多级代理行高额扣费与周末停摆的高效清结算轨道。

与传统金融接口不同，区块链没有“客服冲正”，且存在**私钥被盗即归零、区块重组（Reorg）回滚、用户手动转错金额/转错链、Gas 矿工费补充及黑产污染资金连坐封禁**五大硬核工程挑战。

---

## 1. 支持资产与多链分层矩阵

优先引导用户使用 **低 Gas、秒级确认的主流 Layer-2 与高性能公链稳定币**，同时兼容大额主网清算：

| 资产类型 | 支持币种 | 支持底层网络（Network） | 典型单笔网络成本 | 终局确认阈值（`Finality`） | 典型定位 |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **美元/欧元稳定币（主力）** | **USDC** · **USDT** · **PYUSD** · **EURC** | **Base** · **Arbitrum One** · **Optimism** · **Polygon** | `< 0.01 USD` | L2 Safe / L1 Batch 锚定（约 `15~60s`） | **全球 SaaS 与跨境电商默认推荐链** |
| **高频稳定币网络** | **USDC** · **USDT** | **Solana (SPL)** · **Tron (TRC-20)** | `0.001 ~ 1.0 USD` | Solana `finalized` (`~13s`)；Tron `19 blocks` (`~1m`) | 亚太、拉美、中东跨境贸易高频结算 |
| **大额主网稳定币** | **USDC** · **USDT** · **EURC** | **Ethereum Mainnet (ERC-20)** | `0.5 ~ 10 USD` | `12 ~ 32 blocks` (`finalized` epoch) | 大宗 B2B 账单（`> 10,000 USD`） |
| **原生加密资产** | **BTC** · **ETH** | **Bitcoin 主网** · **Lightning Network（闪电网络）** · **Ethereum / L2** | Lightning `< 0.01 USD` | BTC 主网 `2 ~ 6 blocks`；Lightning 毫秒级 HTLC 原像交割 | 开发者微支付、AI 按次 API 计费与原生加密用户 |

---

## 2. 在线服务器“零私钥”收款与确定性归集架构

**安全铁律**：直接暴露在公网处理订单请求的支付网关与索引服务器，**内存中绝对不允许存放任何可以转走资金的热钱包私钥（Zero Online Private Key）**！

系统针对账户模型链（EVM / Tron / Solana）与 UTXO 链（Bitcoin）采用两套成熟的**一单一专属地址（Per-Invoice Deterministic Address）**架构：

```mermaid
flowchart TB
    subgraph OnlineZone["在线无私钥收单区 (0 Private Key!)"]
        ORD["创建链上 PaymentAttempt\n锁定 15m 汇率报价 FxQuote\n分配单调派生索引 index = 104829"]
        DRV["地址派生引擎\n• BTC/UTXO: BIP-84 只读 xpub -> m/84'/0'/0'/0/104829\n• EVM/Tron: CREATE2 反事实收款子合约地址预测\n  addr = keccak256(0xff, Factory, salt=pa_id, BytecodeHash)"]
        IDX["多源异构 RPC 交叉监听 (pay-chain-indexer)\nAlchemy/Infura + 自建全节点双源校验防单节点假账"]
    end

    subgraph ComplianceCheck["入账合规与重组护栏"]
        CONF["1. 区块确认数达标 & 父块 Hash 连续无 Reorg"]
        KYT["2. 实时链上 KYT 筛查 (OFAC 制裁 + 黑灰产资金污染度)"]
    end

    subgraph OfflineMPC["离线隔离签名与财资归集区 (HSM / MPC Signer)"]
        SWEEP["批量归集调度器 (Batch Sweeper)\n• EVM: 单笔交易批量部署 EIP-1167 极简代理并一键 Sweep 回冷/温财资库 (免先打 Gas 费!)\n• 高危污染资金: 物理隔离保留在原独立地址 (Quarantine)，绝不混入主归集池!"]
        RAMP["持牌稳定币兑付通道 (Circle Mint / 合规机构)\n按商户配置保留 USDC 或 T+0 自动兑付 USD/EUR 至银行户"]
    end

    ORD --> DRV --> IDX --> CONF --> KYT
    KYT -->|"Clean 干净资金 -> 记入商户 Posted 账本"| SWEEP --> RAMP
    KYT -->|"Hit 制裁/黑客地址 -> 锁入 QuarantineHold"| SWEEP
```

### 为什么 EVM 链首选 `CREATE2` 反事实极简代理归集？
如果用传统外部账户（EOA）派生 10 万个收款子地址收 ERC-20 `USDC`，归集时必须先从母钱包给这 10 万个子地址逐一打一笔 `ETH` 当 Gas 费，再发第二笔 `USDC transfer`——既贵又慢还容易卡 Nonce。
采用 **`CREATE2` 反事实地址**后：
1. **未收款时 0 链上部署成本**：纯数学公式离线算出唯一收款地址展示给用户；用户没付款则链上永远不花 1 分钱 Gas；
2. **免预充 Gas 批量原子归集**：确认收款且通过 KYT 后，由归集服务集中调用一次 Factory 合约，在同一笔链上事务内瞬间实例化 `EIP-1167`（仅 45 字节）代理将 `USDC` 直接划入财资库并销毁/复用，Gas 成本直降 **65%+**；
3. **污染资金天然物理隔离**：若某个收款地址意外收到黑客或受制裁地址打来的币（常见粉尘投毒或恶意付款），由于每个订单地址物理独立，只需将该地址标记为 `Quarantined` **不予归集**，即可确保平台主资金池 **100% 不被污染连坐**！

---

## 3. 区块重组（Reorg）防御与两阶段账本确认

公链在出块初期可能发生短暂分叉重组（Reorg），若在 `1` 个确认时就直接给大额订单发货或允许提现，攻击者可通过双花重组盗取商品。

1. **三态链上生命周期**：
   - **`Detected (0-conf / Early Block)`**：监听到交易上链，收银台 UI 立即从“等待付款”切换为“已检测到链上转账，正在确认区块 (`3/12`)”，瞬间消除用户付款后的焦虑感，防止用户重复点击转账；
   - **`Finalized (Confirmed)`**：达到该链预设的安全确认高度（或以太坊/Solana `finalized` 检查点），且通过 **两家独立 RPC 提供商交叉验证同一 `tx_hash`、区块哈希、`To` 地址、Token 合约地址（严防同名假币 Fake USDT 攻击！）与精确 `amount`** 后，正式推进 `PaymentIntent -> Succeeded` 并在账本记为 `Posted`；
   - **`ReorgRolledBack`**：在未达 `Finalized` 前每一新块校验父块哈希链（`parent_hash`），若发生分叉回退导致原交易脱落，自动回退确认计数重新监听，绝不误发货。
2. **强制校验官方 Token 合约白名单**：
   - 索引器**只认硬编码及治理签名的官方 Token 合约地址**（例如 Ethereum 主网 USDC 唯一合法合约 `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48`，精度 `6`），任何攻击者自行部署的同名 `USDC` 代币转账一律直接忽略并记录安全告警。

---

## 4. 锁汇窗口、少付（Underpaid）与多付（Overpaid）工程治理

链上转账由用户在自己的钱包（如 MetaMask / Phantom / 交易所提币）手动输入或扫码发起，极易发生“交易所提币扣了 `1 USDT` 手续费导致实际到账 `99 USDT`（应付 `100 USDT`）”的典型场景：

| 异常场景 | 判定条件 | 自动化标准处置策略 |
| :--- | :--- | :--- |
| **微量提币手续费尾差（Dust Underpayment）** | 差额在商户配置的免补容差内（如差额 `<= 0.5%` 且 `<= 1.00 USDC`） | 自动按商户容差策略核销通过（差额记入商户营销/通道折让科目），避免为几毛钱卡死大额订单 |
| **显著少付（Underpaid）** | 在 15 分钟锁汇窗口内实收 `< 应付 - 容差`（如应付 `100`，实收 `80`） | 状态置为 `RequiresAction (PartiallyPaid)`，原专属地址保持监听并立即展示/邮件推送**“已收 `80 USDC`，请在剩余时间内向同一地址补足 `20 USDC`”**；多笔链上 `tx_hash` 自动累加核销；超时未补足则触发原路退币流 |
| **多付（Overpaid）** | 实收 `> 应付`（如手滑多打了一个 0 或重复转了两笔） | 主订单按应付金额正常 `Succeeded` 发货；超出部分自动在账本记入 `CustomerOverpaymentLiability`（客户溢缴款负债），生成带 KYT 校验的原路退差额工单或经客户确认转为账户余额 |
| **超时晚到款（Late Payment after Quote Expiry）** | 波动币种（如 BTC/ETH）超过 15 分钟锁汇窗口后才到账 | 按到账时刻最新实时汇率重算：若折算法币价值仍覆盖订单金额则自动放行；若因币价下跌不足覆盖，则支持“一键补差价”或“扣除链上 Gas 后原路退回” |

---

## 5. 合规结算闭环（灵活本币 vs 稳定币结算）

商户可在后台按自身司法管辖区合规政策自由配置结算偏好：
1. **稳定币原币留存或提现（Crypto-to-Crypto）**：收到的 `USDC` 直接计入商户 `Posted:USDC` 账本余额，随时可提现至商户报备的企业多签冷钱包或用于支付全球 Web3 供应商；
2. **自动兑付法币结算（Crypto-to-Fiat Off-Ramp）**：通过持牌流动性与托管通道在日终（或满阈值实时）将干净的 `USDC` `1:1` 兑付为 `USD` / `EUR`，经 Wire / SEPA 打入商户传统对公银行账户，商户财务全程只需处理标准法币银行回单。

延伸阅读：[09. 跨境多币种财资、锁汇引擎与全球代付](09-fx-treasury-and-payouts.md) · [11. 全栈风控、AML 与链上 KYT 合规架构](11-risk-antifraud-aml-and-compliance.md)。
