# 银行双向 mTLS 与自签证书接入、指纹钉死与轮换指南

对接传统商业银行、本地清算行或专线前置机时，对方经常要求开启**出/入站双向 TLS（mTLS）**，且发来的服务端或客户端证书往往是**银行自建私有 CA 甚至单张不规范的自签叶证书**（如缺失 `SAN` 扩展、专线裸 IP 访问域名证书、或误带 `CA:TRUE`）。

本指南给出在不关闭证书校验（**严禁 `insecure_skip_verify = true`**）、不污染操作系统全局 CA 信任库的前提下，安全完成接入验收与零停机换证的标准步骤。

---

## 第一步：离线体检银行证书包并选择校验模式

拿到银行技术支持发来的证书文件（`.cer` / `.crt` / `.pfx`）后，先在隔离终端转换并核查其 X.509 关键扩展，切勿直接盲填上线：

```bash
# 1. 若银行为二进制 DER (.cer)，先查看完整扩展字段（重点盯 Basic Constraints、Subject Alternative Name 与 Not After）
openssl x509 -inform DER -in bank_peer.cer -text -noout

# 2. 提取该证书的 SubjectPublicKeyInfo (SPKI) SHA-256 公钥指纹（用于钉死校验，与客户经理双通道核对）
openssl x509 -in bank_peer.pem -pubkey -noout \
  | openssl pkey -pubin -outform DER \
  | openssl dgst -sha256
```

根据体检结果按下表选择该连接器（`connector_id`）的独立 `TlsProfile` 模式：

| 银行证书体检特征 | 应选用的校验模式 (`verify_mode`) | 关键配置项 |
| :--- | :--- | :--- |
| 具备规范 `CA:TRUE` 根证书 + 叶证书含 `CA:FALSE`、`serverAuth` 与匹配的 `SAN` | **`isolated_ca`**（分通道独立 CA 信任库） | `ca_bundle_ref = "vault://certs/bank_a_ca.pem"`（若走专线裸 IP 访问域名证书，加配 `tls_sni_override = "gw.bank.intra"`） |
| 单张裸自签叶证书，缺失 `SAN`（仅含 `CN`）、或叶证书误带 `CA:TRUE`、或无 `EKU` | **`pinned_spki_sha256`**（公钥指纹强钉死） | `allowed_spki_sha256 = ["<主证书公钥64位hex>", "<换证过渡期备证书hex>"]`，同时保持有效期与握手签名强校验 |

---

## 第二步：私钥不出库生成我方双向 mTLS 客户端 CSR

当银行要求我方出示客户端证书时，**优先由我方在 KMS / HSM 内生成密钥对并仅将 `.csr` 公钥请求文件发给银行签发**（避免由银行生成含私钥的 `.pfx` 通过邮件明文传来传去）：

1. 在隔离密钥管理系统内生成 `RSA-2048/4096` 或 `ECDSA P-256`（境内国密通道生成 `SM2` 签名与加密双密钥对）并导出 `merchant_client.csr`；
2. 将 `.csr` 与我方报备的 **1~2 个精确 `/32` 出口静态 IP** 一并提交银行开通白名单；
3. 银行签回客户端证书链后挂载至该连接器独立配置块，并在出站网关绑定对应的 `/32` `bind_ip`。

---

## 第三步：入站银行回调“三重交叉锁死（Triple-Lock）”验收

若银行向平台推送异步通知时也使用双向 mTLS（银行作为 TLS 客户端出示自签或私有 CA 证书），上线前必须按顺序执行以下四组负向对抗测试，证明任何单一防线被绕过都无法伪造入账：

| 对抗测试用例 | 预期拦截层与返回结果 | 验收证明了什么 |
| :--- | :--- | :--- |
| **1. 非白名单 IP + 持合法证书访问** | L4 防火墙 / 网关入口直接丢弃或 `403` | `/32` 源 IP 白名单（经 `PROXY protocol v2` 透传）生效 |
| **2. 白名单 IP + 不带客户端证书访问** | TLS 握手层直接断开（`alert certificate required`） | 入站 `client_auth = "require"` 强制双向认证生效 |
| **3. 持 A 银行合法客户端证书请求 B 银行回调路径 `/webhooks/bank_b`** | L7 网关/回调网关返回 `403 Forbidden` | 网关清洗外部头并按实测 `x-ferry-client-cert-sha256` 绑定专属路由，**彻底阻断跨渠道证书越权** |
| **4. 源 IP 与客户端证书均合法，但篡改 JSON 金额 1 分钱** | `pay-webhook` 报文层二次验签（JWS/XML-DSig/SM2）返回 `401` | 传输层 mTLS 与应用层业务报文签名双重独立生效 |

---

## 第四步：银行换证窗口的零停机轮换顺序

收到 `T-60d` 证书即将到期工单后，严格按**“先加信、再切换、后摘旧”**三步执行，全程 0 秒停机：

1. **对端银行更换服务端/回调客户端证书时**：提前拿到银行新证书（或新公钥指纹），将其追加进该连接器的 `ca_bundle_ref` 或 `allowed_spki_sha256` 列表第二个槽位并热重载；银行在维护夜切证瞬间自动无感命中新槽位；稳定运行 48 小时后移除过期旧指纹。
2. **我方更换出站客户端证书时**：提前用新密钥生成 CSR 请银行签回新客户端证书并确认银行侧已激活新证书信任；在低峰窗口将连接器出站证书指针热切换至新槽位，实时观察 5 分钟内新握手成功率 `100%`（若银行侧未同步生效，1 秒内热回退至仍在有效期内的旧证书槽位）。

延伸阅读：[13. 金融网络边界、单 IP 白名单与 SFTP/FTP 文件网关](../13-network-ip-whitelist-auth-and-file-gateway.md) · [收单与渠道链路排障手册](../runbook-payin-and-channel-troubleshooting.md)。
