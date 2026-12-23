# 代理服务：3x-ui（替换 shadowsocks-rust）

> 面板密码、API Token 等敏感值不入库，见服务器 `/etc/x-ui/install-result.env` 与本机 `.deploy/`。

## 现状

- 面板与内核：**3x-ui 3.12.0 + Xray 26.11.9**，systemd 服务 `x-ui`（enabled）。
- Web 面板：`*:2053`，路径前缀 `/xui-naselz/`，**未对公网放行**（firewalld public 只开 `22022/tcp`、`24443/tcp`）。
- 订阅服务：`*:2096`（同样未放行）。
- 数据：`/etc/x-ui/x-ui.db`（SQLite）。
- 入站：**只剩 `vless-reality-24443`**（见下节）。2026-12-22 起 SS 通道整体下线。
- shadowsocks-rust 已彻底清除：`ssserver-rust.service`、`/etc/shadowsocks-rust/`、`/usr/local/bin/ss*`、用户 `ssuser` 全部删除；SS 入站也从面板删掉，`46242/tcp+udp` 防火墙放行回滚。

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
  --data-urlencode 'port=24443' --data-urlencode 'protocol=vless' \
  --data-urlencode 'listen=::' --data-urlencode 'settings={...}' \
  --data-urlencode 'streamSettings={...}'

# 删除入站（id 从 list 里取）
curl -s -X POST -H "Authorization: Bearer $XUI_TOKEN" \
  http://127.0.0.1:2053/xui-naselz/panel/api/inbounds/del/1
```

- API 路由是 `/panel/api/inbounds/*`（`/panel/inbound/*` 是前端路由，curl 会 404）。
- 用 Cookie 登录时必须带页面里的 `<meta name="csrf-token">`，否则 403 `CSRF validation failed`；**Bearer Token 方式不受 CSRF 限制，优先用它**。

## VLESS + Reality 入站

- 入站 `vless-reality-24443`：VLESS + Reality，`flow=xtls-rprx-vision`，`listen ::`（双栈），防火墙已放行 `24443/tcp`。
- 伪装目标 `dest=www.icloud.com:443`，`serverNames=["www.icloud.com"]`，`fingerprint=chrome`（实测 200 + HTTP/2 + TLS1.3，34ms；微软/英伟达等大站反而更容易被标记）。
- 密钥：`xray x25519` 生成，私钥只存在面板数据库里，公钥写进客户端链接。shortId 为 8 位十六进制（当前 `de8b4bef`）。
- **换密钥要连入站一起重建**：`POST /panel/api/inbounds/update/:id` 虽然返回 success，但 `clients[].id`（UUID）不会变——它按 email 合并旧客户端，忽略新 id。改动 UUID 必须 `del/:id` 后重新 `add`，否则客户端握手失败（现象：代理全超时、`generate_204` 返回 `000`）。
- 客户端链接（含 UUID/公钥，**不入库**）存在本机 `.deploy/reality-link.txt`，可直接粘进 v2rayN「从剪贴板导入」。
- 实测：本机 Xray 走 `[IPv6]:24443` 握手成功，出口 `66.42.85.193`，两次请求分别 2.1s / 1.3s（首连含 TLS 握手）。
- **双栈**：同一入站 `listen ::` 同时收 IPv4，已在服务器上用临时 Xray 客户端经公网 `66.42.85.193:24443` 回环验证（出口 IP 正确、204 正常）。IPv4 链接与 IPv6 链接共用同一 UUID/密钥，只换地址：
  `vless://<uuid>@66.42.85.193:24443?type=tcp&security=reality&...&sid=<sid>&flow=xtls-rprx-vision`
  两个链接都存在 `.deploy/reality-link.txt`，IPv4 解封后直接导入即可。

## Shadowrocket（iOS）兼容性

- 2026-12-22 22:39：Shadowrocket 导入同一 VLESS+REALITY 链接，IPv6 + WiFi/蜂窝 + 全局代理/配置都不通；服务器 `ss` 看不到手机连上（只有本机 v2rayN 的 IPv6 连接），journal 无报错（握手被静默回落伪装站点）。
- 先改过 `minClientVer=1.0.0`，但 **26.11.9 上无效**：26.7.11–26.9.7 的内置下限 `26.3.27` 在 26.9.8 已被取消（`minClientVer` 不再是拦路虎）。
- 真正原因：**Xray ≥ 26.9.8 的 REALITY 要求客户端 ClientHello 带 X25519MLKEM768 key share**；Shadowrocket 2.2.75（2025-12-10 发布）的 TLS 指纹不带该 key share → 服务端静默丢包超时。controlled 测试：Chrome100/120、Safari16 失败，Chrome131 成功（3x-ui #6543 评论）。
- **临时修复（已执行）**：3x-ui 面板 API `POST /panel/api/server/installXray/v26.7.28` 把内核降到 **Xray 26.7.28**（列表里还有 v26.6.27 可退），`minClientVer=1.0.0` 保留（该版本仍要显式设才会绕过 26.3.27 下限）。降级后本机 v2rayN 仍正常（204，815ms）。
- 想回到最新内核需先升级 Shadowrocket 到支持 MLKEM 的版本/改 TLS 指纹（2.2.93 仍有人报失败，Chrome131+ 指纹才通过测试）。

参考：3x-ui issue #5986、#6543、Xray-core v26.7.11 提交 `af7eb68`。

## Windows 客户端：系统代理与 Microsoft Store

- v2rayN 系统代理指向 `127.0.0.1:10808` 时，浏览器正常但 Microsoft Store 报「无法连接到 Microsoft Store」——Windows 的 AppContainer 默认禁止 UWP 访问本机回环地址。
- 修复（管理员）：`CheckNetIsolation.exe LoopbackExempt -a -n=Microsoft.WindowsStore_8wekyb3d8bbwe`，另加 `Microsoft.StorePurchaseApp_8wekyb3d8bbwe`、`Microsoft.Services.Store.Engagement_8wekyb3d8bbwe`；刷新/重开商店即恢复。在 DSH 沙箱里直接跑会返回 exit 5，要用 danger-full-access。
- 备选方案：改用 TUN 模式（不经过本机回环）。

## 遗留

- IPv4 `66.42.85.193` 仍处于被封状态，日常走 IPv6。
- **Xray 的告警**：换 dest 后仍会提示 `REALITY: Choosing "<dest>" as the target will increase the likelihood ... blocked`、`Listening on non-443 ports will increase ...`——这是非 443 端口的固有代价。要彻底消掉，可让 Xray 直接占 443、把非 Reality 流量 fallback 给 nginx（需改生产站点入口，先评估）。
- 2026-12-22 22:06 轮换：新 UUID + 新 x25519 密钥 + `shortId=de8b4bef` + `dest=www.icloud.com`，入站重建为 id=1；旧链接立即失效。新链接已验证（出口 66.42.85.193，gstatic/cloudflare `204` 均通过，首连约 3s）。
