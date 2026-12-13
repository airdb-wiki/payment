# 12. 可观测性、可靠 Webhook 网关、混沌演练与高可用运维架构

支付基础设施直接承载企业现金流，其工程可靠性标准远高于普通互联网业务：**外部收单行随时可能局部抖动、商户接收 Webhook 的服务器随时可能重启宕机、任何单机房故障都绝不允许丢失哪怕一笔已扣款账本分录（`RPO = 0`）**。

---

## 1. 全链路资金可观测性与四大实时告警红线

### 1.1 五码合一全链路穿透追踪
每一笔交易在日志、指标、分布式 Trace（W3C `traceparent`）与管理控制台中统一建立多维索引，支持客服或值班 SRE 用任意一个外部凭证 **1 秒反查完整生命周期瀑布图**：
- 商户业务单号 `merchant_order_id` & 幂等键 `idempotency_key`
- 平台意图号 `pi_...` & 路由尝试号 `pa_...`
- 卡组串联号 `network_transaction_id` / `ARN`（收单行参考号，供持卡人找发卡行查退款去向）
- 银行全球追踪号 `UETR`（ISO 20022 36 位 UUID）
- 区块链交易哈希 `tx_hash` & 派生收款地址

### 1.2 核心金融黄金监控红线（Automated Alerting & Circuit Breaking）

| 监控维度 | 核心指标名称 | 触发阈值（示例） | 系统自动自愈 / 值班响应动作 |
| :--- | :--- | :--- | :--- |
| **账本恒等试算平衡** | `pay_ledger_imbalance_detected_total` | **`> 0`（哪怕差 1 最小原子单位！）** | **P0 最高级别熔断告警**：立即冻结涉事商户自动提现，锁定异常事务上下文交由账本核心组排查 |
| **分通道/发卡国授权通过率** | `pay_auth_acceptance_rate{connector,bin_country}` | 较过去 7 天同时段基线突降 `> 15%`（且样本 `>= 50`） | `pay-router` 自动将该连接器在对应国别的路由权重降级切换至健康备选收单行 |
| **入站成功但未过账积压** | `pay_attempt_succeeded_unposted_age_secs` | `> 30s` | 触发事务补偿巡检 Worker 重推过账，防用户体验“扣款后权益未到账” |
| **三方日终对账短款** | `pay_recon_shortfall_count` | **`> 0`（我方成功、渠道无收款记录）** | **P0 安全与财务联合告警**：自动暂停关联批次结算，核查是否存在回调验签绕过或沙箱/生产密钥混用 |

---

## 2. 企业级高可靠双向 Webhook 网关（`pay-webhook`）

异步通知是连接渠道、支付平台与商户业务系统的主动脉，分为**入站渠道回调网关**与**出站商户通知引擎**两部分：

```mermaid
sequenceDiagram
    participant CH as 外部支付渠道 (Adyen / 微信 / 银行 / 链索引器)
    participant IN as 入站 Webhook 网关
    participant DB as 核心数据库 (状态机 + 账本 + Outbox 表)
    participant OUT as 出站投递 Worker 集群
    participant M as 商户业务回调端点 (https://merchant.com/webhook)

    CH->>IN: 1. 推送支付结果通知
    Note over IN: ① 强制校验渠道非对称签名 / mTLS / HMAC\n② 原始报文落盘归档 (便于排障重放)\n③ 秒回渠道 200 OK 防渠道超时风暴
    IN->>DB: 2. 单本地事务原子执行:\n• 乐观锁推进 PaymentAttempt & PaymentIntent\n• 写入平衡复式账本分录\n• 插入 outbox_events 待投递事件 (0 漏发保证!)
    DB-->>OUT: 3. 轮询 / CDC 消费 outbox_events
    OUT->>M: 4. POST JSON + 请求头 Pay-Signature: t=1765...,v1=<hmac>
    alt 商户返回 2xx (<= 5s)
        M-->>OUT: 200 OK -> 标记 Delivered
    else 商户返回 5xx / 超时
        M--xOUT: 失败 -> 按指数退避重试 (10s -> 1m -> 5m -> 30m -> 2h ... 持续 72h)\n超限转入 DeadLetter 并邮件告警商户，支持控制台一键重放
    end
```

