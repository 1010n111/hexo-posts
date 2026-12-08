---
title: Tinsel Alpha：匿名小模型的真实用法，和它今天就要下线的理由
date: '2026-12-08 17:25:00'
categories:
  - 技术笔记
tags:
  - 大模型
  - Agent
  - Vercel AI Gateway
  - OpenRouter
author: ww
abbrlink: 63e3c391
permalink: posts/tinsel-alpha-stealth-model/
---

2026 年 12 月 4 日，一个叫 `stealth/tinsel-alpha` 的模型同时出现在 Vercel AI Gateway 和 OpenRouter 上，免费、1M 上下文、支持工具调用和结构化输出，但没有任何一方说明它是谁训练的。四天之后，也就是今天，OpenRouter 页面上的退役日期到了：`Retiring December 8, 2026`。

一个真正的新模型发布通常会伴随命名实验室、技术报告、基准表和一串 PR 稿。Tinsel Alpha 一样都没有：只有网关的上架页面、一份 changelog，以及一条"prompts 和输出可能被保留"的隐私说明。这种"stealth 上架"在 2026 年已经成了固定套路——大厂在正式发布前拿真流量测一轮，代价是把推理成本补贴出去。

它的价值不在"又一个免费模型"，而在于它把一件事讲得异常直白：**agent 工作流里，规划模型和执行模型应该分开买。**

## 它是谁：一个没有作者的小模型

能确认的事实只有这些：

