# 📱 iOS 系统部署指南

> 本指南详细介绍如何在 **iPhone / iPad** 上部署「美国住宅 IP 三层链式代理」方案。
>
> 基于 [社媒固定 IP 部署指南](../README.md) 的 iOS 适配版本,所有架构和原理与主文档一致,只是客户端选择和操作有差异。

---

## 💡 我自用的方案(iOS 也一样)

三层链路分别需要机场、VPS 和住宅代理。下面按用途列出选项，机场只需选一家。部分链接为邀请或推广链接，作者可能获得返佣。更多选择和支付方式见 [静态住宅 IP](https://anchor-ip.cc/providers/?category=residential)、[跳板 VPS](https://anchor-ip.cc/providers/?category=vps) 和 [机场订阅](https://anchor-ip.cc/providers/?category=airport)。

### 1️⃣ 机场订阅(翻墙)

- [WgetCloud](https://invite.wgetcloud.ltd/auth/register?code=4YxbYf) 是本文自用组合的第一跳，支持 Trojan 协议。
- [TAG Internet](https://tagss.pro/#/auth/keFKrLkg) 适合需要更多地区可选的读者，覆盖 133 个地区、236 条线路（以服务后台为准）。两者都只负责把流量送往 VPS，最终出口仍由住宅代理提供。

### 2️⃣ 美国 VPS(固定跳板)

**Racknerd 特价 KVM VPS** —— 年付 $10-15,1GB 配置足够做中转,IP 永久固定。

- [RackNerd](https://my.racknerd.com/aff.php?aff=19430)：上文示例使用的 VPS。
- [搬瓦工（BandwagonHost）](https://bandwagonhost.com/aff.php?aff=85555)：也可选它的美国机房做跳板。把 VPS 公网 IP 加入住宅代理白名单，后面的配置步骤相同。

### 3️⃣ 美国住宅 IP(最终出口)

**Cliproxy 静态长效 ISP 住宅 IP** —— $3.8 起/月,IP 固定不变,真实住宅网络,Twitter/Claude/ChatGPT 全部稳定。

👉 **[注册 Cliproxy](https://share.cliproxy.com/share/l1bvl4pxt)**

---

## 📖 目录

- [iOS 客户端选择](#ios-客户端选择)
- [前置准备](#前置准备)
- [完整部署步骤(Stash 方案)](#完整部署步骤stash-方案)
  - [第一步:购买并初始化 VPS](#第一步购买并初始化-vps)
  - [第二步:住宅代理白名单配置](#第二步住宅代理白名单配置)
  - [第三步:下载并安装 Stash](#第三步下载并安装-stash)
  - [第四步:导入机场订阅](#第四步导入机场订阅)
  - [第五步:配置覆写(Override)](#第五步配置覆写override)
  - [第六步:启用并验证](#第六步启用并验证)
- [备选方案:Shadowrocket(小火箭)](#备选方案shadowrocket小火箭)
- [iOS 特有问题](#ios-特有问题)
- [推荐服务商](#推荐服务商)

---

## iOS 客户端选择

iOS 上能搭建链式代理(`dialer-proxy`)的客户端不多。**iOS 的核心限制**:不支持系统级 Tun 模式,所有代理走 VPN 接口实现。

| 客户端 | 是否支持 `dialer-proxy` | 价格 | 推荐 |
|--------|------------------------|------|------|
| **Stash** | ✅ 完整支持 | $3.99 | ⭐⭐⭐⭐⭐ |
| **Shadowrocket** | ❌ 不直接支持(需 VPS 转发) | $2.99 | ⭐⭐⭐ |
| Quantumult X | ⚠️ 部分支持 | $7.99 | ⭐⭐ |
| Surge | ✅ 支持(Surge 配置语法) | $49.99 | ⭐⭐⭐⭐(贵) |

**推荐 Stash**:
- iOS 上唯一**原生支持 Clash/Mihomo 内核 + `dialer-proxy`** 的客户端
- 配置语法和 Clash Verge 完全一致,Mac/iOS 配置可复用
- 价格便宜($3.99 一次性买断)

本指南以 **Stash** 为主要方案。如果你不想花钱,文末有 Shadowrocket 的变通方案。

---

## 前置准备

### 你需要

- ✅ iPhone(iOS 15+)或 iPad
- ✅ **国区以外的 Apple ID**(Stash 仅在美区、港区等部分区域上架)
- ✅ 一个机场订阅 → [WgetCloud](https://invite.wgetcloud.ltd/auth/register?code=4YxbYf) 或 [TAG Internet](https://tagss.pro/#/auth/keFKrLkg)，任选其一
- ✅ 一台美国 VPS → [RackNerd](https://my.racknerd.com/aff.php?aff=19430) 或 [搬瓦工（BandwagonHost）](https://bandwagonhost.com/aff.php?aff=85555)
- ✅ 一个美国住宅 IP → 推荐 [Cliproxy](https://share.cliproxy.com/share/l1bvl4pxt)
- ✅ GitHub 账号(用来托管覆写文件 Gist,免费)

---

## 完整部署步骤(Stash 方案)

### 第一步:购买并初始化 VPS

VPS 购买和初始化流程**与 macOS 完全一致**。用 RackNerd 或搬瓦工都可以，从所选服务商后台取得 VPS 公网 IP。

详细参考主 README 的 [第一步:购买 VPS](../README.md#第一步购买-vps) 章节,**这一步需要用电脑 SSH 到 VPS 操作**,iPhone 自带的终端 App 不便利,建议直接在 Mac/Windows 上完成。

完成后,你应该拥有:
- ✅ VPS IP(例如 `你的 VPS IP`)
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

### 第三步:下载并安装 Stash

#### 切换到非国区 Apple ID

国区 App Store 没有 Stash,需要切换到美区或港区 Apple ID:

1. 打开 **设置 → Apple ID → 媒体与购买项目 → 退出登录**
2. 用美区/港区 Apple ID 重新登录
3. 不需要切换 iCloud,只切换「媒体与购买项目」即可

#### 购买并安装 Stash

1. 打开 App Store
2. 搜索 **Stash**(开发者:Wei Lin)
3. **购买 $3.99** → 下载安装

> 💡 **同区 Apple ID 一次购买,以后切回国区使用也可以**(iOS 应用绑定 Apple ID,不限地区使用)

---

### 第四步:导入机场订阅

1. 打开 Stash → 底部「**配置**」标签
2. 右上角 **+** → **从 URL 添加**
3. 粘贴 WgetCloud 或 TAG 后台复制的 Clash 订阅地址（不是注册邀请链接）
4. 名称填:`Airport-FixedIP`
5. 等待下载完成,显示流量信息说明成功

---

### 第五步:配置覆写(Override)

⚠️ **这是 iOS 部署最关键的一步**。Stash 的覆写功能必须通过 URL 加载(不能直接粘贴文本),所以需要把覆写内容托管到 GitHub Gist。

#### 5.1 创建 GitHub Gist

> 💡 **GitHub Gist 是免费的代码片段托管服务**,用来存我们的覆写文件。

1. 浏览器访问:`https://gist.github.com`(已登录 GitHub)
2. 填写:
   - **Description**:`Stash Override - Fixed IP`
   - **Filename**:`stash-override.yaml`
3. **内容**粘贴下面这段(把占位符替换为你自己的信息):

```yaml
proxies:
  - name: 'US_VPS_Jump'
    type: socks5
    server: YOUR_VPS_IP          # 替换为你的 VPS IP
    port: 1080
    username: YOUR_USER          # 替换为你的 SOCKS5 用户名
    password: 'YOUR_PASSWORD'    # 替换为你的 SOCKS5 密码
    udp: true
  - name: 'US_Static_ISP'
    type: http
    server: RESIDENTIAL_IP       # 替换为你的住宅代理 IP
    port: 443
    username: PROXY_USER         # 替换为你的住宅代理用户名
    password: PROXY_PASSWORD     # 替换为你的住宅代理密码
    dialer-proxy: 'US_VPS_Jump'

proxy-groups:
  - name: '社媒固定IP'
    type: select
    proxies:
      - US_Static_ISP

rules:
  # 国内网站直连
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
  # Cloudflare Tunnel 直连
  - DOMAIN-SUFFIX,cloudflareapi.com,DIRECT
  - DOMAIN-SUFFIX,cloudflareaccess.com,DIRECT
  - DOMAIN-SUFFIX,trycloudflare.com,DIRECT
  - DOMAIN-SUFFIX,argotunnel.com,DIRECT
  # 社媒固定 IP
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
  # AI 服务固定 IP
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
  # 验证用
  - DOMAIN-SUFFIX,ipinfo.io,社媒固定IP
  - DOMAIN-SUFFIX,ifconfig.me,社媒固定IP
  - DOMAIN-SUFFIX,ipify.org,社媒固定IP
```

4. ⚠️ **重要:Gist 必须选 Secret**

页面右下角绿色按钮**旁边的小三角**点开:

- ❌ `Create public gist`(公开 —— 你的 VPS 账密会暴露)
- ✅ **`Create secret gist`**(秘密 —— 安全)

5. 创建后,页面右上角有「**Raw**」按钮,**点它**,浏览器地址栏会显示纯文本版 URL:

```
https://gist.githubusercontent.com/your_username/xxxx/raw/yyyy/stash-override.yaml
```

复制这个 URL。

#### 5.2 在 Stash 配置覆写

1. Stash 主页 → 底部「**配置**」标签
2. 找到你的 `Airport-FixedIP` 配置 → 进入详情
3. 找到「**覆写**」(Override)选项
4. **粘贴刚才复制的 Gist Raw URL**
5. 保存

> 💡 Stash 会自动从 GitHub 下载覆写文件并应用。每次 Stash 启动时会重新拉取,保证内容是最新版。

---

### 第六步:启用并验证

#### 6.1 启用配置

1. Stash 主页 → 点击你的 `Airport-FixedIP` 配置(打勾)
2. 主页顶部的**主开关** → **打开**
3. 第一次会弹「**添加 VPN 配置**」→ 允许 → 输入 iPhone 密码

#### 6.2 验证

打开 Safari,访问:

```
https://ipinfo.io/ip
```

**应该显示**:`你的住宅 IP`(例如 `你的住宅 IP`)

#### 6.3 验证主要服务

| 网站 | 期待表现 |
|------|---------|
| Twitter (X) | 时间线正常加载,无登录验证提示 |
| ChatGPT / Claude | 直接可用,无地区限制 |
| Instagram | 正常浏览 |
| 国内网站(微博/淘宝) | 正常访问(走 DIRECT) |

---

## 备选方案:Shadowrocket(小火箭)

如果你已经买了 Shadowrocket、不想再买 Stash,需要在 **VPS 端做端口转发** 模拟链式代理(因为 Shadowrocket 不支持 `dialer-proxy`)。

### 思路

```
iPhone → Shadowrocket → VPS:8443 (端口转发) → 住宅代理 → 目标
```

VPS 上跑一个**额外的 gost 服务**,自动把流量转给住宅代理。Shadowrocket 看到的只是一个普通 HTTP 代理。

### VPS 上加端口转发服务

SSH 到 VPS:

```bash
cat > /etc/systemd/system/gost-forward.service <<'EOF'
[Unit]
Description=GOST forwarder for iOS Shadowrocket
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/gost -L "http://YOUR_USER:YOUR_PASSWORD@:8443" -F "http://PROXY_USER:PROXY_PASSWORD@RESIDENTIAL_IP:443"
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable gost-forward
systemctl start gost-forward

# 放行 8443 端口
iptables -I INPUT -p tcp --dport 8443 -j ACCEPT
```

### Shadowrocket 添加节点

1. 右上角 **+**
2. 类型选 **HTTPS**(或 HTTP)
3. 地址:VPS IP
4. 端口:`8443`
5. 用户名/密码:上面 gost 设置的认证
6. 备注:`🏠 美国住宅IP`

### Shadowrocket 添加分流规则

`配置 → 添加配置`,添加规则:

```
DOMAIN-SUFFIX,twitter.com,🏠 美国住宅IP
DOMAIN-SUFFIX,claude.ai,🏠 美国住宅IP
DOMAIN-SUFFIX,chatgpt.com,🏠 美国住宅IP
... 其他你需要的域名
```

---

## iOS 特有问题

### Q1: Stash 一开 VPN,蜂窝数据流量上不去

iOS 的 VPN 在切换网络时(WiFi → 4G)可能短暂断流。
**解决**:Stash 设置 → 启用「**On Demand**」(按需连接),系统会智能管理。

---

### Q2: GitHub Gist URL 在 Stash 加载失败

可能 Stash 启动时还没翻墙就尝试拉取覆写。
**解决**:

1. **先关闭 Stash VPN**
2. 用机场代理(浏览器走系统代理)能访问 GitHub
3. 打开 Stash → 拉取一次覆写
4. 之后启动 VPN 即可

或者:把 Gist 的覆写文件**下载到 iCloud Drive**,本地引用,绕过这个先有鸡还是先有蛋的问题。

---

### Q3: 配置文件里的中文字符显示乱码

iOS 文件 App 默认用 ASCII 编码预览。Stash 内部解析没问题,**只是预览乱码不用管**。

---

### Q4: 多设备(Mac + iPhone + iPad)如何同步覆写

GitHub Gist URL **任意设备都能用**,只要在 Stash 里填同一个 URL,所有 Apple 设备共用一份覆写。**改 Gist 一处,所有设备同步**(Stash 启动时拉最新版)。

---

### Q5: 想用 iOS 终端调试,有什么 SSH App 推荐

iOS 端推荐:
- **Termius**(免费,跨平台同步,UI 漂亮)
- **a-Shell**(轻量,纯 Shell 环境)

但**iOS 上调试 VPS 不方便**,推荐去 Mac/Windows 上做服务器端操作。

---

### Q6: Stash 的覆写多久拉取一次?

Stash 每次**启动 VPN 时**会拉一次。也可以在配置详情页**手动刷新**(下拉刷新或刷新按钮)。

---

### Q7: iOS 上能不能像 Mac 一样关闭系统代理只保留 Tun

iOS **没有系统代理和 Tun 之分**,所有代理都通过 VPN 接口实现,只有「开 / 关」两个状态。**所以不存在 Mac 上需要折腾的「关系统代理保 Tun」问题**。

---

### Q8: 延迟非常高,正常吗?

参考主 README 的[延迟排查 FAQ](../README.md#常见问题)。iOS 上的常见原因和 Mac/Windows 一样,主要还是住宅 IP 质量问题,**换个离 VPS 近的城市的 IP 通常能解决**。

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

### iOS 平台额外成本

| 项目 | 费用 | 备注 |
|------|------|------|
| **Stash** | $3.99 | 一次性买断,推荐 |
| Shadowrocket | $2.99 | 一次性买断,变通方案 |

---

## 反馈与贡献

文档有问题或想补充?欢迎在主仓库提 [Issue](https://github.com/caseyjie-create/social-fixed-ip-guide/issues)。

返回 [主 README](../README.md) | 查看 [Windows 部署指南](./windows.md)