### 商户侧 Webhook 安全验签与防重放标准契约
出站发往商户的每条通知均携带：
- `Pay-Event-Id: evt_01J9...`（全局唯一事件 ID，商户侧以此做消费幂等去重）；
- `Pay-Signature: t=<unix_timestamp>,v1=<hex(HMAC_SHA256(webhook_secret, "<timestamp>.<raw_json_body>"))>`（支持新旧双密钥并存平滑轮换 `v1=... , v1=...`）；
- **强制防重放约束**：要求商户 SDK 校验当前服务器时间与 `t` 的偏差在 **`±300 秒`** 以内，且必须使用**未经 JSON 反序列化重排的原始字节流（Raw Body）**计算 HMAC。
- **反 SSRF 出站安全防护**：商户在后台配置的自定义 Webhook URL 必须经过严格反 SSRF 网关（如部署 **Ferry Egress** 开启 `block_private_ips = true`）隔离转发，彻底封死攻击者把 Webhook URL 填成 `http://169.254.169.254/...` 或内网管理端口探测云元数据的漏洞！

---

## 3. 全轨道沙箱仿真与混沌故障注入（Chaos & Sandbox Simulator）

真实银行网与区块链主网无法随意模拟“银行退票”“卡组拒付”或“区块分叉重组”。系统内置与生产代码完全同构的 **`test_` 确定性魔术凭据沙箱（Magic Test Credentials）**：

| 测试目标场景 | 沙箱确定性触发凭证（示例） | 自动模拟的端到端系统行为 |
| :--- | :--- | :--- |
| 卡免密秒过 vs 强制 3DS2 挑战 | 测试卡尾号 `4242`（秒过）/ `3220`（拉起 3DS2 模拟页） | 完整走通前端 SDK `NextAction` 跳转与 `ECI=05` 回调 |
| 软拒付自动级联切通道 | 测试卡尾号 `9991` | 首选模拟通道返回 `503`，验证 `pay-router` 自动创建第 2 条 `PaymentAttempt` 在备通道扣款成功 |
| 银行 ACH `T+2` `R01` 余额不足退票 | 测试路由号 `110000000` + 账号尾号 `0001` | 当天返回 `Processing` 记入 `Pending` 账本，并可通过调试 API 立即快进触发 `R01` 退票冲正分录 |
| 拒付争议（Chargeback）全周期 | 测试卡尾号 `0019` | 入账后自动生成一条 `15 USD` 争议费 + 本金冻结事件，演练抗辩材料上传与胜诉解冻/败诉核销 |
| 链上少付补差与区块 Reorg | 测试网/本地模拟链发 `amount < expected` 或触发 `simulate_reorg` | 验证 `PartiallyPaid` 补款累加核销与未达终局前分叉回退保护 |

---

## 4. 多地域高可用与容灾基线（RPO = 0, RTO < 60s）

1. **核心数据库与账本强一致同城多可用区同步复制**：
   - `payment_intents`、`payment_attempts`、`idempotency_records`、`ledger_transactions` 与 `outbox_events` 开启同步流复制（至少 1 个跨可用区同步备库确认落盘才返回事务提交成功），保证单机房断电或光缆中断时 **已确认交易与账本 `RPO = 0`（零数据丢失）**。
2. **连接器无状态多活与多边缘网关接入**：
   - 接入层与连接器层 100% 无本地状态，可跨地域水平弹性伸缩；某云厂商出口网络异常时，流量秒级切往异地可用区出口。
3. **密钥轮换零停机**：
   - `pay-vault` 数据加密密钥（DEK/KEK）、商户 API Key 与 Webhook 签名密钥均支持带版本号的双密钥重叠窗口轮换（旧密文在线惰性重加密、后台批量渐进迁移），全程零停机窗口。

延伸阅读：[端到端走通首笔多轨收款](guides/quickstart.md) · [收单与渠道链路排障手册](runbook-payin-and-channel-troubleshooting.md) · [账本与对账差错排障手册](runbook-ledger-and-reconciliation.md)。
