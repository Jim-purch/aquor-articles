---
title: 宝塔全局 proxy_cache 把 Next 预渲染页缓存了一年
date: 2026-12-23
summary: 第二次发布后线上仍是旧页面，加个随机参数就变新。服务器本机 curl 是新的，nginx 后面是旧的——问题不在应用，在代理层的共享缓存语义。
tags: [nginx, Next.js, 部署, 踩坑]
---

给这个站点做第二次发布时遇到一个很别扭的现象：`pm2` 已经 reload，`curl 127.0.0.1:3002` 拿到的是新版本，但访问域名拿到的还是旧页面——旧 chunk 名、旧 etag、旧文案，一个字节都没变。

## 一个随机参数定位了范围

第一反应是 CDN 或者浏览器缓存，于是加了 `?cb=<时间戳>` 再请求——新页面回来了。

这说明源站确实是新的，缓存发生在中间。站点没有接 CDN，nginx 里也没写 `proxy_cache`，那缓存从哪来？

## 根因在宝塔的全局配置

宝塔的 `/www/server/nginx/conf/proxy.conf` 里有这么两行，是全局生效的：

```nginx
proxy_cache_path /www/server/nginx/proxy_cache_dir levels=1:2 keys_zone=cache_one:20m inactive=1d max_size=5g;
proxy_cache cache_one;
```

而 Next.js 预渲染页面会带这个响应头：

```
cache-control: s-maxage=31536000
```

`s-maxage` 是给共享缓存（CDN、代理）看的，意思是一年内都算新鲜。nginx 忠实地照做了，把 HTML 缓存了 365 天。

## 为什么第一次发布没事

第一次发布时缓存是空的，写进去的就是新页面，所以「看起来一切正常」。问题只在第二次发布才暴露——这也是这类问题最难查的地方：你必须发布两次才能遇到它。

还有一个误导项：响应头里有 `x-nextjs-cache: HIT`，这是 Next 自己的缓存标记，很容易让人以为是「Next 没重启」。

```visual
{"type":"video","src":"/visuals/2026-12-23-nginx-proxy-cache-nextjs-prerender/cache.mp4","poster":"/images/2026-12-23-nginx-proxy-cache-nextjs-prerender/cache-poster.png","title":"nginx 代理缓存返回旧页面，加随机参数绕过缓存才拿到新页面","caption":"同一个请求：不带参数命中 nginx 的 proxy_cache 拿到旧页面 v1；带 ?cb= 时间戳换 key 透传到源站，才看到 v2。修复是 location / 里 proxy_cache off 并清空缓存目录。","aspect":"16/9"}
```

## 处理

在这个站点的 vhost 里显式关掉：

```nginx
location / {
    proxy_pass http://127.0.0.1:3002;
    # 宝塔全局 proxy.conf 默认开启 proxy_cache，而 Next 预渲染页带
    # s-maxage=31536000——不关掉的话发布后 nginx 会长期返回旧页面。
    proxy_cache off;
}
```

然后 `nginx -s reload`，再清空已有的缓存目录 `/www/server/nginx/proxy_cache_dir/*`。

静态资源不需要代理缓存：Next 的 `/_next/static/*` 文件名带内容哈希，本身就是 immutable 的，浏览器缓存一年也没问题。要防的只是 HTML 被缓存。

## 顺带记一个

同机还跑着别的站点，共用这个缓存区。清缓存时把它们的一起清了（当时 14M），影响不大，但如果哪天有站点依赖缓存扛流量，得挑时间做。

## 教训

`cache-control` 里的 `s-maxage` 是写给共享缓存的，而反向代理**就是**一种共享缓存。凡是自己加了 nginx 代理的站点，都要确认代理层和应用的缓存语义没有打架——尤其当应用框架会主动设置面向 CDN 的缓存头时。

发布后的验收也别只看「返回 200」，要核对产物标识（chunk 名、etag）是否真的变了。
