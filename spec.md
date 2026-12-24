# ACL4SSR fork 说明

`ttqri/ACL4SSR` 是 `ACL4SSR/ACL4SSR` 的 fork，用作个人代理规则源。上游内容由 GitHub Actions（`.github/workflows/update.yml`）每天 06:00 UTC 自动更新并 push；fork 在此之上维护两套自用规则：**家用**一套、**办公**一套。

## 订阅链路

两条链路彼此独立，都由 subconverter（`v1.mk`）按订阅 URL 里的 `config=` 参数拉取：

```
家：机场订阅 ── Fork_ACL4SSR_Online_Full_Netflix.ini
                  ├─ HomeOfficeProxy.list → 🐒 个人代理
                  ├─ SelfProxy.list       → 🐒 个人代理
                  └─ SelfDirect.list      → 🦖 个人直连
办公：机场订阅 ── ACL4SSR_Office.ini
                  ├─ HomeOfficeProxy.list → 🦜 工作代理
                  ├─ WorkDirect.list      → 🐈 工作直连
                  └─ WorkProxy.list       → 🦜 工作代理
```

- ini 是「配方」，list 是「原料」：subconverter 先按 `config=` 拉 ini，再按 ini 里 `ruleset=` 写死的 raw URL 拉各个 list，拼成最终 Clash 配置交给 OpenClash。
- 家用与办公互不引用。五份 list 中 `HomeOfficeProxy.list` 是唯一共用的，装 AI 工具与机场/VPN 订阅站，分别注入两个环境各自的代理分组；其余四份各管一边。
- ini 中的公共规则（ChinaDomain、GFWList、BanAD 等）全部指向**上游** `ACL4SSR/ACL4SSR`，只有这 4 份自定义 list 指向 fork。所以 fork 自动生成的 `ProxyGFWlist`/`mrs` 对这两条链路无影响（除非别处直接引用）。

## 文件角色

| 文件 | 角色 | 规模（2026-12） |
|---|---|---|
| `Clash/HomeOfficeProxy.list` | 家/办公共用的代理规则（AI 工具、VPN 订阅站） | 9 条 |
| `Clash/SelfProxy.list` | 家用「个人代理」规则 | 16 条 |
| `Clash/SelfDirect.list` | 家用「个人直连」规则 | 1 条有效（betvictor） |
| `Clash/WorkProxy.list` | 办公「工作代理」规则（仅金融段，国内大站改用上游 ChinaDomain） | 8 条 |
| `Clash/WorkDirect.list` | 办公「工作直连」规则 | 12 条 |
| `Clash/config/Fork_ACL4SSR_Online_Full_Netflix.ini` | 家用配方（规则集顺序 + 分组定义） | 97 行 |
| `Clash/config/ACL4SSR_Office.ini` | 办公配方（独立一套） | 75 行 |

## 家 vs 办公：核心差异

办公环境本身能直连 Google/YouTube，所以那套配置对境外服务更倾向于直连；家里则默认走代理。

| | 家用（Fork ini） | 办公（Office ini） |
|---|---|---|
| Google / YouTube | 默认**走代理**（📹 油管视频默认「🚀 节点选择」） | 默认**DIRECT**（📹 油管视频、📢 谷歌、📢 谷歌🇨🇳 组首选 DIRECT） |
| 国内域名 | 交给后面的 `ChinaDomain` 直连 | `ChinaDomain` 在 Office ini 里指向 `🦜 工作代理`（公司出口在海外，绕节点反而更快） |
| 中国 IP 兜底 | `ChinaIp` 仍注释；`GEOIP,CN` 在 `FINAL` 前启用为直连兜底（2026-12-23 重新开启，用于吸收 NAS 上 qBittorrent 的 BT 对端流量） | `GEOIP,CN` 启用作为直连兜底 |
| GoogleCN | 并入「🎯 全球直连」 | 单独成组「📢 谷歌🇨🇳」 |
| 奈飞 | 无「奈飞节点」组（2024-10 删除），统一进「🎥 奈飞视频」 | 无奈飞规则 |
| 公司内网 | 无 | naver / LINE（`line.me`、`linecorp.com`、`line-apps.com`、`line-scdn.net`）/ LINE WORKS（`worksmobile.com`、`worksmobile.net`、`worksapis.com`、`works.do`）/ nfra.io 在 `WorkDirect` 直连 |
| PT 默认 | 「DIRECT」（2026-12-23 改回：PT tracker 直连，避免站点看到机场共享 IP） | 「🚀 节点选择」 |

## 匹配顺序

Clash 从上往下匹配，**首条命中即生效**。两份 ini 的自有 list 顺序是反的：

- **家**：`HomeOfficeProxy`、`SelfProxy`（代理）都在 `SelfDirect`（直连）之前 → 同一域名两边都写时**代理赢**。要让某站走直连，必须先把该条目从代理 list 里删掉。
- **办公**：`WorkDirect`（直连）排在所有 `🦜 工作代理` 规则集之前 → **直连赢**。所以 `music.163.com`/`music.126.net` 即使被 `ChinaDomain` 判为代理，仍走直连。

`ChinaDomain` 在 Office ini 里排第 29 行，`ChinaMedia`、`Bilibili`、`NetEaseMusic` 等排在它前面，会先截走部分国内站：`youku.com` → 🌏 国内媒体、`163yun.com` → 🎶 网易音乐、`smtcdns.net` → 📺 哔哩哔哩、`tmall.hk` → 🚀 节点选择。要强制代理这些，需单独写进 `WorkProxy`。

分组默认值：🐒 个人代理 / 🦜 工作代理 / 🧲 PT 默认「🚀 节点选择」；🦖 个人直连 / 🐈 工作直连 默认 DIRECT。

## 提交作者线索

查看历史时可按账号区分意图：

- `tang.siliang <ttquickly@gmail.com>`：个人，家用配置、Self*、Fork ini
- `tang-siliang <tang.siliang@navercorp.com>` / `sterling-tang`：公司，Work*、Office ini
- `ttqri`：早期修改 + 每日 `[AutoUpdate]` 机器人提交
