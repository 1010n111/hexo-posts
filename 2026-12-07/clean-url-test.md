---
title: 干净地址验证
date: '2026-12-07 13:55:00'
categories:
  - 技术笔记
tags:
  - 测试
author: ww
abbrlink: 25bc709
permalink: posts/clean-url-test/
---
# 干净地址验证

验证用户文章的 URL 是否落在 `posts/<slug>/`，而不是 `posts/user-content/<日期>/<slug>/`。验证后删除。

## 参考

- [github-trending 流水线](https://github.com/1010n111/github-trending)
