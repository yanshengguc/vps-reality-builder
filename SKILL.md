---
name: vps-reality-builder
description: 云 VPS 搭建 + VLESS 代理节点部署全流程技能。覆盖 Azure/GCP/任意 Ubuntu VPS 与 Cloady 免费容器平台:CLI 登录、创建 VM、双层防火墙(NSG+ufw)、Xray Reality 443 部署或 Cloady WS+TLS 部署、标准 vless 链接与二维码生成(客户端自选:v2rayN/v2rayNG/Clash 系/NekoBox 等)、连通性诊断;以及 v2rayN 客户端侧的 TUN/全局/分流配置与卡顿排查(DNS 走代理导致分流失效、国内站变慢)。当用户提到"搭 VPS/建服务器/开云主机/搭节点/Reality/xray/v2rayN 节点/科学上网服务器/美国节点/日本节点/检查 IP/端口不通/开 TUN/全局还是分流/国内网站分流/节点卡顿"等任何涉及购买或配置云服务器做代理的场景时,必须使用本技能,即使用户没有明说"Reality"或"代理"字样。也适用于已部署节点出问题时的排查(端口不通、连不上、IP 被墙、能连但慢)。
---

# VPS Reality Builder

从零把一台云 VPS 变成 VLESS Reality 代理节点,并输出标准 vless 链接,用你喜欢的客户端导入(v2rayN/v2rayNG/Clash 系/NekoBox 等)。全流程 CLI 驱动,用户只负责账号登录和最终验收。

## 分工:Agent 做事,用户只做三件

本技能面向**任何支持 Agent Skill 的普通 AI Agent**。把技能装给 Agent 之后,分工是固定的:

| 谁做 | 做什么 |
|---|---|
| **Agent** | 选云建议、CLI 登录、建 VM、双层防火墙、部署 Reality、端到端验证、生成客户端配置、卡顿/IP 被封排查 |
| **用户(只做三件)** | ① **注册账号**(云平台账号,按 Agent 给的链接去注册) ② **回答需求**(Agent 提问:要哪个地区、干什么用、要不要长期用) ③ **最终验收**(在自己手机/电脑上连上节点,确认能用) |

账号密码、MFA、邮箱验证码永远由用户本人操作,Agent 不碰凭据;节点密钥只写用户本地文件。

## 铁律(先读这个)

1. **绝不用浏览器自动化操作云门户**。本机环境拉起的浏览器窗口用户看不到(渲染正常但 GUI 不显示),用户没法在里面登录。一律走 CLI + 设备码登录,登录动作(密码/MFA)永远由用户本人完成,AI 不碰凭据。例外只有一种:平台登录方式本身就是邮箱验证码(验证码由用户在聊天里提供,AI 全程不碰密码),且平台没有可用的 CLI 登录方式;即便如此,有 CLI 或 MCP 时优先走 CLI。2026-11-05 实测:Cloady 邮箱验证码登录走浏览器跑通,登录页 Cloudflare Turnstile 在个别环境下连续拒绝,换环境后通过。
2. **节点密钥绝不外泄**。UUID/私钥/分享链接只写入用户本地文件(如 `vless-node-info.md`),不打印到无关日志、不提交任何仓库、不放进记忆文件。
3. **改 xray 配置前必须 `-test` 校验,失败立即用 `.bak` 回滚**。用户现有节点往往在跑,服务中断是事故。
4. **新增 inbound 共存,但明文协议绝不许与 Reality 同机**——旧节点可能还在用,所以默认保留;但 VMess / Shadowsocks 这类**无 TLS 明文协议**一旦被识别,GFW 封的是**整个 IP**,会把同机的 Reality、Hysteria2 一起拖死(2026-10-29 实战:10086 明文 VMess 导致 Reality+Hysteria2 全灭)。发现同机存在明文 inbound,必须向用户明确提示风险并建议移除。
5. 破坏性操作(删 VM/删资源组/重置配置)先向用户确认。
6. 冗余输出重定向到文件,控制 token 消耗;SSH 命令用脚本文件 `ssh 'bash -s' < script.sh` 传递,避免嵌套引号地狱。
7. **任何新开端口必须端到端验证,不能只看服务端状态**——服务端 `ss -lunp` 显示监听、`systemctl is-active` 显示 active,**都不等于外网能连**(ufw/NSG 在服务端内部完全看不见)。必须"本地发包 + 服务器 tcpdump 抓包"或客户端实连确认。2026-10-29 教训:Hysteria2 部署一个月,NSG 从未放行 UDP 443,服务一直空跑。
8. **客户端分流必须验 DNS 出口,不能只看路由规则**——运行时配置里有 `geosite:cn → direct` 不代表分流生效。Xray 的 DNS 模块查询若经代理发出,国内域名会被解析成海外 CDN 节点,`geoip:cn` 匹配不上,规则等于白写(2026-10-30 实战:baidu 2109ms 比 google 765ms 还慢)。判定与修法见 [references/v2rayn-client.md](references/v2rayn-client.md)。

