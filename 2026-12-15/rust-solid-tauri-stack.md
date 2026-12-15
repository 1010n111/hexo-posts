---
title: Rust + Solid：高上限技术栈的边界、代价与工程骨架
date: 2026-12-15 09:58:00
categories: 技术笔记
tags:
  - SolidJS
  - Rust
  - Tauri
  - Wasm
  - 技术选型
author: ww
abbrlink: e7479c03
permalink: posts/rust-solid-tauri-stack/
---

问到"Rust + Solid"这个组合时，常有两个不相干的问题被捆在一起：这条栈的性能与安全上限有多高，以及 AI 辅助编程能不能扛住它。两个问题都有答案，但答案不一样，混着聊就变成了信仰之争。

先把名词钉住。这里的 Solid 指 SolidJS，一个真正吃细粒度响应式的 UI 框架，不是智能合约语言 Solidity。Rust 出现在两个位置：桌面端用 Tauri 把 WebView 包成本地应用，重计算放进 Rust 后端；浏览器里用 wasm-bindgen 和 wasm-pack 把 Rust 编成 WASM 交给前端调用。

结论先给：这是一条上限很高、但对人和对模型都提要求的路线。它适合本地工具、对包体积和渲染性能敏感的应用、以及需要把性能敏感逻辑下沉的原生壳子；它不适合需求还在剧烈变化的业务后台，也不适合团队里没人能读懂 Rust 编译错误的场景。比"用 Rust + Solid"这个标签更值得带走的，是把边界、版本和禁止项写死在工程骨架里的做法。

## Solid 2.0 换掉的不只是 API

Solid 2.0 在 2026 年 11 月 16 日发布稳定版，代号 The Long Hold。按官方发布说明，API 冻结后 14 周内跑了 23 个 RC，合并 971 个 PR，关闭 753 个 issue。从这组数字看，2.0 是执行模型层面的重写，不是小版本迭代。

变化最大的一处是异步进入响应式图。计算可以返回 Promise 或 async iterator，下游自动接管，竞态由框架处理，失败的乐观更新会回滚。官方同时给出了 `live()` 用于服务端函数的长连接流式传输。这意味着过去围绕 `createResource` 搭的那套加载、刷新、竞态防护逻辑，在新模型里没有对应物了：`createResource` 本身就在移除名单里，和它一起被拿掉的还有 `batch`、`startTransition`、`on`、`produce`、`createComputed`、`createMutable`。资源请求改写成异步 memo：

```ts
// Solid 1
const [user] = createResource(userId, fetchUser);

// Solid 2
const user = createMemo(() => fetchUser(userId()));
```

首屏未就绪的读取交给 `Loading` 边界，它负责分支就绪与 fallback，内容渲染后新的更新会被挂起，保持已提交内容可见。

第二处是 effect 拆成了两段。Solid 1 里 `createEffect` 一个回调同时负责订阅和副作用，Solid 2 把它拆成"compute 只读、effect 只写"：

```ts
createEffect(
  () => title(),
  (value) => {
    document.title = value;
  }
);
```

compute 函数负责追踪依赖，禁止产生应用写入；effect 函数不追踪，可以做命令式操作，并且只能返回清理函数。

