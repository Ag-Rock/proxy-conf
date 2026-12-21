# Proxy-Conf | Clash (Mihomo) / Stash & Quantumult X 多端同步分流配置

本项目维护一套 **Clash (Mihomo / Clash Verge / OpenClash)**、**Stash (iOS / macOS)** 与 **Quantumult X** 多端共享分流目标的配置与规则集。Clash 与 Stash 的主规则逐条同步；QX 保留自身 DNS、UDP 和策略组实现，不能将三端运行行为视为完全一致。

核心针对 **全球 AI 访问与验证**、**美区 Apple 生态与国内满速直连兼顾**、**国际数字银行出口管理** 以及 **流媒体/社媒「控制面与数据面分离」** 四大场景进行了深度定制与优化。

---

## 📁 仓库文件说明

### 1. Clash / Mihomo / Stash 配置文件与规则集

| 文件名                                         | 类型        | 对应策略组 | 说明                                                                                                                                                                                                                                                                                                                                                              |
| :--------------------------------------------- | :---------- | :--------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`clash.yaml`](./clash.yaml)                   | 主配置      | 全局       | Mihomo (Clash Meta) 完整主配置文件。顶部含脱敏占位节点（用于通过客户端订阅校验），支持通过本地 `Merge` 或 OpenClash 覆写注入真实节点；内置 Fake-IP、精细化 `nameserver-policy` DoH 分流、UDP 443 按业务规则分流；纯域名与纯 IP 规则集全量采用 `.mrs` 二进制极速基数树（16 域名集 + 3 IP 集），减少文本规则解析开销。                                              |
| [`stash.yaml`](./stash.yaml)                   | 主配置      | 全局       | Stash (iOS / macOS) 远程订阅专用主配置文件（与 `clash.yaml` 规则 1:1 对齐）。针对 Stash 引擎专门适配了独立 `nameserver-policy` DoH 映射、`default-nameserver` 引导解析、自建节点 300 秒后台测速及 DoH 180 秒故障转移；远程规则集针对 Stash 定制为 `format: yaml` 基数树格式，条目加载情况以客户端检查结果为准，支持通过本地 `.stoverride`（`#!replace`）注入真实节点。 |
| [`AI.yaml`](./AI.yaml)                         | `classical` | `AI`       | 全球人工智能与核心验证分流规则集（与 `QX_AI.list` 1:1 完全同步）。涵盖 Apple Intelligence、iCloud 专用代理、主流大模型、AI 编程 Agent 及人机验证/OAuth/特性开关域名。                                                                                                                                                                                             |
| [`Finance.yaml`](./Finance.yaml)               | `classical` | `Banking`  | 国际数字银行、欧洲电子钱包、外汇券商、加密货币交易所及银行级 KYC/反欺诈组件规则集（与 `Finance.list` 保持 1:1 同步）。                                                                                                                                                                                                                                            |
| [`Private_DIRECT.yaml`](./Private_DIRECT.yaml) | `classical` | `DIRECT`   | 个人定制高优先级直连白名单。包含香港金融机构（BOCHK/HSBC HK/ZA Bank/AlipayHK 等）、常用云服务，以及微软联网探测（`msftconnecttest.com` / `msftncsi.com`）与 Windows/Office/Xbox/Switch 满速下载更新 CDN。                                                                                                                                                                     |

### 2. Quantumult X 规则集与脚本资源

| 文件名                                       | 类型      | 对应策略组 | 说明                                                                                                                                                                                                                                                                |
| :------------------------------------------- | :-------- | :--------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`QX_AI.list`](./QX_AI.list)                 | `filter`  | `AI`       | Quantumult X 全球人工智能与核心服务分流规则集（与 `AI.yaml` 1:1 完全同步），最高优先级置顶防截胡与防去广告误杀。                                                                                                                                                |
| [`Private.list`](./Private.list)             | `filter`  | 多策略组   | Quantumult X 个人核心定制总表（高优先级 `inserted-resource`）。集成海外加密 DNS、Wi-Fi Calling、防欺诈指纹保护、Apple 双策略组精细分流、全球主流服务「控制面 + 数据面」分离规则及直连白名单（与 YAML 端共享主要业务分流目标；远程通用规则来源及顺序存在端别差异）。 |
| [`Finance.list`](./Finance.list)             | `filter`  | `Banking`  | Quantumult X 国际数字银行、欧洲电子钱包与加密货币分流规则集（与 `Finance.yaml` 1:1 同步）。                                                                                                                                                                         |
| [`AllInOne.conf`](./AllInOne.conf)           | `rewrite` | -          | Quantumult X 综合重写（Rewrite）、重定向与去广告规则合集。                                                                                                                                                                                                          |
| [`resource-parser.js`](./resource-parser.js) | `script`  | -          | 资源解析器脚本（©Shawn），支持多格式节点订阅解析、筛选重命名及跨平台分流/重写规则转换。                                                                                                                                                                             |

---

## 🏗️ 核心分流架构设计

### 1. 控制面与数据面分离（锁定位 + 省流量 + 跑满速）

针对 YouTube、Netflix、Telegram、GitHub、Google、X (Twitter)、Instagram、Facebook、Reddit、Discord、TikTok、Amazon、Adobe 等全球高频服务，采用**控制面与数据面剥离**设计：

- **控制面（主站 / 登录鉴权 / API / 地区解锁与趋势定位）** ➔ 走 `🚀 手选主流` 或专属策略组（如 `Google`），可手动固定节点以减少出口变化；下层自动测速组仍可能换节点。
- **数据面（视频流 / 音频流 / 大图 CDN / 软件安装包与更新包）** ➔ 前置剥离至 `GMedia` 大流量媒体组（如 `googlevideo.com`、`nflxvideo.net`、`twimg.com`、`cdninstagram.com`、`fbcdn.net`、`githubusercontent.com`（Raw 域名除外）、`dl.google.com` 等），可使用大带宽/低倍率高速节点，避免挤占高价值或自建节点带宽。

