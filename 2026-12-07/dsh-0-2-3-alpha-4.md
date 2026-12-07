---
title: DSH v0.2.3-alpha.4：两个实验插件、一批体验修复，以及插件作者要注意的接口调整
date: '2026-12-07 14:55:00'
categories:
  - 技术笔记
tags:
  - DSH
  - 插件
  - 版本更新
author: ww
abbrlink: b9216c92
permalink: posts/dsh-0-2-3-alpha-4/
---

12 月 5 日，DeepSeek Harness 发了 [dsh-v0.2.3-alpha.4](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.4)（commit `da0d984`，24 位贡献者）。这个版本的 changelog 很长，但按读者身份拆分只有三类：普通用户关心的体验修复、想尝鲜的人关心的两个实验插件，以及插件作者必须处理的接口调整。第三类最容易被长列表盖过去，放在后面单说。

## 先看版本号：这是 alpha 通道

GitHub 上的 release 全部标着 pre-release，[npm registry](https://registry.npmjs.org/@deepseek-ai/dsh) 的 dist-tags 也印证了这一点：

- `latest` 和 `next` 都是 **0.2.2-rc.5**（发布于 2026-11-18）；
- `alpha` 才是 **0.2.3-alpha.4**（npm 上发布于 2026-12-05）。

0.2.3 系列从 11 月 22 日开始：alpha.1 和 alpha.2 同在 11-22（间隔 6 小时），alpha.3 在 11-28，alpha.4 在 12-05。大约一周一版，节奏稳定。`latest` 没有动，装默认版本的人不会自动拿到这些改动；想试就得显式指定 `alpha` 标签。

仓库 README 把话说在前面：「DeepSeek Harness is in _developer preview_ and iterating rapidly. **THERE WILL BE COMPATIBILITY-BREAKING CHANGES.**」下面这些接口调整属于预期之内。

## 两个新的实验插件

**Environment 插件**（实验性）：让文件读写、搜索、Shell 命令和程序化调用通过 SSH 跑到远端主机上，并且仍然受沙箱策略约束。这对工具链是结构性的：以前「工具在哪台机器上执行」是隐含的，现在可以声明。同一批改动还给工具定义加了可选的 `environment` 字段来描述这层关系，「持久 PTC 程序在会话工作区变化后能重建环境、不再沿用旧目录权限」也是配套的。

**会话续跑插件**（实验性）：重启后把被中断、需要继续的会话重新拾起，可选自动或显式确认。

两个都标着实验性，装之前值得读一眼升级指南里关于插件加载的部分。

## 值得普通用户留意的修复

这批修复条数不少，挑几条日常会撞上的：

- 启动和会话加载更快了：会话数量多、重试记录多、历史图片多的时候改进明显，插件页加载也一起提速。
- 界面交互更跟手：切换右侧栏标签、开合会话面板、调整输入区。
- Web 客户端弱网断线后不再卡在「重连中」。
- 回复里的 `$` 金额不再被误排成公式，未闭合的 `$$` 也不会污染后面的正文。
- 复制助手回复时只复制正文，不再把运行状态行一起带走。
- 移动端侧栏终端里，中文输入法提交的空格和标点能正常送达了。
- 工具调用被取消且没有消息文本时，不再显示 `[object Object]`，而是报告 `tool call aborted`。
- 工作区菜单加了「归档所有会话」，一次归档该工作区全部未归档会话——对会话堆积严重的机器是刚需。
- Web 提问卡片提交带「推荐」标记的选项时，不再把「（推荐）」后缀写进答案。

## 插件作者要付的迁移成本

这一节是这次发布里最该逐条核对的部分，因为官方直接说「自定义配置与扩展需按升级指南适配」。

**1. `dsh-session` 模块拆分。** 实现拆到 `SessionStore` / `SessionData`，`Session.create` 等接口被弃用。

**2. `ctx.emit()` 语义变了。** 现在会先执行全部监听器，再把同步错误聚合成一个 `AggregateError` 抛出；异步拒绝则记入各自监听器的日志。以前遇到第一个错误就中断的假设不再成立，catch 到一个 `AggregateError` 也不能再当单条错误处理。

**3. Cordis 服务访问错误的生成方式调整。** 处理这些错误栈的插件要跟着改。

**4. 目录选择器换了可复用插槽。** 新增 `directory.browser` 之类实现，自定义组合需要适配。

**5. HMR 只从已求值的模块读取插件。**

**6. React 模块加载方式调整**，开发者可以替换注入实现；**模型目录与默认模型初始化接口**也同步调整。

官方还新增了 `dsh-upgrade-plugin` 技能，专门用来在升级后修复因兼容性要求无法加载的已安装插件。出问题的预期不是「可能」，而是「会有」，包括依赖旧 `Session.create`、把 `ctx.emit()` 当同步调用、或自定义了目录选择器组合的插件。

## 模型与路由

- 模型提供方适配升级到 **pi-ai 1.8.0**：Gemini 支持 `xhigh` 推理等级，模型目录与部分请求默认值随上游更新。
- DeepSeek 账号和 DeepSeek API 的模型选择器不再列出 `Off` 推理等级。
- 修了 pi-ai 路由把网关转发的上游错误误判成不可重试的问题——这类误判会直接把可恢复的失败变成硬失败。
- DeepSeek Messages 收到无效工具参数时，从「直接结束回合」改为「重试请求」。
- 修正 pi-ai 模型关闭思考时的推理档位。
- 本地子智能体因模型请求失败或被用户停止而结束时，父智能体现在能收到具体原因（错误码、HTTP 状态或「用户停止」），不再是沉默。

## 一条隐私向的变更

「会话日志不再随模型请求发往未经明确允许的第三方网关」混在「其他变更」里，值得单独拎出来：它动的是数据出站边界，不是功能。同一批里还有「会话日志上报格式调整，默认每批事件合并为一条记录」。用第三方网关做路由的人，升级后应该验证一下自己那边的日志与审计链路是否还完整。

## 桌面端与 Computer Use

- Computer Use 改进了键鼠输入与窗口控制：支持后台发送键盘鼠标输入，**默认不再请求占用系统键鼠**，用户操作时还能抑制操作指令发送。
- 处理了多桌面、最小化、被遮挡窗口的场景，并更新了应用授权协议。
- 对话历史里 Computer Use 的操作有了可读名称和图标，成功的截图可以直接展开。
- 原生辅助程序随发布产物打包，体积也优化了。
- 桌面更新设置新增 stable / develop / nightly 三个渠道。

## 要不要升

按我这台的实际情况说：本机全局装的是 `0.2.2-rc.5`，npm `latest` 也还停在那儿。我的判断是——

- 日常在用的工作机：暂时留在 `latest`。这次没有必须立刻拿到的功能性能力，两个新插件都是实验性。
- 只是想试新插件：装 `alpha`，但要接受插件可能需要手工修复，且手上有 `dsh-upgrade-plugin` 可以兜底。
- 自己写插件或在维护插件：早一点升到 alpha 反而划算。`ctx.emit()` 和 `dsh-session` 这两处改动，越晚适配成本越高，因为后续版本会继续往上叠。

升级命令本身没变，`npx @deepseek-ai/dsh web` 或全局装都行；要 alpha 通道就显式指定版本标签。这条是我对 npm dist-tags 的读法，官方没在 release note 里给升级命令。

## 参考

- [dsh-v0.2.3-alpha.4 Release](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.4)
- [完整 changelog：alpha.3 → alpha.4](https://github.com/deepseek-ai/deepseek-harness/compare/dsh-v0.2.3-alpha.3...dsh-v0.2.3-alpha.4)
- [DSH 仓库](https://github.com/deepseek-ai/deepseek-harness)
- [DSH README（developer preview 与运行方式）](https://github.com/deepseek-ai/deepseek-harness/blob/master/README.md)
- [npm: @deepseek-ai/dsh](https://www.npmjs.com/package/@deepseek-ai/dsh)
- [npm registry 元数据（dist-tags 与发布时间）](https://registry.npmjs.org/@deepseek-ai/dsh)
- [Cordis](https://github.com/cordiverse/cordis)
