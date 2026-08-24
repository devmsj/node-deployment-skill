---
name: node-deployment-skill
description: 在无域名 Ubuntu 服务器上部署并验证 Trojan、AnyTLS、3x-ui Clash/Mihomo 订阅和国内外分流。用于从干净服务器复现本技能包记录的节点架构；不用于未经授权的服务器或第三方账户。
---

# 节点部署技能

## 用途

本技能包是阅读型操作手册，不要求安装或注册。执行者应先阅读本文件，再按任务读取对应参考文件。

最终架构：

```text
Ubuntu 22.04
├─ 3x-ui + Xray-core
│  ├─ Trojan TCP/443 + TLS
│  ├─ HTTPS 回落到 Nginx 127.0.0.1:8080
│  └─ Clash/Mihomo 订阅 TCP/2096
├─ sing-box
│  └─ AnyTLS TCP/8443 + TLS
└─ Mihomo 分流
   ├─ 私网、中国域名、中国 IP：DIRECT
   ├─ 特定国外服务：独立策略组
   └─ 其余流量：AnyTLS/Trojan
```

最终状态不包含 Hysteria2，UDP/443 应保持关闭，除非用户另行明确要求。

## 阅读路由

- 部署 3x-ui、IP 证书、Trojan 和回落站点：读取 [references/trojan-deployment.md](references/trojan-deployment.md)。
- 部署独立 AnyTLS 服务端：读取 [references/anytls-deployment.md](references/anytls-deployment.md)。
- 生成可供 FLClash/Mihomo 导入的订阅和分流：读取 [references/mihomo-routing.md](references/mihomo-routing.md)。
- 使用 3x-ui API 自动化设置：读取 [references/panel-api.md](references/panel-api.md)。
- 完成验收、备份或回滚：读取 [references/verification-recovery.md](references/verification-recovery.md)。

不要一次加载全部参考文件；只读取当前步骤所需文件。

## 执行顺序

1. 只读审计系统、端口、证书、现有服务和防火墙。
2. 明确服务器地址、SSH 凭据、面板凭据、端口及证书来源。
3. 部署 Trojan，并完成 TCP/443、TLS 和回落验证。
4. 开启 3x-ui Clash 订阅，确认 `/clash/<Sub-ID>` 返回 YAML。
5. 部署 AnyTLS，并完成真实隧道请求。
6. 把 Trojan 和 AnyTLS 合并到 Mihomo 配置，应用国内直连规则。
7. 使用官方 Mihomo 内核执行配置检查。
8. 记录脱敏结果，不记录任何密码、Sub-ID、API Token 或真实私钥。

## 不可破坏的约束

- 只操作用户明确授权的服务器。
- 写入配置前备份 `/etc/x-ui/x-ui.db`。
- 不覆盖用户已有入站、规则或外部链接；先读取、合并，再写回。
- 不在终端输出、文档或日志中打印 SSH 密码、面板密码、代理密码、Sub-ID、API Token。
- TLS 证书必须验证公网 IP SAN；客户端保持 `skip-cert-verify: false`。
- AnyTLS 不能作为 Xray/3x-ui 入站创建。它由独立 sing-box 服务提供。
- 3x-ui 的 Mihomo 全局配置一旦写入顶层 `proxies`，会覆盖自动生成的代理列表，必须同时保留所有需要的节点。
- 3x-ui 订阅设置修改后需要重启 `x-ui`，否则订阅可能继续使用旧缓存。
- sing-box 的 systemd 沙箱必须允许 `AF_NETLINK`，否则启动会报 `subscribe route updates: address family not supported by protocol`。
- 开启 UFW 前先确认 SSH 端口已放行。
- 删除端口规则或服务前先确认该端口没有被其他服务使用。

## 版本与时效

本技能包实际验证过：

```text
Ubuntu 22.04 x86_64
3x-ui 3.6.0
Xray-core 26.7.28
sing-box 1.13.19
Mihomo 1.19.30
```

执行新部署时，应从官方发布页核对最新稳定版、资产名称和 SHA-256。版本变化可能改变 API 字段或配置格式；如采用新版本，先在临时目录验证，再替换生产服务。

## 完成标准

只有同时满足以下条件才算完成：

- `x-ui`、Nginx、sing-box 均为 `active`。
- TCP/443、TCP/2096、TCP/8443 正常监听。
- UDP/443 未监听。
- Trojan 和 AnyTLS 均完成真实代理请求。
- 最终订阅包含且只引用存在的节点和策略组。
- Mihomo 返回 `configuration file ... test is successful`。
- 国内域名和中国 IP 命中 DIRECT，未分类国外流量命中“漏网之鱼”。
- 文档和输出通过敏感信息扫描。

