# 全球收单与五大轨道链路排障手册（Pay-In & Channel Runbook）

本手册面向一线值班 SRE、支付研发与清结算运营，提供从**“某地区结账转化率骤降”“客户反映已扣款但订单未成功”“银行来账未自动核销”到“链上转账未到账”**的标准化秒级排查路径。

> **关联手册**：[故障分诊台](guides/triage.md) · [统一状态码与拒付分类参考](reference/decline-and-reason-codes.md) · [账本与对账差错排障手册](runbook-ledger-and-reconciliation.md)。

---

## 1. 60 秒黄金分诊四步法

接到商户报障或监控告警后，先不要盲目重启服务或手动改数据库订单状态，按顺序执行以下 4 步：

1. **凭任意单号拉取全链路追踪树**：用 `pi_...`、`merchant_order_id`、渠道流水号、`UETR` 或链上 `tx_hash` 查询内部交易检视台，定位当前停留在哪个 `PaymentAttempt` 以及具体的标准化 `reason_code`。
2. **区分“平台内部报错 / 风控主动拦截 / 外部渠道拒绝 / 异步在途未达终态”**：
   - `reason_code` 以 `PAY_RISK_*` / `PAY_COMPLIANCE_*` 开头 → 本地风控或制裁拦截，外部渠道收到 0 请求；
   - `PaymentAttempt` 处于 `RequiresAction` 或 `Processing` → 尚未失败，核查用户是否未完成交互、是否处于银行清算周期或区块链确认等待中；
   - 外部收单行返回 `5xx` / 超时 → 检查 `pay-router` 熔断看板是否已自动降权切往备选通道。
3. **核对外部渠道权威查单结果（Single Source of Channel Truth）**：触发后台主动 `SyncFromConnector` 查单接口，对比渠道侧真实状态与本地状态。
4. **核对复式账本是否已产生 `ledger_tx_id`**：凡涉及人工干预补单或退单，必须先确认 `1100:Asset:ChannelClearing` 科目是否已有对应分录，严禁绕过账本直接修改订单 `status` 字段。

---

## 2. 按支付轨道高频故障排障矩阵

### 2.0 金融网络边界、双端 `/32` 单 IP 白名单（L4/L7）与高规格认证故障

传统银行、卡组前置与央行运营机构普遍**拒绝 CIDR 网段、只放行 1~2 个精确 `/32` 静态 IP**，且同时在四层防火墙和七层网关加锁（架构详见 [13. 金融网络边界、单 IP 白名单与 SFTP/FTP 文件网关](13-network-ip-whitelist-auth-and-file-gateway.md)）：

| 线上现象 | 高频根因定位 | 标准验证与止血处置 |
| :--- | :--- | :--- |
| **容器扩容或宿主机迁移后，某银行/收单通道突然 100% TCP 建连超时、`RST` 或返回 `403 IP Not Whitelisted`** | ① 新扩容的 `pay-connectors` 实例未强制走固定静态 EIP 出口网关（误走了云默认 NAT 动态出口 IP）；<br/>② 出站代理未按通道锁定 `bind_ip`，流量落到了未向该银行报备的另一张弹性网卡；<br/>③ 七层请求头残留了内部 `X-Forwarded-For: 10.x.x.x` 被银行 L7 WAF 拦截 | 1. 在出站网关核查目标渠道策略的 `bind_ip` 是否严格锁定在已报备的那 1~2 个 `/32` IP，并在VPC路由表封死业务容器直出公网路径；<br/>2. 若某老银行只允许报备 **唯一 1 个 IP**，检查主备出口节点 VIP/Floating EIP 漂移状态及出站请求头清洗规则。 |
| **大促高峰期某直连银行通道偶发整批连接被 `RST`，10 分钟后又自愈** | 触发了老牌银行前置机对**单个报备源 IP 的最大并发 TCP 连接数硬阈值**（常见限制为单 IP `<= 32` 或 `64` 并发连接，超限即在银行防火墙侧临时拉黑） | 立即在出站网关下调该 `connector_id` 的连接池最大并发上限与新建连接速率，开启 HTTP/ISO8583 长连接复用并分流溢出流量至备选收单行。 |
| **银行声称已发出异步回调通知，但我方业务层收到 0 请求（或网关记大量 `403`）** | ① 我方前置 L4 负载均衡未开启 **`PROXY protocol v2`**，导致入站网关看到的源 IP 全变成了内网 SLB 地址而非银行真实 `/32` IP；<br/>② 银行侧切换了同城灾备机房出口单 IP，但未提前通知更新我方 L4/L7 `/32` 白名单 | 1. 检查边缘网关（Ferry Ingress）访问日志中的四层 `remote_addr` 与 `PROXY protocol` 解析结果（**严禁改用可伪造的 `X-Forwarded-For` 放行银行白名单**！）；<br/>2. 与银行客户经理经双通道核实灾备 `/32` 出口 IP 后，仅在该银行专属回调路由 `/webhooks/<bank>` 下热重载追加该 `/32` IP。 |
| **双向 mTLS / 银行自签证书 / 国密 TLCP 握手失败（报 `unknown ca`、`CertNotValidForName`、`CaUsedAsEndEntity`、`certificate required`）** | ① 银行提供的是**缺失 `SAN` 扩展（仅有 `CN`）或误带 `CA:TRUE` 的裸自签叶证书**，标准 WebPKI 校验器直接拒握；<br/>② 走专线裸 IP（如 `10.240.x.x`）连接但未配 `tls_sni_override` 匹配证书内网域名；<br/>③ 银行客户端/服务端自签证书午夜到期或漏配中间 CA；<br/>④ 报文二次签名节点时钟漂移超过 `±5m` | **严禁临时改成 `insecure_skip_verify = true` 裸奔上线**！<br/>1. 对缺 `SAN` / `CA:TRUE` 的老银行自签证书，将该通道切换为 **`pinned_spki_sha256` 公钥指纹强钉死模式**（并按需配 `tls_sni_override`）；<br/>2. 若属换证窗口，启用新旧双指纹/双 CA 并存槽位热重载（步骤见 [双向 mTLS 与自签证书指南](guides/channel-mtls-and-self-signed-certs.md)）。 |

