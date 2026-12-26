# Surge Rules

个人维护的 Surge 服务分流与隐私拦截规则。

## 规则集

| 文件 | 用途 | 建议策略 |
| --- | --- | --- |
| `services/game-mods.list` | mod.io、Nexus Mods 及其 CDN | `🎮Steam` |
| `services/steam-account.list` | 登录、共享 API 和 CM | `DIRECT` |
| `services/steam-download.list` | 国内游戏内容下载节点 | `DIRECT` |
| `services/steam-community.list` | 商店、社区、帮助和用户图片 | `🎮Steam` |
| `services/steam.list` | 其他 Steam 服务及静态资源 | `🎮Steam` |
| `ai/apple-intelligence.list` | 地区检测、Siri、听写、搜索、Apple 智能扩展和专用云计算 | `🤖OpenAI` |
| `ai/huggingface.list` | Hugging Face 主站与 API | `🤖AI` |
| `ai/huggingface-cdn.list` | Hugging Face 大文件与 Xet 存储 | `⬇️下载` |
| `routing/local-overrides.list` | 本地网络确认过的直连覆盖 | `DIRECT` |
| `routing/geo-hk.list` | 必须使用香港出口的域名 | `🇭🇰香港` |
| `routing/geo-jp.list` | 必须使用日本出口的域名 | `🇯🇵日本` |
| `reject/ads-telemetry.list` | 已从实际请求确认的广告、追踪和遥测 | `REJECT` |
| `reject/bilibili-httpdns.list` | Bilibili 遥测及其 HTTPDNS 重试抑制 | `REJECT-DROP` |
| `reject/optional-telemetry.list` | 可能影响可选功能的遥测，不默认启用 | `REJECT` |

## 模块

| 文件 | 用途 |
| --- | --- |
| `modules/blizzard-cn-cdn.sgmodule` | 将《魔兽世界》国服下载改写到网易雷火 CDN |

## Surge 配置

```ini
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/reject/bilibili-httpdns.list,REJECT-DROP,extended-matching
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/reject/ads-telemetry.list,REJECT,extended-matching
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/ai/apple-intelligence.list,🤖OpenAI
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/routing/local-overrides.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/steam-account.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/steam-download.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/steam-community.list,🎮Steam
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/steam.list,🎮Steam
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/ai/huggingface.list,🤖AI
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/ai/huggingface-cdn.list,⬇️下载
RULE-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/services/game-mods.list,🎮Steam
DOMAIN-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/routing/geo-hk.list,🇭🇰香港
DOMAIN-SET,https://raw.githubusercontent.com/wangkezun/surge-rules/main/routing/geo-jp.list,🇯🇵日本
```

拦截规则应放在各类服务规则、国内直连、China IP 和 `FINAL` 之前。服务分流规则应放在通用 CDN、下载、国内/全球兜底和 `FINAL` 之前。Steam 按登录、国内下载、社区、其他服务的顺序匹配。共享的 api.steampowered.com 整个主机走直连。🎮Steam 仅选代理，默认美国。纯 IP 连接不能由域名表识别。

将 `ai/apple-intelligence.list` 放在 `routing/local-overrides.list` 和 `apple_cdn.conf` 之前，让 `gspe1-ssl.ls.apple.com` 优先于 `ls.apple.com` 的直连规则。`smoot.apple.com` 也用于聚焦和 Safari 等服务的搜索。域名用途见 [Apple 网络要求](https://support.apple.com/zh-cn/101555)。

## 维护原则

- 只提交域名规则，不提交请求日志、设备名、IP、URL 参数或其他私人数据。
- 新域名必须先确认服务归属和用途，再进入规则集。
- 纯广告、追踪与非必要遥测进入 `ads-telemetry.list`。
- 可能影响同步、诊断、奖励或产品可选功能的项目进入 `optional-telemetry.list`，不自动订阅；部分客户端被拦截后会高频重试，应优先在客户端设置中关闭遥测。
- 优先使用精确 `DOMAIN`，只有确认整个注册域用途一致时才使用 `DOMAIN-SUFFIX`。
