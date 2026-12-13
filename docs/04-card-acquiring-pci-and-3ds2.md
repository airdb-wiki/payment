# 04. 国际银行卡与信用卡收单架构（PCI-DSS Vault、Network Token 与 3DS2）

国际与本地银行卡（信用卡 Credit、借记卡 Debit、预付卡 Prepaid、企业商务卡 Commercial）依然是欧美、日韩、澳新及跨境 SaaS/电商交易额占比最高的支柱轨道。本架构全面覆盖 **Visa、Mastercard、UnionPay（银联境内/国际）、American Express、JCB、Discover/Diners** 六大国际卡组，以及法国 **Cartes Bancaires**、德国 **Girocard**、澳洲 **EFTPOS** 等高渗透率本地借记卡网络。

---

## 1. PCI-DSS v4.0 最小化边界设计：`pay-vault` 卡号隔离保险箱

若主干业务服务接触明文主账号（PAN，13~19 位卡号）或安全码（CVV2/CVC2），整套微服务集群、日志管道和数据库都会被划入 **PCI-DSS CDE（持卡人数据环境）**，合规审计成本极高且存在拖库泄露风险。

Airdb Payment 采用 **前端直传隔离箱 + 出站代理透明解引用（Outbound Proxy Detokenization）** 架构，使核心支付编排器 **100% 脱离明文卡号**：

```mermaid
sequenceDiagram
    participant U as 持卡人浏览器 / App
    participant HF as Hosted Fields Iframe (vault.pay.domain)
    participant V as pay-vault (独立 PCI CDE 网络域 + KMS/HSM)
    participant CORE as pay-core / pay-router (非 CDE 普通业务域)
    participant ACQ as 收单行网关 (Adyen / Checkout / 直连 ISO8583)

    U->>HF: 1. 输入 PAN + 有效期 + CVV
    HF->>V: 2. TLS 1.3 直传敏感卡要素
    Note over V: 校验 Luhn 模 10 & BIN 查表\nDEK AES-256-GCM 信封加密存储 PAN\nCVV 仅存短期内存缓存 (TTL 15m，严禁落盘!)
    V-->>HF: 3. 返回无敏令牌 pm_tok_01J9... + 卡前6后4 + BIN 画像
    HF-->>U: 4. 提交业务下单 (仅携带 pm_tok_01J9...)
    U->>CORE: 5. POST /v1/payment_intents/{id}/confirm (pm_tok_01J9...)
    CORE->>V: 6. 经双向 mTLS 发送收单行报文模板 (内含 {{pan}} 占位符)
    Note over V: 校验目标收单行白名单域名\n在内存内替换 {{pan}}/{{cvv}} 并转发，响应回传前擦除回显卡号
    V->>ACQ: 7. 发起授权请求
    ACQ-->>CORE: 8. 返回授权码 / 3DS2 参数 / 标准化结果
```

### 三个关键安全不变量
1. **CVV/CVC 绝对零持久化**：遵循 PCI-DSS 铁律，卡片背面安全码仅在首次授权前暂存于 `pay-vault` 纯内存加密槽（最多 15 分钟，授权完成立即销毁），任何数据库、备份或日志严禁落盘。
2. **卡指纹跨商户去重与防薅羊毛（`card_fingerprint`）**：`pay-vault` 使用 HSM 内部 Pepper 计算 `HMAC-SHA256(pepper, normalized_pan)` 输出不可逆 `card_fp_...`，供风控引擎在不看明文卡号的前提下识别“同一张卡注册 50 个账号刷试用额度”或跨账号关联欺诈。
3. **卡组网络令牌化（Network Tokenization：Visa VTS / Mastercard MDES）**：
   - 绑卡成功后，`pay-vault` 异步向卡组申请专属域名绑定的 **DPAN（设备/商户专属网络令牌）+ 单次交易动态密文（Cryptogram / TAVV）**；
   - **双重核心收益**：① 当用户实体卡丢失换新卡或到期续卡时，卡组自动在云端更新底层映射（联动 Account Updater），**订阅扣款零中断**；② 网络令牌交易在全球主流发卡行的授权通过率平均高出普通 FPAN **3% ~ 5%**，且在部分地区享受更低卡组费率。

---

## 2. EMV 3DS 2.2 与欧盟 PSD2 SCA 动态免密豁免引擎

无脑对所有交易开启 3DS 验证会导致转化率暴跌 10%~20%（用户收不到短信或放弃跳转）；而完全不开 3DS 则在欧盟/英国/印度/日本会被发卡行直接拒付（Soft Decline `65/1A`），且一旦发生盗刷由**商户承担 100% 拒付赔付责任**。

系统内置 **动态 3DS2 决策矩阵**：

