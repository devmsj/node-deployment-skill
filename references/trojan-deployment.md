# Trojan 部署

## 前提

```text
系统：Ubuntu 22.04 x86_64
域名：无
证书：包含服务器公网 IPv4 SAN 的受信任短期证书
Trojan：TCP/443
订阅：TCP/2096
```

使用占位符，不把真实凭据写入文件：

```bash
SERVER_IP='<服务器公网IPv4>'
PANEL_USER='<面板用户名>'
PANEL_PASSWORD='<面板强密码>'
PANEL_PATH='<10位以上随机路径>'
PANEL_PORT='<随机高位端口>'
TROJAN_PASSWORD='<独立随机密码>'
```

## 安装前审计

```bash
cat /etc/os-release
uname -m
ss -lntup
df -h /
free -h
ufw status verbose || true
```

确认 TCP/80 和 TCP/443 未被占用。若已有服务，先确定用途，不要直接停止或覆盖。

## 安装 3x-ui 和 IP 证书

```bash
curl -fsSL \
  https://raw.githubusercontent.com/MHSanaei/3x-ui/master/install.sh \
  -o /root/install-3x-ui.sh
chmod 700 /root/install-3x-ui.sh

XUI_NONINTERACTIVE=1 \
XUI_USERNAME="$PANEL_USER" \
XUI_PASSWORD="$PANEL_PASSWORD" \
XUI_WEB_BASE_PATH="$PANEL_PATH" \
XUI_PANEL_PORT="$PANEL_PORT" \
XUI_DB_TYPE=sqlite \
XUI_SSL_MODE=ip \
XUI_SERVER_IP="$SERVER_IP" \
XUI_ACME_HTTP_PORT=80 \
bash /root/install-3x-ui.sh
```

确认服务与证书：

```bash
systemctl is-active x-ui
openssl x509 -in /root/cert/ip/fullchain.pem \
  -noout -issuer -dates -ext subjectAltName
```

SAN 必须包含：

```text
IP Address:<服务器公网IPv4>
```

短期 IP 证书需要自动续期。检查 acme.sh 计划任务：

```bash
crontab -l | grep acme.sh
~/.acme.sh/acme.sh --list
```

## 配置 HTTPS 回落

```bash
apt-get update
apt-get install -y nginx
install -d -m 0755 /var/www/trojan-decoy
```

在 `/var/www/trojan-decoy/index.html` 放置普通静态页面。

创建 `/etc/nginx/sites-available/trojan-decoy`：

```nginx
server {
    listen 127.0.0.1:8080 default_server;
    server_name _;
    root /var/www/trojan-decoy;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

```bash
rm -f /etc/nginx/sites-enabled/default
ln -s /etc/nginx/sites-available/trojan-decoy \
  /etc/nginx/sites-enabled/trojan-decoy
nginx -t
systemctl enable --now nginx
```

## 创建 Trojan 入站

在 3x-ui 创建：

```text
备注：Trojan-IP-TLS-443
协议：Trojan
监听：留空
端口：443
客户端标识：admin
客户端密码：<Trojan随机密码>
传输：TCP
TCP Header：none
TLS：开启
SNI：<服务器公网IPv4>
最低 TLS：1.2
最高 TLS：1.3
ALPN：http/1.1
证书：/root/cert/ip/fullchain.pem
私钥：/root/cert/ip/privkey.pem
Fallback：127.0.0.1:8080
Fallback xver：0
```

每个订阅用户应有独立随机 Sub-ID。

## 开启 Clash/Mihomo 订阅

在 `设置 → 订阅` 中配置：

```text
启用订阅：是
订阅端口：2096
订阅路径：/sub/
订阅 URI：https://<服务器公网IPv4>:2096/sub/
启用 Clash/Mihomo：是
Clash 路径：/clash/
Clash URI：https://<服务器公网IPv4>:2096/clash/
证书：/root/cert/ip/fullchain.pem
私钥：/root/cert/ip/privkey.pem
```

保存后执行：

```bash
systemctl restart x-ui
```

FLClash/Mihomo 导入地址：

```text
https://<服务器公网IPv4>:2096/clash/<客户端Sub-ID>
```

`/sub/` 是通用 Base64 链接列表，Mihomo 应使用 `/clash/`。

## 防火墙

```bash
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 2096/tcp
ufw allow "$PANEL_PORT/tcp"
ufw logging low
ufw --force enable
ufw status verbose
```

## 初步验证

```bash
systemctl is-active x-ui nginx
ss -lntp | grep -E ':(443|8080|2096)\b'

openssl s_client \
  -connect "$SERVER_IP:443" \
  -verify_ip "$SERVER_IP" \
  -verify_return_error \
  -CApath /etc/ssl/certs </dev/null

curl --fail "https://$SERVER_IP/"
```

节点必须保持：

```yaml
type: trojan
server: <服务器公网IPv4>
port: 443
sni: <服务器公网IPv4>
network: tcp
udp: true
skip-cert-verify: false
alpn: [http/1.1]
```

