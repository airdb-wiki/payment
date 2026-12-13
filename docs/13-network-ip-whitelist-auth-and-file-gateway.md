# 13. 金融网络边界、双端单 IP 白名单、高规格认证与文件传输网关（SFTP / 遗留 FTP 治理）

在真实的国际化银行、卡组直连、央行数字人民币运营机构及各国本地老牌收单行对接中，**网络拓扑限制、严苛的认证加密规格与陈旧的批处理文件协议**往往比业务 JSON 字段本身更难啃：

1. **双端严苛的“单 IP”白名单限制**：大量银行和清算机构在 L4 防火墙与 L7 应用网关同时锁死 IP，且**明确拒绝报备 CIDR 网段（如 `/24`），只允许报备 1 个或 2 个精确到 `/32` 的静态公网 IP**（变更一次白名单往往需走纸质盖章工单耗时 1~2 周）。
2. **极高且异构的金融认证规格（双向 mTLS 与各类银行自签证书常态化并存）**：从**出/入站双向 mTLS**（指定私有金融 CA、欧盟 eIDAS 合格证书、国密 TLCP 双证书，以及大量银行自建私有 CA 甚至**单张裸自签叶证书**）、IPsec/MPLS 物理专线，到 TLS 之上的报文级二次非对称签名与信封加密（JWS+JWE、ISO 20022 XML-DSig、PKCS#7、SM2/SM4、HSM 硬件加密机）。
3. **文件接口的新旧并存现实**：清结算对账单、批量代付指令与拒付报表高度依赖文件传输——**`SFTP`（基于 SSH，安全加密且单端口友好）是现代金融主力标准**，但全球仍有不少地方中小银行、新兴市场老牌收单行及传统主机核心系统**还在强制使用明文 `FTP`（甚至配置生僻的被动模式 `PASV` 或古早 `FTPS`）**。

若让云原生弹性伸缩的业务容器直接对接外部金融网络，扩容漂移会瞬间打穿银行单 IP 白名单导致全线断流，而裸连遗留明文 FTP 更会引入账单篡改与“读半截文件误报千万短款”的生产事故。本文档定义专用的**金融网络边界与文件隔离网关架构**。

---

## 1. 双端 L4 + L7 精确单 IP（`/32`）收敛架构

### 1.1 整体进出站网络收敛拓扑

**核心架构铁律**：任何支付连接器（`pay-connectors`）与文件拉取器所在的业务计算节点**一律禁止配置公网 IP 或走云默认动态 NAT 出网**；所有外部金融交互强制收敛穿过一主一备两台固定弹性公网 IP（`/32` Static EIP）的专职边界网关集群（可直接基于 **Ferry Ingress + Egress** 构建）：

```mermaid
flowchart LR
    subgraph CloudCluster["内部弹性业务集群 (K8s / 多可用区 · 动态内网 IP)"]
        CONN["pay-connectors\n实时交易连接器 (无公网路由)"]
        FGW["pay-file-gateway\nSFTP / 遗留 FTP 隔离摄入服务"]
        WH_IN["pay-webhook\n入站回调处理集群"]
    end

    subgraph BoundaryZone["金融固定 IP 边界区 (仅暴露已报备的 1~2 个精确 /32 静态 IP)"]
        EGR["出站静态 IP 代理集群 (Ferry Egress + L4 Proxy)\n• 主备双活绑定固定 EIP_A (/32) & EIP_B (/32)\n• 按目标渠道精确 bind_ip 锁定源 IP\n• 承载 HTTPS / mTLS / SFTP(:22) / FTP(:21+PASV) / IPsec"]
        ING["入站 L4+L7 零信任网关 (Ferry Ingress + ferry-fw)\n• L4: nftables/安全组仅放行各银行报备的 /32 源 IP\n• PROXY Protocol v2 无损透传四层真实源 IP\n• L7: 路由级 /32 源 IP 与客户端 mTLS 证书 CN 双绑定"]
    end

    subgraph ExternalBanks["外部银行 / 卡组 / 本地清算机构 (严锁 /32 单 IP)"]
        BANK1["大型商业银行 / 卡组前置\n仅放行 EIP_A, EIP_B (L4 防火墙 + L7 网关双检)\n要求双向 mTLS / 国密 TLCP / IPsec 专线"]
        BANK2["传统本地银行 / 老牌收单行\nSFTP (:22) 或遗留 FTP (:21 + PASV 数据端口)\n要求控制流与数据流必须来自同一个 /32 IP"]
    end

    CONN -->|"HTTP CONNECT / 专线路由"| EGR
    FGW -->|"SSH SFTP / 受控 FTP 隧道"| EGR
    EGR ==>|"固定源 IP: EIP_A 或 EIP_B"| BANK1 & BANK2
    BANK1 & BANK2 ==>|"异步通知 / 对账推送"| ING
    ING --> WH_IN & FGW
```

