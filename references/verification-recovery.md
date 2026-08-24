# 验证与回滚

## 服务和端口

```bash
systemctl is-active x-ui nginx sing-box fail2ban
ss -lntup | grep -E ':(22|80|443|8080|2096|8443)\b'
ufw status verbose
```

预期：

```text
TCP/443：Trojan
TCP/8080：仅本机 Nginx 回落
TCP/2096：3x-ui 订阅
TCP/8443：AnyTLS
UDP/443：无监听
```

## TLS

```bash
openssl s_client \
  -connect <服务器公网IPv4>:443 \
  -verify_ip <服务器公网IPv4> \
  -verify_return_error \
  -CApath /etc/ssl/certs </dev/null

openssl s_client \
  -connect <服务器公网IPv4>:8443 \
  -verify_ip <服务器公网IPv4> \
  -verify_return_error \
  -CApath /etc/ssl/certs </dev/null
```

必须出现：

```text
Verify return code: 0 (ok)
```

## 订阅

```bash
curl -fsS -o /dev/null \
  -w '%{http_code} %{content_type}\n' \
  'https://<服务器公网IPv4>:2096/clash/<Sub-ID>'
```

预期为 HTTP 200 和 YAML Content-Type。读取响应头并确认 `Profile-Title` 解码后为预期标题。

解析 YAML 后检查：

```text
节点：trojan、anytls
策略组：节点选择、自动选择、AI服务、国外媒体、即时通讯、开发服务、微软服务、苹果服务、游戏平台、漏网之鱼
规则末尾：MATCH,漏网之鱼
缺失引用：0
```

## Mihomo 配置检查

使用官方发布的 Mihomo，并校验下载资产 SHA-256：

```bash
mihomo -t -f config.yaml
```

成功标志：

```text
configuration file ... test is successful
```

## 真实代理请求

分别固定选择 Trojan 和 AnyTLS，通过本地 Mixed/SOCKS 入站执行：

```bash
curl --socks5-hostname 127.0.0.1:<本地端口> \
  -fsS --max-time 20 https://api.ipify.org
```

仅检查端口或 TLS 握手不算端到端完成。应确认：

- 请求成功返回。
- 出口地址与服务器一致。
- 服务端日志出现已认证用户到目标站点的连接。

## 分流验证

通过 Mihomo API、客户端连接面板或日志确认：

```text
国内站点 → DIRECT
OpenAI/Gemini → AI服务
YouTube/Netflix/Spotify → 国外媒体
Microsoft → 微软服务
普通 Google → 漏网之鱼
未分类国外站点 → 漏网之鱼
```

策略组选择不会全局接管其他组。

## 常见故障

### Clash 路径返回 404

`/sub/<Sub-ID>` 正常而 `/clash/<Sub-ID>` 为 404：检查 `subClashEnable`，保存后重启 `x-ui`。

### 订阅仍是旧标题或旧规则

3x-ui 订阅服务仍在使用启动缓存：

```bash
systemctl restart x-ui
```

### sing-box 不断重启

日志包含：

```text
subscribe route updates: address family not supported by protocol
```

在 systemd 中加入：

```ini
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX AF_NETLINK
```

### 策略组引用不存在

节点名称大小写不一致。固定使用小写 `trojan` 和 `anytls`，并重新运行 Mihomo 检查。

## 回滚

恢复 3x-ui 数据库：

```bash
systemctl stop x-ui
cp -a /root/x-ui-backup/<备份文件>.db /etc/x-ui/x-ui.db
systemctl start x-ui
```

停用 AnyTLS但保留文件：

```bash
systemctl disable --now sing-box.service
ufw delete allow 8443/tcp
```

停用 Trojan 时优先在面板禁用对应入站，不直接删除数据库记录。

删除防火墙规则前先用 `ss` 确认端口没有被其他服务使用。不要删除 SSH 放行规则，除非已经建立其他可靠管理通道。

## 敏感信息扫描

交付前扫描技能包和新文档，确认没有：

```text
真实服务器 IP
SSH 密码
面板用户名和密码
面板随机路径
Trojan/AnyTLS 密码
Sub-ID
API Token
证书私钥内容
```

