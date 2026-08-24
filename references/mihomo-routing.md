# Mihomo 订阅与分流

## 机制

Mihomo 使用从上到下、首次匹配即停止的规则：

```text
私网 → DIRECT
OpenAI/Gemini → AI服务
YouTube/Netflix/Spotify → 国外媒体
Telegram → 即时通讯
GitHub → 开发服务
Microsoft → 微软服务
Apple → 苹果服务
Steam → 游戏平台
中国域名/IP → DIRECT
其他 → 漏网之鱼 → 节点选择
```

策略组只影响命中该组的流量。“微软服务”选择 DIRECT 不会控制 Google；普通 Google 流量未命中特定规则时进入“漏网之鱼”。

## 3x-ui 订阅设置

```text
订阅标题：trojan
备注模板：trojan
更新间隔：12 小时
启用 Clash/Mihomo：开启
启用 Clash/Mihomo 路由：开启
```

备注模板直接填写小写 `trojan`。`{{PROTOCOL}}` 可能生成大写 `TROJAN`，造成策略组引用不一致。

保存设置后重启 `x-ui`。

## 完整模板

以下模板同时包含 Trojan 和 AnyTLS。替换所有占位符后写入 3x-ui 的 Clash/Mihomo 路由框。

```yaml
mixed-port: 7890
allow-lan: false
mode: rule
log-level: info
ipv6: false
unified-delay: true
tcp-concurrent: true

profile:
  store-selected: true
  store-fake-ip: true

dns:
  enable: true
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  default-nameserver: [223.5.5.5, 119.29.29.29]
  nameserver:
    - https://dns.alidns.com/dns-query
    - https://doh.pub/dns-query
  fallback:
    - https://1.1.1.1/dns-query#节点选择
    - https://8.8.8.8/dns-query#节点选择
  fallback-filter:
    geoip: true
    geoip-code: CN
  fake-ip-filter:
    - '*.lan'
    - '*.local'
    - localhost
    - 'time.*.com'
    - '+.pool.ntp.org'
    - 'stun.*.*'
    - 'stun.*.*.*'

proxies:
  - name: trojan
    type: trojan
    server: <服务器公网IPv4>
    port: 443
    password: <Trojan随机密码>
    udp: true
    sni: <服务器公网IPv4>
    alpn: [http/1.1]
    skip-cert-verify: false
    client-fingerprint: chrome
    network: tcp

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

rule-providers:
  private-domain:
    type: http
    behavior: domain
    format: mrs
    path: ./ruleset/private-domain.mrs
    url: https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/private.mrs
    interval: 86400
    proxy: 节点选择
  cn-domain:
    type: http
    behavior: domain
    format: mrs
    path: ./ruleset/cn-domain.mrs
    url: https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/cn.mrs
    interval: 86400
    proxy: 节点选择
  cn-ip:
    type: http
    behavior: ipcidr
    format: mrs
    path: ./ruleset/cn-ip.mrs
    url: https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geoip/cn.mrs
    interval: 86400
    proxy: 节点选择
  openai:
    type: http
    behavior: domain
    format: mrs
    path: ./ruleset/openai.mrs
    url: https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/openai.mrs
    interval: 86400
    proxy: 节点选择
  gemini:
    type: http
    behavior: domain
    format: mrs
    path: ./ruleset/gemini.mrs
    url: https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/google-gemini.mrs
    interval: 86400
    proxy: 节点选择
  youtube:
    type: http
    behavior: domain
    format: mrs
    path: ./ruleset/youtube.mrs
    url: https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/youtube.mrs
    interval: 86400
    proxy: 节点选择
  netflix:
    type: http
    behavior: domain
    format: mrs
    path: ./ruleset/netflix.mrs
    url: https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/netflix.mrs
    interval: 86400
    proxy: 节点选择
  spotify:
    type: http
    behavior: domain
    format: mrs
    path: ./ruleset/spotify.mrs
    url: https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/spotify.mrs
    interval: 86400
    proxy: 节点选择
  telegram:
    type: http
    behavior: domain
    format: mrs
    path: ./ruleset/telegram.mrs
    url: https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/telegram.mrs
    interval: 86400
    proxy: 节点选择
  github:
    type: http
    behavior: domain
    format: mrs
    path: ./ruleset/github.mrs
    url: https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/github.mrs
    interval: 86400
    proxy: 节点选择
  microsoft:
    type: http
    behavior: domain
    format: mrs
    path: ./ruleset/microsoft.mrs
    url: https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/microsoft.mrs
    interval: 86400
    proxy: 节点选择
  apple:
    type: http
    behavior: domain
    format: mrs
    path: ./ruleset/apple.mrs
    url: https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/apple.mrs
    interval: 86400
    proxy: 节点选择
  steam:
    type: http
    behavior: domain
    format: mrs
    path: ./ruleset/steam.mrs
    url: https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/steam.mrs
    interval: 86400
    proxy: 节点选择

proxy-groups:
  - name: 节点选择
    type: select
    proxies: [自动选择, anytls, trojan, DIRECT]
  - name: 自动选择
    type: url-test
    proxies: [anytls, trojan]
    url: https://www.gstatic.com/generate_204
    interval: 300
    tolerance: 50
  - name: AI服务
    type: select
    proxies: [节点选择, DIRECT]
  - name: 国外媒体
    type: select
    proxies: [节点选择, DIRECT]
  - name: 即时通讯
    type: select
    proxies: [节点选择, DIRECT]
  - name: 开发服务
    type: select
    proxies: [节点选择, DIRECT]
  - name: 微软服务
    type: select
    proxies: [DIRECT, 节点选择]
  - name: 苹果服务
    type: select
    proxies: [DIRECT, 节点选择]
  - name: 游戏平台
    type: select
    proxies: [DIRECT, 节点选择]
  - name: 漏网之鱼
    type: select
    proxies: [节点选择, DIRECT]

rules:
  - RULE-SET,private-domain,DIRECT
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - RULE-SET,openai,AI服务
  - RULE-SET,gemini,AI服务
  - RULE-SET,youtube,国外媒体
  - RULE-SET,netflix,国外媒体
  - RULE-SET,spotify,国外媒体
  - RULE-SET,telegram,即时通讯
  - RULE-SET,github,开发服务
  - RULE-SET,microsoft,微软服务
  - RULE-SET,apple,苹果服务
  - RULE-SET,steam,游戏平台
  - RULE-SET,cn-domain,DIRECT
  - RULE-SET,cn-ip,DIRECT,no-resolve
  - MATCH,漏网之鱼
```

## 重要限制

3x-ui/Xray 不原生生成 AnyTLS 节点，且 3x-ui 的外部链接 Clash 转换器也可能忽略 AnyTLS URI。因此使用顶层 `proxies` 注入 AnyTLS。

顶层 `proxies` 会替换 3x-ui 自动生成列表。如果 Trojan 密码、地址或端口变化，必须同步更新此模板。

## 验证引用完整性

解析最终 YAML 后检查：

- `proxies` 中存在 `trojan` 和 `anytls`。
- `proxy-groups` 引用的每个名称都存在于节点或策略组中。
- 每条规则的目标策略组存在。
- 最后一条为 `MATCH,漏网之鱼`。
- AnyTLS 和 Trojan 均为 `skip-cert-verify: false`。

