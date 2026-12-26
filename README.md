# Surge Rules

个人维护的 Surge 服务分流与隐私拦截规则。

## DNS 分流

用于 [Host]，与服务出口独立维护。阿里 CDN 例外应先于 Bilibili，局域网使用系统 DNS。其余域名沿用主配置的加密 DNS。

```ini
[Host]
# DNS bootstrap
dns.alidns.com = 223.5.5.5, 223.6.6.6, 2400:3200:baba::1, 2400:3200::1
dot.pub = server:119.29.29.29
doh.pub = server:119.29.29.29
dns.pub = server:119.29.29.29
# Ali CDN exceptions precede Bilibili
RULE-SET:https://raw.githubusercontent.com/wangkezun/surge-rules/main/dns/alibaba.list = server:https://dns.alidns.com/dns-query
RULE-SET:https://raw.githubusercontent.com/wangkezun/surge-rules/main/dns/tencent.list = server:https://doh.pub/dns-query
RULE-SET:https://raw.githubusercontent.com/wangkezun/surge-rules/main/dns/bilibili.list = server:https://doh.pub/dns-query
RULE-SET:https://raw.githubusercontent.com/wangkezun/surge-rules/main/dns/xiaomi.list = server:https://doh.pub/dns-query
RULE-SET:https://raw.githubusercontent.com/wangkezun/surge-rules/main/dns/baidu.list = server:180.76.76.76
RULE-SET:https://raw.githubusercontent.com/wangkezun/surge-rules/main/routing/lan.list = server:system
```

## 规则集

| 文件 | 用途 | 建议策略 |
| --- | --- | --- |
| `services/github.list` | GitHub、Raw、Releases、GHCR 和 GitHub Copilot | `🐙GitHub` |
| `services/docker.list` | Docker Hub、认证、镜像和客户端更新 | `🐳Docker` |
| `services/jetbrains.list` | JetBrains IDE、插件市场、账号和 Kotlin | `🛠JetBrains` |
| `services/dropbox.list` | Dropbox 客户端、API、文件及静态资源 | `📦Dropbox` |
| `services/apple-cn.list` | 中国区 Apple 与 iCloud 服务 | `DIRECT` |
| `services/apple.list` | Apple、iCloud、App Store 和内容分发 | `🍎Apple` |
| `services/microsoft-cdn.list` | Windows、Office 与开发工具下载 | `🏠国内CDN` |
| `services/onedrive.list` | OneDrive、文件存储和 SharePoint | `☁️OneDrive` |
| `services/microsoft.list` | Microsoft 账号、Office、Windows、Bing 与 Xbox | `Ⓜ️Microsoft` |
| `services/bilibili.list` | 哔哩哔哩、直播、图片及视频分发 | `📺Bilibili` |
| `services/youtube.list` | YouTube、视频分发、缩略图及专用 API | `▶️YouTube` |
| `services/google.list` | Google 搜索、账号、Gmail、API 和共享资源 | `🔍Google` |
| `services/netflix.list` | Netflix 播放、图片、设备接口与测速 | `🎬Netflix` |
| `services/discord.list` | Discord、语音、图片和附件 | `💬Discord` |
| `services/twitter.list` | X、Twitter、短链及媒体 | `🐦Twitter` |
| `services/reddit.list` | Reddit 网站、图片及视频 | `📖Reddit` |
| `services/twitch.list` | Twitch 直播、聊天、视频与静态资源 | `🟣Twitch` |
| `services/telegram.list` | Telegram 站点、短链、Web 和内容分发 | `✈️Telegram` |
| `services/telegram-ip.list` | Telegram IPv4 和 IPv6，保留 no-resolve | `✈️Telegram` |
| `services/epic.list` | Epic 商店、在线服务、Unreal 与游戏更新 | `🎮Epic` |
| `services/ubisoft.list` | Ubisoft Connect、内容与云存档 | `🎮Ubisoft` |
| `services/nintendo.list` | Nintendo 账号、商店、主机联网及更新 | `🎮Nintendo` |
| `services/paypal.list` | PayPal 账号、支付接口及静态资源 | `💳PayPal` |
| `services/wikipedia.list` | 维基百科、维基媒体与姊妹项目 | `📚Wikipedia` |
| `services/speedtest.list` | 测速站点和常用服务端域名 | `🛜speedtest` |
| `services/game-mods.list` | mod.io、Nexus Mods 及其 CDN | `🎮Steam` |
| `services/steam-account.list` | 登录、共享 API 和 CM | `DIRECT` |
| `services/steam-download.list` | 国内游戏内容下载节点 | `DIRECT` |
| `services/steam-community.list` | 商店、社区、帮助和用户图片 | `🎮Steam` |
| `services/steam.list` | 其他 Steam 服务及静态资源 | `🎮Steam` |
| `ai/apple-intelligence.list` | 地区检测、Siri、听写、搜索、Apple 智能扩展和专用云计算 | `🇺🇸美国` |
| `ai/anthropic.list` | Claude 与 Anthropic | `🤖Claude` |
| `ai/openai.list` | ChatGPT、Codex、OpenAI API 和 Sora | `🤖OpenAI` |
| `ai/copilot.list` | Microsoft Copilot 专用主机 | `🤖Copilot` |
| `ai/gemini.list` | Gemini、AI Studio 和模型 API | `🤖Gemini` |
| `ai/opencode.list` | OpenCode 站点及模型目录 | `🤖OpenCode` |
| `ai/grok.list` | Grok 和 xAI | `🤖AI` |
| `ai/zed.list` | Zed 云服务 | `🤖AI` |
| `ai/huggingface.list` | Hugging Face 主站与 API | `🤖AI` |
| `ai/huggingface-cdn.list` | Hugging Face 大文件与 Xet 存储 | `⬇️下载` |
| `routing/local-overrides.list` | 本地网络确认过的直连覆盖 | `DIRECT` |
| `services/cdn.list` | 海外静态资源、安全数据与游戏资源 | `🌐海外CDN` |
| `services/download.list` | 系统更新、应用下载与软件包仓库 | `⬇️下载` |
| `routing/direct.list` | AdGuard 本地资源 | `DIRECT` |
| `routing/lan.list` | 局域网名称、路由器管理入口与反向解析 | `DIRECT` |
| `routing/proxy-overrides.list` | Brave 同步和 WDP | `🚀Proxy` |
| `routing/lan-ip.list` | 局域网、共享地址及组播网段，保留 no-resolve | `DIRECT` |
| `routing/geo-hk.list` | 必须使用香港出口的域名 | `🇭🇰香港` |
| `routing/geo-jp.list` | 必须使用日本出口的域名 | `🇯🇵日本` |
| `reject/ip.list` | IP 防护快照，局域网名称之后、局域网网段之前 | `REJECT-DROP` |
| `reject/drop.list` | 指定遥测端点，先于基础广告库 | `REJECT-DROP,pre-matching` |
| `reject/no-drop.list` | 音视频及游戏 P2P、Google Video 的 UDP 流量，放在基础广告库后 | `REJECT-NO-DROP,extended-matching` |
| `reject/ads-telemetry.list` | 已从实际请求确认的广告、追踪和遥测 | `REJECT` |
| `reject/bilibili-resolve.list` | 仅两个已拦截域名的 HTTPDNS 查询 | REJECT-DROP |
| `reject/httpdns.list` | 指定解析入口及路径 | REJECT |
| `reject/ad-sdk.list` | 广告与统计服务 | REJECT |
| `reject/httpdns-ip.list` | 明确的解析地址，禁止触发 DNS 查询 | REJECT |
| `reject/bilibili-httpdns.list` | Bilibili 遥测及其 HTTPDNS 重试抑制 | `REJECT-DROP` |
| `reject/optional-telemetry.list` | 可能影响可选功能的遥测，不默认启用 | `REJECT` |