- 模型 ID `stealth/tinsel-alpha`，provider 显示为 "Stealth"，Vercel 模型页上的 headquarters 是一道横杠，即没有登记机构信息（[Vercel 模型页](https://vercel.com/ai-gateway/models/stealth/tinsel-alpha)）
- 发布 2026-12-04，以 stealth 预览形式免费开放（[Vercel changelog](https://vercel.com/changelog/tinsel-alpha-is-now-available-in-stealth-for-free-on-ai-gateway)）
- 不是开源权重模型：OpenRouter 的模型元数据里 `is_open_weight` 为 `false`，`hugging_face_id` 为空（[OpenRouter 模型 API](https://openrouter.ai/api/v1/models)）
- 参数量、训练数据、训练方均未公开

有第三方媒体在报道里专门点了一句：这是"网关的一次上架，不是某个命名实验室的发布"，changelog、模型页和 Vercel 的推文都没说谁训的（[subagentic.ai 的报道](https://subagentic.ai/posts/tinsel-alpha-ai-gateway/)）。这句话值得抄下来，因为它是判断这类 stealth 模型可信度的第一步——先确认它到底属于谁。

## 规格：不像小模型的小模型

"small model"是官方定位，但规格表一点也不小。下面的数字来自 OpenRouter 的模型元数据接口，可以直接复现：

| 项目 | 值 |
| --- | --- |
| 上下文 | 1,048,576（1M） |
| 最大输出 | 943,718 token |
| 输入模态 | 文本、图片、视频、文件（PDF）、音频 |
| 输出模态 | 纯文本 |
| 价格 | 输入/输出均为 0（预览期） |
| 支持参数 | `tools`、`tool_choice`、`structured_outputs`、`response_format`、`reasoning`、`reasoning_effort` |
| 推理 | `mandatory: true`，可用档位仅 `max`，默认 `max` |

两点值得单独拎出来。

**第一，1M 输入配 94 万输出，这个比例很奇怪。** 长上下文模型的输出上限通常远小于输入上限——长输出的自回归成本很贵，而多数请求也用不完。Tinsel Alpha 把输出上限拉到 94 万，说明它被设计来干"一次性吐出整文件"的活——重写一个长文件、从一坨日志里抽结构、把整份 PDF 转成表格。这跟"高吞吐执行工人"的定位是一致的。

**第二，它的 reasoning 是强制的，而且只有 `max` 一档。** 这跟"小模型不推理、只执行"的常见印象相反：它内部一定有思考过程，你不能关掉它，也不能调低档位。对调用方意味着两件事——延迟下限被推理吃掉一部分；`max_tokens` 要给思考内容留预算，不能按纯输出估。

## 用法：把规划交给大模型，把执行压给它

Vercel 给的推荐姿势非常具体：大的推理模型负责拆任务、做方案，Tinsel Alpha 负责局部改代码、调工具、从长文档里捞信息、做校验（[changelog](https://vercel.com/changelog/tinsel-alpha-is-now-available-in-stealth-for-free-on-ai-gateway)）。这个分工在成本上成立的前提是：执行步骤的数量远多于规划步骤；而 agent 工作流恰恰是这样的——一次规划可能拆出几十次读文件、改一行、跑一次检查。

接入方式覆盖了主流四种协议，这一点比模型本身更实用：

```ts
import { streamText } from 'ai';

const result = streamText({
  model: 'stealth/tinsel-alpha',
  prompt: '提取源码里所有 TODO 注释和行号',
});
```

- Vercel 侧：AI SDK、OpenAI 兼容的 Chat Completions 与 Responses API、Anthropic 兼容的 Messages API，以及 `npx vercel ai-gateway setup` 之后直接在 Claude Code / Codex / Cursor 里选它
- OpenRouter 侧：`/api/v1/chat/completions`、`/completions`、`/messages`、`/responses` 四个端点都通，模型 ID 直接写 `stealth/tinsel-alpha`

对已经在跑 Claude Code 之类工具的人，这意味着换模型只是改一个字符串——`npx vercel ai-gateway setup` 之后在 agent 里选 `stealth/tinsel-alpha` 就行，不需要改代码。

## 真实流量暴露了它的用途

OpenRouter 的模型页会列出"哪些公开应用往这个模型发了最多 token"，这份榜单比任何营销文案都诚实。按页面数据，Tinsel Alpha 上线四天的调用量排名是：

1. **Hermes Agent**（Nous Research 的开源自改进 agent）——162B token
2. **omp**——65.6B token
3. **Nous Research API**——36.9B token
4. **DeepSeek Harness**——23B token
5. **ZCode**（z.ai 的编码 agent）——21.4B token

清一色的 agent 框架，没有一个聊天应用（[OpenRouter 模型页](https://openrouter.ai/stealth/tinsel-alpha)）。四天里单个框架就灌了 1620 亿 token 进去——这个量级说明它被当成循环里的耗材在用，而不是拿来当主力对话模型。同时这也解释了为什么这类 stealth 模型愿意免费：真实 agent 流量是极好的评测集，比任何静态 benchmark 都贵。

## 免费的真实代价

三个必须写清楚的限制：

**不保证零数据留存。** Vercel changelog 原话是 "Tinsel Alpha does not support Zero Data Retention"，模型页补了一句 prompts 和 outputs 可能被 provider 保留。OpenRouter 的说法稍微具体一点：可能被保留、但不用于训练，其余受 Stealth Model Terms 约束。两家口径的差异在于"保留用途"，不在"是否保留"——对处理客户代码、敏感文档的场景，这条线就是不能碰。

**欧盟区域内路由不可用。** OpenRouter 明确写了 `stealth/tinsel-alpha` 目前不走 EU in-region routing（[llms.txt](https://openrouter.ai/stealth/tinsel-alpha/llms.txt)）。有数据驻留合规要求的团队，这条直接判死。

**它今天下线。** OpenRouter 元数据里的 `expiration_date` 是 `2026-12-08`，页面顶部也挂着"Requests stop after this date"。stealth 预览的周期由提供方单方面决定，四天也算一个完整周期。把它写进生产链路的人，要么已经做好了随时切走的准备，要么就等着某个早上开始报 404。

## 速度数据互相对不上，这本身是信息

同一个模型，三处给出的性能数字差了一个数量级：

| 来源 | 延迟 | 吞吐 |
| --- | --- | --- |
| Vercel 首次报道时 | 4.3 s | 125 tok/s |
| Vercel 模型页（本次抓取） | 2.7 s | 295 tok/s |
| OpenRouter 模型页（P50） | 13.23 s | 20 tok/s |

差异大概率来自测量口径：Vercel 表格里的数字是 provider 自报，OpenRouter 的是自己代理侧量的端到端 P50，中间还叠了推理强制开启带来的思考时间。同一模型能差到这个程度，说明**选模型时看厂商表格没有意义，必须在自己链路上量**——尤其是延迟敏感的场景，13 秒和 2.7 秒是完全不同的产品体验。

顺带一提，OpenRouter 上这个 provider 的可用性数据是 3 天 99.27%、24 小时 99.58%，而 Vercel 刚上架时 uptime 栏位显示"Not enough data"，现在能显示 100% 了。免费预览期通常伴随排队和限流，这些数字参考价值有限。

## 结论：这类模型该怎么看

Tinsel Alpha 值得关注的不是它本身——它已经下线了——而是它示范的三种做法：

**规划与执行分层，是当下 agent 成本结构里最有效的杠杆。** 大模型每拆一步，执行层要跑十步；把执行层换成便宜两个数量级的模型，总账单立刻掉一个档位。前提是执行层要能扛住工具调用和长上下文，Tinsel Alpha 的规格表就是照这个前提写的。

**网关正在变成模型的真正分发渠道。** 同一个模型 ID 在 Vercel 和 OpenRouter 同时出现，四种协议全兼容，换模型只改字符串。模型本身的品牌在弱化，网关的兼容层在变成事实标准。

**"免费"在 stealth 预览里的含义要精确读。** 价格是 0，代价是数据可能被保留、区域路由缺失、以及随时可能消失。判断一个预览能不能进生产，看的不是价格，是那三行小字。

最后一个观察：一个四天生命周期的匿名模型，能被 agent 框架用掉几千亿 token，却没有任何人能说出它是谁训的。这说明 2026 年的模型供给侧已经宽到——**你不认识训练方，也能放心把执行层交给它**，只要你不往里面塞不该塞的东西。

## 参考

- [Tinsel Alpha — Vercel AI Gateway 模型页](https://vercel.com/ai-gateway/models/stealth/tinsel-alpha)
- [Tinsel Alpha is now available in stealth for free on AI Gateway — Vercel Changelog](https://vercel.com/changelog/tinsel-alpha-is-now-available-in-stealth-for-free-on-ai-gateway)
- [Tinsel Alpha — OpenRouter 模型页](https://openrouter.ai/stealth/tinsel-alpha)
- [Tinsel Alpha — OpenRouter 调用指南（llms.txt）](https://openrouter.ai/stealth/tinsel-alpha/llms.txt)
- [OpenRouter 模型元数据 API](https://openrouter.ai/api/v1/models)
- [Vercel lists stealth model Tinsel Alpha free on AI Gateway — subagentic.ai](https://subagentic.ai/posts/tinsel-alpha-ai-gateway/)
