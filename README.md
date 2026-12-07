# hexo-posts

Hexo 文章内容库。dsh 成文后推到这里，`1010n111/github-trending` 每日流水线按日期同步到博客源目录并部署。

## 目录结构

```
YYYY-MM-DD/<slug>.md
```

- 日期目录是北京时间的成文日期。
- 每个 `.md` 是一篇完整的 Hexo 文章，文件名即 slug，全库唯一。

## front-matter

```yaml
---
title: 文章标题
date: '2026-12-07 10:30:00'
categories:
  - 技术笔记
tags:
  - Hexo
  - 自动化
author: ww
abbrlink: 1a2b3c4d
---
```

- `abbrlink`：`crc32(title)` 的十六进制，由 dsh 的 `new_post.py` 生成。
- `permalink`：**必填**，由 `new_post.py` 给出，形如 `posts/<slug>/`。文章放在 `_posts/user-content/<日期>/` 子目录，
  Hexo 全局 `posts/:title/` 会把目录带进 URL，显式 permalink 才能拿到干净地址 `https://119291.xyz/posts/<slug>/`。

## 流程

1. 在 dsh 里发 URL 或文字，要求发博客。
2. dsh 成文并展示，**人工审核通过后才提交推送**。
3. `github-trending` 每日任务（北京 04:24）把本库镜像进博客并部署；急用可手动 `workflow_dispatch`。

## 注意

**本仓库是公开的，不得放草稿、密钥或任何未准备公开的内容。**
