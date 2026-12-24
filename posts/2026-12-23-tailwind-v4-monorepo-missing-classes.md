---
title: Tailwind v4 在 monorepo 里静默丢样式：@source 的路径基准
date: 2026-12-23
summary: 组件包里独有的工具类一个都没生成，构建零报错、页面照常渲染，只是「设计没做完」。问题出在 Tailwind v4 的自动扫描基准目录，以及 @source 路径到底相对谁。
tags: [Tailwind, 前端工程, monorepo, 踩坑]
---

这个站点是用 pnpm monorepo 搭的：页面在 `apps/web`，设计系统组件在 `packages/ui`。上线后看截图，总觉得哪里不对——主按钮没有底色，导航栏没有吸顶也没有毛玻璃，页脚没有居中，图标是方角。

第一反应是「设计稿没实现完」。但翻代码发现这些类名都老老实实写着：`bg-[var(--aq-accent)]`、`sticky top-0`、`backdrop-blur`、`rounded-full`、`text-center`。

## 现象：缺一半，不缺全部

用脚本把「源码里出现过的类名」和「构建产物 CSS 里的选择器」做了一次集合比对，结果是 218 个类名里缺 56 个。

缺失的 56 个有共同点：它们只在 `packages/ui` 里出现过。凡是 `apps/web` 里也用过的同名类（`text-[var(--aq-mist)]`、`px-5`、`inline-flex`）都正常生成了。

这就是最迷惑的地方——如果整个设计系统都没生效，页面会白底黑字，一眼就能看出来；但现在是一部分生效、一部分不生效，看起来像「设计师没做完」而不是「样式没生成」。

## 根因：扫描基准是构建 cwd

Tailwind v4 不再需要 `tailwind.config.js` 里的 `content` 数组，改为自动探测源码。探测的基准目录是**构建时的当前工作目录**。

`pnpm --filter @aquor/web build` 的 cwd 是 `apps/web`，所以 Tailwind 只扫 `apps/web`。`packages/ui/src` 在基准之外；`apps/web/node_modules/@aquor/ui` 是符号链接，而 `node_modules` 本身在忽略列表里——两条路都扫不到。

CSS 是按「候选类名」生成的，缺类不报错，页面也照常渲染。真正让页面「看起来还行」的，是 preflight 和那 162 个碰巧重复的类名。

## @source 的路径相对谁

第一版修复写的是：

```css
/* apps/web/src/app/globals.css */
@source "../../packages/ui/src";
```

我按「相对基准目录 apps/web」推的路径。构建照样通过，但缺失数一个没少——`@source` 指向不存在的目录时是静默失效的。

正确的是相对**这个 CSS 文件自己**：

```css
@source "../../../../packages/ui/src";
```

`apps/web/src/app/globals.css` 往上四级到仓库根，再进 `packages/ui/src`。改完再跑比对脚本，218/218，缺失 0。

![Tailwind v4 自动探测基准是构建 cwd，@source 的路径相对 CSS 文件自己；218 个类名里补回 56 个缺失](/images/2026-12-23-tailwind-v4-monorepo-missing-classes/source-path.png)

## 怎么提前发现

构建日志不会告诉你这件事，得自己造一个检查：扫源码里的 `className`，把每个类名按 CSS 转义规则生成选择器，去产物 CSS 里找，缺一个就失败。

这个脚本不复杂，几十行 Node，值得放进 CI——它 catch 的是「页面能看，但样式少了一半」这类不会报错、只会慢慢消耗设计一致性的问题。

## 一点感想

CSS 缺失是前端里少见的「静默失败」：JS 模块找不到会抛错，TypeScript 类型不对会红，CSS 类没生成什么都没有。

所以涉及自动扫描、自动推导的机制，最好都配一个「产物是否真的包含我以为的东西」的断言，而不是靠构建成功来推断结果正确。