第三处容易被忽略，但对调试影响最直接：组件函数只运行一次，只有 tracking scope 内的读取才会订阅。在组件体里直接读响应式值不会带来更新，开发构建会打出 `Reactive value read directly in <LineItem> will not update.` 这类警告。同时 setter 的写入被暂存，在 microtask 里批量落地，写完之后立刻读拿到的是旧值，需要同步值时要显式 `flush()`；在 memo 里写 signal 会直接抛 `REACTIVE_WRITE_IN_OWNED_SCOPE`。这些语义在[响应式文档](https://docs.solidjs.com/concepts/reactivity)里写得比 1.x 清楚得多，代价是既往经验里"看起来能跑"的写法开始报错了。

依赖位置也重新划过。store 相关 API 从 `solid-js/store` 挪进 `solid-js`，`render`、`hydrate` 挪到 `@solidjs/web`，`jsxImportSource` 要写成 `@solidjs/web`，Vite 插件从 `vite-plugin-solid` 换成 `@solidjs/vite-plugin`。迁移指南把这些列成了一张对照表，但真正的坑不在导入路径上：元框架的状态还没跟上。`@solidjs/start` 最新是 2.2.5，而[官方迁移说明](https://docs.solidjs.com/migration/from-solid-start)写得很直白，已发布的 SolidStart 2 运行在 Solid 1 上、不支持 Solid 2，不要往现有 SolidStart 应用里装 Solid 2。想在 Solid 2 上用元框架，走的是 `@solidjs/vite-plugin` 3 的 start mode 和 `solid-v2` 系列模板，不是 SolidStart。

截至 2026 年 12 月 15 日，npm 上 `solid-js` 最新为 2.0.5，`@solidjs/vite-plugin` 3.0.1，`@solidjs/router` 2.0.1，1.x 线继续以 `v1-latest` 维护在 1.9.21。UI 库这边，[Kobalte](https://kobalte.dev/docs/core/overview/introduction) 2.1.1 明确写着自己"Built for Solid 2.0"，要求 `solid-js` 和 `@solidjs/web` 都是 `^2.0.0`；还在 Solid 1 上的项目只能停在 Kobalte 0.13.x。

## Tauri 的权限模型与体积账

Tauri 2.0 在 2024 年 10 月 2 日 GA，用 permissions、scopes、capabilities 三件套替换了 1.x 的 allowlist：permissions 开关命令，scopes 校验参数，capabilities 把两者绑到具体的 window 或 webview 上。

[capabilities 的行为](https://v2.tauri.app/security/capabilities/)值得单独说，因为它和"权限最小化"这句口号的直觉相反：`src-tauri/capabilities/` 目录里的 capability 文件默认全部启用，只有当你在 `tauri.conf.json` 的 `app.security.capabilities` 里显式列出时，构建才只认列出的那些。所以"我什么都没配"不等于"最小权限"，反而是全部放开。远程页面要访问命令，还需要配 `remote.urls`，官方同时老实承认 Linux 和 Android 上无法区分 iframe 与窗口发起的请求。

官方文档也把安全边界画清楚了：它不保护恶意 Rust 代码，不兜底过松的 scope，不校验命令实现里写错的 scope 判断，WebView 的 0day 与供应链攻击同样不在覆盖范围内。换句话说，Tauri 给的是结构，判断仍然在人手上。

体积主要靠两处配置。[官方方案](https://v2.tauri.app/concept/size/)是在 release profile 里打开 `codegen-units = 1`、`lto = true`、`opt-level = "s"`、`panic = "abort"`、`strip = true`，再用 `"build": { "removeUnusedCommands": true }` 把没在 ACL 里放行的命令裁掉。后一项要求 `tauri` 2.4、`tauri-build` 2.1、`tauri-plugin` 2.1、`tauri-cli` 2.4 以上。相比 Electron 要带一整套运行时，Tauri 直接复用系统 WebView，这也是本地小工具场景偏向它的原因。

版本上，截至 2026 年 12 月 15 日，`@tauri-apps/cli` 与 crates.io 上的 `tauri` 都是 2.13.1（CLI 于 12 月 12 日更新），3.0 还在 alpha 线上，最新是 3.0.0-alpha.7（12 月 13 日）。这一轮 alpha 的头条改动是把 WebView runtime 从 core crate 里拆出去，属于第三方分析，官方尚未把迁移方案写全，因此生产项目不应基于 3.0 设计。

前端接入方面，[create-tauri-app](https://github.com/tauri-apps/create-tauri-app) 提供 `solid` 和 `solid-ts` 模板，Vite 侧按普通 Vite 项目接即可，Tauri 官方文档没有 Solid 专页。

## AI 在这里是杠杆，也是放大器

这条栈在 AI 辅助下有两类实在的收益，也有三类反复出现的失败。

收益方面，Solid 的 API 是显式的，没有 hooks 顺序规则，没有闭包陷阱那套隐式约定，模型不太容易在"什么时候重新渲染"上翻车。更关键的是它把诊断做成了反馈回路：Solid 2 的开发构建用稳定错误码加源码位置报告响应式问题，还会抓失控的 effect 和瀑布式请求，官方明确说这套东西的目标读者包括写代码的 agent。Rust 那边，编译器就是免费的代码评审，所有权、借用和 `Send + Sync` 把一整类并发错误挡在运行之前。UI 层由 TypeScript 兜住类型，边界两侧的结构体靠 serde 对齐，模型幻觉很容易在编译期暴露。

失败方面，第一类是版本记忆错位。模型对 Solid 的印象停在 1.x，会自然地写出 `createResource`、单回调 `createEffect`、`batch`、`produce`，这些在 2.0 里要么移除要么改了签名；也会把 `render` 从 `solid-js/web` 引入，把 store API 从 `solid-js/store` 引入。第二类是生态配套错配，比如把 Solid 2 装进 SolidStart 项目，或者沿用 Kobalte 0.13 要求的老 peer 依赖。第三类在 Rust 侧：能编译但设计可疑的方案，`Arc<Mutex<_>>` 一把梭、到处 `clone` 换取借用检查过关、硬拗生命周期。这些都不是语法错误，编译器和单元测试都不会说话。

把三类失败并列起来看，结论很朴素：关键不在模型能不能写 Rust + Solid，而在团队能不能给出一个它不容易跑偏的边界。边界越具体，AI 的收益越接近杠杆；边界越模糊，它越是把既有缺陷放大。

## 什么时候该选，什么时候不该

适合的信号比较集中：做本地消费级工具、本地 AI 客户端或 MCP 客户端，需要读写本地文件、调用系统能力、又要保持界面流畅；界面渲染重、列表长、交互密集，性价比明显；要把解析、编解码、代理转发、本地推理这类逻辑下沉；不愿意为 Electron 的运行时体积买单。

不该选的信号同样集中：业务规则周周变、靠现成组件库堆速度的后台系统；团队里没人能在 Rust 编译报错面前站得住；核心诉求是 SSR 与元框架全家桶，而 Solid 2 的元框架还在 1.x 上，这个时间差不是靠提示词能补的。

中间地带更常见：Solid + TypeScript 管页面、表单、状态、路由，Rust 只吃性能敏感、安全敏感、本地资源访问的那一小块，其余业务逻辑照旧用 TS 快速堆。这条分工能让收益立刻可见，也让 AI 的出错范围被限制在可控的几个 command 里。

## 骨架怎么定

如果决定动手，先定死工程骨架，别急着写业务。经验上它只需要回答四组问题。

结构上，monorepo 以 Tauri 根为仓库根，`./web/` 放前端，`./src-tauri/` 放 Rust，用 pnpm workspace 串起来，`pnpm dev` 同时拉起前端 dev server 和 `tauri dev`。

边界上，前端只负责 UI、表单、状态与路由，所有本地能力统一经 `invoke` 调用；Rust 负责系统敏感操作与重计算，自己校验参数与权限；禁止用全局变量做跨层状态同步。

规范上，Solid 侧只用 `createSignal`、`createMemo`、`createEffect`，不许带 React hooks 思维；Rust 侧统一用 `anyhow`，每个 command 独立模块，入参用 serde 结构体，基础日志不能省。

版本上，把具体版本号写进骨架，而不是写"最新稳定版"。这一条最值得单独强调：版本一旦留白，模型就会用训练语料里的记忆填空，而它记住的往往是 Tauri v1 和 Solid 1 的写法，包括已经废弃的 `allowlist`、`createResource` 和单回调 effect。

这些都要落成可执行的禁令而不是概念：不要 Electron，不要把 React 习惯搬过来，不要前端裸调系统 API，不要用 Tauri v1 的过期 API，不要把业务逻辑堆进 Rust。

剩下的交给模板：一份能直接贴进对话的主提示词，一份让模型交付前自查的清单，再加三条按需叠加的增量指令。

## 完整的提示词模板

骨架的四个问题要落成能直接喂给模型的东西，下面这份主提示词就是可用的起点。版本基线里前端给了 A、B 两条路线，选一条并在全仓库统一，别混着用。

```text
你是资深全栈工程师。为一个新项目搭建工程骨架：前端 SolidJS，桌面外壳 Tauri v2，重计算与本地能力用 Rust。
先输出目录树，再按文件给出完整代码，最后写 README 初始化步骤。不要省略任何文件。

1. 技术栈与版本基线
- Tauri v2：tauri 2.13.x、@tauri-apps/cli 2.13.x，禁止使用 Tauri v1 的任何 API
- 前端二选一，选好后全仓库统一：
  A) solid-js 2.0.x + @solidjs/vite-plugin 3.x（Solid 2 路线，不要引入 SolidStart）
  B) solid-js 1.9.x + @solidjs/start 2.x（SolidStart 2 路线，不要安装 solid-js 2）
- 包管理 pnpm + workspace；Rust 用 stable，不用 nightly
- 依赖只允许：solid-js、路由库（A 路线 @solidjs/router 2.x）、serde、serde_json、anyhow

2. 目录结构
仓库根即 Tauri 根，./web/ 放前端，./src-tauri/ 放 Rust，根目录放 pnpm-workspace.yaml

3. 边界规则
前端只负责 UI、表单、状态、路由；所有本地能力统一走 invoke('xxx_command')；
Rust 负责系统敏感操作与重计算，并自行校验参数与权限；
禁止用全局变量做跨层状态同步；业务逻辑留在前端，不要堆进 Rust。

4. 代码规范
Solid：只用 createSignal / createMemo / createEffect，禁止 useState/useEffect/useContext 思维；
createEffect 必须拆成 compute 与 effect 两段，compute 只读、effect 只写；
异步数据用 async memo（A 路线），不要用 createResource；
不要在组件体里直接读响应式值。

Rust：错误统一 anyhow；每个 command 独立模块；入参用 serde 结构体；
生产路径禁止 unwrap/expect；加基础日志。

5. 工程配置
web 侧 Vite 插件按选定路线配置；tauri.conf.json 里权限最小化，
capabilities 在 app.security.capabilities 中显式列举，不要依赖目录默认全开；
pnpm scripts：dev、build、lint、typecheck、tauri。

6. 示例 Demo
一个按钮调用 Rust command 读取前端传入路径的本地文本文件，结果显示在页面上；
一个 createSignal + createMemo 的派生示例（同一份状态算出两个视图值）。

7. 交付物
目录树、每个文件的完整内容、初始化与启动步骤、架构与调用链说明。

8. 禁止行为
禁止 Electron；禁止 React hooks 思维；禁止前端裸调 fs / shell 等系统能力；
禁止 Tauri v1 API（allowlist 等）；禁止把业务逻辑堆进 Rust；禁止省略文件与用省略号占位。

9. 输出格式
先目录树，再按文件输出代码块并在首行注明文件路径，最后 README 初始化步骤；不要复述需求。
```

模型交付时让它自己过一遍下面这份清单，比事后人工挑错省时间：

```text
交付前逐条自查，每条回答“是/否”，答“否”就先改代码再重新回答：
1. 依赖是 Tauri v2 吗？有没有残留 v1 的 allowlist 或旧 API？
2. 前端没有 useState / useEffect / useContext？
3. 每个 invoke('x') 都能对上 #[tauri::command] fn x？
4. capabilities 是显式列举而非目录默认全开？权限里没有通配符？
5. pnpm workspace 同时串起 web 与 src-tauri，pnpm dev 能一起拉起前端和 tauri dev？
6. 前端 try/catch 与 Rust 的 Result/anyhow 对齐？生产路径没有 unwrap？
7. serde 结构体字段与前端传参类型逐一对齐？可选字段用 Option？
```

骨架跑通后再按需叠加能力，每次只加一层：

```text
新增 ./wasm-calc 子包：Rust + wasm-bindgen + wasm-pack，只做纯计算，不碰系统调用和网络。
导出 haversine(lat1, lon1, lat2, lon2) 返回两点距离（公里），给出构建脚本与前端调用示例。
不要改动现有 tauri command。注意 wasm-bindgen 与 wasm-pack 版本配套
（2026-12-15 时为 wasm-bindgen 0.2.130、wasm-pack 0.15.1）。
```

```text
在 Rust 侧新增 MCP 客户端模块，作为独立的 tauri command 暴露：
connect / list_tools / call_tool，带超时、重试与参数校验，
工具列表与调用结果用 serde 结构体返回。前端用 signal 保存连接状态，
失败要有可见错误提示。不要引入 Tauri v1 API。
```

```text
把 web 改成 SSR 模式。服务端运行环境不能直接调用 tauri command，只能在客户端 invoke；
明确列出需要 hydration 边界的组件和改造后的文件清单，不要伪造服务端可用的本地能力。
```

两个坑来自顺序。一是别在骨架没跑通的前提下叠加增量，环境问题和生成质量会纠缠在一起，排查成本翻倍。二是别指望模型自己纠正风格漂移，一旦输出里出现 `useEffect` 或 `createResource`，用一句"全部改成标准 Solid 响应式写法，禁止 useEffect/useState 思维"把它拽回来，比反复解释原理有效。

## 最后

Rust + Solid 不是通用最优解，它是一条有明确适用区的路：前端细粒度、后端可下沉、体积与安全敏感，三个条件至少命中最少两个才值得上。它之所以在 AI 时代变得可用，靠的是这条栈足够硬的反馈：Solid 2 把响应式错误编码成可定位的诊断，Rust 把并发错误挡在编译期，Tauri 把权限写成可审计的配置文件。把版本基线、模块边界、禁止项和自查清单一起写进骨架，人只需要判断架构，模型负责填实现。

## 参考

- [Solid 2.0 发布说明（GitHub Release）](https://github.com/solidjs/solid/releases/tag/solid-js%402.0.0)
- [Solid 响应式语义](https://docs.solidjs.com/concepts/reactivity)
- [Solid 1 → 2 迁移指南](https://docs.solidjs.com/migration/from-solid-1)
- [SolidStart 迁移说明](https://docs.solidjs.com/migration/from-solid-start)
- [Kobalte 文档](https://kobalte.dev/docs/core/overview/introduction)
- [solid-js on npm](https://www.npmjs.com/package/solid-js)
- [Tauri 2.0 发布公告](https://v2.tauri.app/blog/tauri-20/)
- [Tauri Capabilities 文档](https://v2.tauri.app/security/capabilities/)
- [Tauri 应用体积优化](https://v2.tauri.app/concept/size/)
- [create-tauri-app](https://github.com/tauri-apps/create-tauri-app)
- [tauri on crates.io](https://crates.io/crates/tauri)
- [Model Context Protocol 简介](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)
