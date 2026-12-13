# 沙箱入门：端到端走通首笔多轨收款与账本核验

无论底层最终由信用卡、本地实时银行网、移动钱包、数字人民币还是链上稳定币完成交割，商户服务端与 Airdb Payment 的交互始终遵循固定的四步闭环：**幂等创建支付意图（`PaymentIntent`）→ 客户端绑定凭据并执行 `NextAction` → 服务端验签消费异步 Webhook → 核对复式账本借贷平衡分录**。

---

## 第一步：幂等创建支付意图（`PaymentIntent`）

在商户后端收到业务订单（如订单号 `ord_20261213_001`，金额 `49.90 USD`，即最小原子单位 `4990`）时发起创建请求。必须携带与该业务动作唯一绑定的 `Idempotency-Key`：

```http
POST /v1/payment_intents HTTP/1.1
Host: api.pay.airdb.local
Authorization: Bearer sk_test_merchant_demo
Idempotency-Key: idem_ord_20261213_001_create
Content-Type: application/json

{
  "merchant_order_id": "ord_20261213_001",
  "pricing_money": {
    "amount_minor": 4990,
    "currency": "USD",
    "scale": 2
  },
  "capture_method": "automatic",
  "allowed_rails": ["card", "apple_pay", "bank_rtp", "alipay", "ecny", "crypto_usdc"],
  "return_url": "https://shop.example.com/checkout/return"
}
```

预期返回 `201 Created`，此时状态为 `requires_payment_method`，尚未创建任何外部渠道扣款请求，账本分录数为 `0`：

```json
{
  "id": "pi_01J9Z8M4K2N6P8Q0R2S4T6V8W0",
  "status": "requires_payment_method",
  "client_secret": "pi_01J9Z8M4K2N6P8Q0R2S4T6V8W0_secret_x9a2...",
  "pricing_money": { "amount_minor": 4990, "currency": "USD", "scale": 2 }
}
```

---

## 第二步：确认支付并观察不同轨道的 `NextAction`

前端收银台用 `client_secret` 提交用户选定的支付方式后，编排层生成首条 `PaymentAttempt`（`pa_...`），按轨道特征返回标准化 `next_action`：

| 测试传入的支付方式 | 沙箱测试凭据 | 预期返回的 `status` 与 `next_action.type` | 证明了什么 |
| :--- | :--- | :--- | :--- |
| 免 3DS 国际信用卡 | `pm_tok_test_visa_4242` | `succeeded`，`next_action.type = "none"` | 隔离 Vault 解引用与同步授权请款闭环通畅 |
| 欧盟强认证信用卡 | `pm_tok_test_visa_3220` | `requires_action`，`redirect_to_url` | 动态 3DS2 挑战跳转与回跳收敛机制生效 |
| 数字人民币 / 支付宝扫码 | `rail = "ecny"`（主扫） | `requires_action`，`display_qr_code` | 二维码载荷生成与后台阶梯查单轮询已启动 |
| Base 链 USDC 稳定币 | `rail = "crypto_usdc"`, `network = "base"` | `requires_action`，`await_bank_or_chain_transfer` | 在线零私钥派生出专属订单收款地址并锁定 15 分钟 `FxQuote` |

---

## 第三步：核验异步 Webhook 与复式账本恒等分录

切勿仅凭前端页面回跳（`return_url`）给用户发货——用户随时可能在付款成功瞬间关闭浏览器。服务端必须以验签通过的 `payment_intent.succeeded` Webhook（或后台主动查单接口返回的 `status == "succeeded"`）作为唯一发货依据。

交易进入 `succeeded` 后，立即调用账本查询接口验证该笔 `PaymentAttempt` 关联的复式记账事务：

```http
GET /v1/ledger/transactions?source_id=pa_01J9Z8M9A1B2C3D4E5F6G7H8J9 HTTP/1.1
Host: api.pay.airdb.local
Authorization: Bearer sk_test_merchant_demo
```

### 验收通过的三个必检证据
1. **幂等重放零副作用**：用完全相同的 `Idempotency-Key` 重复发送第一步或确认请求，返回相同 `pi_...` 且 `PaymentAttempt` 数量不增加。
2. **无明文敏感凭据落盘**：检查订单详情、Webhook 载荷与应用日志，仅含 `pm_tok_...`、卡后四位 `4242` 与 `card_fp_...`，**0 明文卡号、0 CVV**。
3. **账本借贷分毫守恒**：返回的 `ledger_entries` 中，`1100:Asset:ChannelClearing` 借方金额严格等于 `2100:Liability:MerchantPending`（商户待结算净额）与 `4100:Revenue:PlatformFee`（平台手续费）贷方之和，差值为 **`0`**。

**下一步**：[幂等防重扣与异步 Webhook 验收](idempotency-and-webhooks.md) · [多币种定价与锁汇验收](multi-currency-and-fx.md) · [五大轨道能力参考矩阵](../reference/rail-capability-matrix.md)。