### 1.2 出站（Egress）：解决“银行只认 1~2 个 `/32` IP”的四大工程设计
1. **按渠道精细绑定出口源 IP（Per-Channel `bind_ip` Pinning）**：
   - 出站网关网卡同时挂载已向各银行报备的少量高价值静态 `/32` EIP（如主 `203.0.113.10`、备 `198.51.100.20`）；
   - 通过出站策略按目标银行域名/IP 显式指定 `bind_ip`：有些极严苛的老银行**连双 IP 都不支持、只准填 1 个 IP**，则日常 100% 绑定 `EIP_A`，当宿主机维护或单可用区故障时，通过云厂商高可用虚拟 IP（HAVIP / Floating EIP API）在 1~3 秒内将同一个 `EIP_A` 漂移至备机，**银行侧看到的四层 TCP 源 IP 始终一成不变**。
2. **L4 + L7 双层出口源 IP 一致性**：
   - 部分银行不仅在四层防火墙检查 TCP 源 IP，还会在七层报文体（如请求 JSON 中的 `client_ip` / `merchant_server_ip` 字段）校验是否与报备 IP 一致，且严禁暴露内部容器私网 `10.x` 地址或 `X-Forwarded-For` 内网链——出站网关强制剥离所有内部 `X-Forwarded-*` / `Via` 头，防止银行 L7 WAF 误判为非法代理拒绝。
3. **公网与物理专线 / IPsec VPN 混合选路**：
   - 对走金融物理专线或站点到站点 IPsec VPN 的内网目标（银行常分配 `10.240.x.x` 或 `172.30.x.x` 专有对端私网 IP），出站网关为该专属策略单独设置精确目标 `IP:Port` 路由至 VPN 隧道接口（仅对该白名单对端豁免通用反 SSRF 私网拦截，其余策略保持 `block_private_ips = true`）。
4. **连接池长连接保活与并发连接数硬限**：
   - 不少传统银行前置机限制单个报备 IP 的最大并发 TCP 连接数（如不得超过 `32` 或 `64` 条并发连接，超限直接拉黑 IP 10 分钟！）。出站网关必须按目标银行限制连接池上限与每秒新建握手速率。

### 1.3 入站（Ingress）：双向 L4 + L7 源 IP 与身份交叉锁死
1. **严禁仅靠 `X-Forwarded-For` 校验银行入站白名单**：
   - 攻击者可轻易伪造 HTTP `X-Forwarded-For: <银行IP>`。如果前置有四层负载均衡（NLB/SLB），必须强制开启 **`PROXY protocol v2`**（或直接由边缘机器四层网卡接收），提取不可伪造的真实 TCP 对端四层 IP。
2. **L4 核态秒丢 + L7 通道级最小权限绑定（防跨通道横向伪造）**：
   - **L4 层**：`ferry-fw` (`nftables`) / 云安全组仅对已登记的所有合作渠道 `/32` IP 开放专用金融回调端口（如 `:8443` 专用于金融渠道回调，与面向公网消费者的收银台端口物理分离！）；
   - **L7 层**：**A 银行报备的 `/32` IP 只允许访问 `/webhooks/bank_a`**，访问 `/webhooks/bank_b` 直接返回 `403`——即使某一家小型本地钱包商服务器被黑客攻破，攻击者也无法利用其在总防火墙里的白名单身份去伪造其他大银行的入账回调。

---

## 2. 金融级高规格认证、双向 mTLS 与银行自签证书零妥协架构

### 2.1 四层金融认证与报文加密矩阵

针对不同司法管辖区与银行安全等级，`pay-connectors` 与边界网关采用**“专线隧道 + 传输层双向认证/钉死 + 报文层非对称签名信封 + HSM 硬件密钥隔离”**四层解耦模型：