## 流程总览

```
① 选云 → ② CLI 登录(设备码) → ③ 建 VM + 开端口 → ④ SSH 部署 Reality
→ ⑤ 端到端验证 → ⑥ 生成客户端配置(链接+二维码) → ⑦ 用户双端验收

零成本 / 不想绑卡分支:③④ 换成 ④-B Cloady 免费容器(VLESS + WS + TLS,无 SSH)
```

### ① 选云(先问清用户的"地区"需求)

### 先问一句:是不是学生(有学生认证吗)

学生和非学生的可选范围不一样,先确认身份再推荐:

- **学生(有学生认证)**:优先 Azure for Students——$100/年、**不用绑卡**;要美国节点走 AWS($200 额度)或 GCP($300 试用);不要钱走 Cloady $0 免费档。
- **非学生**:没有 Azure 学生版和学生包。优先 GCP $300/90 天或 AWS $200/6 个月(都要绑卡);不想绑卡只剩 Cloady $0 免费档。

| 云 | 学生额度 | 区域限制 | 适用 |
|---|---|---|---|
| AWS | 新账号 $200 额度/6 个月,EC2 从额度里扣(2025-07-15 前老账号:750 小时/月 t2.micro 12 个月) | 无 | ✅ 已确认跑通;美国区首选之一,需绑卡,记得设账单告警;**CLI 完备,Agent 操作友好** |
| Azure for Students | $100/年 | **有系统区域白名单**,美国区全封死 | ✅ 已确认跑通;亚太节点(日/韩/新/马/印尼);**az CLI 完备,Agent 操作友好** |
| GCP 免费试用 | $300/90天,无需学生认证,绑卡即得 | 无 | 美国节点首选 |
| DigitalOcean(学生包) | $200/1年 | 无 | 备胎 |
| 甲骨文 OCI Always Free | 永久免费:2 OCPU / 12GB ARM + 2 台 AMD 微型机(2026-06 砍半) | 无 | 新加坡/东京可选;需绑卡 $1 验证,**新加坡 Ampere 常无库存要抢**;CLI(`oci`)可用但建机部署**未实测** |
| Cloady 免费档(容器平台,非 VPS) | $0 永久,0.5 vCPU/1GB/5GB,不绑卡 | usw1 等区域免费 | ✅ 已确认跑通(2026-11-05 实测);**不要钱、快速上线首选**;WS+TLS,延迟比直连高 |
| 任意裸 VPS | - | 无 | 通用 |

**Azure 区域白名单是订阅级系统策略,用户改不了,别浪费时间试**。查询方法见 [references/azure.md](references/azure.md)。用户要美国 IP 时直接推荐 AWS 或 GCP。提醒用户:订阅 ChatGPT、谷歌商店、GitHub 等**不需要美国 IP**(日韩新加坡均支持),先确认真实需求再选区,能省一半延迟。

**选云优先看 CLI 完备度**:AWS 与 Azure 的 CLI 覆盖最全,Agent 全程 CLI 操作最顺手,优先推荐;需要浏览器操作的平台一律降级(见铁律 1)。

### ② CLI 登录(参考各云 reference)

- Azure:`az login --use-device-code`,设备码 15 分钟过期,过期就重发,让用户"输完码走到显示已登录为止"。
- **Windows 沙箱坑**:bash 沙箱写 `~/.azure` 会被拒(报 FileNotFoundError 但目录实际存在)。解法:`AZURE_CONFIG_DIR` 指向工作区目录,如 `.workbuddy/azconfig`,所有 az 命令都带这个环境变量(建议写 wrapper 脚本)。
- GCP:`gcloud auth login --no-launch-browser`。

### ③ 建 VM + 防火墙

标准配置:Ubuntu 24.04 LTS、SSH 密钥登录(专用新密钥,如 `~/.ssh/id_ed25519_<cloud>`)、独立安全组。
**防火墙是两层的**:云安全组(NSG/防火墙规则)+ 系统内 ufw。两层都要放行所需端口(典型 22/443)。见 [references/troubleshooting.md](references/troubleshooting.md) 的"443 连不通"诊断顺序。

### ④ 部署 Reality(核心脚本 `scripts/deploy_reality.sh`)

前置检查:服务器上已有 xray 则直接复用二进制;没有则先装(官方安装脚本)。然后:

1. 测候选 SNI 伪装站(要求 TLS1.3 + h2),选与服务器**地理/品牌合理**的大站(首尔机配 samsung.com 是范例)
2. 生成 UUID / x25519 密钥对 / shortId
3. **合并**新 443 Reality inbound 进现有 config.json(保留旧 inbound),改前自动备份
4. `xray -test -config` 校验 → `systemctl restart xray` → 确认新旧端口都在监听

