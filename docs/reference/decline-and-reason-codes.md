# 统一状态码与渠道拒付分类参考手册

全球不同收单行（ISO 8583 两位响应码、PSP 自定义英文码）、银行清算网（Nacha ACH `R01~R85`、SEPA ISO 20022 四位原因码）、移动钱包、数字人民币运营机构及公链 RPC 的报错格式千差万别。

Airdb Payment 将所有非成功结果统一映射为 **`<轨道前缀>_<大类>_<具体原因>`**，并强制绑定 **`retry_policy`（重试与路由级联策略）**，杜绝业务方盲猜报错含义或因违规重刷硬拒付卡吃到卡组罚单。

---

## 一、三大重试决策分类（`retry_policy` 铁律）

| `retry_policy` 取值 | 路由与业务处置规则 | 典型触发场景 |
| :--- | :--- | :--- |
| **`auto_cascade`（后台自动切通道/升级）** | `pay-router` 可在当前请求周期内**自动换备用收单行**或**原地升级拉起 3DS2**，对消费者无感或平滑引导 | 收单行 HTTP `502/504`（且确认未落单）、卡组交换中心临时不可用（ISO `91`）、欧盟发卡行要求补做 3DS2 SCA（ISO `65` / `1A`） |
| **`customer_retry`（提示用户重试或换方式）** | **禁止后台用同一张卡静默重刷**；前端提示用户核对输入、充值余额或换用其他支付轨道（如卡失败引导切 Apple Pay / 钱包 / 银行直连） | 余额/信用额度不足（`51`）、CVV/有效期输错（`N7`/`54`）、单日交易限额超限（`61`）、3DS 验证码输错或放弃、二维码超时未付 |
| **`hard_stop`（永久硬阻断 · 严禁重刷！）** | **严禁任何自动或周期扣款重试**！订阅引擎必须立即挂起该绑卡凭据，合规拦截项直接锁定订单 | 挂失卡/被盗卡（`41`/`43`）、无效卡号（`14`）、持卡人向银行撤销全部周期授权（`R0`/`R1`/`R3`）、命中风控/OFAC 制裁/链上 KYT 污染 |

---

## 二、国际银行卡收单状态码字典（`PAY_CARD_*`）

| 统一状态码 (`reason_code`) | 常见 ISO 8583 映射 | `retry_policy` | 含义与排查/引导建议 |
| :--- | :---: | :---: | :--- |
| `PAY_CARD_SCA_REQUIRED` | `65` · `1A` | `auto_cascade` | 发卡行拒绝免密直连并要求执行 3DS2 强客户认证（系统自动原地升级返回 `NextAction(3DS2)`） |
| `PAY_CARD_ACQUIRER_UNAVAILABLE` | `91` · `96` · `5xx` | `auto_cascade` | 当前收单行或发卡行前置交换机瞬时故障，自动级联切换至异构备用收单行 |
| `PAY_CARD_INSUFFICIENT_FUNDS` | `51` | `customer_retry` | 卡内余额或可用信用额度不足；订阅场景可间隔 24~72 小时发薪日择机有限重试（遵循卡组窗口限制） |
| `PAY_CARD_INVALID_CVV_OR_EXPIRY` | `N7` · `82` · `54` | `customer_retry` | 安全码 CVV 校验失败或卡片已过期（若已开通 Network Tokenization，系统优先尝试拉取最新云端令牌有效期） |
| `PAY_CARD_EXCEEDS_LIMIT` | `61` · `65` | `customer_retry` | 超出持卡人单笔或单日网上/跨境消费限额；引导客户在手机银行调额或改用 vIBAN 银行转账 |
| `PAY_CARD_3DS_AUTH_FAILED` | — | `customer_retry` | 持卡人在发卡行 3DS2 挑战页验证失败或超时放弃 |
| `PAY_CARD_DO_NOT_HONOR` | `05` | `customer_retry` | 发卡行通用风控拒付（最高频模糊码！若走的是跨境收单行，改走发卡国本地本币收单 + 开启 3DS2 可挽回 30%+ 此类订单） |
| `PAY_CARD_LOST_OR_STOLEN` | `41` · `43` | **`hard_stop`** | 挂失卡或被盗卡，立即作废本地绑卡 Token 并计入设备风险画像 |
| `PAY_CARD_INVALID_NUMBER` | `14` | **`hard_stop`** | 卡号不存在或已被发卡行销卡 |
| `PAY_CARD_STOP_RECURRING` | `R0` · `R1` · `R3` | **`hard_stop`** | 持卡人已在发卡行侧下达停止该商户周期扣款指令；**继续强刷会直接触发卡组高额合规罚金** |

---

## 三、全球银行、移动钱包、数字人民币与加密轨道状态码字典

### 1. 银行清算与直连轨道（`BNK_*`）

