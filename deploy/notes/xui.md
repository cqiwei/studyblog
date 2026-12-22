# 代理服务：3x-ui（替换 shadowsocks-rust）

> 面板密码、API Token 等敏感值不入库，见服务器 `/etc/x-ui/install-result.env` 与本机 `.deploy/`。

## 现状

- 面板与内核：**3x-ui 3.12.0 + Xray 26.11.9**，systemd 服务 `x-ui`（enabled）。
- Web 面板：`*:2053`，路径前缀 `/xui-naselz/`，**未对公网放行**（firewalld public 只开 `22022/tcp`、`46242/tcp`、`46242/udp`）。
- 订阅服务：`*:2096`（同样未放行）。
- 数据：`/etc/x-ui/x-ui.db`（SQLite）。
- 入站：`ss-46242`（shadowsocks / `chacha20-ietf-poly1305` / `listen ::` 双栈 / tcp+udp），参数与原 shadowsocks-rust 完全一致，**老客户端配置无需改动**。
- 旧 shadowsocks-rust 配置保留在 `/etc/shadowsocks-rust/config.json`，服务已 `disable --now`，需要回退时一条命令即可。

## 访问面板

```bash
ssh -6 -i C:\Users\123\.ssh\id_ed25519 \
    -L 2053:127.0.0.1:2053 root@[2001:19f0:5401:153b:5400:06ff:fe34:5179]
# 然后本机打开 http://127.0.0.1:2053/xui-naselz/
```

## 用 API 建入站（v3 注意 CSRF）

```bash
curl -X POST -H "Authorization: Bearer $XUI_TOKEN" \
  http://127.0.0.1:2053/xui-naselz/panel/api/inbounds/add \
  --data-urlencode 'port=46242' --data-urlencode 'protocol=shadowsocks' \
  --data-urlencode 'listen=::' --data-urlencode 'settings={"method":"chacha20-ietf-poly1305","password":"...","network":"tcp,udp"}'
```

- API 路由是 `/panel/api/inbounds/*`（`/panel/inbound/*` 是前端路由，curl 会 404）。
- 用 Cookie 登录时必须带页面里的 `<meta name="csrf-token">`，否则 403 `CSRF validation failed`；**Bearer Token 方式不受 CSRF 限制，优先用它**。

## VLESS + Reality 入站

- 入站 `vless-reality-24443`：VLESS + Reality，`flow=xtls-rprx-vision`，`listen ::`（双栈），防火墙已放行 `24443/tcp`。
- 伪装目标 `dest=www.microsoft.com:443`，`serverNames=["www.microsoft.com"]`，`fingerprint=chrome`（该站从本机测得 HTTP/2 + TLS1.3 正常，适合做 Reality 的落地面）。
- 密钥：`xray x25519` 生成，私钥只存在面板数据库里，公钥写进客户端链接。shortId 为 8 位十六进制。
- 客户端链接（含 UUID/公钥，**不入库**）存在本机 `.deploy/reality-link.txt`，可直接粘进 v2rayN「从剪贴板导入」。
- 实测：本机 Xray 走 `[IPv6]:24443` 握手成功，出口 `66.42.85.193`，两次请求分别 2.1s / 1.3s（首连含 TLS 握手）。
- **双栈**：同一入站 `listen ::` 同时收 IPv4，已在服务器上用临时 Xray 客户端经公网 `66.42.85.193:24443` 回环验证（出口 IP 正确、204 正常）。IPv4 链接与 IPv6 链接共用同一 UUID/密钥，只换地址：
  `vless://<uuid>@66.42.85.193:24443?type=tcp&security=reality&...&sid=<sid>&flow=xtls-rprx-vision`
  两个链接都存在 `.deploy/reality-link.txt`，IPv4 解封后直接导入即可。

## 遗留

- IPv4 `66.42.85.193` 仍处于被封状态，日常走 IPv6。
- SS 入站与 Reality 入站并存：SS 兼容老客户端，Reality 抗封锁，建议新设备直接用 Reality。