---

### 2.1 国际银行卡与信用卡（Visa / MC / 银联 / Amex / Apple Pay）

| 线上现象 | 高频根因定位 | 标准验证与止血处置 |
| :--- | :--- | :--- |
| **某国（如法国/德国/英国）卡授权通过率突然跌破 50%，大量报 `PAY_CARD_SCA_REQUIRED` 或 `05`** | ① 动态 3DS2 豁免（TRA）因近期拒付率波动被收单行临时驳回，且降级拉起 3DS2 链路配置缺失；<br/>② 本地收单通道熔断后切到了非欧盟跨境收单备通道 | 1. 查看分国别 `pay_auth_acceptance_rate` 面板确认发生突降的具体 `connector_id`；<br/>2. 对该区域临时将 3DS2 策略切为 `force_3ds2` 保住通过率与责任转移，排查主本地收单通道健康度。 |
| **SaaS 订阅次月自动续费（MIT）大面积被拒** | ① 落单漏传首次签约 CIT 返回的 `network_transaction_id`；<br/>② 错误将 `initiator` 标成了持卡人在场 `CIT`（无 CVV/无 3DS 被发卡行秒拒）；<br/>③ 客户实体卡过期且未开启 VTS/MDES Network Token | 1. 抽检失败 `PaymentAttempt` 报文是否包含原 `network_transaction_id` 与 `recurring` 标记；<br/>2. 若报错为 `PAY_CARD_STOP_RECURRING (R0/R1/R3)`，**严禁重刷**，自动通知终端客户重新绑卡。 |
| **客户在 3DS2 页面验证完后白屏或订单仍停在 `RequiresAction`** | 客户手机浏览器拦截了跨域回跳，且收单行异步 `Authorisation` Webhook 延迟或验签失败 | 检查入站 Webhook 网关原始日志（排查是否收单行轮换了 HMAC 密钥导致 `401` 拒收）；立即触发主动查单任务拉回权威授权结果推进过账。 |
| **Apple Pay 面板弹出后瞬间闪退或报 `Invalid Payment Token`** | ① Web 端商户域名未放置最新的 `.well-known/apple-developer-merchantid-domain-association` 验证文件或证书过期；<br/>② `pay-vault` 解包证书与前端传入的 `merchantIdentifier` 环境（Sandbox vs Prod）错配 | 检查证书到期监控面板与域名验证文件 HTTP `200` 可达性；核对 `pay-vault` 中对应 Merchant ID 的加密私钥版本。 |

---

### 2.2 全球银行网络、vIBAN 电汇与 ACH/SEPA 借记