**关键坑:Xray 26.x 的 `xray x25519` 输出格式是 `PrivateKey: xxx` 和 `Password (PublicKey): xxx`(冒号后无空格、字段名带空格变化),解析必须用 `awk -F': *' '{print $2}'` 兜底,拿到空值就是事故**(会导致配置校验失败、服务中断)。脚本已内置健壮解析。

### ④-B Cloady 容器部署(免费档,VLESS + WS + TLS)

不走 VPS 时的另一条路,全流程见 [references/cloady.md](references/cloady.md)。只留要点:

1. 邮箱验证码注册,新建 workspace 与应用(区域 usw1,环境 production),部署前先在 Billing 页核实免费档仍在(PLAN: Free,月费 $0.00);出现 `payment_required` 说明超出免费额度,先缩小配置,不要绑卡硬上。
2. 文件夹上传三个文件:`Dockerfile`(多阶段构建,官方 xray 镜像没有 shell,必须把二进制拷进 Alpine)、`docker-compose.yml`(端口 `3000:3000`,资源限制 0.5 CPU/512M)、`config.json`(VLESS + WS,容器内监听 3000,TLS 由平台边缘终结)。可用 `scripts/gen_cloady_ws.sh <目标目录>` 一键生成。
3. 平台自动签发通配符 TLS 证书,对外 443,域名形如 `<应用名>-<随机码>-<workspace>.cloady.io`。

### ⑤ 端到端验证(部署完必做,按顺序)

```bash
# 1. 云外 TCP 可达(从本地跑,不是服务器上跑)
python -c "import socket;s=socket.socket();s.settimeout(8);s.connect(('<IP>',443));print('OPEN')"
# 2. 伪装验证:看到的必须是伪装站真证书
echo | openssl s_client -connect <IP>:443 -servername <SNI> 2>/dev/null | grep -E 'subject=|TLSv1.3'
```

不通就按 troubleshooting 的三层顺序查:云安全组 → ufw → 网络路径/GFW。

WS + TLS 节点(Cloady)的验证不同:域名可解析后,对 WS 路径发 HTTPS 请求应返回 **400**(xray 对非 WS 请求的正常响应),根路径 404 也正常;再把 `vless://` 链接导入用户选定的客户端实连。延迟与速度不要用部署侧的机器代测:2026-11-05 教训,本机出站经出口代理中转,TLS 握手被中间人拦截,直连建连时间测到的是网关不是节点,5 次重试退避还会被误读成延迟;真实数字必须在用户手机客户端里测(节点延迟测试 + 实际打开网页/下载)。

### ⑥ 客户端配置(`scripts/gen_client_config.py`)

生成三件套到工作区:`vless://` 分享链接、二维码 PNG、参数明细 Markdown(含服务器 SSH 信息与变更记录,文件头标注"仅限本人,勿外传勿提交")。二维码依赖 `qrcode` 库(装在隔离 venv)。

**客户端按用户喜好自选,不替用户定**:先问用户用什么客户端(v2rayN/v2rayNG/Clash 系/NekoBox/Streisand/sing-box 等);没偏好默认 v2rayN/v2rayNG。vless 链接与二维码可直接导入 v2rayN/v2rayNG/NekoBox/Streisand/sing-box 系客户端;Clash 系(Mihomo 内核)不直接吃 vless 链接,需用参数明细手动填代理配置或走订阅转换,不要硬说链接通用。详见 [references/clients.md](references/clients.md)。

### ⑦ 用户验收清单

用用户选定的客户端导入并设为活动节点(电脑 v2rayN 导入链接,手机 v2rayNG 扫码,Clash 系见 references/clients.md);验证 Google Play、ChatGPT、GitHub、YouTube 4K。卡在订阅支付时提醒:国内卡直付 OpenAI 常被 Stripe 拒,走 iOS 应用内订阅。

## 运维:IP 被封后的判定与换 IP(2026-10 实战)

节点"突然全挂"时,**先定性,别急着重装**。三步 5 分钟:

### ① 判定(区分"机器死了"和"IP 被墙")

| 检查 | 方法 | 读法 |
|---|---|---|
| 本地端口矩阵 | 连 22/443/旧端口 + 几个随机端口 | **全 Timeout(静默丢包)= IP 级黑名单**;部分 RST = 端口关闭,机器活着 |
| **22 通但 443 断** | SSH 能进 + 境外测 443 可连 + 本地客户端 TCPing 全 -1 | **端口级封锁**(2026-11-18 Azure 韩国+日本同天中招,存活 20 天 / 6 天);换 IP 即可,服务端零改动 |
| 境外回连 | `check-host.net/check-tcp?host=<ip>:443`(API 见 troubleshooting 四) | 境外全通 + 本地全断 = **IP 被墙**,服务器无辜 |
| 路由 | `tracert -d <ip>` | 能到云厂商骨干(如 Azure `51.10.x.x`)却到不了目标端口 = 定向丢包,不是出口拥堵 |

