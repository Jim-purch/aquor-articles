---
title: nginx 1.24 不支持 http2 on 指令
date: 2026-12-23
summary: 按新版本文档写的 vhost 模板，落到旧版本 nginx 上直接 unknown directive。顺带记一下 HTTP/2 和 WebSocket 升级为什么不能同时要。
tags: [nginx, HTTP/2, WebSocket, 踩坑]
---

给站点写 nginx 模板时照着较新的文档写了一句 `http2 on;`，落到服务器上 `nginx -t` 直接报 `unknown directive "http2"`。

## 两个写法对应两个版本段

| 写法 | 引入版本 | 现状 |
|---|---|---|
| `listen 443 ssl http2;` | 老写法 | 1.25.1 起废弃 |
| `http2 on;` | 1.25.1+ | 1.24 不认 |

宝塔装的是 nginx 1.24.0，只认第一种。所以这台机器上写 `listen 443 ssl;` 就行——同端口已有其它 vhost 开了 http2，端口级的协议协商不受单个 vhost 写法影响。

## HTTP/2 与 WebSocket 的冲突

同一台机器上还有个更实际的约束：nginx 的 HTTP/2 是**按监听端口**开启的，不是按 server 块。

这意味着只要 443 端口上有一个 vhost 写了 `http2`，这个端口上的所有站点都能协商到 h2。而 WebSocket 依赖 `Connection: Upgrade` / `Upgrade: websocket` 头——HTTP/2 没有这两个头，客户端如果协商到 h2，升级请求会被丢掉，表现为 `/ws/` 返回 404。

所以同时跑 WebSocket 服务的站点，vhost 里不要写 `listen 443 ssl http2`，并且自检时强制 HTTP/1.1：

```bash
curl -s --http1.1 -o /dev/null -w '%{http_code}\n' \
  -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  https://example.com/ws/rooms/nonexistent
```

返回 101 或 4xx 都算到了应用层；返回 404/502 就是没进对 location。

![nginx 1.24 与 1.25.1 的两种 http2 写法，以及 HTTP/2 按端口协商如何拦掉 WebSocket 升级](/images/2026-12-23-nginx-http2-directive/two-versions.png)

## 教训

nginx 的指令集随版本变化不小，模板落到服务器上前先跑一次 `nginx -t`。跨机器复用的配置尤其要注意——本地能过的配置，不等于线上那台也能过。
