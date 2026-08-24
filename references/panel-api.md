# 3x-ui API 自动化

## 何时使用

需要批量、可复现地读取或修改入站、客户端和订阅设置时使用。普通一次性操作可直接通过面板完成。

## 会话与 CSRF

3x-ui 3.6.0 的面板 API 需要会话 Cookie 和 CSRF Token。请求流程：

1. `GET <面板基础地址>/`
2. `GET <面板基础地址>/csrf-token`
3. 从 JSON 的 `obj` 读取 Token。
4. `POST <面板基础地址>/login`，表单包含用户名和密码，并设置 `X-CSRF-Token`。
5. 后续 API 请求复用同一个 Session 和 CSRF Header。

如果本机配置了系统代理而目标地址又是代理服务器本身，应对请求 Session 设置 `trust_env=False`，避免请求绕回代理形成自连接。

## 常用端点

```text
POST /panel/api/setting/all
POST /panel/api/setting/update
GET  /panel/api/inbounds/list
GET  /panel/api/inbounds/get/<id>
POST /panel/api/inbounds/add
POST /panel/api/inbounds/update/<id>
POST /panel/api/clients/<email>/attach
POST /panel/api/clients/<email>/externalLinks
```

API 路径应拼接到真实 WebBasePath 后。例如面板基础地址已经包含随机路径时，再追加 `/panel/api/...`。

## 修改设置

`/setting/update` 接收完整设置对象，不应只发送局部字段：

1. 先调用 `/setting/all`。
2. 在返回对象上修改目标字段。
3. 将完整对象发送到 `/setting/update`。
4. 重启 `x-ui` 使订阅服务重新加载配置。

设置视图中的敏感字段可能被留空并用 `has*` 标志表示已配置。3x-ui 3.6.0 会保留未明确清除的敏感字段，但仍应在测试环境确认版本行为。

## 入站修改

更新入站时：

1. 获取完整入站对象。
2. 只修改目标字段，例如 `enable=false`。
3. 将完整对象发送到 `/inbounds/update/<id>`。

不要使用列表页的精简对象作为更新载荷；它可能不包含完整 `settings` 和 `streamSettings`。

## 订阅关键字段

```text
subEnable
subPort
subPath
subURI
subClashEnable
subClashPath
subClashURI
subClashEnableRouting
subClashRules
subTitle
remarkTemplate
subUpdates
subCertFile
subKeyFile
```

## 备份

在任何写操作前：

```bash
install -d -m 0700 /root/x-ui-backup
cp /etc/x-ui/x-ui.db \
  "/root/x-ui-backup/x-ui-before-change-$(date +%Y%m%d-%H%M%S).db"
chmod 0600 /root/x-ui-backup/*.db
```

不要在 API 调试输出中打印完整设置、客户端密码、外部链接或 Sub-ID。

