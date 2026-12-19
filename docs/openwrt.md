# 🌐 OpenWrt 旁路由部署指南

> 本指南详细介绍如何在 **OpenWrt 旁路由** 上部署「美国住宅 IP 三层链式代理」方案,实现**全屋设备自动走固定 IP**,无需每台设备单独配置客户端。
>
> 基于 [社媒固定 IP 部署指南](../README.md) 的路由器适配版本。

---

## 🎯 为什么用旁路由方案

前面几份文档(Mac / Windows / iOS / Android)都是**每台设备单独装客户端**。但有些场景单设备方案搞不定:

- 🖥️ **智能电视 / 机顶盒**:无法装 Clash 客户端,但想看 Netflix / YouTube
- 📷 **网络摄像头 / IoT 设备**:需要固定 IP 才能稳定连接海外服务
- 👨‍👩‍👧 **全家共用**:家人的设备懒得一台台配
- 🎮 **游戏机 / NAS**:无法装代理软件

**旁路由方案一次配好,接入这个网络的所有设备自动走固定 IP**,这才是终极形态。

### 旁路由 vs 主路由

| 方案 | 优点 | 缺点 |
|------|------|------|
| **主路由**(代理跑在唯一的路由器上) | 全自动,所有设备无感 | 配置出错全家断网,对路由器性能要求高 |
| **旁路由**(代理跑在额外的小盒子上) | 不影响主网络,出问题只需拔掉旁路由,灵活可控 | 需要额外一台设备,要手动指定网关 |

**本指南采用旁路由方案**,因为它**风险可控** —— 旁路由挂了,主路由还能正常上网,只是没了代理而已。

---

## 💡 我自用的方案(路由器也一样)

