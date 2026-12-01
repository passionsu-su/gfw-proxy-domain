# gfw-proxy-domain

合并多个开源规则库的国外代理（GFW / Proxy）域名，去掉前缀、正则、关键词和 IP 类规则，统一小写、校验格式后去重，并剔除与国内直连列表完全相同的域名，输出一行一个的纯域名。每月 1 日北京时间 08:45 由 GitHub Actions 自动更新。

最近更新：2026-12-02 00:39 CST　上游来源：33 个（成功 33，失败 0）

## 文件

| 文件 | 说明 | 条数 | 下载 |
| --- | --- | ---: | --- |
| gfw-proxy-domains.txt | 精简版（父域名已在列表时去掉子域名） | 50,136 | [raw](https://raw.githubusercontent.com/passionsu-su/gfw-proxy-domain/main/gfw-proxy-domains.txt) · [ghfast](https://ghfast.top/https://raw.githubusercontent.com/passionsu-su/gfw-proxy-domain/main/gfw-proxy-domains.txt) · [gh-proxy](https://gh-proxy.com/https://raw.githubusercontent.com/passionsu-su/gfw-proxy-domain/main/gfw-proxy-domains.txt) · [jsDelivr-Fastly](https://fastly.jsdelivr.net/gh/passionsu-su/gfw-proxy-domain@main/gfw-proxy-domains.txt) · [jsDelivr-CF](https://testingcf.jsdelivr.net/gh/passionsu-su/gfw-proxy-domain@main/gfw-proxy-domains.txt) |
| gfw-proxy-domains-full.txt | 完整去重版 | 60,025 | [raw](https://raw.githubusercontent.com/passionsu-su/gfw-proxy-domain/main/gfw-proxy-domains-full.txt) · [ghfast](https://ghfast.top/https://raw.githubusercontent.com/passionsu-su/gfw-proxy-domain/main/gfw-proxy-domains-full.txt) · [gh-proxy](https://gh-proxy.com/https://raw.githubusercontent.com/passionsu-su/gfw-proxy-domain/main/gfw-proxy-domains-full.txt) · [jsDelivr-Fastly](https://fastly.jsdelivr.net/gh/passionsu-su/gfw-proxy-domain@main/gfw-proxy-domains-full.txt) · [jsDelivr-CF](https://testingcf.jsdelivr.net/gh/passionsu-su/gfw-proxy-domain@main/gfw-proxy-domains-full.txt) |
| stats.json | 各来源条数与失败来源 | - | [raw](https://raw.githubusercontent.com/passionsu-su/gfw-proxy-domain/main/stats.json) · [ghfast](https://ghfast.top/https://raw.githubusercontent.com/passionsu-su/gfw-proxy-domain/main/stats.json) · [gh-proxy](https://gh-proxy.com/https://raw.githubusercontent.com/passionsu-su/gfw-proxy-domain/main/stats.json) · [jsDelivr-Fastly](https://fastly.jsdelivr.net/gh/passionsu-su/gfw-proxy-domain@main/stats.json) · [jsDelivr-CF](https://testingcf.jsdelivr.net/gh/passionsu-su/gfw-proxy-domain@main/stats.json) |

国内访问：raw 直连不稳定时可用表中镜像。ghfast / gh-proxy 为第三方 GitHub 代理，实时获取最新文件；jsDelivr（Fastly / Cloudflare 节点）有缓存，每次更新后工作流会主动刷新缓存，个别节点可能仍滞后几分钟到数小时。第三方镜像可能随时失效，请多备一个。

## 上游规则库

| # | 来源 | 规则库 | 文件 | 有效域名数 | 状态 |
| ---: | --- | --- | --- | ---: | --- |
| 1 | Loyalsoldier proxy-list | [Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat) | [proxy-list.txt](https://github.com/Loyalsoldier/v2ray-rules-dat/blob/release/proxy-list.txt) | 27,221 | 正常 |
| 2 | Loyalsoldier gfw | [Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat) | [gfw.txt](https://github.com/Loyalsoldier/v2ray-rules-dat/blob/release/gfw.txt) | 4,484 | 正常 |
| 3 | Loyalsoldier clash-rules proxy | [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) | [proxy.txt](https://github.com/Loyalsoldier/clash-rules/blob/release/proxy.txt) | 27,221 | 正常 |
| 4 | Loyalsoldier clash-rules gfw | [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) | [gfw.txt](https://github.com/Loyalsoldier/clash-rules/blob/release/gfw.txt) | 4,484 | 正常 |
| 5 | gfwlist | [gfwlist/gfwlist](https://github.com/gfwlist/gfwlist) | [gfwlist.txt](https://github.com/gfwlist/gfwlist/blob/master/gfwlist.txt) | 4,415 | 正常 |
| 6 | blackmatrix7 Global_Domain | [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) | [Global_Domain.list](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Shadowrocket/Global/Global_Domain.list) | 35,122 | 正常 |
| 7 | blackmatrix7 Proxy_Domain | [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) | [Proxy_Domain.list](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Shadowrocket/Proxy/Proxy_Domain.list) | 6,859 | 正常 |
| 8 | ACL4SSR ProxyGFWlist | [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) | [ProxyGFWlist.list](https://github.com/ACL4SSR/ACL4SSR/blob/master/Clash/ProxyGFWlist.list) | 7,254 | 正常 |
| 9 | ACL4SSR ProxyLite | [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) | [ProxyLite.list](https://github.com/ACL4SSR/ACL4SSR/blob/master/Clash/ProxyLite.list) | 377 | 正常 |
| 10 | Johnshall sr_top500_banlist | [Johnshall/Shadowrocket-ADBlock-Rules-Forever](https://github.com/Johnshall/Shadowrocket-ADBlock-Rules-Forever) | [sr_top500_banlist.conf](https://github.com/Johnshall/Shadowrocket-ADBlock-Rules-Forever/blob/release/sr_top500_banlist.conf) | 30,226 | 正常 |
| 11 | LOWERTOP RULE-SET AI.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [AI.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/AI/AI.list) | 168 | 正常 |
| 12 | LOWERTOP RULE-SET YouTube.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [YouTube.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/YouTube/YouTube.list) | 179 | 正常 |
| 13 | LOWERTOP RULE-SET Netflix.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [Netflix.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/Netflix/Netflix.list) | 32 | 正常 |
| 14 | LOWERTOP RULE-SET Disney.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [Disney.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/Disney/Disney.list) | 234 | 正常 |
| 15 | LOWERTOP RULE-SET HBO.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [HBO.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/HBO/HBO.list) | 89 | 正常 |
| 16 | LOWERTOP RULE-SET Spotify.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [Spotify.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/Spotify/Spotify.list) | 29 | 正常 |
| 17 | LOWERTOP RULE-SET Telegram.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [Telegram.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/Telegram/Telegram.list) | 30 | 正常 |
| 18 | LOWERTOP RULE-SET PayPal.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [PayPal.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/PayPal/PayPal.list) | 246 | 正常 |
| 19 | LOWERTOP RULE-SET Twitter.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [Twitter.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/Twitter/Twitter.list) | 27 | 正常 |
| 20 | LOWERTOP RULE-SET Facebook.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [Facebook.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/Facebook/Facebook.list) | 548 | 正常 |
| 21 | LOWERTOP RULE-SET Amazon.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [Amazon.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/Amazon/Amazon.list) | 234 | 正常 |
| 22 | LOWERTOP RULE-SET Sony.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [Sony.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/Sony/Sony.list) | 126 | 正常 |
| 23 | LOWERTOP RULE-SET Nintendo.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [Nintendo.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/Nintendo/Nintendo.list) | 127 | 正常 |
| 24 | LOWERTOP RULE-SET Epic.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [Epic.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/Epic/Epic.list) | 15 | 正常 |
| 25 | LOWERTOP RULE-SET SteamCN.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [SteamCN.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/SteamCN/SteamCN.list) | 18 | 正常 |
| 26 | LOWERTOP RULE-SET Steam.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [Steam.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/Steam/Steam.list) | 66 | 正常 |
| 27 | LOWERTOP RULE-SET Game.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [Game.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/Game/Game.list) | 1,173 | 正常 |
| 28 | LOWERTOP RULE-SET GitHub.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [GitHub.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/GitHub/GitHub.list) | 64 | 正常 |
| 29 | LOWERTOP RULE-SET Microsoft.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [Microsoft.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/Microsoft/Microsoft.list) | 754 | 正常 |
| 30 | LOWERTOP RULE-SET Google.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [Google.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/Google/Google.list) | 866 | 正常 |
| 31 | LOWERTOP RULE-SET TikTok.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [TikTok.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/TikTok/TikTok.list) | 59 | 正常 |
| 32 | LOWERTOP RULE-SET Global.list | [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) | [Global.list](https://github.com/SynlenceLab/SynlenceRule/blob/main/Rules/Shadowrocket/Global/Global.list) | 29,552 | 正常 |
| 33 | LOWERTOP lazy.conf 内联 PROXY | [LOWERTOP/Shadowrocket](https://github.com/LOWERTOP/Shadowrocket) | [lazy.conf](https://github.com/LOWERTOP/Shadowrocket/blob/main/lazy.conf) | 0 | 无内容 |

有效域名数为从该文件解析出的合法域名条数（含与其他来源重叠的部分）。LOWERTOP 的规则集由 lazy.conf 中所有 `RULE-SET ...,PROXY` 动态解析，Johnshall 只取策略为 Proxy 的规则，lazy.conf 变化时来源会随之增减。

## 处理规则

- gfwlist 先 Base64 解码，按 AutoProxy 语法取主机名，跳过 @@ 白名单和正则
- 去掉开头的点和 full: / domain: / +. 前缀
- 丢弃 regexp: / keyword: / DOMAIN-KEYWORD / IP-CIDR / GEOIP / USER-AGENT 等非域名规则
- 统一小写，校验域名格式（需含点，排除纯 IP），去重
- 与 [china-direct-domain](https://github.com/passionsu-su/china-direct-domain) 完整版完全相同的域名会被剔除（本次 714 条）
- 精简版：父域名已收录时去掉其子域名
- raw.githubusercontent.com 下载失败时自动改用 jsDelivr 镜像，仍失败的来源 15 秒后重试一次
- 某个来源失败时用其余来源继续，失败项写入 stats.json；总数少于 20,000 时本次不提交
