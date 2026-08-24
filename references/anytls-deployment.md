# AnyTLS 部署

## 架构约束

FLClash/Mihomo 支持 AnyTLS 客户端，但 Xray-core 不支持 AnyTLS 入站。不要向 3x-ui/Xray 写入 AnyTLS 入站 JSON；使用独立 sing-box 服务。

```text
服务端：sing-box
端口：TCP/8443
认证：32 位以上随机密码
TLS：受信任 IP SAN 证书
运行用户：sing-box
```

## 安装官方 sing-box

本技能验证版本：

```bash
VERSION='1.13.19'
ASSET="sing-box-${VERSION}-linux-amd64.tar.gz"
URL="https://github.com/SagerNet/sing-box/releases/download/v${VERSION}/${ASSET}"
EXPECTED_SHA256='ef88a9e577d474210867bd708933d042e9b70106529df2656182c9db90106aa1'
TMP_DIR="$(mktemp -d /tmp/sing-box-install.XXXXXX)"

curl -fsSL -o "$TMP_DIR/$ASSET" "$URL"
echo "$EXPECTED_SHA256  $TMP_DIR/$ASSET" | sha256sum -c -
tar -xzf "$TMP_DIR/$ASSET" -C "$TMP_DIR"
install -m 0755 \
  "$TMP_DIR/sing-box-${VERSION}-linux-amd64/sing-box" \
  /usr/local/bin/sing-box
rm -rf -- "$TMP_DIR"
```

新部署应先从官方 release API 核对版本和 SHA-256。

## 创建用户与目录

```bash
id -u sing-box >/dev/null 2>&1 || useradd --system \
  --home-dir /var/lib/sing-box \
  --create-home \
  --shell /usr/sbin/nologin sing-box

install -d -m 0750 -o root -g sing-box /etc/sing-box /etc/sing-box/cert
install -d -m 0750 -o sing-box -g sing-box /var/lib/sing-box
install -d -m 0755 /usr/local/libexec
```

复制证书：

```bash
install -m 0644 -o root -g sing-box \
  /root/cert/ip/fullchain.pem /etc/sing-box/cert/fullchain.pem
install -m 0640 -o root -g sing-box \
  /root/cert/ip/privkey.pem /etc/sing-box/cert/privkey.pem
```

## 服务端配置

创建 `/etc/sing-box/config.json`：

```json
{
  "log": { "level": "info", "timestamp": true },
  "inbounds": [
    {
      "type": "anytls",
      "tag": "anytls-in",
      "listen": "0.0.0.0",
      "listen_port": 8443,
      "users": [
        {
          "name": "admin",
          "password": "<AnyTLS随机密码>"
        }
      ],
      "tls": {
        "enabled": true,
        "server_name": "<服务器公网IPv4>",
        "min_version": "1.2",
        "max_version": "1.3",
        "alpn": ["h2", "http/1.1"],
        "certificate_path": "/etc/sing-box/cert/fullchain.pem",
        "key_path": "/etc/sing-box/cert/privkey.pem"
      }
    }
  ],
  "outbounds": [
    { "type": "direct", "tag": "direct" }
  ],
  "route": { "final": "direct" }
}
```

```bash
chown root:sing-box /etc/sing-box/config.json
chmod 0640 /etc/sing-box/config.json
sing-box check -c /etc/sing-box/config.json
```

## systemd 服务

创建 `/etc/systemd/system/sing-box.service`：

```ini
[Unit]
Description=AnyTLS Server (sing-box)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=sing-box
Group=sing-box
ExecStart=/usr/local/bin/sing-box run -c /etc/sing-box/config.json
Restart=on-failure
RestartSec=5s
LimitNOFILE=1048576
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/sing-box
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
LockPersonality=true
RestrictSUIDSGID=true
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX AF_NETLINK

[Install]
WantedBy=multi-user.target
```

`AF_NETLINK` 是必需项。

```bash
systemctl daemon-reload
systemctl enable --now sing-box.service
ufw allow 8443/tcp comment 'AnyTLS'
systemctl is-active sing-box.service
ss -lntp 'sport = :8443'
```

AnyTLS 使用 TCP；UDP 由 UDP-over-TCP 承载，不开放 UDP/8443。

## 证书同步

创建 `/usr/local/libexec/sing-box-sync-cert.sh`：

```sh
#!/bin/sh
set -eu
dst=/etc/sing-box/cert
changed=0

if ! cmp -s /root/cert/ip/fullchain.pem "$dst/fullchain.pem"; then
  install -m 0644 -o root -g sing-box \
    /root/cert/ip/fullchain.pem "$dst/fullchain.pem"
  changed=1
fi

if ! cmp -s /root/cert/ip/privkey.pem "$dst/privkey.pem"; then
  install -m 0640 -o root -g sing-box \
    /root/cert/ip/privkey.pem "$dst/privkey.pem"
  changed=1
fi

if [ "$changed" -eq 1 ] && systemctl is-active --quiet sing-box.service; then
  systemctl try-restart sing-box.service
fi
```

创建 oneshot 服务和 12 小时定时器，使 IP 短期证书续期后自动复制并重启 sing-box。定时器关键字段：

```ini
[Timer]
OnBootSec=5min
OnUnitActiveSec=12h
RandomizedDelaySec=30min
Persistent=true
```

## Mihomo 节点字段

```yaml
- name: anytls
  type: anytls
  server: <服务器公网IPv4>
  port: 8443
  password: <AnyTLS随机密码>
  client-fingerprint: chrome
  udp: true
  sni: <服务器公网IPv4>
  alpn: [h2, http/1.1]
  skip-cert-verify: false
  idle-session-check-interval: 30
  idle-session-timeout: 30
  min-idle-session: 0
```

## 真实连接验证

不要只检查端口。使用 sing-box 或 Mihomo 客户端建立本地 SOCKS/Mixed 入站，再执行：

```bash
curl --socks5-hostname 127.0.0.1:<本地端口> \
  -fsS --max-time 20 https://api.ipify.org
```

返回值应为服务器出口地址，服务端日志应出现已认证用户的目标连接。

