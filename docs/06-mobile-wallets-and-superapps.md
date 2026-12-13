# 06. 移动支付、数字钱包与先买后付（BNPL）接入架构

在移动互联网与亚太跨境消费场景中，**设备硬件钱包（Apple Pay / Google Pay）**、**超级应用生态钱包（支付宝 Alipay / Alipay+、微信支付 WeChat Pay、PayPal、GrabPay、GCash、PayPay、KakaoPay）** 以及 **欧美先买后付（Klarna / Affirm / Afterpay）** 构成了转化率最高的移动端结账入口。

---

## 1. 两类本质完全不同的“移动钱包”解耦架构

工程架构上，绝不能把 Apple Pay 与支付宝混为一谈——它们在底层清算链路上处于完全不同的位置：

```mermaid
flowchart TB
    subgraph PassThrough["类型一：设备硬件令牌钱包 (OEM Token Wallets)"]
        AP["Apple Pay (PKPaymentToken)\nGoogle Pay (ECv2 Signed Token)"] --> DEC["pay-vault 硬件令牌验签与解包\nECDH 共享密钥 + AES-256-GCM 解密"]
        DEC --> DPAN["提取卡组 DPAN (16位设备虚拟卡号)\n+ 3DS 等效动态密文 (Cryptogram / ECI)"]
        DPAN --> CARD_PIPE["直接复用 04 号国际银行卡收单管线!\n智能路由至最优收单行 (免二次 3DS 弹窗)"]
    end

    subgraph StoredValue["类型二：独立账户生态钱包与超级应用 (Account-Based Wallets & BNPL)"]
        EW["Alipay / Alipay+ · 微信支付 · PayPal\nGrabPay · GCash · PayPay · Klarna BNPL"] --> W_CONN["独立钱包连接器 (Wallet Connectors)\nRSA-PSS / 国密 / HMAC 双向报文签名"]
        W_CONN --> ACT["输出统一 NextAction\n(二维码 / App Scheme / JSAPI / H5 跳转)"]
        ACT --> RECON_W["钱包侧独立资金清算池\n异步 Webhook + 主动轮询补单 + T+1 账单勾稽"]
    end
```

---

## 2. Apple Pay 与 Google Pay：零卡号暴露直通多收单行路由

很多初级系统把 Apple Pay 锁死在某一家特定 PSP 的前端 SDK 上，一旦该 PSP 故障或费率过高就无法切换收单行。Airdb Payment 采用 **平台自有 Merchant ID 证书托管于 `pay-vault` 解包模式**（同时兼容 PSP 透传模式）：

1. **一次接入、全收单行自由路由**：
   - 前端唤起系统原生 Apple Pay / Google Pay 生物识别（FaceID / TouchID），拿到加密载荷提交至 `pay-vault`；
   - `pay-vault` 验证签名链（如 Google Pay 根公钥轮转列表校验）并用隔离区私钥解密出 **卡组 DPAN + 有效期 + 在线动态加密因子（`onlinePaymentCryptogram`）**；
   - 随后直接进入 `pay-router` 按发卡行国别和实时成功率，自由路由至 Adyen、Checkout.com、Stripe 或本地直连银行通道！
2. **原生自带持卡人强认证（免二次 3DS2 折损）**：
   - Apple Pay 在设备安全隔区（Secure Element）通过生物识别生成的 Cryptogram 天然满足卡组与欧盟 PSD2 SCA 双因素认证要求（对应 Visa ECI `05` / Mastercard ECI `02`），**结账耗时从输卡号+等短信的 45 秒压缩至 2 秒，授权通过率普遍高于手输卡号 5%~10%**。

---

## 3. 支付宝（Alipay / Alipay+）与微信支付全终端统一适配

针对中国境内收单及全球跨境商户（出海收东南亚钱包，或海外商户收中国游客人民币跨境付款）：

### 3.1 终端环境自适应映射矩阵
商户后端只需传入统一的 `payment_method_type = "wechat_pay" | "alipay"` 与客户端上下文（`client_env`），连接器自动映射底层产品形态：

