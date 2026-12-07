---
title: Hexo 内容旁路联调测试
date: '2026-12-07 13:38:00'
categories:
  - 技术笔记
tags:
  - 测试
author: ww
abbrlink: 519df87e
---
# Hexo 内容旁路联调测试

这是一篇用于验证 `hexo-posts` → `github-trending` 同步链路的测试文章，验证完成后会被删除。

## 验证点

- 内容库日期目录能被同步脚本识别
- 文章在 Hexo 站点可访问
- 删除后再次同步能清理 blog 仓库中的副本

## 参考

- [github-trending 流水线](https://github.com/1010n111/github-trending)
- [hexo-posts 内容库](https://github.com/1010n111/hexo-posts)
