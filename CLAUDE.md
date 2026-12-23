# ACL4SSR fork — 自维护规则说明

本仓库是 `ACL4SSR/ACL4SSR` 的 fork（`ttqri/ACL4SSR`）。上游内容由 GitHub Actions（`.github/workflows/update.yml`）每天 06:00 UTC 自动更新并 push；**下列自定义文件是 fork 独有、需要人主动维护的部分**。改动这些文件后必须 push 到 `ttqri/master`，因为订阅链路通过 GitHub raw 拉取。

## 1. 需要主动维护的文件

| 文件 | 角色 | 被谁引用 | 规模（2026-12） |
|---|---|---|---|
| `Clash/SelfProxy.list` | 家用「个人代理」规则 | `Fork_ACL4SSR_Online_Full_Netflix.ini` → 🐒 个人代理 | 28 条 |
| `Clash/SelfDirect.list` | 家用「个人直连」规则 | 同上 → 🦖 个人直连 | 1 条有效（betvictor） |
| `Clash/WorkProxy.list` | 办公「工作代理」规则 | `ACL4SSR_Office.ini` → 🦜 工作代理 | 101 条 |
| `Clash/WorkDirect.list` | 办公「工作直连」规则 | 同上 → 🐈 工作直连 | 14 条（内网/LINE/网易云/Zoom） |
| `Clash/config/Fork_ACL4SSR_Online_Full_Netflix.ini` | 家用配方（规则集顺序 + 分组定义） | subconverter 的 `config=` | 96 行 |
| `Clash/config/ACL4SSR_Office.ini` | 办公配方（独立一套） | subconverter 的 `config=` | 74 行 |

**不要手改**（上游/脚本生成物）：`Acl/fullgfwlist.acl`、`Clash/Providers/ProxyGFWlist.yaml`、`Clash/Ruleset/ProxyGFWlist.list`、`Clash/Providers/UnBan.yaml`、`Clash/Ruleset/UnBan.list`、`Clash/mrs/*.mrs`。它们由下游第 4 节的流程重新生成。

## 2. 两条独立链路

```
家：机场订阅 ──┐
               ├─ subconverter（v1.mk）─ 拉 Fork_...Netflix.ini ─ 拉 SelfProxy/SelfDirect.list ─► Clash 配置 ─► OpenClash
办公：机场订阅 ─┘
                                  └─ 拉 ACL4SSR_Office.ini ─ 拉 WorkProxy/WorkDirect.list ─► 另一份配置
```

- ini 是「配方」，list 是「原料」：subconverter 先按订阅 URL 的 `config=` 拉 ini，再按 ini 里 `ruleset=` 写死的 raw URL 拉规则，
  拼成最终配置交给 OpenClash。
- 家用与办公互不引用；四份 list 也不共享，AI/VPN 等条目两边各维护一份。
- ini 中除了 4 个自定义 list（写的是 `ttqri/ACL4SSR`）外，公共规则全部指向上游 `ACL4SSR/ACL4SSR`。
  因此 fork 自动生成的 `ProxyGFWlist`/`mrs` 不会被这两份 ini 使用（除非别处另有直接引用）。

## 3. 两份配置的差异与匹配顺序（最重要的坑）

| | 家用（Fork ini） | 办公（Office ini） |
|---|---|---|
| 自有 list 位置 | 第 1–2 行 | 第 1–2 行 |
| Google / YouTube | 默认**走代理**（📹 油管视频默认「🚀 节点选择」） | 默认**DIRECT**（📹 油管视频、📢 谷歌、📢 谷歌🇨🇳 组首选 DIRECT）——公司网络本身能打开 |
| 国内域名 | 交给后面的 `ChinaDomain` 直连 | 腾讯/阿里/网易/新浪/微博/百度/知乎/小红书等在 `WorkProxy` 里**强制代理** |
| 中国 IP 兜底 | `ChinaIp` 与 `GEOIP,CN` 均被注释（2024-12-28 主动关闭）；只留 `ChinaIpV6`/`ChinaDomain`/`ChinaCompanyIp`/`Download` | `GEOIP,CN` 启用作为直连兜底 |
| GoogleCN | 并入「🎯 全球直连」 | 单独成组「📢 谷歌🇨🇳」 |
| 奈飞 | 无「奈飞节点」组（2024-10 删除），统一进「🎥 奈飞视频」 | 无奈飞规则 |
| PT 默认 | 「🚀 节点选择」（2025-10 从直连改回） | 「🚀 节点选择」 |