## 模块

| 文件 | 用途 |
| --- | --- |
| `modules/blizzard-cn-cdn.sgmodule` | 将《魔兽世界》国服下载改写到网易雷火 CDN |

## Surge 配置

```ini
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/reject/bilibili-resolve.list,REJECT-DROP
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/reject/bilibili-httpdns.list,REJECT-DROP,extended-matching
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/reject/ads-telemetry.list,REJECT,extended-matching
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/reject/drop.list,REJECT-DROP,pre-matching
# 基础广告域名库放在这里
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/reject/httpdns.list,REJECT,extended-matching
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/reject/ad-sdk.list,REJECT,extended-matching
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/reject/httpdns-ip.list,REJECT,no-resolve
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/reject/no-drop.list,REJECT-NO-DROP,extended-matching
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/ai/apple-intelligence.list,🇺🇸美国
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/routing/local-overrides.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/steam-account.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/steam-download.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/steam-community.list,🎮Steam
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/steam.list,🎮Steam
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/ai/anthropic.list,🤖Claude
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/ai/openai.list,🤖OpenAI
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/ai/copilot.list,🤖Copilot
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/ai/gemini.list,🤖Gemini
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/ai/opencode.list,🤖OpenCode
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/ai/grok.list,🤖AI
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/ai/zed.list,🤖AI
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/ai/huggingface.list,🤖AI
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/ai/huggingface-cdn.list,⬇️下载
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/speedtest.list,🛜speedtest,extended-matching
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/wikipedia.list,📚Wikipedia
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/paypal.list,💳PayPal
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/nintendo.list,🎮Nintendo
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/ubisoft.list,🎮Ubisoft
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/epic.list,🎮Epic
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/discord.list,💬Discord
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/twitter.list,🐦Twitter
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/reddit.list,📖Reddit
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/twitch.list,🟣Twitch
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/telegram.list,✈️Telegram
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/github.list,🐙GitHub
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/docker.list,🐳Docker
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/jetbrains.list,🛠JetBrains
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/dropbox.list,📦Dropbox
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/apple-cn.list,DIRECT
AND,((RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/apple.list),(GEOIP,CN)),DIRECT
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/apple.list,🍎Apple
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/microsoft-cdn.list,🏠国内CDN
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/onedrive.list,☁️OneDrive
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/microsoft.list,Ⓜ️Microsoft
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/bilibili.list,📺Bilibili
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/youtube.list,▶️YouTube
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/google.list,🔍Google
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/netflix.list,🎬Netflix
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/game-mods.list,🎮Steam
DOMAIN-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/routing/geo-hk.list,🇭🇰香港
DOMAIN-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/routing/geo-jp.list,🇯🇵日本
# Explicit resource hosts after service and region rules
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/cdn.list,🌐海外CDN,extended-matching
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/download.list,⬇️下载,extended-matching
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/routing/lan.list,DIRECT
# 通用 IP 拦截应在局域网名称之后，避免 DNS 失败提前进入 FINAL
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/reject/ip.list,REJECT-DROP
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/telegram-ip.list,✈️Telegram,no-resolve
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/routing/direct.list,DIRECT,extended-matching
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/routing/proxy-overrides.list,🚀Proxy
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/routing/lan-ip.list,DIRECT,no-resolve
GEOIP,CN,DIRECT
FINAL,🚀Proxy,dns-failed
```

