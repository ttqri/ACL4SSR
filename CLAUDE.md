# ACL4SSR fork — 维护规范

仓库是什么、两份配置怎么分流、家/办公为何不同，见 `spec.md`。本文件只写改动时必须遵守的规矩。

## 1. 可改与不可改

可改（fork 独有，需人维护）：

- `Clash/HomeOfficeProxy.list` —— 家/办公共用（AI 工具、VPN 订阅站）
- `Clash/SelfProxy.list`、`Clash/SelfDirect.list` —— 家用
- `Clash/WorkProxy.list`、`Clash/WorkDirect.list` —— 办公
- `Clash/config/Fork_ACL4SSR_Online_Full_Netflix.ini`、`Clash/config/ACL4SSR_Office.ini`

不要手改（上游或脚本生成，会被重新生成覆盖）：`Acl/fullgfwlist.acl`、`Clash/Providers/ProxyGFWlist.yaml`、`Clash/Ruleset/ProxyGFWlist.list`、`Clash/Providers/UnBan.yaml`、`Clash/Ruleset/UnBan.list`、`Clash/mrs/*.mrs`。

## 2. 改规则

1. 在 list 对应分类注释下追加：`DOMAIN-SUFFIX`（含子域）/ `DOMAIN`（精确）/ `DOMAIN-KEYWORD`（子串，不支持正则）/ `IP-CIDR,...,no-resolve`。
2. 改之前确认目标域名没被另一份 list 抢先命中——两份 ini 的代理/直连先后顺序相反，见 `spec.md`「匹配顺序」。
3. ini 中 `ruleset=` 的组名必须与 `custom_proxy_group=` 逐字一致，否则规则静默失效。
4. 改完 push 到 `ttqri/master`，再在 OpenClash 里刷新对应订阅才生效。当前转换由 NAS 上的自建 subconverter 完成（无缓存），刷新即拿到最新规则；部署细节见 homelab 仓库 `network/代理与DNS.md`。

## 3. 同步上游

```bash
git fetch origin upstream
git merge --ff-only origin/master          # 先同步 fork 自身（含自动更新提交）
git merge upstream/master                  # 冲突通常只在生成物上
python3 scripts/gfwlist_parser.py          # 重新抓取 GFWList，生成 acl/yaml/list + 临时拆分文件
# 用 mihomo 全量重建 mrs（见 .github/workflows/update.yml 中 "Convert to mrs format" 步骤）
rm -f Clash/Providers/*_domain.yaml ...    # 清理临时文件（与 workflow 一致）
git add -A && git commit && git push origin master
```

- 冲突文件一般只有：`Acl/fullgfwlist.acl`、`Clash/Providers/ProxyGFWlist.yaml`、`Clash/Ruleset/ProxyGFWlist.list`、`Clash/mrs/ProxyGFWlist_domain.mrs`，重新生成后 `git add` 即可。
- 上游解析脚本的 MRS 输入格式为 `+.domain`（中间文件），最终 yaml/list 仍是 `DOMAIN-SUFFIX,domain`。
- 上游测试：`cd scripts/tests && python3 -m unittest -v test_mrs_domain_patterns`。

## 4. 上游模板漂移检查

Fork ini 拷自上游同名模板，上游改动不会自动流入：

```bash
diff <(git show upstream/master:Clash/config/ACL4SSR_Online_Full_Netflix.ini) \
     Clash/config/Fork_ACL4SSR_Online_Full_Netflix.ini
# Office ini 最接近上游 ACL4SSR_Online_Full.ini
```

截至 2026-12，Fork ini 与上游模板相差 14 行（自有 list、PT、ChinaIpV6、禁 GEOIP CN、去奈飞节点、日本节点正则）。

## 5. 待办

1. `SelfDirect.list` 中 `mypikpak.com` 已注释、仅剩 1 条有效规则，可清理。
2. 两份 ini 的公共规则指向上游而非 fork，fork 自动生成的 GFWList/mrs 对这两条链路无影响。