| 流量与发卡行区域 | 风险与合规判定条件 | 3DS2 路由策略 | 欺诈拒付责任归属（Liability Shift） |
| :--- | :--- | :--- | :--- |
| **EEA / UK（强监管 SCA 区）** | 金额 `< 30 EUR` 且累计免密未超限，或平台整体欺诈率极低符合 **TRA（交易风险分析豁免，最高至 `250~500 EUR`）** | 请求报文中携带 `sca_exemption = "tra" \| "low_value"` 直发授权；若发卡行返回 `Soft Decline 65`，**0 感知原地切入 3DS2 流程** | 申请豁免方承担（用低欺诈率换高转化率） |
| **EEA / UK / 印度 / 日本** | 首次绑卡（CIT）、高客单价或未命中豁免条件 | 走 **3DS 2.2 SDK 采集 100+ 设备/浏览器特征**：90% 低风险请求触发发卡行 **Frictionless（无感静默通过）**，仅高疑请求弹出 **Challenge（App 生物识别/OTP）** | **转移至发卡行**（ECI `05`/`02`） |
| **北美 / 拉美 / 东南亚（非强制区）** | `pay-risk` 评分 `< 40`（低风险老客 + AVS 账单邮编匹配） | 直接走非 3DS 极速授权（`Friction-Zero`），最大化结账转化率 | 商户侧承担 |
| **全球任意地区** | `pay-risk` 评分 `40 ~ 75`（中高风险：新设备、跨国 IP 与发卡国不符、高变现虚拟商品） | **主动强制拉起 3DS2**，利用发卡行持卡人本人认证过滤盗卡团伙并转移欺诈拒付责任 | **转移至发卡行** |

---

## 3. 首次持卡人交易（CIT）与商户周期扣款（MIT）凭据串联

针对 SaaS 订阅、自动续费、出行后付费（先乘车后扣款）与 AI Token 按量自动充值场景，卡组严格要求区分 **CIT（Customer-Initiated Transaction）** 与 **MIT（Merchant-Initiated Transaction）**：

1. **首次签约（CIT）**：持卡人在场完成首次付款（或通过 `SetupIntent` 完成 `0` 元预授权 + 3DS2 强认证），必须明确传入 `setup_future_usage = "off_session"`；收单行返回卡组级全局唯一追踪号 **`network_transaction_id`（Visa `TID` / Mastercard `Banknet Reference Number`）**，持久化绑定在 `PaymentMethod` 上。
2. **后续离场自动扣款（MIT）**：当月度账单到期时，商户后端直接调用确认接口（`off_session = true`），连接器自动在 ISO 8583 / 收单报文填报：
   - `initiator = "merchant"`、`mit_category = "recurring" | "unscheduled"`；
   - **原样回传首次 CIT 的 `network_transaction_id`**（无须 CVV、无须 3DS 弹窗，因持卡人不在场）。若漏传该串联 ID，欧美发卡行会以“未授权无卡交易”高比例拒付。

---

## 4. 信用卡资金全生命周期闭环（Auth / Capture / Void / Refund / Chargeback）

不同于扫码即时扣款，国际信用卡天然是**“授权（冻结额度）与清算（真实划款）两阶段分离”**的体系：

```mermaid
flowchart LR
    AUTH["1. 预授权 (Authorization)\n冻结持卡人信用额度 (通常 7~30 天有效)"]
    INC["1b. 增量授权 (Incremental Auth)\n酒店/租车/算力超额追加冻结"]
    CAP["2a. 请款清算 (Capture)\n支持全额 / 小于授权额部分请款 / 多包裹分批请款"]
    VOID["2b. 授权撤销 (Authorization Void)\n未请款前取消 -> 实时释放额度且免收清算交换费"]
    REF["3. 退货退款 (Refund)\n已请款后全额或多次部分原路退回 (T+1~T+5)"]
    CB["4. 拒付争议 (Chargeback / Dispute)\n发卡行强制扣回资金 + 15~25 USD 争议处理费"]
    REP["4b. 抗辩举证 (Representment)\n自动组装 3DS ECI + 物流签收/IP/设备证据链申诉赢回资金"]

    AUTH --> INC --> CAP
    AUTH --> CAP
    AUTH --> VOID
    CAP --> REF
    CAP --> CB --> REP
```

### 工程实现关键细节
- **智能 Void vs Refund 自动路由**：当商户对一笔当日刚成功的卡订单发起“全额退款”时，若底层收单批次尚未日切提交清算（`Uncaptured` 或处于收单行 `Auto-Capture` 截单窗口前），引擎自动优先改发 **`Void`（冲正撤销）** 而非 `Refund`——帮助持卡人秒级恢复额度，同时为商户节省非退还型收单清算手续费。
- **拒付预警与自动化抗辩（Dispute Automation）**：
  - 对接 **Visa Verifi (CDRN / RDR)** 与 **Mastercard Ethoca** 拒付前早期预警：对小额争议在演变为正式拒付前自动触发极速退款止损，保住商户拒付率红线（Visa 严控拒付率 `< 0.9%`）；
  - 一旦收到正式拒付 Webhook，复式账本立即将商户对应争议金额与争议费从可用余额划入 **`DisputeReserve`（争议冻结户）**，并自动从订单上下文抽取 3DS2 认证流水、客户端 IP/设备指纹、历史正常消费记录与商户上传的履约凭证，按卡组模板一键生成抗辩材料包提交收单行。

延伸阅读：[03. 统一支付核心模型与智能路由](03-domain-model-idempotency-and-routing.md) · [统一状态码与拒付分类手册](reference/decline-and-reason-codes.md) · [收单与渠道排障手册](runbook-payin-and-channel-troubleshooting.md)。
