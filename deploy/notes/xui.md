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

## 遗留

- Xray 26.x 对 SS 提示 *deprecated, migrate to VLESS Encryption*；考虑到 IPv4 已被墙过一次，后续可加一个 VLESS + Reality 入站做备用。
- IPv4 `66.42.85.193` 仍处于被封状态，日常走 IPv6。