| 安全层级 | 全球常见高规格认证形态 | 典型要求机构 | 工程落地与零停机轮换设计 |
| :--- | :--- | :--- | :--- |
| **L4 / 隧道层** | **MPLS 物理金融专线** · **IPsec VPN (IKEv2 + BGP/静态路由)** | 银联直连、e-CNY 2.0 运营机构、东南亚/中东本地核心行 | 双运营商异构物理路由 / 双隧道主备自动 BFD 秒级切换，严控单端路由泄露 |
| **L5/L6 传输层** | **双向 mTLS (出站+入站)** · **银行私有自建 CA / 裸自签叶证书** · **欧盟 PSD2 eIDAS (QWAC)** · **CFCA 金融根** · **国密 TLCP 双证书（签名+加密）** | 境内外商业银行总对总直连、卡组清算网关、政企专线前置机 | 每个 `connector_id` 拥有物理隔离的 `TlsProfile`（**独立信任锚 + `SPKI SHA-256` 公钥指纹钉死**，严禁污染系统全局 CA 库，严禁 `insecure_skip_verify`！） |
| **L7 报文层** | **JWS + JWE（先签名后加密）** · **ISO 20022 XML-DSig / `head.001`** · **PKCS#7 / CMS detached 签名** · **国密 SM2 签名 + SM4 随机密钥信封** · **PGP 对账文件加密** | 跨国清算大行、央行互联互通平台、高合规卡收单行 | 统一封装在独立 `crypto-provider` 模块：验签必须先于业务 JSON/XML 解析，且强制校验报文唯一 `Nonce` 与 `Timestamp`（`±5m`）防抓包重放 |
| **密钥托管层** | **云 KMS / FIPS 140-3 Level 3 硬件加密机 (HSM)** | PCI-DSS / 持牌机构监管硬要求 | 私钥在 HSM 内生成并仅导出 `.csr` 交银行签发（私钥永不出库）；定期按银行规范执行新旧双证书重叠轮换 |

---

### 2.2 银行“自签证书”的五大反现代标准缺陷与零妥协钉死方案（严禁关校验！）

在实际对接城商行、新兴市场本地银行或银行专线前置机（如 `https://10.240.18.6:9443`）时，对方科技部发来的往往不是规范的 WebPKI 商业证书，而是自建私有 CA 甚至一行 `openssl req -x509` 生成的**裸自签证书**，高频带有以下 **5 种会导致现代 TLS 库（`rustls` / Go 1.15+ / Java）直接握手报错的历史缺陷**：

1. **缺失 `SubjectAltName (SAN)` 扩展**：只写了 `Subject CN = bank-pay-gw`，没有 SAN（现代 RFC 6125 / WebPKI 校验器已废弃纯 CN 匹配，直接报 `CertNotValidForName`）；
2. **专线裸 IP 连接与证书内部域名不匹配**：连接目标写的是专线私网 IP `10.240.18.6`，但自签证书里写的是银行内网域名 `gw.bank.intra`；
3. **`BasicConstraints` 误设为 `CA:TRUE` 的叶证书**：`openssl` 默认自签参数未设 `CA:FALSE`，严格校验器直接报 `CaUsedAsEndEntity` 拒绝握手；
4. **缺少 `ExtendedKeyUsage`（`serverAuth` / `clientAuth`）或有效期长达 10~20 年**；
5. **下发格式混杂**：加密的 `.pfx` / `.p12`、二进制 DER `.cer`、漏附中间证书链的半截 PEM 或 Java `.jks`。

> [!CAUTION]
> **安全红线：生产环境绝对禁止设置 `insecure_skip_verify = true`（`danger_accept_invalid_certs`）！**
> 一旦关闭证书校验，任何网络路径上的中间人都能用伪造证书劫持代付指令或篡改收款结果，且直接违反 PCI-DSS v4.0 审计红线；同时，**也绝对禁止将某家银行给的自签根证书安装进宿主机 `/etc/ssl/certs` 操作系统全局信任库**——否则一旦某家小型合作银行的私有 CA 私钥外泄，攻击者就能签发假冒 `api.visa.com` 或 `api.adyen.com` 的合法证书横向劫持全平台所有通道！

#### 正确的金融级解法：分通道隔离信任槽 + `SPKI SHA-256` 公钥指纹强钉死（Pinning）

针对每个外部渠道单独声明独立的 `TlsProfile`，按对方证书合规度提供两档零妥协校验模式：

