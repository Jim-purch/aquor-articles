---
title: 备案通过之后：给站点签证书并切到 HTTPS
date: 2026-12-23
summary: 域名备案通过只是第一步。80 端口的 vhost 要先能响应 acme 验证，证书签发后才能切 443，最后还要把裸域和 HTTP 都规范化到一个地址。
tags: [HTTPS, acme.sh, nginx, 部署]
---

域名备案通过那天，站点还在返回 503 维护页。把站点真正切到 HTTPS 的顺序比想象中讲究一点，写下来备忘。

## 顺序不能反

```
1. 装 80 端口 vhost（只放 acme 验证路径 + 跳转）
2. acme.sh 用 webroot 模式签发证书
3. 安装证书到宝塔惯例目录
4. 换完整的 443 vhost
5. nginx -t && nginx -s reload
```

![切 HTTPS 的五个步骤与三个入口的规范化跳转](/images/2026-12-23-acme-https-cutover/cutover-order.png)

关键是第 1 步必须在第 2 步之前：webroot 模式的 HTTP-01 验证要访问 `http://<域名>/.well-known/acme-challenge/`，80 端口的 vhost 得先把这个路径指到正确的目录，否则验证请求会落进别的 vhost 的兜底 location。

## 签发与安装

```bash
~/.acme.sh/acme.sh --issue --server letsencrypt \
  --webroot /www/wwwroot/www.aquor.space \
  -d www.aquor.space -d aquor.space --keylength ec-384

~/.acme.sh/acme.sh --install-cert -d www.aquor.space --ecc \
  --key-file /www/server/panel/vhost/cert/www.aquor.space/privkey.pem \
  --fullchain-file /www/server/panel/vhost/cert/www.aquor.space/fullchain.pem \
  --reloadcmd "nginx -s reload"
```

`--install-cert` 的 `--reloadcmd` 不能省——证书换了但 nginx 不重载，等于没换。acme.sh 会把续期任务写进自己的 crontab，到期前自动跑一遍同样的流程。

一次签发同时带上 `www` 和裸域，证书的 SAN 里两个都在，裸域才能直接做 301 而不是握手失败。

## 规范化：只留一个地址

我把 `www.aquor.space` 定为规范地址，裸域和 HTTP 都跳过来：

```nginx
server {
    listen 80;
    server_name aquor.space www.aquor.space;

    location ^~ /.well-known/acme-challenge/ {
        root /www/wwwroot/www.aquor.space;
    }

    location / {
        return 301 https://www.aquor.space$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name aquor.space www.aquor.space;

    # ... ssl 配置

    if ($host = aquor.space) {
        return 301 https://www.aquor.space$request_uri;
    }
}
```

80 端口的验证路径要保留——续期时还要用。`if ($host = ...)` 里的跳转要在 SSL 握手之后才生效，所以裸域的证书必须覆盖裸域本身。

应用侧的绝对链接（canonical、RSS、sitemap）统一从 `NEXT_PUBLIC_SITE_URL` 读，和 nginx 的规范地址保持一致。

## 备案号

页脚放备案号，链接到 `https://beian.miit.gov.cn/`。我把它做成全站共用的页脚组件，所有页面都会带——不只首页。

## 验收清单

```bash
# 证书
echo | openssl s_client -servername www.aquor.space -connect www.aquor.space:443 2>/dev/null \
  | openssl x509 -noout -subject -dates

# 三个入口的跳转
curl -sI http://www.aquor.space/   | grep -i '^location'
curl -sI http://aquor.space/       | grep -i '^location'
curl -sI https://aquor.space/      | grep -i '^location'
```

三条都应该指向 `https://www.aquor.space`。最后别忘了 HTTPS 页面里的静态资源也要走 HTTPS，否则会被混合内容策略拦掉。
