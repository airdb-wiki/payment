# 10. 不可篡改复式记账账本与自动化三方对账架构

在金融级支付系统中，**“业务订单状态显示成功”绝不等于“钱算清楚了”**。任何通过 `UPDATE merchant_wallets SET balance = balance + 97.10` 直接修改余额字段的系统，在面对并发部分退款、跨币种换汇、通道阶梯返佣、跨日清算时差和拒付追索时，必然走向账实不符与审计灾难。

Airdb Payment 以 **不可篡改多币种复式记账账本（Immutable Double-Entry Ledger）** 为全平台唯一资金真相源（Single Source of Financial Truth）。

---

## 1. 金额精度与核心会计恒等式

### 1.1 全栈 `i128` 最小原子单位算术（兼容法币与 18 位链上资产）
所有账本分录金额统一采用 **带符号 128 位整数 `i128`（最大约 `1.7 × 10^38`）+ 显式资产代码 + 精度 `scale`**，一套账本内核无缝兼容全球所有法币与加密资产：

| 货币 / 资产类别 | 代表代码 | 标准精度 (`scale`) | 1 个标准单位对应的账本原子整数 (`amount_minor`) |
| :--- | :--- | :---: | :--- |
| 零小数法币 | `JPY` · `KRW` · `VND` | `0` | `1 JPY` = `1` |
| 二位小数主流法币与 e-CNY | `USD` · `EUR` · `CNY` · `e-CNY` · `GBP` · `HKD` | `2` | `1.00 USD` = `100` |
| 三位小数中东法币 | `KWD` · `BHD` · `OMR` | `3` | `1.000 KWD` = `1_000` |
| 主流链上稳定币与 BTC | `USDC` · `USDT` (`6`) / `BTC` (`8`, Satoshi) | `6` / `8` | `1 USDC` = `1_000_000`；`1 BTC` = `100_000_000` |
| EVM 原生资产 | `ETH` (Wei) | `18` | `1 ETH` = `1_000_000_000_000_000_000` |

### 1.2 标准五大会计科目体系（Chart of Accounts）
遵循会计复式记账原理：
- **资产类（`Asset`）与费用类（`Expense`）**：**借增贷减**（Debit `+`, Credit `-`）；
- **负债类（`Liability`）、权益类（`Equity`）与收入类（`Revenue`）**：**贷增借减**（Credit `+`, Debit `-`）。

| 科目编码前缀 | 会计分类 | 核心子科目示例 | 业务含义 |
| :--- | :---: | :--- | :--- |
| `1100:Asset:ChannelClearing:<Conn>` | 资产 | `Asset:ChannelClearing:Adyen_EU` | 渠道已扣款成功、尚未打入平台托管银行户的**渠道应收在途款** |
| `1200:Asset:SafeguardingBank:<Bank>` | 资产 | `Asset:SafeguardingBank:JPM_USD` / `MPC_USDC` | 平台客户备付金/保障银行物理专户或链上归集库真实存款 |
| `2100:Liability:MerchantPending:<M>` | 负债 | `Liability:MerchantPending:m_881:USD` | 应付商户**在途未到期结算余额**（如 ACH 观察期或 `T+2` 结算周期内，不可提现） |
| `2200:Liability:MerchantAvailable:<M>` | 负债 | `Liability:MerchantAvailable:m_881:USD` | 应付商户**已清算可用余额**（可随时提现、代付、退货扣减） |
| `2300:Liability:MerchantReserve:<M>` | 负债 | `Liability:MerchantReserve:m_881:USD` | 滚动风险保证金（Rolling Reserve）与**拒付争议冻结户（Dispute Hold）** |
| `4100:Revenue:PlatformFee` | 收入 | `Revenue:PlatformFee:Acquiring` / `FX_Spread` | 平台向商户收取的支付手续费收入与换汇点差毛利 |
| `5100:Expense:ChannelCost` | 费用 | `Expense:ChannelCost:Adyen_Interchange` / `Chain_Gas` | 应付底层卡组/收单行的通道成本与链上归集 Gas 成本 |

---

## 2. 核心交易生命周期标准会计分录模板

每一笔账本事务（`LedgerTransaction`）由 `2 ~ N` 条分录（`LedgerEntry`）组成，数据库层强约束同一 `tx_id` 下**每种货币的 `SUM(debit) == SUM(credit)`**：

### 场景 A：消费者刷卡成功 `100.00 USD`（平台收商户 `2.90% + 0.30 = 3.20 USD`，底层通道预估成本 `1.80 USD`）
- **借（Debit `+`）** `1100:Asset:ChannelClearing:Adyen_US`：`10_000` (`100.00 USD` 应收渠道款增加)
- **借（Debit `+`）** `5100:Expense:ChannelCost:Adyen_US`：`180` (`1.80 USD` 通道成本确认)
- **贷（Credit `+`）** `2100:Liability:MerchantPending:m_01:USD`：`9_680` (`96.80 USD` 商户在途净额增加)
- **贷（Credit `+`）** `4100:Revenue:PlatformFee:Acquiring`：`320` (`3.20 USD` 平台手续费收入确认)
- **贷（Credit `+`）** `1100:Asset:ChannelClearing:Adyen_US_FeePayable`：`180` (`1.80 USD` 渠道扣费抵减项)
> 核验：借方合计 `10,180` == 贷方合计 `10,180`，分毫闭合！