- **模式 A：`isolated_ca`（对方提供规范的银行私有 Root CA / 中间 CA）**：
  - 为该 `connector_id` 构建**仅包含该银行私有 CA（不含任何公网商业 CA）**的独立内存 `RootCertStore`；若通过专线裸 IP 访问域名证书，显式配置 `tls_sni_override = "gw.bank.intra"` 完成严格域名与证书链核验。
- **模式 B：`pinned_spki_sha256`（专治缺 SAN / `CA:TRUE` 等不规范裸自签叶证书）**：
  - 实现受控自定义 `ServerCertVerifier` / `ClientCertVerifier`：**不依赖易出兼容性问题的 X.509 域名/CA 扩展字段，但强制执行三项密码学硬核验**：
    1. 提取对端证书的 `SubjectPublicKeyInfo (SPKI)`（或整张证书 DER）计算 `SHA-256`，必须 **100% 命中经线下双通道（客户经理邮件+电话/纸质盖章件）核验登记的 `allowed_spki_sha256` 指纹白名单**（支持主备双指纹用于平滑轮换）；
    2. 强制核验当前系统时间落在证书 `not_before <= now <= not_after` 有效期内；
    3. 强制核验 TLS 1.2 / 1.3 握手 `CertificateVerify` 私钥签名真实有效（证明对端确实持有该自签证书对应的私钥）。
  - 这一设计既 **100% 兼容任何老银行的畸形自签 X.509 证书**，又具备比公网 CA 体系更高的抗伪造安全性。

---

### 2.3 出站与入站“全双向 mTLS”架构（Triple-Lock 三重交叉锁死）

金融对接中的双向认证同时存在于**“我们调银行（出站 mTLS）”**与**“银行回调我们（入站 mTLS）”**两个方向：

```mermaid
sequenceDiagram
    participant C as pay-connectors (出站连接器)
    participant HSM as KMS / HSM & 分通道 TlsProfile
    participant BANK as 银行核心网关 (要求双向 mTLS + 自签证书)
    participant ING as Ferry Ingress (:8443 金融回调专口)
    participant WH as pay-webhook (入站回调网关)

    Note over C,BANK: 方向一：出站双向 mTLS (平台 -> 银行下单/代付/查单)
    C->>HSM: 1. 加载 bank_x 专属 TlsProfile\n(出示我方客户端证书 + 仅信任 bank_x 私有 CA / SPKI 指纹)
    C->>BANK: 2. 经固定报备 /32 bind_ip 发起 mTLS 握手\n(连接池按 connector_id + cert_sha256 严格隔离复用)
    BANK-->>C: 3. 校验我方源 IP + 客户端证书 + 报文二次签名通过

    Note over BANK,WH: 方向二：入站双向 mTLS (银行 -> 平台异步回调通知)
    BANK->>ING: 4. 向专属 SNI 域名 bank-x.mtls.pay.domain 发起连接\n出示银行客户端证书 (可能为私有 CA 或自签客户端证书)
    Note over ING: 5. Triple-Lock 前两锁 (边界层直接拦截):\n锁① 四层 PROXY Protocol 源 IP 命中 bank_x /32 白名单\n锁② TLS 层校验银行客户端证书链或钉死指纹\n剥离外部伪造头 -> 注入实测 x-ferry-client-cert-sha256
    ING->>WH: 6. 转发至 /webhooks/bank_x
    Note over WH: 7. Triple-Lock 第三锁:\n校验该路由绑定的证书指纹 == bank_x 登记指纹\n且报文体 JWS / XML-DSig / SM2 业务签名验签通过!
    WH-->>BANK: 8. 原子入账并返回签名回执
```

#### 防止“跨通道证书串门”的入站隔离约束
如果平台同时对接了 20 家要求入站 mTLS 的银行，**绝不能把 20 家银行的自签 CA 混成一个大 Bundle 却不在 L7 区分身份**（否则 A 银行的客户端证书在 TLS 层握手通过后，可越权请求 `/webhooks/bank_b`）。
- **标准做法**：每家银行分配独立回调子域名（SNI 级独立 `client_ca_path`），并在网关层把实测客户端证书的 `x-ferry-client-cert-sha256` 注入请求头，由路由规则与 `pay-webhook` 强制断言 `(source_ip in bank_b_ips) && (client_cert_sha256 in bank_b_certs)`。

---

### 2.4 证书全生命周期治理：60 天提前换证预警与双槽位零停机轮换

