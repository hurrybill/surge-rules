# Surge 通用分流规则

在 Surge 的 `[Rule]` 段引用这些规则集。将示例中的策略名替换为配置里已有的策略名，并把规则放在 `FINAL` 之前。

| 规则集 | 匹配内容 | 示例策略 |
| --- | --- | --- |
| [Tailscale.list](./Tailscale.list) | Tailscale 的服务域名与 MagicDNS 后缀 | `DIRECT` |
| [Direct.list](./Direct.list) | 直连服务域名 | `DIRECT` |
| [Auto.list](./Auto.list) | 使用自动选择策略组的域名 | `自动选择` |
| [Docker.list](./Docker.list) | Docker 索引、认证与 Hub 的三个精确域名 | `节点选择` |

```ini
RULE-SET,https://raw.githubusercontent.com/hurrybill/surge-rules/main/Tailscale.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/hurrybill/surge-rules/main/Direct.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/hurrybill/surge-rules/main/Auto.list,自动选择
RULE-SET,https://raw.githubusercontent.com/hurrybill/surge-rules/main/Docker.list,节点选择,extended-matching
```
