# 故障分诊：从业务症状直达排障手册

先区分问题发生在**资金流入（Pay-In 收单）**、**资金流出（Pay-Out 代付/退款）**还是**账务核对（复式账本与三方对账）**。切勿在未查明渠道真实状态前手工改数据库状态或盲目重发打款请求。

| 观察到的线上症状 | 所属域 / 轨道 | 第一项核查动作 | 对应手册入口 |
| :--- | :--- | :--- | :--- |
| 扩容后某银行通道全线连接超时/`RST`/报 `IP Not Whitelisted`，或渠道回调全被 `403` 拒收 | **网络边界 · 单 IP 白名单** | 核查出站网关是否锁定已报备的 1~2 个 `/32` `bind_ip`，入站前置 SLB 是否开启 `PROXY protocol v2` 透传四层源 IP | [收单排障 §2.0](../runbook-payin-and-channel-troubleshooting.md) · [单 IP 白名单与认证网关](../13-network-ip-whitelist-auth-and-file-gateway.md) |
| 对接银行报 TLS `unknown ca` / 缺 `SAN` / `CaUsedAsEndEntity` / `certificate required` | **网络边界 · 双向 mTLS 与自签证书** | 严禁关证书校验！体检对方是否属畸形自签叶证书（改用分通道 `SPKI SHA-256` 指纹钉死 + `tls_sni_override`）并核对客户端证书有效期 | [双向 mTLS 与自签证书指南](channel-mtls-and-self-signed-certs.md) · [收单排障 §2.0](../runbook-payin-and-channel-troubleshooting.md) |
| 某国信用卡通过率突降，大量报 `65` / `05` / `Do Not Honor` | **Pay-In · 银行卡** | 查分国别通过率监控：确认是否触发欧盟 SCA 要求补做 3DS2，或本地收单通道跌落到了跨境备通道 | [收单排障手册](../runbook-payin-and-channel-troubleshooting.md) · [卡收单与 3DS2 设计](../04-card-acquiring-pci-and-3ds2.md) |
| 订阅周期扣款（MIT）失败，或担心重试触发卡组罚款 | **Pay-In · 银行卡** | 核对标准化 `reason_code` 的 `retry_policy`（`hard_stop` 如 `R0/41/43` 严禁重刷！）并检查是否透传了首次 `network_transaction_id` | [统一状态码与拒付分类](../reference/decline-and-reason-codes.md) · [卡收单设计](../04-card-acquiring-pci-and-3ds2.md) |
| 客户已电汇打款至 `vIBAN`，但订单一直未自动核销 | **Pay-In · 银行网** | 用水单 36 位 `UETR` 查在途位置；检查 `vIBAN` 挂账池是否因中间行扣费少到账或非同名代付命中 AML 冻结 | [收单排障手册](../runbook-payin-and-channel-troubleshooting.md) · [全球银行与 vIBAN 设计](../05-bank-rails-rtp-and-open-banking.md) |
| 微信 / 支付宝 / 数字人民币显示已扣款，商城订单却显示超时关闭 | **Pay-In · 钱包 / e-CNY** | 查异常长款队列与主动查单日志：是否跨关单临界点晚到付款（默认自动原路退款，或经审批补单） | [收单排障手册](../runbook-payin-and-channel-troubleshooting.md) · [账本长短款排障](../runbook-ledger-and-reconciliation.md) |
| 客户发了链上 `USDC`/`USDT` 转账截图，但收银台未确认或显示少付 | **Pay-In · 加密轨道** | 核对 `tx_hash` 所在公链 `ChainId`、官方代币合约地址、确认数进度，以及是否交易所提币扣费导致 `PartiallyPaid` | [收单排障手册](../runbook-payin-and-channel-troubleshooting.md) · [加密与稳定币架构](../08-crypto-and-stablecoin-rails.md) |
| 交易已成功，但商户一直没收到 Webhook 回调 | **公共底座 · Webhook** | 查看出站投递队列与响应码，核查商户是否用错 JSON 重排验签或返回了 `5xx` 进入指数退避重试 | [幂等与 Webhook 验收](idempotency-and-webhooks.md) · [Webhook 网关设计](../12-observability-webhooks-and-ops.md) |
| 订单早已 `Succeeded`，但商户可提现余额（`Available`）未增加 | **账本与财资** | 核对该轨道结算观察期（如 ACH `T+5` 锁定期）、渠道日终清算单是否到齐、以及是否命中拒付滚动保证金 | [五大轨道清算矩阵](../reference/rail-capability-matrix.md) · [账本排障手册](../runbook-ledger-and-reconciliation.md) |
| 日终 `SFTP` / 老银行 `FTP` 账单下载卡死超时，或凌晨突然爆出几千笔连续短款 | **文件网关 · 账本对账** | 排查 FTP `PASV` 同源 `/32` IP 与内网地址修正、`SFTP` 主机指纹变更，以及是否未等 `.ok` 哨兵拉到了半截账单 | [账本排障 §2.5](../runbook-ledger-and-reconciliation.md) · [SFTP 与遗留 FTP 文件网关](../13-network-ip-whitelist-auth-and-file-gateway.md) |
| 日终三方对账报长款、短款或手续费分厘差异 | **账本与对账** | 先排除日切 `±15m` 跨日时差单；短款按 P0 立即冻结涉事提现，长款走挂账退回/补单调账分录 | [对账验收演练](reconciliation-acceptance.md) · [账本与对账排障手册](../runbook-ledger-and-reconciliation.md) |

---

## 值班交接必备要素

跨班次移交任何支付异常工单时，必须附上：**平台意图号 `pi_...` 与尝试号 `pa_...`、轨道与连接器 `connector_id`、外部渠道唯一凭证（`pspReference` / `UETR` / `tx_hash`）、复式账本事务号 `ledger_tx_id`（或明确标注尚未过账）、当前资金所处科目位置**。严禁在工单、群聊或日志中粘贴任何明文银行卡号、CVV、客户身份证照片或私钥种子。