公网 Let's Encrypt 证书可以提前 1 小时自动续签，但**银行双向 mTLS 与自签证书换证通常需要走银行内部变更审批窗口（耗时 1~3 周）**。一旦证书在午夜过期，整条资金通道瞬间归零。

1. **入库格式归一化与静态体检（`cert-normalizer`）**：
   - 将银行发来的 `.pfx`/`.p12`、DER `.cer` 或国密双证书包统一转换为受控 PEM 元数据并存入 KMS/Vault（销毁本地临时明文私钥），自动扫描输出 SAN 缺失预警、有效期起止与 `SPKI SHA-256` 指纹。
2. **四级长周期到期告警（`T-60d` / `T-30d` / `T-14d` / `T-3d`）**：
   - Prometheus 实时暴露每张渠道根证书、对端自签叶证书与我方出站客户端证书的剩余有效天数；**提前 60 天自动创建银行换证跟进工单**，提前 14 天尚未录入下一代备用证书即升级为 P1 值班告警。
3. **双槽位新旧重叠平滑切换（Dual-Slot Hot Rotation）**：
   - **验签侧（信任对端）**：`allowed_spki_sha256` 与 `client_ca_bundle` 原生支持同时挂载 `[current_cert, upcoming_cert]`。银行在维护窗口切换新自签证书的瞬间，平台无需掐秒表重启，毫秒级无感兼容；待观察 48 小时稳定后再移除旧证书。
   - **发证侧（我方出站客户端证书）**：在 HSM 内提前用新密钥生成 CSR 交银行签回 `upcoming_client_cert` 预置入库，按与银行约定的生效时刻通过配置热重载原子切换 `active_slot`，存量在途请求零中断（实操步骤见 [银行双向 mTLS 与自签证书接入指南](guides/channel-mtls-and-self-signed-certs.md)）。

---

## 3. 文件传输网关（`pay-file-gateway`）：安全 `SFTP` 标准与遗留 `FTP` 安全治理

在大宗清算对账（`T+1` Settlement Files）、银行批量代付发盘/回盘与拒付争议文件交换中，HTTP API 远未一统天下——**`SFTP` 必不可少且安全可靠，但部分传统银行至今只提供明文 `FTP`（或老旧 `FTPS`）也是必须正视的客观现实**。

### 3.1 文件传输协议安全分级与接入红线

| 协议类型 | 安全性定级 | 端口与连接特征 | 平台接入策略与强制补偿护栏 |
| :--- | :---: | :--- | :--- |
| **`SFTP` (SSH File Transfer Protocol, SSHv2)** | **安全（首选标准）** | 单一 TCP `22` 端口（无额外动态数据端口，极易穿过单 `/32` 静态出口代理！） | 1. 认证优先采用 **`Ed25519` / `RSA-4096` 密钥对**（或银行要求的“公钥 + 密码”双因素）；<br/>2. **强制钉死对端服务器 `known_hosts` 主机公钥指纹（Strict Host Key Checking）**，一旦对端指纹突变立即熔断报警，彻底杜绝 DNS/BGP 劫持喂入假对账单！ |
| **`FTPS` (FTP over Explicit/Implicit TLS)** | **较安全（次选）** | 控制端口 `21`/`990` + **动态被动数据端口 `PASV`** | 强制 TLS 1.2+ 与服务端证书链校验，启用 **TLS Session Reuse**（许多银行 FTPS 服务器强制要求数据连接复用控制连接的 TLS 会话，否则拒绝传文件！），并绑定同一固定 `/32` 出口源 IP |
| **明文 `FTP`（老旧遗留通道）** | **高危（严格隔离受控！）** | 明文控制端口 `21` + 明文动态 `PASV` 数据端口（账密与账单裸奔） | **严禁核心网直接裸连公网明文 FTP！必须同时满足三项补偿控制**：<br/>① **网络层补偿**：必须运行在已建立的 **银行 IPsec VPN 加密隧道或物理专线** 内部（由底层隧道提供传输加密）；<br/>② **内容层防篡改补偿**：若银行确无专线，强制要求账单文件采用 **PGP/GPG 非对称加密签名**，或通过独立 HTTPS/SFTP 控制接口核对当日账单文件的 **SHA-256 摘要 + 总笔数 + 总金额**；<br/>③ 仅在独立沙箱 `pay-file-gateway` 运行极简无特权客户端，账号严格限制为单目录只读。 |

---

### 3.2 遗留 `FTP` / `SFTP` 生产落地的四大经典深坑与工程解法

