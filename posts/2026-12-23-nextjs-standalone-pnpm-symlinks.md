---
title: Next.js standalone 产物里的 pnpm 符号链接：别用 cp -r
date: 2026-12-23
summary: 把 standalone 目录拷到临时目录做冒烟测试，启动就报 Cannot find module '@swc/helpers'。文件一个不少，链接关系却断了。
tags: [Next.js, pnpm, 部署, 踩坑]
---

Next.js 的 `output: "standalone"` 会把运行时需要的依赖收拢到一个目录里，理论上拷走就能跑。我在本地把它拷到 `/tmp` 做冒烟测试，结果启动直接报错：

```
Error: Cannot find module '@swc/helpers/_/_interop_require_default'
```

## 文件都在，模块却找不到

打开临时目录看，`node_modules` 是完整的，包一个不少。问题出在链接上。

pnpm 的依赖是「硬链接 + 符号链接」的结构：`.pnpm/` 里存真实包，`node_modules/next` 只是一个指向 `../.pnpm/next@16.4.3_.../node_modules/next` 的符号链接。standalone 产物保留了这套结构。

而 `cp -r` 会**跟随**符号链接，把目标内容拷成实体目录。于是 `apps/web/node_modules/next` 从「一个指向 .pnpm 的链接」变成了「一个普通目录」，它旁边那些靠相对路径互相解析的兄弟依赖（`@swc/helpers` 就是其中之一）就再也找不到了。

![rsync -a 保留 pnpm 符号链接；cp -r 会跟随链接把 next 变成实体目录，导致 @swc/helpers 解析失败](/images/2026-12-23-nextjs-standalone-pnpm-symlinks/symlink.png)

## 修复

用保留链接的方式拷：

```bash
rsync -a apps/web/.next/standalone/ /tmp/release/
# 或者 cp -a
```

上传到服务器同理，用 `rsync -az`。

## 为什么原目录能跑、拷贝后不能

原目录里链接关系是完整的；`cp -r` 之后目录结构看着一样，但 Node 解析 `require` 时依赖的「相对路径 + 兄弟目录」关系已经断了。这类问题不会在拷贝时报错，只在运行时解析模块时才炸。

顺带一提，CI 里如果用 `cp -r` 组装 release，同样有风险——只是 GitHub runner 上目录结构有时恰好能兜住，不一定每次都暴露。

## 一个更省事的判断

组完产物先确认链接还在：

```bash
ls -la release/apps/web/node_modules | head
```

看到 `next -> ../../../node_modules/.pnpm/...` 这样的箭头就对了；如果是普通目录，说明链接被解引用了。
