# 核心领域模型、金额精度与状态机参考手册

本手册定义 Airdb Payment 统一 API、内部事件总线与复式账本共用的核心数据结构、核心字段契约以及正向/逆向交易的合法状态迁移规则。

---

## 一、精确金额结构：`Money`

```rust
pub struct Money {
    /// 最小原子单位带符号整数（账本冲正与差额计算支持负值，支付下单请求必须 > 0）
    pub amount_minor: i128,
    /// ISO 4217 三位法币代码（"USD", "CNY", "JPY"）或受控数字资产代码（"E_CNY", "USDC", "BTC"）
    pub currency: CurrencyCode,
    /// 资产标准小数位数（如 JPY=0, USD/CNY=2, KWD=3, USDC=6, BTC=8, ETH=18）
    pub scale: u8,
}
```

**不变量校验规则**：
1. 算术加减仅允许在 `a.currency == b.currency && a.scale == b.scale` 时执行，且统一使用 `checked_add` / `checked_sub` 防溢出；
2. 费率与分账比例计算一律采用基点（Basis Points，`1 bps = 0.01% = 1 / 10_000`）整数乘除并配合银行家舍入或显式余数归属规则（**多方分账各子项之和必须严格等于母单总额，1 分钱尾差固定归入主收款方或平台调尾项**）。

---

## 二、收单双层核心对象：`PaymentIntent` 与 `PaymentAttempt`

### 1. `PaymentIntent`（支付意图 —— 1 笔商业订单对应 1 个意图）

| 字段名 | 类型 | 必填 | 说明 |
| :--- | :--- | :---: | :--- |
| `id` | `String` (`pi_...`) | 自动生成 | 全局唯一 ULID 主键（带时间序，便于索引分区） |
| `merchant_id` | `String` (`m_...`) | 是 | 归属认证商户 ID |
| `merchant_order_id` | `String` | 是 | 商户侧业务订单号（同一商户下可设唯一防重约束） |
| `pricing_money` | `Money` | 是 | 订单基准定价金额与币种 |
| `settlement_currency` | `String` | 否 | 期望清算入账币种（未传时默认按原币或商户默认本币入账） |
| `capture_method` | `"automatic" \| "manual"` | 否 | 默认 `"automatic"`（授权即请款）；酒店押金/预售/BNPL 设为 `"manual"` |
| `allowed_rails` | `Vec<String>` | 否 | 允许收银台展示的轨道列表（如 `["card", "apple_pay", "alipay", "ecny", "crypto_usdc"]`） |
| `status` | `IntentStatus` | 自动维护 | `requires_payment_method` / `requires_confirmation` / `requires_action` / `processing` / `requires_capture` / `succeeded` / `canceled` |
| `active_attempt_id` | `Option<String>` | 自动维护 | 当前唯一在途的 `pa_...` 引用 |
| `amount_capturable` / `amount_received` / `amount_refunded` | `i128` | 自动维护 | 可请款余额、实际已收总额、累计已退总额（满足 `0 <= amount_refunded <= amount_received`） |
| `split_rule` | `Option<SplitRule>` | 否 | 平台多方分账规则（实时分账或担保延迟分账） |
| `expires_at` | `Timestamp` | 否 | 意图关单截止时间（到期自动关闭在途二维码/锁汇单） |

### 2. `PaymentAttempt`（底层路由尝试 —— 1 个意图可关联 `1..N` 次尝试）

| 字段名 | 类型 | 说明 |
| :--- | :--- | :--- |
| `id` | `String` (`pa_...`) | 全局唯一尝试单号，**直接作为发往外部渠道的幂等外部单号（`out_trade_no` / `UETR` 种子）** |
| `intent_id` | `String` (`pi_...`) | 关联父级 `PaymentIntent` |
| `attempt_no` | `u16` | 从 `1` 递增；级联容灾重试时自动生成 `attempt_no = 2` |
| `rail` & `connector_id` | `String` | 轨道（`"card"` / `"bank_rtp"` / `"wallet"` / `"ecny"` / `"crypto"`）与具体通道实例 ID（如 `"adyen_eu_01"`） |
| `presentment_money` | `Money` | 本次尝试向付款人实际展示与扣款的本币/稳定币金额 |
| `fx_quote_id` | `Option<String>` | 跨币种时的锁汇凭证 ID（`fxq_...`） |
| `payment_method_token` | `Option<String>` | `pay-vault` 无敏卡令牌 `pm_tok_...` 或 e-CNY 子钱包协议号 / ACH `mandate_id` |
| `deposit_target` | `Option<DepositTarget>` | 虚拟银行户 `vIBAN` 或链上派生专属收款地址 + 链网络标识 |
| `connector_txn_id` | `Option<String>` | 外部渠道回执流水号（收单行 `pspReference` / 微信 `transaction_id` / 链上 `tx_hash`） |
| `next_action` | `Option<NextAction>` | 返回给前端 SDK 的下一步交互载荷 |
| `reason_code` & `raw_connector_code` | `Option<String>` | 标准化原因码（如 `PAY_CARD_INSUFFICIENT_FUNDS`）与渠道原始返回码（如 ISO 8583 `"51"`） |
| `ledger_tx_id` | `Option<String>` | 成功入账后绑定的复式账本事务编号（强唯一，防二次过账） |

---

## 三、逆向与出款状态机合法迁移表

### 1. 退款状态机（`Refund`：`rf_...`）
- `RefundCreated`（本地事务预先从商户 `Available` 账本扣减冻结退货资金；若商户可用余额不足且未开启垫资，直接同步拒绝退款）
- `→ RefundSubmitted`（已向原渠道发出原路退货，或针对链上收款已提交离线 MPC 签名队列）
- `→ RefundSucceeded`（收到渠道退款成功通知或日终账单确认，正式冲销在途冻结）
- `→ RefundFailed`（如原卡已注销退回失败：自动在复式账本冲正恢复商户余额，并标记支持改走替补线下/银行转账退还流程）

### 2. 拒付争议状态机（`Dispute`：`dp_...`）
- `WarningNeedsResponse`（早期预警 RDR/Ethoca：自动退款化解则转 `WarningClosed`）
- `→ NeedsResponse`（正式一轮拒付：账本立即冻结争议本金 + 争议手续费）
- `→ UnderReview`（已自动/人工提交 3DS2、物流、IP 与履约抗辩证据包，等待发卡行 30~75 天裁决）
- `→ Won`（抗辩胜诉：资金返还，解冻商户争议本金） / `Lost`（败诉或放弃抗辩：永久核销争议冻结金）

### 3. 代付出款状态机（`PayoutOrder`：`po_...`）
- `PayoutCreated`（扣减冻结商户可用余额 + 收款人 AML/KYT 筛查）
- `→ AwaitingApproval`（命中大额或新账号风控规则时等待 Maker-Checker 审批）
- `→ PayoutSubmitted`（已发往银行/钱包/链签名器；**若遇网络超时进入 `PayoutUnknown` 锁定查单，严禁重发！**）
- `→ PayoutSucceeded`（清算成功 / 链上终局确认） / `PayoutBounced`（银行退汇如账号户名不符：凭退汇电子回单冲正恢复商户可用余额）

相关文档：[03. 统一支付核心模型与智能路由](../03-domain-model-idempotency-and-routing.md) · [统一状态码与拒付分类参考](decline-and-reason-codes.md)。