**顺序不对称**（Clash 从上往下首条命中即生效）：

- 家：`SelfProxy`（代理）在 `SelfDirect`（直连）之前 → 同一域名两边都写时**代理赢**。要让家走直连，必须先从 `SelfProxy` 删掉该条目。
- 办公：`WorkDirect`（直连）在 `WorkProxy`（代理）之前 → **直连赢**。因此 `WorkDirect` 里的 `music.163.com`/`music.126.net` 能盖过 `WorkProxy` 里整段的网易代理规则；`WorkDirect` 还包含公司内网（naver/works/nfra.io）与 LINE 全套域名（`line.me`/`linecorp.com`/`line-apps.com`/`line-scdn.net`）。

分组默认值：🐒/🦜/🧲 默认「🚀 节点选择」；🦖/🐈 默认 DIRECT。

## 4. 维护与上游同步流程

### 加规则
1. 在对应 list 的分类注释下追加：`DOMAIN-SUFFIX`（含子域）/ `DOMAIN`（精确）/ `DOMAIN-KEYWORD`（子串，**不支持正则**，`\b`、`|` 等会被当字面量）/ `IP-CIDR,...,no-resolve`。想限定「整词匹配」只能拆成若干条 `DOMAIN-SUFFIX`（2025-03 的 `\bline\b` 就是这么失效的，2026-12 已修）。
2. push 到 `ttqri/master`；如 subconverter 开了缓存，需在 OpenClash 里刷新订阅。
3. 改 ini 同理。`ruleset=` 的组名必须与 `custom_proxy_group=` 逐字一致，否则规则会失效或报错。

### 同步上游
```bash
git fetch origin upstream
git merge --ff-only origin/master          # 先同步 fork 自身（含自动更新提交）
git merge upstream/master                  # 冲突通常只在 4 个生成物上
python3 scripts/gfwlist_parser.py          # 重新抓取 GFWList，生成 acl/yaml/list + 临时拆分文件
# 用 mihomo 全量重建 mrs（见 .github/workflows/update.yml 中 "Convert to mrs format" 步骤）
rm -f Clash/Providers/*_domain.yaml ...    # 清理临时文件（与 workflow 一致）
git add -A && git commit && git push origin master
```
- 冲突文件一般只有：`Acl/fullgfwlist.acl`、`Clash/Providers/ProxyGFWlist.yaml`、`Clash/Ruleset/ProxyGFWlist.list`、`Clash/mrs/ProxyGFWlist_domain.mrs`，重新生成后 `git add` 即可。
- 上游解析脚本的 MRS 输入格式为 `+.domain`（中间文件），最终 yaml/list 仍是 `DOMAIN-SUFFIX,domain`。
- 上游测试：`cd scripts/tests && python3 -m unittest -v test_mrs_domain_patterns`。

### 上游模板漂移检查
Fork ini 拷自上游同名模板，上游改动不会自动流入：
```bash
diff <(git show upstream/master:Clash/config/ACL4SSR_Online_Full_Netflix.ini) \
     Clash/config/Fork_ACL4SSR_Online_Full_Netflix.ini
# Office ini 最接近上游 ACL4SSR_Online_Full.ini
```
截至 2026-11-28，Fork ini 与上游模板只差 14 行（自有 list、PT、ChinaIpV6、禁 GEOIP CN、去奈飞节点、日本节点正则）。

## 5. 已知问题 / 待办

1. AI/VPN 条目（`monica.so`、`ttsreader.com`、`gpt.ge`、`tabbit`、`immersivetranslate`、`socloud`、`ikuuu`、`43.132.225.172`）在 Self/Work 两个 proxy list 各有一份，容易改一漏一；可抽 `CommonProxy.list` 供两个 ini 共用。
2. `SelfDirect.list` 中 `mypikpak.com` 已注释、仅剩 1 条有效规则，可清理。
3. 两份 ini 的公共规则指向上游而非 fork，fork 自动生成的 GFWList/mrs 当前对这两条链路无影响。

## 6. 提交作者线索

查看历史时可按账号区分意图：
- `tang.siliang <ttquickly@gmail.com>`：个人，家用配置、Self*、Fork ini
- `tang-siliang <tang.siliang@navercorp.com>` / `sterling-tang`：公司，Work*、Office ini
- `ttqri`：早期修改 + 每日 `[AutoUpdate]` 机器人提交
