# 03. 统一支付核心模型、幂等防重与智能路由引擎

为了让商户用**同一套 API** 同时受理秒级授权的信用卡、需要扫码跳转的支付宝/e-CNY、T+2 到账的美国 ACH 银行借记以及等待区块确认的 USDC 稳定币，核心编排层必须在领域模型上将**“商户的收款意图”**与**“底层的某一次通道扣款尝试”**彻底拆开。

---

## 1. `PaymentIntent` 与 `PaymentAttempt` 双层解耦模型

### 1.1 为什么绝不能只设计一张“支付订单表”？
如果把商户订单与渠道流水塞进同一张表，会立刻遇到三个死结：
1. 用户第一次刷 Visa 卡因收单行 A 网络抖动报软错误，系统想在后台毫秒级无感切到备用收单行 B 重试——单表模型下外部请求流水号会被覆盖，一旦收单行 A 其实扣款成功就会造成**双倍扣款且无法对账**；
2. 用户先选了信用卡但 3DS 验证放弃，回到收银台改选 Apple Pay 或数字人民币扫码完成支付；
3. 加密货币场景下用户第一次转少了（少付 `80 USDC` / 应付 `100 USDC`），随后在有效期内补转了第二笔 `20 USDC`。

因此，Airdb Payment 严格采用 **`1 PaymentIntent : N PaymentAttempt`** 双层模型（完整字段字典见 [核心领域模型与状态机参考手册](reference/payment-models-and-state-machines.md)）：

- **`PaymentIntent`（支付意图 —— 面向商户与收银台）**：代表“向某客户收取某笔业务订单的指定金额（如 `100.00 USD`）”，在整个商业交易周期内 ID 唯一不变（`pi_01J9...`）。
- **`PaymentAttempt`（支付尝试 —— 面向路由与底层连接器）**：代表“针对某个 `PaymentIntent`，选定具体轨道、具体连接器（如 `adyen_eu` 或 `ecny_icbc`）发起的一次确定性外部交互（`pa_01J9...`）”。同一时刻最多只允许存在 **1 条活跃（非终态）** 的 `PaymentAttempt`。

### 1.2 统一支付意图状态机

```mermaid
stateDiagram-v2
    [*] --> RequiresPaymentMethod: 创建 PaymentIntent
    RequiresPaymentMethod --> RequiresConfirmation: 绑定卡 Token / 选定钱包或链
    RequiresConfirmation --> RequiresAction: 需 3DS2 挑战 / 展示二维码 / 钱包跳转 / 等待链上转账
    RequiresConfirmation --> Processing: 免密直连已提交渠道 (卡直通 / ACH / 子钱包快付)
    RequiresAction --> Processing: 用户完成前端交互或监听到首笔入账 (0-conf)
    RequiresAction --> RequiresPaymentMethod: 交互失败或放弃，允许换一种支付方式重试
    Processing --> RequiresCapture: 信用卡预授权成功 (capture_method = manual)
    Processing --> Succeeded: 资金扣款/区块确认达标 -> 触发复式账本入账
    Processing --> RequiresPaymentMethod: 软拒付且无可切换备通道，退回让用户换卡
    RequiresCapture --> Succeeded: 执行全额或部分请款 (Capture)
    RequiresCapture --> Canceled: 执行预授权撤销 (Void)
    RequiresPaymentMethod --> Canceled: 超时关闭或商户主动取消
    RequiresAction --> Canceled: 锁汇报价/二维码过期未付
    Succeeded --> [*]
    Canceled --> [*]
```

### 1.3 五类标准化前端交互动作（`NextAction`）
屏蔽全球上百种支付方式的 UI 差异，所有通道连接器返回给前端收银台 SDK 的下一步动作仅允许收敛为以下 5 种标准契约之一：

| `NextAction.type` | 典型触发轨道 | 前端收银台 SDK 标准行为 |
| :--- | :--- | :--- |
| `none` | 免 3DS 卡交易、MIT 周期扣款、e-CNY 已签约子钱包快付 | 无需额外交互，直接渲染成功或处理中状态 |
| `redirect_to_url` | 3DS2 Challenge 挑战页、支付宝/PayPal H5、欧洲 iDEAL/Open Banking | 跳转或内嵌渲染认证 URL，完成后跳回 `return_url` |
| `display_qr_code` | 微信 Native、支付宝主扫、数字人民币聚合码、巴西 Pix、泰国 PromptPay、新加坡 PayNow | 渲染带倒计时的标准二维码并订阅状态 WebSocket/轮询 |
| `invoke_client_sdk` | Apple Pay、Google Pay、微信小程序/App SDK、数字人民币 App 拉起 | 将签名参数包喂给宿主原生 SDK 拉起系统支付面板 |
| `await_bank_or_chain_transfer` | 专属 vIBAN/VAN 银行转账、USDC/USDT 链上专属地址、BTC Lightning Invoice | 展示收款虚拟银行账号/链上充值地址+金额+锁汇剩余倒计时 |

---

## 2. 全链路三层幂等防重架构（Zero Double-Charge）

分布式支付系统中“超时”是常态。为确保任何层级的重试都 **100% 不会重复扣款或重复出款**，系统在入口层、编排层与渠道层同时实施三道幂等护栏：