⚠️ 陷阱:测端口时会发现 **25 端口"OPEN"**——那是国内运营商对 SMTP 的伪响应劫持,连谁都通,不能当连通证据。

### ② 换 IP(服务端一行都不用改)

xray / hysteria 都监听 `0.0.0.0`,NSG/ufw 绑在 NIC/子网上,**换 IP 不影响任何服务配置**,只需更新客户端地址。
- Azure:`az network public-ip create` → `az network nic ip-config update` → 删旧 IP(命令见 references/azure.md)
- AWS:分配新 Elastic IP → 关联实例 → **释放旧 IP**(不释放会持续计费)

### ③ 换完必须做的两件事

1. **移除明文 inbound**(VMess/SS)——否则新 IP 会以同样方式再被封,换 IP 只是续命。
2. **端到端回归**:本地 TCP 可达 → TLS 伪装证书正确 → 客户端实连测速。

### ④ 反复被封的终极方案

套 **Cloudflare**(VLESS + WebSocket + TLS),对外 IP 是 CF 的,封不到源站;代价是延迟 +30~80ms。
Reality **不能**过 CDN(它依赖直连 TLS 握手特征),要上 CF 必须换传输层。

## 客户端:v2rayN 的 TUN 与分流

服务端通了不等于用着快。全量解剖见 [references/v2rayn-client.md](references/v2rayn-client.md),这里只留最关键的三件事。

### 三种模式的本质差别

| 模式 | 捕获层 | 命令行/游戏/UWP |
|---|---|---|
| 系统代理(规则) | 应用层,程序可无视 | 不走 |
| 系统代理(全局) | **同上,只是规则全转发** | 不走 |
| TUN | 虚拟网卡 + 路由表 | 走 |

"全局"不改捕获层——不认系统代理的程序照样直连,这是最普遍的误解。

### 一分钟判定在不在分流

```powershell
$xid = (Get-Process xray).Id
Get-NetTCPConnection -OwningProcess $xid |
  Where-Object { $_.RemoteAddress -notmatch '^(127\.|::1|0\.0\.0\.0)' } |
  Group-Object RemoteAddress | Sort-Object Count -Descending | Select-Object Count, Name -First 15
```

只有代理服务器 IP = 全局;出现国内 IP = 分流生效。

### DNS 解析到海外:先看是不是全局模式

根因是运行时配置末条 `{ "inboundTag": ["dns-module"], "outboundTag": "proxy" }`,**但这条坑只在全局模式下踩得到**。2026-12-15 实测:切到「绕过大陆」后,规则里 `geoip:cn → direct` 排在前面,119.29.29.29 的查询命中它走直连,国内域名回归国内 IP(baidu 2109ms → 136ms)。**先确认路由预设,别急着换核心。**

### 提权限制(AI 必读)

AI 无法自动提权启动 GUI:UAC 弹窗无人应答、`Start-Process powershell -Verb RunAs` 被安全策略拦。**改完配置后,"以管理员身份启动 v2rayN"必须交给用户手动完成**,AI 只做改配置和事后验证。

## Reference 索引(按云读取,不要全读)

- [references/aws.md](references/aws.md) — 免费额度新老账号差异、账单告警、建机与安全组、删机防扣费
- [references/azure.md](references/azure.md) — az wrapper、设备码登录、AZURE_CONFIG_DIR 沙箱坑、区域白名单查询、vm create/NSG 完整命令
- [references/gcp.md](references/gcp.md) — gcloud 安装登录、e2-micro 免费层、美国区建机、防火墙规则、出站流量计费提醒
- [references/cloady.md](references/cloady.md) — Cloady 免费档核实、邮箱验证码注册、Dockerfile 多阶段构建、compose 部署、WS+TLS 端到端验证、与 VPS Reality 的取舍
- [references/oracle.md](references/oracle.md) — 甲骨文 Always Free 现状、oci CLI 两种认证、建机待实测(草稿状态)
- [references/clients.md](references/clients.md) — 各客户端导入方式对照表(v2rayN/v2rayNG/NekoBox/Streisand/sing-box/Clash 系)
- [references/troubleshooting.md](references/troubleshooting.md) — 443 连不通三层诊断、x25519 解析、设备码过期、节点 IP 被墙判断与换 IP
- [references/v2rayn-client.md](references/v2rayn-client.md) — v2rayN 配置地图、TUN/全局/分流判定、DNS 走代理导致分流失效、TUN 连带影响、提权限制