拦截规则应放在各类服务规则、国内直连、GEOIP 和 `FINAL` 之前。服务分流规则应放在通用 CDN、下载、国内/全球兜底和 `FINAL` 之前。Steam 按登录、国内下载、社区、其他服务的顺序匹配。共享的 api.steampowered.com 整个主机走直连。🎮Steam 仅选代理，默认美国。纯 IP 连接不能由域名表识别。

将 `ai/apple-intelligence.list` 放在 `routing/local-overrides.list` 和 `services/apple.list` 之前，让 `gspe1-ssl.ls.apple.com` 优先于 `ls.apple.com` 的直连规则。`smoot.apple.com` 也用于聚焦和 Safari 等服务的搜索。域名用途见 [Apple 网络要求](https://support.apple.com/zh-cn/101555)。

AI 专用规则先于 Google、Microsoft 等通用服务规则。Microsoft Copilot 单独分流，GitHub Copilot 仍随 GitHub。共享验证码、支付和日志服务按各自规则处理。Grok 和 Zed 默认共用 AI 组，可按需分开。

开发工具与 Dropbox 置于通用 CDN、下载和国内外兜底之前。GitHub Copilot 和 GHCR 随 GitHub。registry.npmjs.org 由下载列表处理。CDN 与下载仅收录明确的主机名，跳过共享云平台后缀、时间同步与通用证书查询。JetBrains 默认美国，Dropbox 默认跟随 Proxy。

Apple 智能固定使用美国组，独立于 OpenAI。中国区专用入口和本地例外优先直连。其他 Apple 域名按解析地址判断，CN 直连，其余走 Apple 组。Microsoft 下载和 OneDrive 均先于 Microsoft 通用列表，Copilot 继续独立分流。

先匹配拦截规则和本地例外。Gemini、YouTube 优先于 Google，Google 共享更新资源随 Google。Bilibili 默认直连，Netflix 默认香港。未使用共享 AWS 区域、整段云服务 IP 或通用 User-Agent 识别流媒体。

Discord 附件优先于 Google，Reddit 专用上传地址优先于 Dropbox，Grok 独立于 X。Telegram 域名和 IP 共用香港优先的策略组，IP 规则位于 IP 拦截之后和 GEOIP 之前。Twitch 默认跟随 Proxy。

测速规则先于 Netflix，fast.com 默认走测速组。第三方自有测速节点按需补充。Ubisoft 国服 CDN 保留本地模块的直连例外。Nintendo 仅按服务域名匹配。PayPal 默认美国，Wikipedia 默认跟随 Proxy。

## 维护原则

- `routing/lan-ip.list` 仅允许校验脚本列出的标准网段。通用流量先匹配明确例外，再由 GEOIP 和 FINAL 分流。
- [IP 防护快照](reject/ip.list) 基于 [SukkaW/Surge](https://github.com/SukkaW/Surge) 的 2026-12-17 版本，见[许可文本](reject/ip.LICENSE.txt)。移除 ASN 与私网段，保留两个特殊地址规则及原有解析选项。上游变更只用于人工复核。已暂停通用 URL 正则，专用 HTTPDNS 规则继续生效。
- `services/telegram-ip.list` 可记录已审核的公开服务网段，按 [Telegram 官方清单](https://core.telegram.org/resources/cidr.txt) 核对并单列兼容项。HTTPDNS 地址仅限审核过的单个公网地址。不得提交请求日志、设备信息、私人地址、签名或真实查询串。静态匹配只使用公开域名和固定参数名。
- 新域名必须先确认服务归属和用途，再进入规则集。
- 纯广告、追踪与非必要遥测进入 `ads-telemetry.list`。
- 可能影响同步、诊断、奖励或产品可选功能的项目进入 `optional-telemetry.list`，不自动订阅；部分客户端被拦截后会高频重试，应优先在客户端设置中关闭遥测。
- 优先使用精确 `DOMAIN`，只有确认整个注册域用途一致时才使用 `DOMAIN-SUFFIX`。