### 2.1 第一层：商户 API 入口幂等（`Idempotency-Key` + 请求指纹校验）
- 所有写接口（`POST /v1/payment_intents`、`confirm`、`capture`、`refunds`、`payouts`）强制要求请求头携带 `Idempotency-Key`（有效期默认 24 小时，持久化于强一致幂等表 `(merchant_id, endpoint, idempotency_key)` `UNIQUE` 约束）。
- **三种并发/重放命中分支**：
  1. **相同 Key + 不同请求体 SHA-256 摘要** → 立即返回 `422 Unprocessable Entity (PAY_IDEMPOTENCY_PAYLOAD_MISMATCH)`，防止客户端误复用旧 Key 发新订单；
  2. **相同 Key + 前序请求仍在执行中（`in_flight`）** → 返回 `409 Conflict (PAY_IDEMPOTENCY_IN_PROGRESS)`（附 `Retry-After: 1`），绝不并发打穿至下游渠道；
  3. **相同 Key + 前序请求已拿到确定性结果** → 直接原样回放保存的状态码与 JSON 响应体。

### 2.2 第二层：连接器出站确定性流水号（`pa_id` 绑定渠道幂等键）
- 向外部 PSP、收单行或银行网关发起请求时，**严禁在 HTTP 重试循环里现场生成随机 UUID**！
- 必须使用事前已落库的 `PaymentAttempt.id`（或其确定性映射，如 ISO 8583 的 `STAN + RRN`、微信/支付宝/e-CNY 的 `out_trade_no = pa_id`、SWIFT `pacs.008` 的 `UETR`）作为传给渠道的唯一幂等单号。即便网络在回包瞬间断开，后台查单或安全重发也指向渠道侧同一笔交易。

### 2.3 第三层：入站 Webhook / 对账单与账本过账幂等
- 外部渠道经常在 1 秒内并发推送多次同一交易的成功 Webhook，或“Webhook 通知”与“主动轮询查单”在同一毫秒返回成功。
- 状态推进采用**数据库乐观条件更新**（`UPDATE payment_attempts SET status = 'succeeded', version = version + 1 WHERE id = $1 AND status IN ('processing', 'requires_action')`），仅影响行数为 `1` 的唯一胜出线程在同一本地事务内写入 **`ledger_entries`（以 `(source_type, source_id, step)` 建唯一索引）** 与 **`outbox_events`**。

---

## 3. 多维智能路由引擎（Smart Routing & Cascading Failover）

针对全球多收单行接入场景（例如同时接了 Adyen EU、Stripe US、Checkout.com UK、银联国际香港与东南亚本地通道），`pay-router` 按 **“硬约束过滤 → 多目标打分排序 → 软拒付级联切换”** 三步在 `< 2ms` 内完成选路：

```mermaid
flowchart LR
    IN["待路由请求\nBIN=411111(FR) · EUR · 120.00"] --> F["Step 1: 硬约束过滤\n牌照国别 · 币种支持 · 支付方式 · 渠道熔断态"]
    F --> S["Step 2: 多因子加权评分\n① 本地收单亲和度 (+40)\n② 近 15m 同 BIN 段成功率 (+35)\n③ Interchange++ 综合费率成本 (+15)\n④ 商户合同保底量权重 (+10)"]
    S --> C1["首选通道: Acquirer_EU_Local"]
    C1 -->|"软拒付: 收单行超时 / 5xx / 要求升 3DS"| C2["级联备选: Acquirer_Global_Backup"]
    C1 -->|"硬拒付: 挂失盗卡 / 余额不足 / 非法卡号"| STOP["立即终止重试!\n返回结构化硬拒付码防卡组罚金"]
```

### 3.1 本地收单亲和度优先（Local-to-Local Matching）
- 通过实时维护的 8 位卡组 **BIN 表（Issuer Country / Card Brand / Funding Type / Commercial vs Consumer）** 识别发卡地：
  - 欧盟/英国发行的卡 → 优先路由至欧盟/英国本地收单主体（享 EEA 本地交换费并显著降低发卡行跨区风控误拦）；
  - 美国发行的卡 → 优先路由至美国本地收单主体（支持 AVS 邮编校验降费率）；
  - 日本 JCB / 中国银联卡 → 优先路由至对应直连本币通道。

### 3.2 自适应通道健康度与熔断（Sliding-Window Circuit Breaker）
- 按 `(connector_id, payment_method, issuer_country_bucket)` 维护近 5 分钟与 15 分钟无锁滑动窗口指标：
  - 当某通道连续出现 `HTTP 5xx` / 网络超时率 `> 15%`，或某发卡行在该通道的授权通过率突降超过基线 `25%` 时，自动将该通道降权至探索流量（`5%` 探针流量用于自动探测恢复），主流量瞬时切往健康备通道。

### 3.3 严格区分“软拒付可重试”与“硬拒付禁重试”（防卡组巨额罚单！）
Visa 与 Mastercard 对恶意反复重刷硬拒付卡（Excessive Retry）有极其严厉的罚款规则（单笔罚金至封禁商户号）。路由引擎严格依据 [统一状态码与拒付分类手册](reference/decline-and-reason-codes.md) 执行级联边界：

- **允许自动切备通道重试（`Retryable / Cascadable`）**：仅限**当前通道技术故障**（连接超时、渠道维护 `91 Issuer/Switch Inoperative`、通道限流，且已确认未产生扣款）或**发卡行要求升级 3DS 强认证（Soft Decline `65/1A` -> 原地升级触发 3DS2 Challenge）**；单笔 `PaymentIntent` 跨通道自动切换上限严格限制为 **最多 2 次**。
- **严禁任何自动重试（`Hard Decline — Do Not Retry`）**：卡号无效（`14`）、挂失卡/被盗卡（`41/43`）、发卡行明确永久拒绝（`04/07/57/R0/R1/R3 Stop All Recurring`）——系统立即终止级联并将该凭据标记为失效，防止商户与平台触发卡组惩罚。

延伸阅读：[04. 国际银行卡与信用卡收单架构](04-card-acquiring-pci-and-3ds2.md) · [核心领域模型与状态机参考手册](reference/payment-models-and-state-machines.md)。