| 线上现象 | 高频根因定位 | 标准验证与止血处置 |
| :--- | :--- | :--- |
| **客户提供了银行电汇水单，但超过 24 小时订单仍未入账** | ① 走了跨境 SWIFT（非本地 SEPA Instant / FPS），中间代理行仍在流转（`T+1 ~ T+3`）；<br/>② 中间行扣除了 `15~25 USD` 过路费导致实收金额小于账单应付额，停在 `PendingPartial`；<br/>③ 客户由非同名第三方公司代付，触发 AML `ComplianceHold` | 1. 用水单上的 **36 位 `UETR`** 查询 SWIFT GPI 追踪位置；<br/>2. 检查 `vIBAN` 待认领池与合规挂起队列：若属正常中间行扣费，按商户手续费吸收策略一键核销；若属非同名第三方代付，严禁擅自入账，交合规官审核原路退汇。 |
| **美国企业客户 ACH 扣款 2 天后报 `R29 (Corporate Customer Advises Not Authorized)`** | 企业银行账户开启了 **ACH Debit Block / Positive Pay** 防护，未将本平台的 `ACH Company ID` 加入其网银扣款白名单 | 属于 `hard_stop` 不可直接重扣；引导客户联系其开户行或网银管理员将平台 `ACH Company ID` 加入白名单后重新签署 Mandate。 |

---

### 2.3 移动钱包与数字人民币（支付宝 / 微信 / Alipay+ / e-CNY）

| 线上现象 | 高频根因定位 | 标准验证与止血处置 |
| :--- | :--- | :--- |
| **客户手机微信/支付宝/数字人民币 App 显示扣款成功，但商户侧显示“已超时关闭”** | 用户在二维码有效期的最后几秒扫码，停留在输入密码页跨过了本地关单时间点，且本地关单时未成功调通渠道 `CloseOrder` 接口（产生**晚到成功长款**） | 系统入站 Webhook 收到已关闭订单的成功通知时，会自动写入**异常长款队列**：<br/>• 若商品库存仍可履约且商户允许晚到补单，经审批调用账本补单入账；<br/>• 默认安全策略自动触发**原路全额退款**，资金秒退客户钱包。 |
| **数字人民币直连通道报验签失败或 TLS 握手不通** | 2.0 运营机构国密证书到期轮换，或 SM2 签名原文字符编码/字段排序与机构网关规范不一致 | 检查 `pay-connectors::ecny` 国密证书有效期告警，用机构沙箱验签工具比对 SM3 摘要前的规范化字节流；单机构维护期间由 `pay-router` 一键切往第二家热备运营机构对公母钱包。 |

---

### 2.4 加密货币与稳定币（USDC / USDT / BTC Lightning）

| 线上现象 | 高频根因定位 | 标准验证与止血处置 |
| :--- | :--- | :--- |
| **客户提供了区块浏览器成功截图，但系统完全没检测到该笔转账** | ① **转错了公链网络**（例如收银台选的是 `Base` 链 `USDC`，客户从交易所提币选成了 `Arbitrum` 或 `BSC` 链发往同一 `0x...` 地址）；<br/>② **转入了非白名单代币或同名假币**（如收 `USDC` 却转了 `USDT`，或假合约代币）；<br/>③ 单一公链 RPC 节点卡块延迟 | 1. 检查 `pay-chain-indexer` 双源 RPC 区块高度差（若某 RPC 落后则自动切备用节点重扫区块区间）；<br/>2. 在多链浏览器核对客户 `tx_hash` 的真实 `ChainId` 与 `Token Contract Address`：<br/>   - 若是同名假币攻击：直接拒绝，0 损失；<br/>   - 若是真实客户在同构 EVM 其他支持链上误转了真 `USDC`：由于 `CREATE2` 工厂在各支持 EVM 链地址与盐值同构，可由财资团队在离线 MPC 审批后在目标链实例化归集并按实收协助入账或退回。 |
| **交易所提币扣除固定手续费导致少到账 `1 USDT`，订单卡在 `PartiallyPaid`** | 交易所提币界面默认从提币总额内扣除了链上手续费 | 用户可直接向同一订单专属地址补转 `1 USDT`（系统自动合并两笔 `tx_hash` 金额即时核销）；或商户在后台调高 `underpayment_tolerance_bps` 免补尾差容差。 |
| **链上已达确认数，但订单状态变为 `ComplianceQuarantined`** | 付款来源地址命中链上 KYT 制裁或高危黑灰产资金污染红线 | **严禁运维手动放行或执行 Sweep 归集**！保持资金隔离在原独立子地址，统一移交合规官按监管流程处置。 |

---

## 3. 紧急通道熔断与切流止血清单

当确认某一家外部收单行或公链网络出现区域性瘫痪时：
1. 在路由控制台将该 `connector_id` 状态置为 `Draining`（不再分配新建 `PaymentAttempt`，保留入站 Webhook 与主动查单继续收敛存量在途单）；
2. 验证流量已 100% 平滑切往同区域备选收单行或引导前端隐藏故障子支付方式（例如某公链拥堵停摆时，收银台自动置灰该链并高亮推荐 `Base` / `Solana`）；
3. 故障恢复后先切回 `5%` 灰度探针流量观察 15 分钟授权通过率与平均耗时正常，再恢复全量权重。