| 统一状态码 (`reason_code`) | 典型底层代码 (ACH / SEPA) | `retry_policy` | 含义与标准处置 |
| :--- | :---: | :---: | :--- |
| `BNK_DEBIT_INSUFFICIENT_FUNDS` | ACH `R01` / SEPA `AM04` | `customer_retry` | 拉取借记时银行账户余额不足退票；冲正 `Pending` 账本，最多允许择机重扣 1~2 次 |
| `BNK_ACCOUNT_CLOSED_OR_INVALID` | ACH `R02`/`R03`/`R04` / SEPA `AC01`/`AC04` | **`hard_stop`** | 银行账号不存在或已销户；立即作废对应借记 `Mandate` 或打款收款人模板 |
| `BNK_MANDATE_REVOKED_OR_DISPUTED` | ACH `R07`/`R10`/`R29` / SEPA `MD01`/`MD06` | **`hard_stop`** | 付款人撤销授权或申诉未授权企业扣款（企业户忘记将本平台 Company ID 加白名单常报 `R29`） |
| `BNK_VIBAN_PARTIAL_AMOUNT` | — | `customer_retry` | 专属虚拟账户收到电汇金额小于订单应付额（且超出中转行手续费容差），挂账通知买家补齐差额 |
| `BNK_PAYOUT_NAME_MISMATCH` | CoP / VoP Reject | `customer_retry` | 出款前置核验发现收款人姓名与银行开户名不匹配，拦截出款提示更正 |

### 2. 移动钱包与数字人民币轨道（`WLT_*` / `ECNY_*`）

| 统一状态码 (`reason_code`) | 适用轨道 | `retry_policy` | 含义与标准处置 |
| :--- | :---: | :---: | :--- |
| `WLT_QR_OR_SESSION_EXPIRED` | 微信 / 支付宝 / Pix / PayNow | `customer_retry` | 二维码或拉起会话超时未付，已同步调用渠道关单接口 |
| `WLT_USER_CANCELED` | Apple Pay / PayPal / 各钱包 | `customer_retry` | 用户在支付面板主动点击取消，退回 `RequiresPaymentMethod` 允许重选 |
| `ECNY_WALLET_TIER_LIMIT_EXCEEDED` | 数字人民币 (e-CNY) | `customer_retry` | 超出用户当前四类/三类数字人民币钱包单笔或日累计限额，提示用户在数字人民币 App 升级至二类钱包或换卡支付 |
| `ECNY_SUBWALLET_AUTH_EXPIRED` | 数字人民币子钱包快付 | `auto_cascade` | 子钱包免密推送授权已解约或超出用户自设免密额，自动降级为唤起数字人民币 App 验密支付 |
| `ECNY_CONTRACT_CONDITION_UNMET` | 数字人民币元管家合约 | **`hard_stop`** | 预付资金监管合约解冻请求的履约签名凭证不满足备案合约条件 |

### 3. 加密货币与稳定币轨道（`CRY_*`）

| 统一状态码 (`reason_code`) | `retry_policy` | 含义与标准处置 |
| :--- | :---: | :--- |
| `CRY_UNDERPAID_AWAITING_TOPUP` | `customer_retry` | 链上实收金额低于应付金额（超出免补尾差），保持原派生地址有效并提示用户补转差额 |
| `CRY_QUOTE_EXPIRED_LATE_ARRIVAL` | `customer_retry` | 超过 15 分钟锁汇窗口后才监听到链上入账，触发按实时汇率重算补差或原路退币流程 |
| `CRY_REORG_DETECTED` | `auto_cascade` | 区块未达终局前发生链分叉重组，索引器自动回退确认计数继续追踪主链 |
| `CRY_UNSUPPORTED_TOKEN_CONTRACT` | **`hard_stop`** | 向收款地址转入了非白名单代币合约（如伪造同名代币或转错币种），不予入账并记录告警 |
| `CRY_KYT_QUARANTINED` | **`hard_stop`** | 链上 KYT 检出付款地址关联 OFAC 制裁、混币器或黑客被盗资金，**资金物理锁死在独立子地址隔离池（严禁归集）**并转交合规官 |

---

## 四、平台公共幂等与风控错误码（`PAY_SYS_*` / `PAY_RISK_*`）

- `PAY_IDEMPOTENCY_PAYLOAD_MISMATCH` (`422`)：复用了已存在的 `Idempotency-Key`，但请求参数与首次不一致；
- `PAY_IDEMPOTENCY_IN_PROGRESS` (`409`)：同一 `Idempotency-Key` 的前序请求正在处理中，请按 `Retry-After` 稍后查询；
- `PAY_RISK_BLOCKED_VELOCITY` (`403`, `hard_stop`)：触发高频测卡（Card Testing）或滑动窗口频次拦截；
- `PAY_COMPLIANCE_SANCTION_HIT` (`403`, `hard_stop`)：命中全球制裁名单或商户 KYB 未激活。

相关文档：[收单与渠道链路排障手册](../runbook-payin-and-channel-troubleshooting.md) · [账本与对账差错排障手册](../runbook-ledger-and-reconciliation.md)。