| 客户端运行环境 (`client_env`) | 微信支付底层形态 | 支付宝 / Alipay+ 底层形态 | 返回给收银台的统一 `NextAction` |
| :--- | :--- | :--- | :--- |
| **桌面 PC 网页** | Native 扫码支付 (`code_url`) | 当面付扫码 / PC 网站扫码 | `display_qr_code`（前端渲染二维码 + WebSocket 状态推送） |
| **手机外部浏览器 (Safari/Chrome)** | H5 支付 (`mweb_url` / Deeplink) | 手机网站支付 / App Scheme 唤起 | `redirect_to_url`（唤起本地 App，未安装则降级 H5） |
| **宿主内嵌 WebView / 小程序** | JSAPI / 小程序支付（需绑定 `openid`） | 生活号 / 小程序 `tradeNO` 唤起 | `invoke_client_sdk`（返回预签名唤起参数包） |
| **原生 iOS / Android App** | App 支付（`prepay_id` 二次签名包） | App 支付签名 OrderString | `invoke_client_sdk` |
| **线下 POS / 自助终端被扫** | 付款码支付（18 位 `10~15` 开头条码） | 当面付条码（`25~30` 开头动态码） | 同步等待或转 `Processing` 密码输入轮询 |

### 3.2 Alipay+ 一点接入东南亚与日韩主流移动钱包
- 通过集成 **Alipay+ 跨境全球钱包互联协议**，无需在十几个国家分别成立本地主体逐一谈判，即可通过同一套标准接口与清算协议一次性覆盖：**AlipayHK（香港）、GCash / Maya（菲律宾）、Touch 'n Go（马来西亚）、TrueMoney（泰国）、DANA（印尼）、KakaoPay / Toss / NaverPay（韩国）、PayPay（日本）**，前端可根据用户 IP 或选择的国家自动展示本地最熟悉的钱包品牌 Logo 与本币标价。

---

## 4. 移动钱包掉单根治：异步通知 + 阶梯式主动查单自愈引擎

移动钱包最经典的线上故障是**“用户手机显示已扣款，但商户页面一直转圈或订单超时关闭”**（原因包括：用户付完直接划掉 App 未触发前端回跳、公网抖动导致渠道首条 Webhook 丢失、或用户扫了即将过期的二维码跨分界点付款）。

为实现 **0 掉单率**，编排层内置 **双通道状态收敛机制**：

1. **阶梯式指数退避主动查单（Active Polling Worker）**：
   - 只要 `PaymentAttempt` 进入 `RequiresAction`（二维码已生成 / App 已拉起）或 `Processing`，后台调度器即按 **`+5s, +15s, +30s, +1m, +3m, +5m, +15m` 直至凭证关单时间 + 5 分钟** 的节奏，主动调用钱包侧 `QueryOrder` 接口拉取权威状态；
   - 无论是被动 Webhook 先到还是主动查单先查到成功，均通过同一乐观锁幂等推进至 `Succeeded` 并写入账本。
2. **明确调用渠道关单接口（Explicit Remote Close）**：
   - 当本地订单超时取消、或用户在收银台放弃微信改用信用卡发起新 `PaymentAttempt` 时，**必须先同步调用原钱包渠道的 `CloseOrder` 接口锁死旧支付单**，严防用户两分钟后又去扫刚才截屏保存的旧二维码造成**同一订单双渠道重复付款**；
   - 若万一在关单临界毫秒内仍发生了双渠道同时付款成功，后到达的那一笔自动命中 `PaymentIntent` 终态锁，直接转入**重复支付自动原路全额退款队列（`AutoRefundDuplicate`）**，全流程无需人工介入。

---

## 5. 先买后付（BNPL：Klarna / Affirm / Afterpay）特殊协同

在欧美高客单价（`100 ~ 3000 USD/EUR`）消费品场景，接入 BNPL 可提升客单价 20%~40%，工程上需注意三项与普通钱包的差异：
1. **强制明细购物车与收货地址强校验**：发起会话时必须透传结构化的 `line_items[]`（商品 SKU、单价、税额、运费）与实名账单/收货地址供 BNPL 机构做实时信用审批。
2. **授权与发货请款分离**：客户在 Klarna 完成分期签约后仅产生 `Authorized`（`RequiresCapture`），必须等商户实际发货并回传物流单号触发 `Capture` 后，BNPL 机构才向商户一次性全额结算（扣除 3%~6% 商户贴息手续费），后续用户的分期违约坏账风险 **100% 由 BNPL 机构承担**。

延伸阅读：[07. 数字人民币（e-CNY）受理与智能合约监管架构](07-ecny-digital-rmb-architecture.md) · [幂等与异步 Webhook 验收指南](guides/idempotency-and-webhooks.md)。