三层链路分别需要机场、VPS 和住宅代理。下面按用途列出选项，机场只需选一家。部分链接为邀请或推广链接，作者可能获得返佣。更多选择和支付方式见 [静态住宅 IP](https://anchor-ip.cc/providers/?category=residential)、[跳板 VPS](https://anchor-ip.cc/providers/?category=vps) 和 [机场订阅](https://anchor-ip.cc/providers/?category=airport)。

### 1️⃣ 机场订阅(翻墙)

- [WgetCloud](https://invite.wgetcloud.ltd/auth/register?code=4YxbYf) 是本文自用组合的第一跳，支持 Trojan 协议。
- [TAG Internet](https://tagss.pro/#/auth/keFKrLkg) 适合需要更多地区可选的读者，覆盖 133 个地区、236 条线路（以服务后台为准）。两者都只负责把流量送往 VPS，最终出口仍由住宅代理提供。

### 2️⃣ 美国 VPS(固定跳板)

**Racknerd 特价 KVM VPS** —— 年付 $10-15,1GB 配置足够做中转,IP 永久固定。

- [RackNerd](https://my.racknerd.com/aff.php?aff=19430)：上文示例使用的 VPS。
- [搬瓦工（BandwagonHost）](https://bandwagonhost.com/aff.php?aff=85555)：也可选它的美国机房做跳板。把 VPS 公网 IP 加入住宅代理白名单，后面的配置步骤相同。

### 3️⃣ 美国住宅 IP(最终出口)

**Cliproxy 静态长效 ISP 住宅 IP** —— $3.8 起/月,IP 固定不变,真实住宅网络。

👉 **[注册 Cliproxy](https://share.cliproxy.com/share/l1bvl4pxt)**

> 💡 已有可用机场订阅可以沿用。

---

## 📖 目录

- [架构原理](#架构原理)
- [前置准备](#前置准备)
- [完整部署步骤](#完整部署步骤)
  - [第一步:VPS 和住宅 IP 准备](#第一步vps-和住宅-ip-准备)
  - [第二步:旁路由网络设置](#第二步旁路由网络设置)
  - [第三步:安装 OpenClash](#第三步安装-openclash)
  - [第四步:OpenClash 基础配置](#第四步openclash-基础配置)
  - [第五步:导入订阅 + 链式代理覆写](#第五步导入订阅--链式代理覆写)
  - [第六步:让设备走固定 IP](#第六步让设备走固定-ip)
  - [第七步:验证](#第七步验证)
- [其他方案简介](#其他方案简介)
- [OpenWrt 特有问题](#openwrt-特有问题)
- [推荐服务商](#推荐服务商)

---

## 架构原理

旁路由方案的完整流量路径:

```
设备(电视/手机)
  → 旁路由 OpenClash(规则分流)
  → 机场节点(翻墙)
  → 美国 VPS(固定跳板)
  → 住宅 IP(最终出口)
  → 目标网站
```

- 国内流量:旁路由 OpenClash 判定为 DIRECT → 直接走主路由出去
- 固定 IP 流量(Twitter / Claude 等):走机场 → VPS → 住宅 IP 链式代理
- 其他海外流量:走机场节点

**所有逻辑都在旁路由上完成**,设备只需要把网关指向旁路由即可。

---

## 前置准备

### 硬件要求

- ✅ **一台已经刷好 OpenWrt 的设备**做旁路由(本指南假设你已有 OpenWrt 系统)
  - 推荐:**N1 盒子 / R2S / R4S / x86 软路由 / 树莓派**
  - ⚠️ **内存至少 256MB**(OpenClash + Mihomo 内核比较吃内存,128MB 勉强,512MB+ 最佳)
- ✅ 一个能正常上网的主路由
- ✅ 旁路由和主路由在**同一局域网**

> 💡 **推荐固件**:如果你还在选 OpenWrt 固件,**ImmortalWrt**(国人维护,插件源丰富,中文友好)是不错的选择。本指南假设你已经装好系统,不涉及刷机过程。

### 软件 / 服务

- ✅ 一个机场订阅 → [WgetCloud](https://invite.wgetcloud.ltd/auth/register?code=4YxbYf) 或 [TAG Internet](https://tagss.pro/#/auth/keFKrLkg)，任选其一
- ✅ 一台美国 VPS → [RackNerd](https://my.racknerd.com/aff.php?aff=19430) 或 [搬瓦工（BandwagonHost）](https://bandwagonhost.com/aff.php?aff=85555)
- ✅ 一个美国住宅 IP → 推荐 [Cliproxy](https://share.cliproxy.com/share/l1bvl4pxt)
- ✅ GitHub 账号(用于托管链式代理覆写文件,免费)

---

## 完整部署步骤

### 第一步:VPS 和住宅 IP 准备

VPS 购买和初始化、住宅代理白名单配置,**与其他平台完全一致**,参考主 README 的 [第一步:购买 VPS](../README.md#第一步购买-vps)。

完成后你应该有:
- ✅ VPS IP、SOCKS5 端口(1080)、账密
- ✅ 住宅 IP、账密(并已把 VPS IP 加入住宅代理白名单)

记下旁路由的局域网 IP 规划,例如:
- 主路由:`192.168.1.1`
- 旁路由:`192.168.1.2`(待会设置)

---

### 第二步:旁路由网络设置

旁路由的核心是:**只做代理网关,不做 DHCP**(DHCP 仍由主路由负责)。

#### 2.1 设置旁路由的 LAN IP

登录旁路由 LuCI 后台(默认通常是 `192.168.1.1`,如与主路由冲突需要改)。

进入 **网络 → 接口 → LAN → 修改**:

- **IPv4 地址**:设为一个和主路由同网段、但不冲突的地址,例如 `192.168.1.2`
- **IPv4 网关**:填**主路由**的地址 `192.168.1.1`
- **使用自定义 DNS**:填主路由地址 `192.168.1.1`(或加一个 `223.5.5.5` 保险)
- **子网掩码**:`255.255.255.0`

#### 2.2 关闭旁路由的 DHCP

进入 **网络 → 接口 → LAN → DHCP 服务器 → 常规设置**:

- ✅ 勾选 **「忽略此接口」**(Ignore interface)

这样旁路由不会和主路由抢着分配 IP。

#### 2.3 关闭 IPv6(避免泄露)

进入 **网络 → 接口 → LAN → DHCP 服务器 → IPv6 设置**:

- **RA 服务**:已禁用
- **DHCPv6 服务**:已禁用
- **NDP 代理**:已禁用

> ⚠️ IPv6 不关的话,设备的 IPv6 流量会绕过 OpenClash 直接出去,导致**固定 IP 失效或 IP 泄露**。

#### 2.4 保存应用

点 **保存并应用**。之后用新的旁路由 IP(`192.168.1.2`)重新登录后台。

---

### 第三步:安装 OpenClash

#### 3.1 检查内核架构

SSH 登录旁路由:

```bash
ssh root@192.168.1.2
opkg print-architecture
uname -m
```

记下架构(后面装 Mihomo 内核要对应)。

#### 3.2 安装依赖

```bash
opkg update
opkg install coreutils-nohup bash iptables dnsmasq-full curl ca-certificates ipset ip-full libcap libcap-bin ruby ruby-yaml kmod-tun kmod-inet-diag unzip kmod-nft-tproxy luci-compat luci-base
```

> 💡 如果提示 `dnsmasq-full` 与 `dnsmasq` 冲突,先卸载 dnsmasq:
> ```bash
> opkg remove dnsmasq && opkg install dnsmasq-full
> ```

#### 3.3 下载并安装 OpenClash

去 [OpenClash Releases](https://github.com/vernesong/OpenClash/releases) 下载最新的 `luci-app-openclash_x.x.x_all.ipk`。

可以直接在旁路由上下载安装(需要先能翻墙,或用主路由的代理):

```bash
cd /tmp
wget https://github.com/vernesong/OpenClash/releases/download/v0.46.xxx/luci-app-openclash_0.46.xxx_all.ipk
opkg install luci-app-openclash_0.46.xxx_all.ipk
```

> 💡 把 `0.46.xxx` 替换成实际最新版本号。

安装完成后,LuCI 后台 **服务** 菜单下会出现 **OpenClash**。

#### 3.4 安装 Mihomo 内核

OpenClash 需要 Mihomo(Meta)内核才支持 `dialer-proxy`。

进入 **服务 → OpenClash → 版本更新**:

- 找到 **「Meta 内核」** → 点击下载
- 等待内核下载完成

如果在线下载失败(网络问题),可以去 [Mihomo Releases](https://github.com/MetaCubeX/mihomo/releases) 手动下载对应架构的内核,通过 LuCI 上传。

---

### 第四步:OpenClash 基础配置

进入 **服务 → OpenClash → 全局设置**。

#### 4.1 模式设置

- ✅ **使用 Meta 内核**:勾选(必须,否则不支持 dialer-proxy)
- **运行模式**:选 **Fake-IP(增强)模式**(官方推荐,响应快)
- **代理模式**:选 **Rule(规则)**

#### 4.2 流量控制(旁路由关键设置)

- ✅ **路由本机代理**:勾选
- ✅ **禁用 QUIC**:勾选(防止 QUIC 绕过分流)
- ✅ **仅允许内网**:勾选(旁路由模式必须,只代理局域网设备)
- ⚠️ **绕过中国大陆 IP**:勾选(国内流量直连优化)

#### 4.3 DNS 设置

- ✅ **本地 DNS 劫持**:选 **「使用 Dnsmasq 转发」** 或 **「使用 Firewall 转发」**
- ✅ **禁止 Dnsmasq 缓存 DNS**:勾选

进入 **全局设置 → DNS 设置**:

- ✅ **自定义上游 DNS 服务器**:勾选
- ✅ **Fake-IP 持久化**:勾选
- **国内 DNS**:填主路由地址或 `223.5.5.5`(阿里 DNS)

> 💡 旁路由 DNS 配置不当容易导致国内网站打不开。最稳妥:国内 DNS 用运营商或 `223.5.5.5`,Fallback 不填。

#### 4.4 保存

点保存,**先不要启动**,等导入订阅和覆写后再启动。

---

### 第五步:导入订阅 + 链式代理覆写

OpenClash 0.46.150+ 支持**远程覆写文件**,这是注入链式代理配置最优雅的方式。

#### 5.1 导入机场订阅

进入 **服务 → OpenClash → 配置订阅**:

1. 点 **添加**
2. **配置文件名**:`Airport-FixedIP`
3. **订阅地址**:粘贴 WgetCloud 或 TAG 后台复制的 Clash 订阅地址（不是注册邀请链接）
4. ✅ 勾选 **在线订阅转换**(把各种协议统一转为 Clash 格式)
5. **订阅转换模板**:选一个带分流规则的模板
6. ✅ 启用 **添加 Emoji**、**UDP 支持**
7. 保存 → 点 **更新配置**

等待下载完成。

#### 5.2 准备链式代理覆写文件(GitHub Gist)

链式代理(VPS + 住宅 IP)需要通过覆写注入。我们把覆写内容托管到 GitHub Gist。

1. 浏览器访问 `https://gist.github.com`
2. **Filename**:`openclash-override.yaml`
3. **内容**粘贴下面这段(替换占位符):

```yaml
proxies:
  - name: 'US_VPS_Jump'
    type: socks5
    server: YOUR_VPS_IP
    port: 1080
    username: YOUR_USER
    password: 'YOUR_PASSWORD'
    udp: true
  - name: 'US_Static_ISP'
    type: http
    server: RESIDENTIAL_IP
    port: 443
    username: PROXY_USER
    password: PROXY_PASSWORD
    dialer-proxy: 'US_VPS_Jump'

proxy-groups:
  - name: '社媒固定IP'
    type: select
    proxies:
      - US_Static_ISP

rules:
  - DOMAIN-SUFFIX,eastmoney.com,DIRECT
  - DOMAIN-KEYWORD,eastmoney,DIRECT
  - DOMAIN-SUFFIX,cls.cn,DIRECT
  - DOMAIN-SUFFIX,cninfo.com.cn,DIRECT
  - DOMAIN-SUFFIX,sse.com.cn,DIRECT
  - DOMAIN-SUFFIX,szse.cn,DIRECT
  - DOMAIN-SUFFIX,sina.com.cn,DIRECT
  - DOMAIN-SUFFIX,sinajs.cn,DIRECT
  - DOMAIN-SUFFIX,baidu.com,DIRECT
  - DOMAIN-SUFFIX,cloudflareapi.com,DIRECT
  - DOMAIN-SUFFIX,cloudflareaccess.com,DIRECT
  - DOMAIN-SUFFIX,trycloudflare.com,DIRECT
  - DOMAIN-SUFFIX,argotunnel.com,DIRECT
  - DOMAIN-SUFFIX,twitter.com,社媒固定IP
  - DOMAIN-SUFFIX,x.com,社媒固定IP
  - DOMAIN-KEYWORD,twitter,社媒固定IP
  - DOMAIN-SUFFIX,twimg.com,社媒固定IP
  - DOMAIN-SUFFIX,t.co,社媒固定IP
  - DOMAIN-SUFFIX,instagram.com,社媒固定IP
  - DOMAIN-SUFFIX,cdninstagram.com,社媒固定IP
  - DOMAIN-SUFFIX,facebook.com,社媒固定IP
  - DOMAIN-SUFFIX,fbcdn.net,社媒固定IP
  - DOMAIN-SUFFIX,tiktok.com,社媒固定IP
  - DOMAIN-SUFFIX,tiktokcdn.com,社媒固定IP
  - DOMAIN-SUFFIX,claude.ai,社媒固定IP
  - DOMAIN-SUFFIX,claude.com,社媒固定IP
  - DOMAIN-SUFFIX,anthropic.com,社媒固定IP
  - DOMAIN-KEYWORD,anthropic,社媒固定IP
  - DOMAIN-KEYWORD,claude,社媒固定IP
  - DOMAIN-SUFFIX,openai.com,社媒固定IP
  - DOMAIN-SUFFIX,chatgpt.com,社媒固定IP
  - DOMAIN-KEYWORD,openai,社媒固定IP
  - DOMAIN-KEYWORD,chatgpt,社媒固定IP
  - DOMAIN-SUFFIX,gemini.google.com,社媒固定IP
  - DOMAIN-SUFFIX,aistudio.google.com,社媒固定IP
  - DOMAIN-SUFFIX,ipinfo.io,社媒固定IP
  - DOMAIN-SUFFIX,ifconfig.me,社媒固定IP
  - DOMAIN-SUFFIX,ipify.org,社媒固定IP
```

4. ⚠️ **务必选 `Create secret gist`**(含 VPS 账密,不能公开)
5. 创建后点 **Raw** 按钮,复制纯文本 URL

#### 5.3 在 OpenClash 配置远程覆写

进入 **服务 → OpenClash → 覆写设置** 或 **配置文件** 相关菜单,找到**远程覆写文件**选项:

1. 填入刚才的 Gist Raw URL
2. 保存

> 💡 不同 OpenClash 版本菜单位置略有不同。如果你的版本没有「远程覆写」入口,可以**直接编辑配置文件**:进入 **配置文件** → 选中你的 `Airport-FixedIP` 配置 → 编辑,把上面那段 YAML 的内容**手动插入**到对应的 `proxies` / `proxy-groups` / `rules` 段落(参考 Android 文档的手动插入方法)。

#### 5.4 启动 OpenClash

进入 **服务 → OpenClash → 运行状态**:

- 点击 **启用 OpenClash**
- 看日志没有报错,内核成功启动

---

### 第六步:让设备走固定 IP

旁路由配好了,但设备默认还是走主路由。有三种方式让设备走旁路由(从而走固定 IP):

#### 方式 A:单个设备手动指定网关(推荐先测试)

在某台设备(比如电脑)的网络设置里:

- **网关**:改成旁路由 IP `192.168.1.2`
- **DNS**:改成旁路由 IP `192.168.1.2`

只有这台设备会走代理,其他设备不受影响。**适合先测试**。

#### 方式 B:主路由 DHCP 全局指向旁路由(全屋生效)

在**主路由**的 DHCP 设置里,把**默认网关**和 **DNS** 都改成旁路由 IP `192.168.1.2`。

这样所有连接主路由的设备**自动走旁路由 → 走固定 IP**。

> ⚠️ 这个改动影响全屋。旁路由一旦关机,全屋断网(需要改回主路由)。建议先用方式 A 测试稳定后再用。

#### 方式 C:只让特定设备走(访客网络 / 静态绑定)

在主路由给特定设备(比如电视的 MAC 地址)单独设置 DHCP 静态分配,网关指向旁路由。其他设备走主路由。

**最灵活**,适合只想让电视/特定设备走固定 IP 的场景。

---

### 第七步:验证

#### 7.1 在已指定旁路由网关的设备上测试

浏览器访问:

```
https://ipinfo.io/ip
```

**应该显示你的住宅 IP**(例如 cliproxy 给你的那个美国 IP)。

#### 7.2 OpenClash 连接日志

进入 **服务 → OpenClash → 运行状态 → 连接**,访问 ipinfo.io 后,看到对应连接的链路应该是:

```
社媒固定IP → US_Static_ISP
```

#### 7.3 验证主要服务

- Twitter / Claude / ChatGPT:正常访问,无需验证
- 国内网站:正常(走 DIRECT)
- 电视上的 YouTube / Netflix:正常解锁

---

## 其他方案简介

除了 OpenClash,OpenWrt 上还有两个链式代理方案,简单介绍供参考:

### ShellCrash

- **特点**:纯 shell 脚本,**极省内存**,适合 64-128MB 的低配路由器
- **内核**:支持 Mihomo,同样支持 dialer-proxy
- **安装**:SSH 一行命令安装
  ```bash
  sh -c "$(curl -kfsSl https://gh-proxy.com/raw.githubusercontent.com/juewuy/ShellCrash/master/install.sh)"
  ```
- **适合**:不想装 LuCI 插件、追求轻量的玩家
- **缺点**:没有图形界面,全命令行操作,门槛较高

### Nikki (MihomoTProxy)

- **特点**:新一代 OpenWrt mihomo 插件,基于 TProxy
- **内核**:原生 Mihomo,dialer-proxy 支持完整
- **优点**:比 OpenClash 更轻、更新更快、配置更接近原生 mihomo
- **缺点**:相对新,生态和文档不如 OpenClash 成熟
- **适合**:喜欢尝鲜、熟悉 mihomo 原生配置的发烧友

> 💡 **新手建议还是用 OpenClash**:文档最全,遇到问题网上资料最多。等熟悉了再尝试 ShellCrash(省内存)或 Nikki(更现代)。

---

## OpenWrt 特有问题

### Q1: 旁路由模式下国内网站打不开

最常见问题,通常是 **DNS 配置不当**导致 OpenClash 劫持了所有 DNS。

排查:

1. 确认勾选了 **「仅允许内网」**
2. DNS 设置里国内 DNS 用 `223.5.5.5` 或主路由地址
3. 确认 **「绕过中国大陆 IP」** 已勾选
4. 重启 OpenClash

---

### Q2: 设备指定旁路由网关后完全上不了网

可能旁路由的 LAN 网关/DNS 没配对。检查:

1. 旁路由 **网络 → 接口 → LAN** 的网关是否指向主路由 `192.168.1.1`
2. 旁路由自己能不能上网(SSH 进去 `ping baidu.com`)
3. OpenClash 是否正常运行(没崩溃)

如果旁路由自己都不能上网,先解决旁路由的基础联网,再谈代理。

---

### Q3: 内核启动失败,日志报 YAML 错误

覆写文件的 YAML 缩进错误会导致内核无法启动。

- 检查 Gist 里的 YAML 缩进是否正确
- `proxies` 下每个节点 `- name:` 前 2 空格,字段前 4 空格
- `rules` 下每条 `-` 顶格

---

### Q4: 固定 IP 时有时无 / IP 偶尔泄露

通常是 **IPv6 没关干净**。检查:

1. 旁路由 LAN 的 IPv6(RA / DHCPv6 / NDP)全部禁用
2. 主路由如果分配 IPv6,设备可能走 IPv6 绕过旁路由
3. 必要时在主路由也关闭 IPv6 下发

---

### Q5: 内存占用过高,路由器卡顿

OpenClash + Mihomo 比较吃内存。如果你的路由器内存小:

1. 关闭不必要的功能(如不用的规则集)
2. 改用 **ShellCrash**(省内存方案)
3. 换内存更大的设备做旁路由(256MB+ 推荐)

---

### Q6: push2 类国内 CDN(东方财富等)访问异常

某些国内服务(如东方财富 push2)走腾讯云香港 CDN,国内运营商直连有时被干扰。如果你在路由器上跑量化/爬虫遇到这个问题,可以参考主项目里的经验:把 push2 类域名规则改为走机场美国节点而非 DIRECT。

---

### Q7: 旁路由重启后代理失效

OpenClash 没设置开机自启,或内核没加载。检查:

1. **服务 → OpenClash** 里确认「开机启动」已开启
2. 重启后等 1-2 分钟让内核完全加载

---

### Q8: 延迟比单设备方案高

旁路由多了一层转发,加上链式代理本身的延迟叠加,会比单设备稍高。如果延迟异常(3000ms+),参考主 README 的[延迟排查 FAQ](../README.md#常见问题),**主要还是住宅 IP 质量问题**。

---

## 推荐服务商

部分链接为邀请或推广链接，作者可能获得返佣。

| 服务 | 推荐 | 链接 | 备注 |
|------|------|------|------|
| 🛰️ 机场(翻墙) | WgetCloud 全球加速 | [注册](https://invite.wgetcloud.ltd/auth/register?code=4YxbYf) | Trojan 协议,IEPL 专线 |
| 🛰️ 机场(翻墙) | TAG Internet | [注册](https://tagss.pro/#/auth/keFKrLkg) | 地区选择多，可作第一跳或备用 |
| 🖥️ VPS(跳板) | Racknerd | [注册](https://my.racknerd.com/aff.php?aff=19430) | 年付 $10-15 特价 |
| 🖥️ VPS(跳板) | 搬瓦工 | [套餐](https://bandwagonhost.com/aff.php?aff=85555) | 可选美国机房，KiwiVM 管理 |
| 🏠 美国住宅 IP | Cliproxy 静态长效 ISP | [注册](https://share.cliproxy.com/share/l1bvl4pxt) | $3.8 起/月 ⭐ |

> 价格和优惠以服务商结算页为准。

### 成本估算

| 项目 | 费用 | 频率 | 年化成本 |
|------|------|------|----------|
| [WgetCloud 机场](https://invite.wgetcloud.ltd/auth/register?code=4YxbYf) / [TAG Internet](https://tagss.pro/#/auth/keFKrLkg)（任选一家） | WgetCloud 示例：~$10-15 | 月 | ~$120-180（示例） |
| [Racknerd VPS](https://my.racknerd.com/aff.php?aff=19430) | **$10-15** | **年** | **~$10-15** ⭐ |
| [Cliproxy 住宅代理](https://share.cliproxy.com/share/l1bvl4pxt) | $3.8+ | 月 | ~$45+ |
| **总计** | | | **~$175-240 / 年** |

机场费用按 WgetCloud 示例估算。若选 TAG，请用所选套餐的实际价格替换这一项，两家不用重复计费。VPS 按 RackNerd 特价示例估算，搬瓦工请按所选套餐另算。

> 💡 旁路由方案**一份订阅服务全屋共享**,相比每台设备单独买,多设备家庭更划算。

### 旁路由方案的价值

一次配置,**全屋设备(包括无法装客户端的电视、IoT、游戏机)自动走固定 IP**。相比每台设备单独配置,旁路由方案在多设备家庭里性价比最高。

---

## 反馈与贡献

文档有问题或想补充?欢迎在主仓库提 [Issue](https://github.com/caseyjie-create/social-fixed-ip-guide/issues)。

返回 [主 README](../README.md) | [Windows](./windows.md) | [iOS](./ios.md) | [Android](./android.md)
