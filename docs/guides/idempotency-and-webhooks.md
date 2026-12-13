# 幂等防重扣与异步 Webhook 验收：如何证明网络抖动不丢钱不重扣

线上支付最危险的两类工程缺陷是：**客户端超时重试导致用户被扣两次款**，以及**异步 Webhook 乱序/重复/伪造导致业务错误发货或账本二次入账**。上线任何新支付通道或商户接入层前，必须逐项跑通本指南中的五组对抗测试。

---

## 一、入站 API 幂等性四象限验收

准备同一商户密钥，围绕 `POST /v1/payment_intents/{id}/confirm` 执行以下四组请求：

| 用例 | 请求构造方式 | 预期 HTTP 状态与响应 | 底层必须核验的不变量 |
| :--- | :--- | :--- | :--- |
| **1. 正常串行重试** | 第一次确认成功后，用**完全相同**的 `Idempotency-Key` 与 JSON Body 再发 3 次 | `200 OK`，原样返回首次响应 JSON | 外部渠道仅收到 **1 次** 扣款请求；账本仅 **1 笔** 分录 |
| **2. 参数篡改拦截** | 复用刚才的 `Idempotency-Key`，但将请求体中的支付方式或金额改动 1 个字节 | `422 Unprocessable Entity` (`PAY_IDEMPOTENCY_PAYLOAD_MISMATCH`) | 拦截在入口层，原订单与账本不受任何影响 |
| **3. 毫秒级并发撞击** | 对模拟慢响应（延迟 2s）的沙箱卡，用 `10` 个并发线程同时发送同一 `Idempotency-Key` | **仅 1 个线程** 穿透执行并返回 `200`，其余 `9` 个线程立即收到 `409 Conflict` (`PAY_IDEMPOTENCY_IN_PROGRESS`) | 数据库仅产生 **1 条** `PaymentAttempt`，绝无并发双扣 |
| **4. 换通道级联安全** | 首张卡触发收单行 `503` 软失败，系统内部自动创建 `attempt_no = 2` 切备选通道成功 | `200 OK`，`PaymentIntent` 终态为 `succeeded` | `attempt#1` 与 `attempt#2` 拥有各自独立的确定性渠道单号 `pa_id` |

---

## 二、商户接收 Webhook 的安全验签与乱序幂等验收

支付平台向商户推送事件时，网络重传和跨协程并发投递会导致**重复送达**与**乱序送达**（例如 `charge.refunded` 或 `payment_intent.succeeded` 与前端查单并发到达）。

### 1. 签名防伪造与防重放校验清单
商户接收端处理每条 `POST /webhook` 请求时，必须按以下固定顺序执行，任何一步不通过立即丢弃并返回 `401`：

1. **读取原始字节流（Raw Body）**：严禁先用 Web 框架解析为 JSON 对象再重新序列化（键顺序或空格变化会导致 HMAC 不匹配）。
2. **解析 `Pay-Signature: t=<timestamp>,v1=<sig>` 并校验时间窗**：
   - 计算 `abs(now_unix_sec - t)`，若 **`> 300 秒`（5 分钟）** 直接拒绝，防止攻击者截获历史合法通知重放。
3. **常量时间比对 HMAC-SHA256**：
   - 计算 `expected = HMAC_SHA256(webhook_secret, "{t}.{raw_body}")`，使用常量时间比较函数（Constant-Time Compare）与头中的 `v1` 列表逐一比对（兼容密钥轮换期的双签名）。

### 2. 乱序与重复投递演练

| 注入异常场景 | 验收操作 | 商户与账本预期表现 |
| :--- | :--- | :--- |
| **同一成功事件重复投递 5 次** | 在控制台对同一 `evt_01J9...` 点击 5 次“重放 Webhook” | 商户凭 `Pay-Event-Id` 或订单终态幂等去重，均返回 `200 OK`，仅发放 **1 次** 权益 |
| **退款事件早于成功事件到达** | 模拟消费者秒退，先投递 `refund.succeeded` 再投递延迟的 `payment_intent.succeeded` | 状态机按领域版本号或前置依赖推进（或暂挂重试拉取最新 `PaymentIntent` 快照），最终状态收敛为已全额退款，不发生倒退为“已付款待发货” |
| **商户端点宕机 2 小时后恢复** | 停止商户接收服务 2 小时，期间完成 10 笔沙箱收款，随后恢复商户服务 | `pay-webhook` 按指数退避自动重推，10 条事件全部投递成功（`Delivered`），0 漏单 |

延伸阅读：[03. 统一支付核心模型与幂等架构](../03-domain-model-idempotency-and-routing.md) · [12. 可观测性与高可靠 Webhook 网关](../12-observability-webhooks-and-ops.md)。
