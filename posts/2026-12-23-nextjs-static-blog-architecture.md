---
title: 用 Next.js + Markdown 搭一个纯静态博客
date: 2026-12-23
summary: 文章是仓库里的 Markdown 文件，frontmatter 用 gray-matter 解析，正文用 remark 渲染成 HTML，全部页面在构建期静态生成。不需要数据库，也不需要运行时读文件。
tags: [Next.js, 博客, 静态生成, remark]
---

这个博客的技术选型很朴素：文章是仓库里的 Markdown 文件，站点是 Next.js App Router，构建时把所有页面静态生成，部署时只需要一个 Node 进程托管静态产物。

## 内容管线

```
content/blog/*.md
   │  gray-matter  → frontmatter（title / date / summary / tags）
   │  remark + remark-gfm + remark-html → 正文 HTML
   ▼
/blog/[slug]  ← generateStaticParams 枚举全部 slug
```

`lib/posts.ts` 只暴露两个函数：

- `getAllPosts()`：读目录、解析 frontmatter、过滤草稿、按日期倒序返回元信息
- `getPostBySlug(slug)`：读单篇并渲染成 HTML

`remark-html` 是 `remark-rehype` + `rehype-sanitize` + `rehype-stringify` 的快捷方式，默认会过滤掉危险标签和属性，所以正文可以直接用 `dangerouslySetInnerHTML` 注入。

![内容管线：Markdown 经 gray-matter 与 remark 解析，构建期生成全部静态页面，运行时只发文件](/images/2026-12-23-nextjs-static-blog-architecture/pipeline.png)

## 为什么不用 MDX 或 CMS

| 方案 | 代价 |
|---|---|
| MDX | 能在正文里嵌组件，但需要为每篇文章编译一次，构建复杂度上去了；纯文字博客用不上 |
| Headless CMS | 多一个外部依赖和一套 API，写作时还得切到浏览器 |
| 数据库 | 备份、迁移、升级都成了长期负担 |

Markdown + Git 的好处是写作就在编辑器里，`git log` 就是修订历史，回滚一篇文章是一次 revert。

## 静态生成意味着什么

`generateStaticParams` 在构建期把所有文章路径枚举出来，页面在构建期渲染成 HTML。运行时 Node 只负责把文件发出去，不读 Markdown、不跑 remark。

带来两个直接好处：

1. **standalone 产物不依赖内容目录**——但我仍然保留了 `outputFileTracingIncludes`，让 `/blog/feed.xml` 这类 Route Handler 在需要时能读到源文件。
2. **发布就是重新构建**——新增一篇文章必须走一次构建，没有「后台点保存就上线」的即时性。对个人博客来说这个约束是好事：改一个字也要过一遍构建和验收。

## frontmatter 的字段

```yaml
---
title: 文章标题
date: 2026-12-23
summary: 一句话摘要，用在列表页、RSS 和 meta description
tags: [标签一, 标签二]
---
```

`draft: true` 的文章不会出现在列表、详情和 RSS 里——这是唯一的「隐藏」机制。

阅读时长按中文字数 350 字/分钟、英文词数 220 词/分钟估算，只在列表和详情页显示，不参与任何逻辑。

## RSS 与 sitemap

RSS 手写 XML 字符串，字段全部做实体转义；`sitemap.ts` 和 `robots.ts` 用 Next 的 Metadata API 生成，直接读 `getAllPosts()`。

两者都指向 `NEXT_PUBLIC_SITE_URL` 这个环境变量，而不是从请求的 Host 推导——反代后面的应用看到的 origin 永远是上游地址，靠 Host 推导会在换域名时出错。

## 一点取舍

`remark-html` 输出的是没有工具类的语义化 HTML，样式要单独写一份 `.aq-prose` 的 CSS。好处是样式完全受设计令牌控制，不会因为 Markdown 里混进 class 而失控；坏处是加一种新元素（比如脚注）时得记得补样式。
