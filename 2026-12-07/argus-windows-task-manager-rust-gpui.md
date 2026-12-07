---
title: 又是 Rust！不到两个月 7.5K Star，这款开源 Windows 任务管理器有点强
date: '2026-12-07 15:05:00'
categories:
  - 技术笔记
tags:
  - Rust
  - Windows
  - 开源
  - 任务管理器
  - GPUI
author: ww
abbrlink: eab24a5c
permalink: posts/argus-windows-task-manager-rust-gpui/
---

电脑卡的时候，你打开任务管理器，CPU 已经回落到 12%。刚才到底是谁吃的资源，系统不告诉你。

Argus 想解决的就是这件事。项目 2026 年 10 月 12 日建仓，10 月 16 日发第一个版本，到写这篇时 GitHub 上已经有 **7,582 个 Star**、258 个 Fork（[GitHub API](https://api.github.com/repos/Ray-lea/Argus) 实时读数）。官方站点 11 月 28 日的快照还写着 3.1K Star，一周多翻了一倍。

## 先把历史记录补上

Windows 自带的任务管理器只有「此刻」。Argus 默认保留最近 30 天的曲线，历史页可以选时间范围，再点曲线上的任意时刻，下方列出那会儿最忙的进程（[官网功能说明](https://argustask.com/)）。

排查「昨天下午三点电脑特别卡」这种问题，靠的就是这个。CPU、内存、磁盘、网络、GPU 的曲线都在，也能看到当时的进程排行。

这功能不新鲜，资源监视器、Perfmon 都能做，但那些工具要么得提前开好计数器，要么得会读日志。拖时间轴看，是另一种门槛。

## 拖进去，查谁锁着文件

删文件提示「正在被另一个程序使用」，系统不告诉你哪个程序。Argus 的做法是把文件或文件夹直接拖进窗口，列出占用它的进程，可以顺手结束（[README](https://github.com/Ray-lea/Argus)）。

端口同理。连接页能按端口搜索，同时列出监听方和连接方，还能直接断开。本地起了服务发现 8080 被占，以前要 `netstat -ano` 再对 PID，现在搜索框里敲个 8080。

这两项系统任务管理器都没有，得开资源监视器。

## 其他该有的

- 进程按应用、进程树、列表三种视图切换，支持多选和批量结束、批量调优先级
- CPU 分每核心显示，性能核与能效核分开筛；有温度、功耗、频率
- 磁盘详情有健康度、剩余寿命、SMART 属性
- 服务可改启动类型，启动项可启停删除，非系统的登录/开机计划任务也列出来
- 优先级和效率模式可以存成规则，程序下次启动自动套用
- 托盘图标、桌面监控、任务栏监控常驻显示读数
- Mica 材质、跟随系统强调色、深浅主题，界面支持 9 种语言

## 没有 WebView

Argus 早期的界面是 Tauri + SolidJS + WebView2，v0.4.0 整体迁到 Rust + GPUI Kit 原生栈（[更新日志](https://github.com/Ray-lea/Argus/blob/main/changelog/zh-CN.md)）。数据直接从 NT 和 Win32 接口读，窗口用 Direct3D 11 画、DirectComposition 合成。

落到手感上就是刷新方式不同：任务管理器每次采样跳一格曲线，Argus 按显示器刷新率平移曲线，165Hz 屏上就是 165 次每秒的连续移动（[架构文档](https://github.com/Ray-lea/Argus/blob/main/docs/architecture/README.md)）。

性能这块官方给了一组对比：从 CPU 性能页切回进程页，Argus 中位 92 毫秒，系统任务管理器 1,405 毫秒。数据出自官网自带的[可复现基准](https://argustask.com/benchmarks/windows-interaction.json)，口径是他们自己测的，当作量级参考比较合适，别当第三方评测。

## 架构里几个值得抄的细节

**采样线程产出不可变 `Arc`，直接交给界面层。** 视图模型用零拷贝索引组织进程分组和树，不逐拍序列化 JSON，也不逐行克隆进程，排序状态和行选择还能保住。对每秒刷新一次、几百个进程的列表来说，这个设计决定了会不会 GC 抖动。

**改进程之前核对 PID 加创建时间。** PID 会被复用，只按 PID 结束进程，可能杀错刚启动的新进程。这是一个很小但很容易漏的检查，Argus 连创建时间为零的情况也做了处理。

**更新包双签名。** 应用内更新除了 Minisign 的 Ed25519，v0.8.0 起加了 ML-DSA-65（FIPS 204）后量子签名，签名对象绑定文件种类、版本号和 SHA-512 摘要，换个版本或换个架构都不能用。目前后量子签名只校验并写日志，后续版本才会强制两者都通过。

**特权服务和驱动是分开的。** 需要内核权限的传感器读数走独立 Windows 服务，加载固定的 PawnIO 模块；普通权限就能看全部进程，缺数据的位置标「未知」而不是编一个值。

## MCP 已经有了，顺手改一条过期信息

原文说 MCP 支持还只在开发版、作者没发版。这条现在过期了：**v0.8.0 于 2026 年 12 月 5 日发布，AI 访问正式落地**（[更新日志](https://github.com/Ray-lea/Argus/blob/main/changelog/zh-CN.md)）。

开关在设置页的「AI 访问」，默认关闭。开启后 Argus 建一个只允许当前 Windows 用户访问的命名管道，AI 客户端以 stdio 方式拉起 `argus.exe --mcp`，通过 10 个只读工具查询系统概况、进程、历史读数与事件、服务与启动项。查询用的是最近一次采样，不会让 Argus 额外采一次样。

边界写得很清楚：不能结束进程、不能改服务或设置；返回内容不含命令行、窗口标题、运行账户，不含网络连接、IP、MAC 和硬件序列号，路径里的用户目录用环境变量或占位符替换（[AI 访问文档](https://github.com/Ray-lea/Argus/blob/main/docs/guide/settings/ai-access.md)）。用云端模型时，查询结果还是会发给模型服务商，这点作者提示了要自己确认。

于是那句「帮我看看昨天下午为什么变卡」现在真的能问。

## 替换 Ctrl+Shift+Esc 是怎么做的

不是改系统文件，是走 IFEO：固定修改 `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\taskmgr.exe` 的 `Debugger` 值，指向 `Argus Privileged` 目录里的启动器（[替换机制文档](https://github.com/Ray-lea/Argus/blob/main/docs/architecture/task-manager.md)）。

几个防守点做得比较克制：发现已有 Debugger（包括空值）、UseFilter 或子项时直接拒绝启用，并在状态里说明撞到了哪一项；启动器只为授权账户启动 Argus，其他账户回落到系统任务管理器；随时可以关闭替换并恢复。

## 用之前要知道的

**没有 Authenticode 签名。** 正式发布用的是未签署的文件，Windows SmartScreen 会拦一下。免费签名由 SignPath 提供，目前接入了测试签名。作者建议从官网下载并核对 SHA-256，仓库里也确实提供了 `SHA256SUMS.txt`。

**许可证是 AGPL-3.0-or-later。** 自用没影响，想拿它改一个闭源产品卖，就要看 AGPL 的条款了。

**传感器数据看硬件。** CPU 温度、功耗这类读数依赖 PawnIO 驱动和硬件支持范围，ARM64 上暂时没有内核传感器，笔记本上能读到什么也得看型号。

**系统要求写明了。** Windows 10 22H2（内部版本 19045）及以上，需要支持 DirectX 11 的显卡和驱动，x64 和 ARM64 都提供安装包。

x64 安装包 8.87 MiB，免安装版是单文件 30.81 MiB（[Release 资产列表](https://github.com/Ray-lea/Argus/releases/tag/v0.7.0)），两种装法共用设置和历史数据。

## 值不值得装

如果你只是想看看 CPU 占用，系统任务管理器够用，装这个是浪费。

如果你经常干这几件事——查端口、查文件占用、事后复盘卡顿、调进程优先级——那它省下的时间是从「再开三个工具」里抠出来的。7.5K Star 里有相当一部分是这批人点的。

项目地址：[github.com/Ray-lea/Argus](https://github.com/Ray-lea/Argus)
官方网站（可直接在浏览器里交互体验界面）：[argustask.com](https://argustask.com/)
下载页：[argustask.com/download](https://argustask.com/download/)

## 参考

- [Ray-lea/Argus 仓库](https://github.com/Ray-lea/Argus)
- [README（中文）](https://github.com/Ray-lea/Argus/blob/main/README.md)
- [更新日志（中文）](https://github.com/Ray-lea/Argus/blob/main/changelog/zh-CN.md)
- [架构文档](https://github.com/Ray-lea/Argus/blob/main/docs/architecture/README.md)
- [系统任务管理器替换机制](https://github.com/Ray-lea/Argus/blob/main/docs/architecture/task-manager.md)
- [AI 访问文档](https://github.com/Ray-lea/Argus/blob/main/docs/guide/settings/ai-access.md)
- [v0.7.0 Release 页面](https://github.com/Ray-lea/Argus/releases/tag/v0.7.0)
- [Argus 官方网站](https://argustask.com/)