### 2. 苹果生态分流

将国内基础服务和海外服务分组管理；实际可用性还取决于账户、地区、设备和服务端限制：

- **`AppleAI`** 负责 Apple Intelligence、私有云计算（PCC）、Siri、听写与搜索，首选 `🚀 手选主流`，候选策略包含 `🚀 手选主流`、`🇺🇸 US+`、`🇨🇭 CH+`、`🇺🇸 US`、`🇯🇵 JP`、`🇼🇸 TW`（剔除香港与直连防锁区）。**`PrivateRelay`** 单独处理引擎捕获并识别的 iCloud 专用代理连接。[Apple 企业网络主机清单](https://support.apple.com/zh-cn/101555)
- 系统是否启用 Private Relay 取决于设备、网络和 VPN 路由。确认策略命中需要连接日志，系统状态需另外查看。[Apple VPN 与隐私说明](https://www.apple.com/uk/legal/privacy/data/en/vpns/)
- `AI.yaml` 保留跨端共享的 Apple 条目，Clash / Stash 以专用前置规则覆盖。QX 仍使用原有策略，未随之新增这两个组。未确认归属的 Apple 关联主机继续沿原 AI 路径。
- **`AppleProxy` 策略组（美区专属服务与商店控制面）**：精准剥离 Apple News、Apple TV+ 控制面、Apple Podcasts、Stocks 以及 App Store 搜索与探索页面接口（`amp-api-edge.apps.apple.com` / `search.itunes.apple.com` 等），默认通过 `🚀 手选主流`，其首项为美国自动测速组，出口可能变化（Apple TV+ 纯视频流 `hls-svod.itunes.apple.com` 剥离至 `GMedia`）。
- **`Apple` 策略组（高速直连保障全链路）**：涵盖 iOS/macOS 系统与固件更新、App Store 应用安装与增量升级包（`mzstatic.com` / `iosapps.itunes.apple.com`）、Apple Music 无损音频流、iCloud 全家桶（相册/云盘/备忘录/APNs 推送）及 Apple Maps 导航定位，配合国内 DNS 解析优先直连（首选项为 `DIRECT`）。

### 3. AI 全链路覆盖与防误杀保护

全球人工智能与核心验证分流规则集（`AI.yaml` / `QX_AI.list`）提供全品类 AI 及底层鉴权覆盖，解决常见的“登录死循环”、“人机验证失败”与“地区不支持”问题：

- **规则优先级保护**：在 `clash.yaml`、`stash.yaml` 与 Quantumult X 中，直连白名单（`AgPrivate`）、AI 核心验证（`AgAI` / `AppleAI` / `PrivateRelay`）、Apple 生态以及国际金融风控保护（`Finance`）均**置于广告拦截规则（`GEOSITE,category-ads-all,REJECT` 与 `RULE-SET,AdvertisingLite,REJECT`）之前**，防止 AI 遥测、特性开关或银行风控/客服组件被去广告规则提前误杀；随后由广告拦截规则切断常规广告追踪流量。
- **底层鉴权与风控白名单**：完整收录 Cloudflare Turnstile / Arkose Labs / hCaptcha / reCAPTCHA 人机验证，Auth0 / Okta / Clerk / WorkOS / Supabase 等 OAuth 统一身份认证组件，以及 Statsig / LaunchDarkly / Datadog / Sentry 等特性开关（Feature Flags）与核心遥测域名，防止被去广告规则误杀导致前端默认判定“所在地区未开放”。
- **全品类 AI 覆盖**：涵盖 OpenAI (ChatGPT/Sora/LiveKit)、Google AI (Gemini/NotebookLM/AI Studio/DeepMind)、Anthropic (Claude)、xAI (Grok)、AI 编程与软件工程 Agent（Cursor / Windsurf / Copilot / Antigravity / Trae / Devin / Lovable / Bolt / v0 等）、AI 搜索与学术（Perplexity / Genspark / Felo / Consensus）、多模态生成（Midjourney / Runway / Luma / Suno / ElevenLabs）、推理算力平台（OpenRouter / Groq / Hugging Face）及全球 `.ai` 顶级域名兜底。

### 4. 金融出口与共享客服

- **Banking**：首选 `🇨🇭 CH+`（由自建瑞士节点自动测速优选）。在 Banking 内直接筛选 KKK 机场的瑞士、德国、英国、法国、荷兰、爱尔兰等欧洲节点。
- **PayPal**：首选 `🇺🇸 US+`（由自建美国节点自动测速优选）。在 PayPal 内直接筛选美国、德国、英国、日本、香港、菲律宾节点。可用地区取决于 KKK 订阅实际提供的节点及名称；筛选组不会凭空生成节点。
- **固定出口**：CH+ / US+ 仍是自动测速组，不能保证固定 IP。需要保持同一出口时，选择具体节点，直接在 Banking / PayPal 中选定节点；节点供应商本身也可能更换出口。没有新增跨地区自动故障切换。
- **Intercom**：`intercom.io` 用于客服组件及接口，`intercomcdn.com` 用于脚本、附件和媒体；不是银行专属风控域名。两者连同 `intercom.com`、`intercom-chat.com`、`intercom-sheets.com` 统一使用 `🚀 手选主流`，从 AI / Finance 清单移出，并先于广告规则匹配。[Intercom 官方说明](https://www.intercom.com/help/en/articles/12292300-resolving-content-security-policy-csp-errors)
- **共享客服的边界**：Intercom 直接使用手选主流，不另建策略组。仅靠共享域名无法识别调用它的银行或 AI 应用，也无法自动保持各应用同 IP。
- **其他共享组件**：Sumsub、Jumio、Onfido 等保留在 Banking；其归类是本配置的取舍，不保证所有应用的验证请求都与主站同出口。香港金融服务保留原有直连策略。

### 5. DNS 分流与端别差异

- **Clash / Stash**：
  - **海外纯净 DoH（第 1 优先级与兜底）**：`rule-set:AgAI`、`geosite:category-ai-!cn`、`+.ai`、AppleAI（含 `cp4.cloudflare.com`、`guzzoni.apple.com`、`+.smoot.apple.com`）、iCloud Private Relay、Apple 定位校验（`gspe*-ssl.ls.apple.com`）与 `location.microsoft.com` 置顶使用 Cloudflare / Google DoH；其余未命中国内规则的非大陆域名由底部 `geosite:geolocation-!cn` 兜底使用海外 DoH。
  - **国内高速 DoH（直连白名单、Apple / 微软 / Xbox 主机与流媒体直连 CDN）**：`rule-set:AgPrivate`、Apple 国内高速服务与 CDN、微软及 Xbox 全系服务（`geosite:microsoft`、`geosite:xbox`、`+.xboxlive.com`、`+.live.com`、`+.microsoftonline.com`、`+.msauth.net`、`+.msftauth.net` 等）、联网探测（`+.msftconnecttest.com`、`+.msftncsi.com`）、主机游戏满速下载 CDN 以及 Spotify 直连音频流 CDN（`+.spotifycdn.com`、`+.scdn.co` 等）统一使用阿里 / 腾讯 DoH 解析。
  - **Xbox 主机与 Microsoft 直连/代理双模兼容**：将微软账户登录、Xbox 服务与下载 CDN 纳入 `fake-ip-filter` 与国内 DoH，并在 `sniffer.skip-domain` 中跳过 `msftconnecttest.com` / `msftncsi.com` 明文探测（保留 `xboxlive.com` 嗅探）。既消除 OpenClash 开启 `respect-rules: true` 时因跨代理 DoH 握手延迟导致的 Xbox「DNS 无法解析服务器名称」报错，又保障 `Microsoft` 策略组选 `DIRECT` 时直连国内/亚太低延迟节点秒登录 Microsoft 账户，`Game` 策略组选 `🇯🇵 JP` 时正常分流至日服商店与联机。
  - Clash 使用 `respect-rules`；Stash 保留 `follow-rule`、独立展开映射及引导 DNS。[Stash 官方 DNS 文档](https://stash.wiki/en/features/dns-server)
  - 节点 DNS（`proxy-server-nameserver`）使用 `223.5.5.5`、`119.29.29.29`，`yinlei.live`、`yinlei.art` 和 `captive.apple.com` 也定向至这两个国内 IP DNS。自建域名及国内 DNS 服务在主规则中明确直连，位于 `AgPrivate` 等远程规则集之前。
  - 海外 DoH 与 `raw.githubusercontent.com` 走前置的 `🛡️ DoH容灾`，依次选择 US+、CH+、CF 和 KKK 各地区组。24 个远程规则集统一声明通过该组下载，并用 GitHub Raw 分流规则覆盖遵循主规则的下载行为。其他 GitHub CDN 域名继续走 GMedia。Stash 是否实际读取规则提供者的 `proxy` 字段以客户端验证为准。
  - 自建节点使用 `http://captive.apple.com/hotspot-detect.html` 检测实际代理连通性，每 300 秒主动检测（`lazy: false`），测试超时为 10 秒。Stash 需在实际 `.stoverride` 的十二个自建节点上设置 `benchmark-url` 和 `benchmark-timeout`。US+ 包含四个 VLESS 和四个 Hysteria2 节点，CH+ 包含两个 VLESS 和两个 Hysteria2 节点。Hysteria2 使用 UDP 21443 与独立的 TLS SHA-256 证书指纹。DoH容灾保持 Cloudflare 测速地址，每 180 秒检测。
- **QX 默认解析**：使用阿里、腾讯 DoH，启用 `no-system` / `no-ipv6`。自建域名 `yinlei.live`、`yinlei.art`（根域名和子域名）、Apple 心跳域名以及国内 DoH 服务域名定向使用 `223.5.5.5`、`119.29.29.29` 两个 IP DNS。Apple、微软和游戏 CDN 的其他定向 DNS 使用阿里 DoH。QX 默认加密 DNS 会忽略未绑定域名的普通 DNS，但允许指定域名使用普通 DNS。
- **QX 自建节点心跳与容灾**：六个本地 VLESS 节点和六个 Hysteria2 节点分别通过 `server_check_url` 指定 Apple 心跳地址；US+、CH+ 使用 `check-interval=300`、`alive-checking=true`、`tolerance=150`，空闲时也会测速。Hysteria2 需要支持该协议的 QX 版本，使用 `tls-verification=true` 和 `tls-cert-sha256` 校验证书。全局 `server_check_timeout=5000` 为 QX 支持的上限，其他节点继续使用原有 Cloudflare 测速地址。`available` 型 DoH容灾优先 US+、CH+、CF 和 KKK 各地区组，依据请求触发检测。[QX 官方配置示例](https://github.com/crossutility/Quantumult-X/blob/master/sample.conf)
- **QX 引导规则**：`filter_local` 和 `Private.list` 均包含自建域名、国内 DNS 直连及海外 DNS、GitHub Raw 容灾规则。`Private.list` 的 Raw 规则优先于普通 GitHub CDN 分流。内置 DoH 和资源下载是否遵循普通分流规则需在实际 iOS 网络验证。
- **QX 海外定向解析**：从 QX_AI、Finance、Private 中属于 AI / Banking 的明确域名及手选主流下的五个 Intercom 域名生成 Cloudflare DoH 映射，包括 Private Relay、Apple Intelligence 和 `.ai`。根域名与子域名分别声明，同一上游的重复父子域名会合并。
- **边界**：QX 的关键词规则、远程通用规则及 geosite 不会被自动转换为 DNS 通配规则；未显式覆盖的域名仍用默认 DoH。代理连接通常由节点端解析目标域名，不能把本地 DNS 查询结果当作最终代理目标 IP。QX 内置 DNS 请求不保证服从普通代理规则，因此不承诺海外 DoH 自动通过节点访问；需要在实际 Wi-Fi/蜂窝网络验证可达性。[QX 官方示例](https://github.com/crossutility/Quantumult-X/blob/master/sample.conf)
- **维护**：运行 `python3 proxy-conf/scripts/sync_qx_dns.py` 更新私人 QX 配置中的标记区块；不要手工修改生成区块。脚本不输出订阅、节点凭证或证书。

---

## 🎯 策略组架构一览

| 策略组名称                                                | 类型       | 核心用途说明                                                                                                                           |
| :-------------------------------------------------------- | :--------- | :------------------------------------------------------------------------------------------------------------------------------------- |
| `🚀 手选主流`                                             | `select`   | **核心主策略组与全球兜底**。聚合各地区自动测速组与自建节点组，供主流海外控制面、定位服务及未命中细分规则的海外流量兜底调用（默认首选 `🇺🇸 US+`）。 |
| `🎯 手选节点`                                             | `select`   | 手动选择冷门地区或特定单节点（如英国 Wi-Fi Calling 等特定需求）。                                                                      |
| `AI`                                                      | `select`   | ChatGPT、Gemini 等全球 AI 服务与关联验证域名，首选 `🇺🇸 US+`（候选：`🇺🇸 US+`、`🇨🇭 CH+`、`🇺🇸 US`、`🇯🇵 JP`、`🇼🇸 TW`）。 |
| `AppleAI`                                                 | `select`   | Apple Intelligence、PCC、Siri 与搜索，首选 `🚀 手选主流`（候选：`🚀 手选主流`、`🇺🇸 US+`、`🇨🇭 CH+`、`🇺🇸 US`、`🇯🇵 JP`、`🇼🇸 TW`）。 |
| `PrivateRelay`                                            | `select`   | iCloud Private Relay 相关连接。                                                                                                        |
| `GMedia`                                                  | `select`   | **大流量流媒体与 CDN 数据面组**。承接视频流、音频流、社媒大图与软件安装包下载，剥离自建节点防大流量被封，首选 `🏴‍☠️ CF`（候选：`🏴‍☠️ CF`、`🇺🇸 US`、`🇯🇵 JP`、`🇭🇰 HK`、`🇼🇸 TW`）。 |
| `Banking`                                                 | `select`   | 首选 `🇨🇭 CH+`；组内直接筛选 KKK 机场的欧洲节点（瑞士、德国、英国、法国、荷兰、爱尔兰等）。                                             |
| `PayPal`                                                  | `select`   | 首选 `🇺🇸 US+`；组内聚合美、德、英、日、港、菲等地区筛选节点。                                                                          |
| `AppleProxy`                                              | `select`   | Apple 美区专属服务（News / TV+ 控制面 / 美区商店搜索）策略组。                                                                         |
| `Apple`                                                   | `select`   | Apple 国内高速保障服务（系统更新 / App 下载 / iCloud / Music）策略组，首选项为 `DIRECT`（候选：`DIRECT`、`🇺🇸 US+`、`🇨🇭 CH+`、`🇺🇸 US`、`🇭🇰 HK`、`🇯🇵 JP`、`🎯 手选节点`）。 |
| `Google`                                                  | `select`   | Google 搜索、YouTube 主站控制面与 API 服务策略组。                                                                                     |
| `Microsoft`                                               | `select`   | 微软国际服务与账户策略组（联网探测、系统更新与 Office CDN 已前置直连）。                                                               |
| `OneDrive`                                                | `select`   | OneDrive 云盘同步专属策略组。                                                                                                          |
| `Game`                                                    | `select`   | 任天堂 Switch 与 Xbox 联机大厅/外服商店策略组（游戏本体下载 CDN 已前置直连）。                                                         |
| `🛡️ DoH容灾` | `fallback` | 海外 DoH 和 GitHub Raw 下载的故障转移组，优先 US+、CH+，其次 CF 和 KKK 各地区组，180 秒检测间隔。 |
| `🇺🇸 US+` / `🇨🇭 CH+`                                       | `url-test` | 美国（4 个 VLESS、4 个 Hysteria2 节点）/ 瑞士（2 个 VLESS、2 个 Hysteria2 节点）自动测速组（按延迟自动优选，Apple 心跳地址，`lazy: false`，300 秒检测间隔，10 秒超时）。 |
| `🇺🇸 US` / `🇭🇰 HK` / `🇯🇵 JP` / `🇼🇸 TW` | `url-test` | 机场订阅对应国家/地区正则筛选自动测速组（自动剔除免费/试用/失联/高倍率节点）。                                                         |
| `🏴‍☠️ CF`                                                   | `url-test` | 优选备份节点自动测速组。                                                                                                               |

---

## 🚀 快速使用指南

### 一、Clash Verge / Mihomo Party 使用方法

1. **导入订阅配置**
   在客户端新建远程配置（Profiles），填入本仓库 `clash.yaml` 的 Raw 链接：

   ```text
   https://raw.githubusercontent.com/Ag-Rock/proxy-conf/main/clash.yaml
   ```

2. **配置全局 Merge 覆写（注入真实节点）**
   由于公开仓库中的 `clash.yaml` 顶部使用的是 `127.0.0.1` 脱敏占位节点，请在客户端的 **「全局扩展覆写配置 (Merge)」** 中填入你的真实订阅与自建节点（会自动覆盖顶部的占位配置）：

   ```yaml
   # Clash Verge Merge 覆写示例
   proxy-providers:
     KKK:
       type: http
       url: "https://your-airport-subscription-url"
       path: ./proxy_provider/KKK.yaml
       interval: 86400
       health-check:
         enable: true
         url: https://www.gstatic.com/generate_204
         interval: 600
         lazy: true
     CF.live:
       type: http
       url: "https://your-backup-sub-1"
       path: ./proxy_provider/CF.live.yaml
       interval: 86400
       proxy: 🛡️ DoH容灾
     CF.art:
       type: http
       url: "https://your-backup-sub-2"
       path: ./proxy_provider/CF.art.yaml
       interval: 86400
       proxy: 🛡️ DoH容灾

   proxies:
     - {
         name: 🇺🇸 美国-1,
         server: your.us1.domain,
         port: 443,
         type: vless,
         uuid: your-uuid,
         alterId: 0,
         cipher: auto,
         udp: true,
         tls: true,
         client-fingerprint: chrome,
         network: ws,
         ws-opts: { path: /us, headers: { Host: your.us1.domain } },
       }
     - {
         name: 🇺🇸 美国-2,
         server: your.us2.domain,
         port: 443,
         type: vless,
         uuid: your-uuid,
         alterId: 0,
         cipher: auto,
         udp: true,
         tls: true,
         client-fingerprint: chrome,
         network: ws,
         ws-opts: { path: /us, headers: { Host: your.us2.domain } },
       }
     - {
         name: 🇺🇸 美国-3,
         server: your.us3.domain,
         port: 443,
         type: vless,
         uuid: your-uuid,
         alterId: 0,
         cipher: auto,
         udp: true,
         tls: true,
         client-fingerprint: chrome,
         network: ws,
         ws-opts: { path: /us, headers: { Host: your.us3.domain } },
       }
     - {
         name: 🇺🇸 美国-4,
         server: your.us4.domain,
         port: 443,
         type: vless,
         uuid: your-uuid,
         alterId: 0,
         cipher: auto,
         udp: true,
         tls: true,
         client-fingerprint: chrome,
         network: ws,
         ws-opts: { path: /us, headers: { Host: your.us4.domain } },
       }
     - {
         name: 🇺🇸 美国-1 HY2,
         type: hysteria2,
         server: your.us1.domain,
         port: 21443,
         password: your-hy2-password,
         obfs: salamander,
         obfs-password: your-hy2-obfs-password,
         sni: your.us1.domain,
         fingerprint: "your-sha256-certificate-fingerprint",
         skip-cert-verify: false,
       }
     - {
         name: 🇺🇸 美国-2 HY2,
         type: hysteria2,
         server: your.us2.domain,
         port: 21443,
         password: your-hy2-password,
         obfs: salamander,
         obfs-password: your-hy2-obfs-password,
         sni: your.us2.domain,
         fingerprint: "your-sha256-certificate-fingerprint",
         skip-cert-verify: false,
       }
     - {
         name: 🇺🇸 美国-3 HY2,
         type: hysteria2,
         server: your.us3.domain,
         port: 21443,
         password: your-hy2-password,
         obfs: salamander,
         obfs-password: your-hy2-obfs-password,
         sni: your.us3.domain,
         fingerprint: "your-sha256-certificate-fingerprint",
         skip-cert-verify: false,
       }
     - {
         name: 🇺🇸 美国-4 HY2,
         type: hysteria2,
         server: your.us4.domain,
         port: 21443,
         password: your-hy2-password,
         obfs: salamander,
         obfs-password: your-hy2-obfs-password,
         sni: your.us4.domain,
         fingerprint: "your-sha256-certificate-fingerprint",
         skip-cert-verify: false,
       }
     - {
         name: 🇨🇭 瑞士-1,
         server: your.ch1.domain,
         port: 443,
         type: vless,
         uuid: your-uuid,
         alterId: 0,
         cipher: auto,
         udp: true,
         tls: true,
         client-fingerprint: chrome,
         network: ws,
         ws-opts: { path: /ch, headers: { Host: your.ch1.domain } },
       }
     - {
         name: 🇨🇭 瑞士-2,
         server: your.ch2.domain,
         port: 443,
         type: vless,
         uuid: your-uuid,
         alterId: 0,
         cipher: auto,
         udp: true,
         tls: true,
         client-fingerprint: chrome,
         network: ws,
         ws-opts: { path: /ch, headers: { Host: your.ch2.domain } },
       }
     - {
         name: 🇨🇭 瑞士-1 HY2,
         type: hysteria2,
         server: your.ch1.domain,
         port: 21443,
         password: your-hy2-password,
         obfs: salamander,
         obfs-password: your-hy2-obfs-password,
         sni: your.ch1.domain,
         fingerprint: "your-sha256-certificate-fingerprint",
         skip-cert-verify: false,
       }
     - {
         name: 🇨🇭 瑞士-2 HY2,
         type: hysteria2,
         server: your.ch2.domain,
         port: 21443,
         password: your-hy2-password,
         obfs: salamander,
         obfs-password: your-hy2-obfs-password,
         sni: your.ch2.domain,
         fingerprint: "your-sha256-certificate-fingerprint",
         skip-cert-verify: false,
       }
   ```

---

### 二、OpenClash (软路由) 使用方法

1. **添加配置订阅**：
   - 进入 `OpenClash` -> `配置订阅` -> `新增`，订阅地址填入 `clash.yaml` 的 Raw 链接（若软路由直连 GitHub 困难，可使用 `https://testingcf.jsdelivr.net/gh/Ag-Rock/proxy-conf@main/clash.yaml` 镜像加速）。
   - **在线订阅转换**：保持**关闭（不勾选）**，以完整保留配置内的策略组与规则结构。
2. **防覆写冲刷设置**：
   - `全局设置 -> 模式设置`：确认启用 **Meta 内核**（支持 `.mrs` 规则集与 `geosite`）。
   - `全局设置 -> DNS 设置`：**不勾选**「自定义上游 DNS 服务器」，保留本配置自带的 `nameserver-policy`。
   - `覆写设置 -> 规则设置`：**不勾选**第三方规则集与自定义规则。
3. **开发者选项注入节点**：
   - 在 `覆写设置 -> 开发者选项`（自定义覆写脚本）的 `exit 0` 上方通过 Ruby 脚本将 `config["proxy-providers"]` 与 `config["proxies"]` 替换为真实节点配置。

---

### 三、Stash (iOS / macOS) 使用方法

1. **导入远程订阅配置**：
   - 打开 Stash -> `设置` -> `配置文件` -> `从 URL 下载`，填入 `stash.yaml` 的 Raw 链接：
     ```text
     https://raw.githubusercontent.com/Ag-Rock/proxy-conf/main/stash.yaml
     ```
   - **配置家庭 Wi-Fi 自动挂起（交给软路由 OpenClash）**：
     - 进入 Stash -> `设置` -> `按需连接 (On-Demand)`，开启 `按需连接`，在下方 `排除 SSIDs (Excluded SSIDs)` 中添加家庭 Wi-Fi 名称（如 `Ag`、`Ag_5G`），并确保**关闭** `保持持续运行`。
     - 在 iOS 系统 `设置 -> 隐私与安全性 -> 定位服务 -> Stash` 中将定位权限设为 `始终`（用于识别 Wi-Fi SSID）。

2. **配置本地 `.stoverride` 覆写（注入真实节点）**：
   - 在 Stash 的 `覆写 (Override)` 中新建本地覆写（或放入 `iCloud Drive/Stash/Overrides/local_nodes.stoverride`）并启用，通过 `#!replace` 完整替换 `stash.yaml` 顶部的 `127.0.0.1` 脱敏占位节点。实际覆写中的每个自建节点都须保留示例中的 `benchmark-url` 与 `benchmark-timeout`：

     ```yaml
     name: 私人节点注入 (Local Nodes)
     desc: 替换 GitHub 公开 stash.yaml 中的 127.0.0.1 占位节点与机场订阅，敏感信息仅保存在本地
     icon: https://raw.githubusercontent.com/Vbaethon/HOMOMIX/refs/heads/main/Icon/Color/Large/Global.png
     category: 本地节点

     proxy-providers: #!replace
       KKK:
         url: "https://your-airport-subscription-url"
         type: http
         interval: 86400
         health-check:
           enable: true
           url: https://www.gstatic.com/generate_204
           interval: 600
           lazy: true
           timeout: 10000
       CF.live:
         url: "https://your-backup-sub-1"
         type: http
         interval: 86400
         proxy: 🚀 手选主流
         health-check:
           enable: true
           url: https://www.gstatic.com/generate_204
           interval: 600
           lazy: true
           timeout: 10000
       CF.art:
         url: "https://your-backup-sub-2"
         type: http
         interval: 86400
         proxy: 🚀 手选主流
         health-check:
           enable: true
           url: https://www.gstatic.com/generate_204
           interval: 600
           lazy: true
           timeout: 10000

     proxies: #!replace
       - {
           name: 🇺🇸 美国-1,
           server: your.us1.domain,
           port: 443,
           type: vmess,
           uuid: your-uuid,
           alterId: 0,
           cipher: auto,
           udp: true,
           tls: true,
           network: ws,
           benchmark-url: "http://captive.apple.com/hotspot-detect.html",
           benchmark-timeout: 10,
           ws-opts: { path: /us, headers: { Host: your.us1.domain } },
         }
       - {
           name: 🇺🇸 美国-2,
           server: your.us2.domain,
           port: 443,
           type: vmess,
           uuid: your-uuid,
           alterId: 0,
           cipher: auto,
           udp: true,
           tls: true,
           network: ws,
           benchmark-url: "http://captive.apple.com/hotspot-detect.html",
           benchmark-timeout: 10,
           ws-opts: { path: /us, headers: { Host: your.us2.domain } },
         }
       - {
           name: 🇺🇸 美国-3,
           server: your.us3.domain,
           port: 443,
           type: vmess,
           uuid: your-uuid,
           alterId: 0,
           cipher: auto,
           udp: true,
           tls: true,
           network: ws,
           benchmark-url: "http://captive.apple.com/hotspot-detect.html",
           benchmark-timeout: 10,
           ws-opts: { path: /us, headers: { Host: your.us3.domain } },
         }
       - {
           name: 🇺🇸 美国-4,
           server: your.us4.domain,
           port: 443,
           type: vmess,
           uuid: your-uuid,
           alterId: 0,
           cipher: auto,
           udp: true,
           tls: true,
           network: ws,
           benchmark-url: "http://captive.apple.com/hotspot-detect.html",
           benchmark-timeout: 10,
           ws-opts: { path: /us, headers: { Host: your.us4.domain } },
         }
       - {
           name: 🇺🇸 美国-1 HY2,
           type: hysteria2,
           server: your.us1.domain,
           port: 21443,
           auth: your-hy2-password,
           obfs: salamander,
           obfs-password: your-hy2-obfs-password,
           sni: your.us1.domain,
           server-cert-fingerprint: "your-sha256-certificate-fingerprint",
           skip-cert-verify: false,
           benchmark-url: "http://captive.apple.com/hotspot-detect.html",
           benchmark-timeout: 10,
         }
       - {
           name: 🇺🇸 美国-2 HY2,
           type: hysteria2,
           server: your.us2.domain,
           port: 21443,
           auth: your-hy2-password,
           obfs: salamander,
           obfs-password: your-hy2-obfs-password,
           sni: your.us2.domain,
           server-cert-fingerprint: "your-sha256-certificate-fingerprint",
           skip-cert-verify: false,
           benchmark-url: "http://captive.apple.com/hotspot-detect.html",
           benchmark-timeout: 10,
         }
       - {
           name: 🇺🇸 美国-3 HY2,
           type: hysteria2,
           server: your.us3.domain,
           port: 21443,
           auth: your-hy2-password,
           obfs: salamander,
           obfs-password: your-hy2-obfs-password,
           sni: your.us3.domain,
           server-cert-fingerprint: "your-sha256-certificate-fingerprint",
           skip-cert-verify: false,
           benchmark-url: "http://captive.apple.com/hotspot-detect.html",
           benchmark-timeout: 10,
         }
       - {
           name: 🇺🇸 美国-4 HY2,
           type: hysteria2,
           server: your.us4.domain,
           port: 21443,
           auth: your-hy2-password,
           obfs: salamander,
           obfs-password: your-hy2-obfs-password,
           sni: your.us4.domain,
           server-cert-fingerprint: "your-sha256-certificate-fingerprint",
           skip-cert-verify: false,
           benchmark-url: "http://captive.apple.com/hotspot-detect.html",
           benchmark-timeout: 10,
         }
       - {
           name: 🇨🇭 瑞士-1,
           server: your.ch1.domain,
           port: 443,
           type: vmess,
           uuid: your-uuid,
           alterId: 0,
           cipher: auto,
           udp: true,
           tls: true,
           network: ws,
           benchmark-url: "http://captive.apple.com/hotspot-detect.html",
           benchmark-timeout: 10,
           ws-opts: { path: /ch, headers: { Host: your.ch1.domain } },
         }
       - {
           name: 🇨🇭 瑞士-2,
           server: your.ch2.domain,
           port: 443,
           type: vmess,
           uuid: your-uuid,
           alterId: 0,
           cipher: auto,
           udp: true,
           tls: true,
           network: ws,
           benchmark-url: "http://captive.apple.com/hotspot-detect.html",
           benchmark-timeout: 10,
           ws-opts: { path: /ch, headers: { Host: your.ch2.domain } },
         }
       - {
           name: 🇨🇭 瑞士-1 HY2,
           type: hysteria2,
           server: your.ch1.domain,
           port: 21443,
           auth: your-hy2-password,
           obfs: salamander,
           obfs-password: your-hy2-obfs-password,
           sni: your.ch1.domain,
           server-cert-fingerprint: "your-sha256-certificate-fingerprint",
           skip-cert-verify: false,
           benchmark-url: "http://captive.apple.com/hotspot-detect.html",
           benchmark-timeout: 10,
         }
       - {
           name: 🇨🇭 瑞士-2 HY2,
           type: hysteria2,
           server: your.ch2.domain,
           port: 21443,
           auth: your-hy2-password,
           obfs: salamander,
           obfs-password: your-hy2-obfs-password,
           sni: your.ch2.domain,
           server-cert-fingerprint: "your-sha256-certificate-fingerprint",
           skip-cert-verify: false,
           benchmark-url: "http://captive.apple.com/hotspot-detect.html",
           benchmark-timeout: 10,
         }
     ```

   - **验证生效**：
     - 在 Stash 首页启动连接，进入「规则提供者 (Rule Providers)」页面点击刷新，确认全部 24 个规则集均正常显示非零条目数量。更新实际节点覆写后，模拟 CF.art 与 KKK 同时不可用并重启连接，检查 US+、CH+ 测速、实际海外访问和规则集刷新结果。

---

### 四、Quantumult X 使用方法

私人完整配置为工作区根目录的 `QX_Pro.conf`，不发布到本仓库。Intercom 规则直接引用现有的 `🚀 手选主流`。自建节点与 DNS 引导规则已内联至私人配置，并在远程 `Private.list` 中同步；更新 QX 后可模拟 CF.art 和 KKK 同时不可用，检查 US+、CH+ 心跳、海外代理及远程资源刷新。

Clash / Stash 更新后请检查保存的策略选择，尤其是 `AppleAI`、`PrivateRelay` 和 `Apple`。首项只定义初始选择，客户端可能恢复先前保存的手动选择。

在 Quantumult X 配置文件的 `[filter_remote]` 模块顶部按如下顺序引入本仓库的三大核心分流规则（开启 `inserted-resource=true` 确保优先级高于去广告与通用规则）：

```ini
[filter_remote]
# 1. 最高优先级：AI 全链路、个人定制总表与国际金融规则（置于去广告规则之前）
https://raw.githubusercontent.com/Ag-Rock/proxy-conf/main/QX_AI.list, tag=AI, force-policy=AI, update-interval=86400, opt-parser=false, inserted-resource=true, enabled=true
https://raw.githubusercontent.com/Ag-Rock/proxy-conf/main/Private.list, tag=Private, update-interval=86400, opt-parser=true, inserted-resource=true, enabled=true
https://raw.githubusercontent.com/Ag-Rock/proxy-conf/main/Finance.list, tag=Banking, force-policy=Banking, update-interval=86400, opt-parser=false, inserted-resource=true, enabled=true

# 2. 去广告规则（置于上方三条规则之后，防止误杀 AI 遥测与银行风控验证域名）
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/Advertising/Advertising.list, tag=Advertising, force-policy=REJECT, update-interval=345600, opt-parser=true, inserted-resource=true, enabled=true
```

重写模块可在 `[rewrite_remote]` 中引用：

```ini
[rewrite_remote]
https://raw.githubusercontent.com/Ag-Rock/proxy-conf/main/AllInOne.conf, tag=AllInOne, update-interval=345600, opt-parser=false, enabled=true
```

---

## 🔄 维护规范

- `Clash_Pro.yaml` 与 `QX_Pro.conf` 是工作区根目录的私人配置，只保存在本地，不纳入公开仓库。
- `Clash_Pro.yaml` 保留真实节点与订阅；作为本地完整配置备份，更新状态与公开 `clash.yaml` 分开维护。远程规则集内容仍由对应文件维护，并非离线内嵌快照。
- `stash.yaml` 的主规则和业务策略与 Clash 同步，但保留 flow-style YAML、独立 DNS 映射、`follow-rule`、引导 DNS、自建节点的独立后台心跳检测，以及 YAML 格式规则提供者；不直接用 Mihomo 配置覆盖它。
- 修改共享业务规则时核对 `AI.yaml` / `QX_AI.list`、`Finance.yaml` / `Finance.list` 和 `Private.list` 的策略与优先级。Intercom 已由 QX 的 `Private.list` 路由到手选主流，两份 YAML 主配置有相同的前置规则，可覆盖尚未刷新的 AgAI 缓存。
- Mihomo 的纯域名/IP 提供者保留 MRS；Stash 保留 domain/ipcidr + YAML；复合自定义规则保留 classical + YAML。
- Spotify 的显式 CDN 规则走 `DIRECT`，其余 Spotify 规则集走手选主流。QX 与 Clash / Stash 保留各自的 GMedia 默认策略。

### UDP 443

Clash / Stash 的 UDP 443 由置顶的直连白名单（`private` / `AgPrivate`）、PrivateRelay、AppleAI、AI、Apple 生态与金融风控保护规则优先匹配，随后经广告拦截规则（`category-ads-all` / `AdvertisingLite`）过滤已识别的广告流量（按 `REJECT` 拒绝），其余流量由媒体、国内直连和通用兜底规则依次分类。UDP 转发取决于节点能力及 TUN、透明代理或 Network Extension 是否捕获流量。QX 保持自身的 UDP 配置。

### 实机排查结论与 iOS / OpenClash 最佳实践

针对近期在 iOS 设备（iPhone）、软路由 OpenClash 网关及移动漫游场景下的实机排查与对照测试，验证沉淀了以下三个独立结论与长期配置建议：

1. **广告拦截问题（OpenClash 大陆 IP 绕过）**：
   - **结论**：OpenClash 的「绕过中国大陆 IP」机制会使匹配到境内 IP / CDN 的广告与追踪请求直接通过底层网络直连，绕过了内核的 `rules` 规则匹配，从而显著削弱了广告过滤效果。关闭「绕过大陆 IP」（全量交由内核规则判定）后，广告过滤明显改善。
2. **Claude App 连通性故障根因**：
   - **结论**：iOS 端 Claude App 的连接故障与系统设置中的 **Connectivity Assist（无线局域网助理）** 启用状态直接相关。Wi-Fi 波动引发双通道并发竞争，易触发服务商严格的风控异常；关闭 Connectivity Assist 后应用恢复正常。
3. **Private Relay（iCloud 专用代理）影响边界**：
   - **结论**：Private Relay 并不是本次 Claude App 故障的必要条件；开启与关闭状态下 Claude 均可正常运行。但开启 Private Relay 会在 Safari 层面绕过本地路由器 DNS / Fake-IP 劫持，进而可能会影响 Safari 网页浏览时的路由器级广告过滤效果。

#### 💡 长期稳定部署建议
- **设备端配置**：建议将**「家庭 Wi-Fi 关闭 Connectivity Assist（无线局域网助理）」**作为 iPhone 的长期稳定系统设置，规避双网卡并发竞争引发的高敏感应用网络阻断。
- **架构保留**：继续保留当前的**「家庭 OpenClash 透明代理网关 + 外出自动无缝切换 Stash」**协同架构（基于 Wi-Fi SSID 自动切换），兼顾家庭网络免客户端配置与移动漫游体验。

### 静态验证与上线检查

在公开仓库根目录运行（需要 Ruby / Psych）：

```sh
ruby scripts/validate_configs.rb
git diff --check
```

目前每端有 222 条主规则、22 个策略组、24 个规则提供者。脚本检查主规则同序、组引用、循环、节点 DNS、自建节点心跳、DoH 容灾顺序、规则集下载代理、DNS 定向映射和域名分流（共 48 项分流断言），并模拟远程规则集不可用时的 8 项引导分流。默认使用最小广告样例，传入下载的 `AdvertisingLite.list` 可改用实际条目。公开 Clash 和本地私有 Clash 配置已通过 Mihomo v1.19.33 的 `-t` 检查。还需验证 Stash 原生导入、OpenClash 生效配置，以及 CF.art 和 KKK 同时不可用时的冷启动、测速、海外访问和规则集刷新。

控制器配置保留公开占位值。部署时需核对实际监听范围、路由器防火墙、仪表盘依赖及本地私有密钥覆写，控制接口安全整改待完成。