### 场景 B：`T+2` 收到收单行银行打款净额 `98.20 USD` 并与对账单勾稽通过，同时释放商户可用额度
1. **银行实际资金到账分录**：
   - **借（Debit `+`）** `1200:Asset:SafeguardingBank:Citi_USD`：`9_820`
   - **借（Debit `+`）** `1100:Asset:ChannelClearing:Adyen_US_FeePayable`：`180`
   - **贷（Credit `-`）** `1100:Asset:ChannelClearing:Adyen_US`：`10_000`（渠道在途应收清零！）
2. **商户在途转可用结转分录**：
   - **借（Debit `-`）** `2100:Liability:MerchantPending:m_01:USD`：`9_680`
   - **贷（Credit `+`）** `2200:Liability:MerchantAvailable:m_01:USD`：`9_680`

### 场景 C：跨币种换汇（商户将 `1,000.00 EUR` 按锁汇价 `1.0800` 换为 `1,080.00 USD`）
跨币种事务通过**双币种桥接清算科目（`FXPositionBridge`）**保持每个币种内部各自借贷绝对平衡：
- **EUR 腿**：借 `Liability:MerchantAvailable:m_01:EUR` `100_000` / 贷 `Equity:FXPositionBridge:EUR` `100_000`；
- **USD 腿**：借 `Equity:FXPositionBridge:USD` `108_000` / 贷 `Liability:MerchantAvailable:m_01:USD` `108_000`。

---

## 3. 大促高并发“热点商户账户”无锁分片设计（Hot-Account Sharding）

黑色星期五或头部大商户秒杀活动期间，如果同一商户每秒涌入 `5,000` 笔成功入账，全部去抢 `Liability:MerchantPending:m_top1:USD` 同一行余额快照锁，会导致严重的行锁排队。

- **入账（Credit）分片打散**：对标记为高频的账户自动启用 `K` 个物理子分片（默认 `K = 16` 或 `64`，如 `...:shard_00` ~ `...:shard_15`），收款入账按 `hash(payment_attempt_id) % K` 均匀路由到不同分片行，单商户入账吞吐线性扩展至 **数万 TPS**；
- **出款/退款（Debit）确定性扣减**：查询总可用余额时对 `K` 个分片求 `SUM`（内存缓存 + 数据库聚合 `< 0.5ms`）；执行大额提现扣款时优先扣减余额充足的分片，必要时在单事务内按分片序号升序（**严格升序加锁彻底杜绝死锁**）合并扣减。

---

## 4. `T+0` 流式 + `T+1` 批式自动化三方对账引擎（`pay-recon`）

对账是支付系统的生命线。任何外部回调都可能造假或遗漏，**只有跟银行/卡组/钱包/区块链的日终资金清算单逐笔勾稽一致，才算真正平账**。

```mermaid
flowchart TB
    A["数据源 1：业务交易单\n(PaymentAttempt / Refund / Payout)"]
    B["数据源 2：内部复式账本\n(1100:ChannelClearing 明细流水)"]
    C["数据源 3：外部渠道权威清算单\n(经 pay-file-gateway 固定单 IP 拉取:\n安全 SFTP 主力 · 遗留 FTP/FTPS 隔离核验\nSWIFT camt.053 · 链上区块快照)"]

    A & B & C --> ENG["pay-recon 三方双阶段勾稽引擎\n按渠道唯一流水号 / UETR / tx_hash 哈希连接"]
    ENG -->|"三方状态 & 金额 & 币种 & 费率完全一致 (99.9%+)"| OK["标记 Reconciled\n自动触发在途转已清算结转"]
    ENG -->|"落入日切跨日窗口 (±15m)"| ROLL["自动归入 RollingWindow 挂账池\n次日账单到达自动二次核销 (消除 95% 假差错报警!)"]
    ENG -->|"真实差异"| DIFF["自动分类生成差错工单 & P0/P1 告警"]
    DIFF --> D1["长款 (渠道有成功 · 我方为关闭/无单)\n=> 校验后自动原路退回或审批补单"]
    DIFF --> D2["短款 (我方为成功 · 渠道未收款!)\n=> P0 最高告警! 立即冻结关联商户提现并核查验签漏洞"]
    DIFF --> D3["手续费尾差 (四舍五入 ±0.01)\n=> 落入阈值内自动记入 RoundingDiff 调平科目"]
```

> **账单文件安全摄入前置条件**：外部银行与老牌收单行的日终清算文件大多通过 **`SFTP`**（以及部分传统银行遗留的 **`FTP` / `FTPS`**）下发，且对拉取端有严格的 **`/32` 固定单 IP 白名单限制**。所有账单文件必须先经过 `pay-file-gateway` 完成固定源 IP 传输、`.ok` 就绪哨兵检测、首尾汇总行（`total_count` / `total_amount`）闭合核验与 WORM 原件存证后，才允许进入 `pay-recon` 引擎，彻底杜绝因拉取到“写了一半的残缺 FTP 账单”而误触发全站短款熔断（详见 [13. 金融网络边界、单 IP 白名单与 SFTP/FTP 文件网关](13-network-ip-whitelist-auth-and-file-gateway.md)）。

延伸阅读：[日终三方对账与长短款演练指南](guides/reconciliation-acceptance.md) · [账本与对账差错排障手册](runbook-ledger-and-reconciliation.md)。