#### 坑一：老银行 `FTP` 被动模式（`PASV`）过单 IP 边界失败 & 吐回银行内网私网 IP
- **现象**：控制通道 `21` 登录成功，一执行 `LIST` 或 `RETR` 下载账单就卡死超时或被银行防火墙 `RST`。
- **两大真凶与解法**：
  1. **控制流与数据流出口 IP 不一致**：如果负载均衡把 `21` 控制连接分到了 `EIP_A`，把 `PASV` 高位端口数据连接分到了 `EIP_B`，银行 FTP 防火墙检测到 IP 变化会立即判定为连接劫持踢掉！`pay-file-gateway` 对同一会话的控制流与数据流**强制绑定同一个 `/32` 本地出口 `bind_ip`**。
  2. **`227 Entering Passive Mode (192,168,10,5, ...)` 内网地址泄漏**：许多老银行的 FTP 服务架在自家 NAT 后面却忘了配外网宣告地址，`PASV` 响应报文里返回的是银行内部 `192.168.x.x` 私网 IP！客户端配置 `pasv_promiscuous_override_ip = true`（仅针对已认证白名单银行网关），自动丢弃响应里的不可达私网 IP、改连控制通道已验证的银行公网/专线对端 IP + 协商端口，一举打通。

#### 坑二：银行批处理慢速写文件导致“拉走半截对账单”，引发几万笔 P0 假短款报警！
- **现象**：银行凌晨 `02:00` 启动 COBOL/批处理脚本往 SFTP/FTP 目录生成 300MB 对账单（耗时 4 分钟写完），我方定时任务 `02:01` 连上去把刚写了 50MB 的半截文件拉回来直接开跑对账，结果剩下 80% 的订单全被判成“渠道无记录（P0 短款）”并误冻结全站商户提现！
- **三道原子完整性护栏（缺一不可）**：
  1. **只认哨兵就绪文件（Sentinel / Flag File）**：优先遵循金融规范——必须检测到配套的 `settlement_20261213.csv.ok`（或 `.done` / `.chk` / `.sha256`）出现后，才开始下载主数据文件，且自动过滤忽略 `.tmp` / `.part` / `.writing` 临时后缀文件；
  2. **无哨兵老银行的“静默稳定窗口（Quiescence Check）”**：对不提供 `.ok` 文件的简陋银行 FTP，网关连续两次间隔 `30 秒` 轮询检查文件 `size` 与 `mtime` 均不再增长后才启动下载；
  3. **首尾控制行强校验（Header & Trailer Control Totals）**：进入 `pay-recon` 解析前，强制核对文件尾行汇总记录（如 `TRAILER|total_records=48291|total_amount_minor=984210500`）与实际解析出的明细行数、明细金额累加和 **100% 相等**；凡差 1 行或少换行符，一律判定为 `IncompleteFile` 丢弃并延迟 15 分钟重拉，**绝不把残缺账单喂进对账引擎**！

#### 坑三：账单文件投毒、超大解压炸弹与编码乱码（`GBK` / `EBCDIC` / `Shift_JIS`）
- **防护与归一化**：
  - 流式限制单文件与 ZIP/GZIP 解压后最大字节上限（防 Zip Bomb 打爆对账节点内存）；
  - 按通道配置显式字符集解码器（国内老银行常见 `GBK`/`GB18030`，日本银行 Zengin 常见 `Shift_JIS` 半角片假名，欧美老主机定长文件常见 `ISO-8859-1`），统一无损转码为严格校验的 `UTF-8`；
  - 导出给财务人员查看的差异报表自动剥离单元格首字符危险公式前缀（`=`, `+`, `-`, `@`, `\t`, `\r`），防止恶意商户在订单备注中藏匿 **CSV/Excel 公式注入载荷**。

#### 坑四：原始账单不可抵赖存证
- `pay-file-gateway` 每成功下载一份外部银行/卡组账单原件，在解析入库前**先对原始未改动字节流计算 `SHA-256` 并连同 PGP/脱离签名一并归档至只读 WORM 对象存储**。日后与银行或商户发生任何清结算金额争议时，可随时调出带哈希时间戳的银行原始电子账单原件举证。

延伸阅读：[02. 总体架构设计](02-overall-architecture.md) · [10. 不可篡改复式记账账本与三方对账架构](10-double-entry-ledger-and-reconciliation.md) · [收单与渠道排障手册](runbook-payin-and-channel-troubleshooting.md)。
