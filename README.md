# surge_rule_set

| 文件 | 用途 |
| --- | --- |
| `direct` | 自定义直连域名。部分配置也用它为这些域名选择阿里 DoH。 |
| `proxy` | 自定义代理域名。 |
| `rules/ffsb/proxy.list` | FFSB 指定端点的 TCP 443 流量。 |
| `rules/ffsb/direct.list` | FFSB 服务器地址及 macOS 隧道进程的直连规则。 |

## FFSB

在 Surge 的 `[Rule]` 中按下面的顺序引用。对于同时匹配的端点，TCP 443 代理规则优先于 IP 直连规则。

```ini
RULE-SET,https://raw.githubusercontent.com/Z761293629/surge_rule_set/main/rules/ffsb/proxy.list,Proxy,update-interval=86400
RULE-SET,https://raw.githubusercontent.com/Z761293629/surge_rule_set/main/rules/ffsb/direct.list,DIRECT,update-interval=86400
```

端点变更时，同时核对两份列表和本机配置 `[General]` 中的 `always-real-ip`、`tun-excluded-routes`。后两项也服务于其他流量，由本机配置维护。

发布前用 `surge-cli --check` 校验配置副本。更新后用 `surge-cli rule explain` 分别验证指定端点的 TCP 443、同一 IP 的其他端口和 `ffsb-service` 进程。需要回滚时，撤销规则提交后重新加载外部资源。
