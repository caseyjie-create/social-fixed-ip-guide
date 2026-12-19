# 🤖 Android 系统部署指南

> 本指南详细介绍如何在 **Android 手机 / 平板** 上部署「美国住宅 IP 三层链式代理」方案。
>
> 基于 [社媒固定 IP 部署指南](../README.md) 的 Android 适配版本,所有架构和原理与主文档一致,只是客户端选择和操作有差异。

---

## 💡 我自用的方案(Android 也一样)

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

---

## 📖 目录

- [Android 客户端选择](#android-客户端选择)
- [前置准备](#前置准备)
- [完整部署步骤(CMFA 方案)](#完整部署步骤cmfa-方案)
  - [第一步:购买并初始化 VPS](#第一步购买并初始化-vps)
  - [第二步:住宅代理白名单配置](#第二步住宅代理白名单配置)
  - [第三步:下载并安装 CMFA](#第三步下载并安装-cmfa)
  - [第四步:导入机场订阅](#第四步导入机场订阅)
  - [第五步:修改配置文件加入固定 IP](#第五步修改配置文件加入固定-ip)
  - [第六步:启用并验证](#第六步启用并验证)
- [备选方案:FlClash(更现代的 UI)](#备选方案flclashflclash更现代的-ui)
- [Android 特有问题](#android-特有问题)
- [推荐服务商](#推荐服务商)

---

## Android 客户端选择

Android 上能搭建链式代理(`dialer-proxy`)的客户端有几个,**只有支持 Mihomo 内核的才能用**:

| 客户端 | 内核 | 是否支持 `dialer-proxy` | UI 体验 | 推荐 |
|--------|------|------------------------|--------|------|
| **Clash Meta for Android (CMFA)** | Mihomo | ✅ 完整支持 | 朴素但稳定 | ⭐⭐⭐⭐⭐ |
| **FlClash** | Mihomo | ✅ 完整支持 | Material You 漂亮 | ⭐⭐⭐⭐⭐ |
| **Surfboard** | Surge 兼容 | ⚠️ 语法不同 | 漂亮 | ⭐⭐⭐(配置要重写) |
| **NekoBox** | sing-box | ⚠️ 用 `detour` 字段 | 中等 | ⭐⭐⭐ |
| **v2rayNG** | xray | ❌ 不支持 | 普通 | ❌(放弃) |

**首选 CMFA 或 FlClash**(本质同一个内核,**配置文件 100% 互通**):

- **CMFA**:开发更早,文档多,稳定可靠
- **FlClash**:UI 更现代化,跨平台(还有 Windows / Mac / Linux 版),操作更友好

本指南**主推 CMFA**(因为遇到问题时网上资料更多),末尾给出 FlClash 的简单迁移说明。

---

## 前置准备

### 你需要

- ✅ Android 手机或平板(Android 7.0+,主流手机都满足)
- ✅ 一个机场订阅 → [WgetCloud](https://invite.wgetcloud.ltd/auth/register?code=4YxbYf) 或 [TAG Internet](https://tagss.pro/#/auth/keFKrLkg)，任选其一
- ✅ 一台美国 VPS → [RackNerd](https://my.racknerd.com/aff.php?aff=19430) 或 [搬瓦工（BandwagonHost）](https://bandwagonhost.com/aff.php?aff=85555)
- ✅ 一个美国住宅 IP → 推荐 [Cliproxy](https://share.cliproxy.com/share/l1bvl4pxt)
- ✅ **一个安卓文本编辑器 App**(推荐 [QuickEdit Text Editor](https://play.google.com/store/apps/details?id=com.rhmsoft.edit) 或 Markor)
- ✅ 一个文件管理器(系统自带的就行)

---

## 完整部署步骤(CMFA 方案)

### 第一步:购买并初始化 VPS

VPS 购买和初始化流程**与 macOS 完全一致**。用 RackNerd 或搬瓦工都可以，从所选服务商后台取得 VPS 公网 IP。

详细参考主 README 的 [第一步:购买 VPS](../README.md#第一步购买-vps) 章节,**这一步需要用电脑 SSH 到 VPS 操作**。

完成后,你应该拥有:
- ✅ VPS IP(例如 `YOUR_VPS_IP`)
- ✅ SOCKS5 端口(`1080`)
- ✅ SOCKS5 用户名和密码

---

### 第二步:住宅代理白名单配置

操作与 macOS 一致,以 [Cliproxy](https://share.cliproxy.com/share/l1bvl4pxt) 为例:

1. 浏览器登录 [Cliproxy 控制台](https://dash.cliproxy.com)
2. 进入**白名单管理**
3. 添加 VPS IP
4. 保存

---

### 第三步:下载并安装 CMFA

⚠️ **CMFA 不在 Google Play 商店,需要从 GitHub 下载 APK 手动安装。**

#### 3.1 下载 APK

浏览器访问:

```
https://github.com/MetaCubeX/ClashMetaForAndroid/releases
```

下载最新版本的 APK:

- **大多数现代手机**:挑 `clash.meta-android-x.x.x-meta-arm64-v8a-release.apk`
- **不确定架构的**:挑 `clash.meta-android-x.x.x-meta-universal-release.apk`(通用版,体积大)

#### 3.2 安装 APK

1. 文件管理器找到刚下载的 APK
2. 点击安装
3. 系统会提示「**未知来源应用**」→ 在弹窗里**授权**该浏览器/文件管理器可以安装应用
4. 完成安装

---

### 第四步:导入机场订阅

1. 打开 CMFA → 主界面点 **「配置」** 标签
2. 右下角 **「+」** → 选 **「从 URL 导入」**
3. 粘贴 WgetCloud 或 TAG 后台复制的 Clash 订阅地址（不是注册邀请链接）
4. **名称**:填 `Airport-FixedIP`(或其他你喜欢的名字)
5. 等待下载完成,会显示流量信息

---

### 第五步:修改配置文件加入固定 IP

⚠️ **这是 Android 部署最关键的一步**。

CMFA 与 Clash Verge(macOS)的差异:**CMFA 不支持 JavaScript Script 覆写**,必须直接编辑 YAML 配置文件。同时,**部分 CMFA 版本也没有独立的 Profile Override 入口**,需要直接修改订阅下载下来的 yaml。

#### 5.1 用文件管理器找到配置文件

1. CMFA 主界面 → **「配置」** 标签
2. 点你的 `Airport-FixedIP` 配置
3. 找到 **「浏览文件」** 选项
4. 你会看到一个 `配置文件.yaml`(几百 KB)
5. **右上角三个点 ⋮** → 选 **「打开方式」** → 选 **QuickEdit** 或 Markor 等文本编辑器

> 💡 如果文本编辑器找不到这个文件,可以**复制一份到手机内存**(比如 Downloads 目录),然后用编辑器打开。改完后再传回去。

#### 5.2 添加 3 段配置

打开 yaml 后,需要在**三个位置**插入内容。

##### ① 在 `proxies:` 后插入两个节点

用编辑器的搜索功能(放大镜图标)搜索 `proxies:`(找第一个出现的)。

在它**下一行**插入(注意缩进):

```yaml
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
```

⚠️ **替换占位符**:
- `YOUR_VPS_IP`:你的 VPS IP
- `YOUR_USER` / `YOUR_PASSWORD`:VPS 的 SOCKS5 账密
- `RESIDENTIAL_IP`:Cliproxy 给你分配的住宅 IP
- `PROXY_USER` / `PROXY_PASSWORD`:Cliproxy 的账密

##### ② 在 `proxy-groups:` 后插入新代理组

搜索 `proxy-groups:`,在它**下一行**插入:

```yaml
  - name: '社媒固定IP'
    type: select
    proxies:
      - US_Static_ISP
```

##### ③ 在 `rules:` 后插入规则

搜索 `rules:`,在它**下一行**插入(注意:规则的 `-` 顶格,不缩进):

```yaml
- DOMAIN-SUFFIX,eastmoney.com,DIRECT
- DOMAIN-KEYWORD,eastmoney,DIRECT
- DOMAIN-SUFFIX,cls.cn,DIRECT
- DOMAIN-SUFFIX,10jqka.com.cn,DIRECT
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

#### 5.3 保存文件

编辑器右上角点 **保存图标 💾**(QuickEdit 是磁盘形状)。

> ⚠️ CMFA 的 yaml 必须严格符合缩进,改错会导致配置无法加载。如果保存后 CMFA 加载失败,**通常是缩进不对**,核对一下每段开头的空格数。

---

### 第六步:启用并验证

#### 6.1 启用配置

1. CMFA 主界面 → **「配置」** 标签 → 点 `Airport-FixedIP` 让它打勾 ✓
2. 回主界面 → 顶部 **「启动」** 按钮
3. 弹窗提示 **「VPN 连接请求」** → 允许
4. 状态栏出现 **VPN 钥匙图标** = 成功

#### 6.2 验证出口 IP

打开 Chrome 或任意浏览器,访问:

```
https://ipinfo.io/ip
```

**应该显示**:你的住宅 IP(204.1.115.2 是示例,你的会不同)。

#### 6.3 看连接日志

CMFA 主界面 → **「连接」** 标签

访问几次 ipinfo.io,应该能看到对应的连接,链路应该显示:

```
社媒固定IP / US_Static_ISP
```

如果显示这个,大功告成。

---

## 备选方案:FlClash(更现代的 UI)

如果你嫌 CMFA UI 朴素,**FlClash 是 1:1 兼容的现代化客户端**,配置可以原样复制。

### 安装

```
https://github.com/chen08209/FlClash/releases
```

下载最新版 APK。FlClash 的优势:

- ✅ **跨平台**:Android / Windows / Mac / Linux 共用一套配置
- ✅ **UI 漂亮**:Material You 设计,iOS 用户也不违和
- ✅ **配置兼容**:CMFA 配置直接复制粘贴可用

### 迁移配置

1. 把上面 CMFA 改好的 yaml 文件**完整复制**
2. FlClash 主界面 → 「配置」 → 从文件导入(选刚才那个 yaml)
3. 启动 VPN,验证同样的 ipinfo.io

---

## Android 特有问题

### Q1: 安装 APK 时提示「未知来源」无法安装

需要给浏览器或文件管理器授权可以安装应用:

1. **设置 → 安全 / 应用 / 隐私(各品牌不同)**
2. 找到 **「未知来源应用安装权限」**
3. 找到 Chrome / 浏览器 / 文件管理器 → **开启**

安装完后建议**关掉**,防止恶意 APK 自动安装。

---

### Q2: CMFA 启动 VPN 失败,提示「已有 VPN 服务在运行」

Android 系统**同一时间只能跑一个 VPN**。如果你之前装过其他 VPN App(比如 VPN Master、Express VPN),需要先在那些 App 里断开连接,或者直接卸载。

也可以在 **设置 → 网络 → VPN** 里手动关闭其他 VPN。

---

### Q3: 编辑 yaml 文件保存后,CMFA 加载失败

**99% 是缩进错误**。YAML 对缩进非常严格。

排查方法:

1. 重新打开 yaml 文件
2. **确保每段缩进对齐**,不要有 Tab 字符(只用空格)
3. 如果实在找不出问题,**重新导入订阅** → 从头改一遍

> 💡 推荐用 **QuickEdit** 编辑,它有语法高亮,看到红色波浪线就是 YAML 错误。

---

### Q4: 改完 yaml,但 CMFA 没生效

可能 CMFA 还在用缓存。强制刷新:

1. CMFA 主界面 → **「配置」** → 你的配置卡片右上角 **三个点 ⋮**
2. 选 **「更新」** 或 **「重新加载」**
3. 如果还不生效,**关掉 VPN 重开**

---

### Q5: 国产手机系统(MIUI / EMUI / OriginOS)杀后台导致 VPN 断连

国产 Android 系统对**非系统 VPN App** 后台杀得很狠。需要:

1. **设置 → 应用 → CMFA**
2. **电池 → 不限制(或允许后台运行)**
3. **自启动 → 允许**
4. **锁屏后保留应用** → 开启
5. 主屏幕**长按 CMFA 卡片** → **锁定**(防止内存清理)

不同品牌设置路径略有差异,核心是让 CMFA 后台**别被系统杀掉**。

---

### Q6: VPN 启动后,国内 App 无法登录(微信/支付宝)

可能国内域名走了代理。检查:

1. yaml 里 `DIRECT` 规则是否在最前面
2. CMFA 「连接」页面看微信/支付宝的连接走的是 `DIRECT` 还是某个代理组

如果走了代理,说明规则顺序错了。**国内域名直连规则必须放在最前面**。

---

### Q7: 配置文件下载或更新慢

CMFA 从订阅 URL 拉取 yaml 时**走系统网络**(不走 VPN),如果你的网络对那个订阅 URL 不通畅,会很慢。

解决:

1. **先开机场代理**(用其他翻墙 App 临时挂着)
2. 在 CMFA 里更新订阅
3. 完成后关闭其他 VPN
4. 启用 CMFA 自己的 VPN

---

### Q8: 平板 / 折叠屏使用问题

CMFA 是手机 App,**在平板上 UI 不太适配**(按钮可能被拉伸)。

**推荐**:平板用 **FlClash**(Material You 设计,自动适配大屏)。

---

### Q9: 延迟非常高,正常吗?

参考主 README 的[延迟排查 FAQ](../README.md#常见问题)。Android 上的常见原因和 Mac/Windows 一样,主要还是住宅 IP 质量问题,**换个离 VPS 近的城市的 IP 通常能解决**。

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

### Android 端额外成本

| 项目 | 费用 | 备注 |
|------|------|------|
| **Clash Meta for Android** | 免费 | GitHub 开源 |
| **FlClash** | 免费 | GitHub 开源 |

Android 端**完全免费**,这是相比 iOS(需要 $3.99 Stash)的额外优势。

---

## 反馈与贡献

文档有问题或想补充?欢迎在主仓库提 [Issue](https://github.com/caseyjie-create/social-fixed-ip-guide/issues)。

返回 [主 README](../README.md) | 查看 [Windows 部署指南](./windows.md) | 查看 [iOS 部署指南](./ios.md)
