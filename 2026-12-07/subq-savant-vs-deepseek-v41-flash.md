---
title: 4M 上下文能不能当生产力？SubQ Savant 1.4 与 DeepSeek V4.1 Flash 的选型账
date: '2026-12-07 14:20:00'
categories:
  - 技术笔记
tags:
  - LLM
  - 长上下文
  - SubQ
  - DeepSeek
  - 模型选型
author: ww
abbrlink: e15bdc41
permalink: posts/subq-savant-vs-deepseek-v41-flash/
---

4M token 的上下文窗口，是「把整个仓库塞进去」的许愿，还是「等 132 秒才吐出第一个字」的代价？SubQ Savant 1.4 和 DeepSeek V4.1 Flash-1017 正好代表两条不同的路：一条改注意力算法，一条压 KV 缓存。这篇文章把两边的官方数字、独立实测和真实账单摆在一起，回答一个很具体的问题——什么时候值得吃这 4M。

## 两边到底是什么

先把事实对齐，避免拿不同口径的数字互相比。

| 维度 | SubQ Savant 1.4 | DeepSeek V4.1 Flash-1017 |
| --- | --- | --- |
| 上下文 | 4,194,304 token（输入输出共享） | 1M token |
| 最大输出 | 官方未单独标注，与输入共享窗口 | 384K |
| 权重 | 不开放 | MIT，可本地部署 |
| 多模态 | 官方材料未涉及视觉 | 原生图像理解 |
| 输入价 / 1M | $0.10 | 峰时 $0.30，谷时 $0.15（缓存未命中） |
| 缓存输入 / 1M | $0.01 | 峰时 $0.006，谷时 $0.003 |
| 输出价 / 1M | $0.50 | 峰时 $1.20，谷时 $0.60 |
| 推理控制 | 常开，low / high / max | 思考/非思考可切，强度 1–100 |

Savant 的数据来自 [Subquadratic 发布公告](https://subq.ai/introducing-subq-savant) 和 [定价页](https://subq.ai/pricing)；窗口大小、温度固定为 1、限流（250 请求/分钟、5M 输入 token/分钟、10 并发）这些细节来自[独立评测](https://news.sulat.com/2026/12/07/subq-savant/)。DeepSeek 一侧来自[官方定价与模型说明](https://api-docs.deepseek.com/quick_start/pricing.md)和 [Hugging Face 模型卡](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash)。

一个容易踩的坑：所谓 `subq-savant-1.4-free` 并不是一个独立免费模型，而是 OpenCode 等渠道的限时免费通道，带额度和速率限制，且标注了非零数据保留（Not ZDR）。免费额度用完就只能走付费 API，[实测者就是在免费额度耗尽后全程用付费接口跑完的](https://news.sulat.com/2026/12/07/subq-savant/)。

## 4M 是怎么来的：两条完全不同的技术路线

Savant 的核心是 SSA（Subquadratic Sparse Attention，次二次稀疏注意力）。它不是固定的滑动窗口或分块稀疏，而是按内容为每个 query 动态挑选真正需要关注的位置，选择过程与注意力计算都随序列长度线性增长，同时保留访问任意远处位置的能力。官方给出的数字是：4M token 时，单注意力层 prefill 的 FLOPs 比稠密 GQA 少 **575 倍**，128K 时这个数字是 23 倍，且差距随长度继续拉大（见[技术说明](https://subq.ai/how-ssa-makes-long-context-practical)）。

关键在于它是**原生可训练**的。绝大多数长上下文方案是给训好的稠密模型打稀疏补丁，Savant 直接在百万级序列上训练，让路由和位置表征一起收敛——这是「有效长上下文」和「形式上长窗口」的分界线。

DeepSeek 走的是另一条路：不追求把窗口推到极致，而是在 1M 内把成本压到极低。按[官方模型卡](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash)，552B 主干参数的 MoE 采用因果编码器-解码器结构，prefill 每 token 只激活 8B、decode 激活 16B；CSA2 稀疏注意力按层复用 KV 和 Top-K 索引，主 KV 用 FP4 缓存，把全局 KV 压到 **890 字节/token**，约为上一代的四分之一。换句话说，Savant 省的是注意力计算，DeepSeek 省的是 KV 显存。

两条路线的取舍也很直白：Savant 敢说 4M，代价是私有实现、没有权重、没有视觉；DeepSeek 只到 1M，但开源、多模态、便宜。

## 官方数字 vs 实测数字

这一节的差距是全文最值得读的部分。

Subquadratic 宣称 Savant 在 4M 输入下首 token 45.00 秒、1M 下 10.28 秒，输出吞吐 386 tokens/s。独立评测作者在同一台普通机器（4 核 16GB）上实测：

- 首 token 等待：128K 约 3.3 秒，1M 约 **47 秒**（官方称 10.28 秒），3.5M 约 **132 秒**；
- 输出速度：**57–109 tokens/s**，官方称 386；
- 藏针测试：从 128K 到 3.5M，三轮问题（代号、跨文档拼接、多份配额求和）**全部答对**。

所以结论不是「官方吹牛」，而是「能力兑现了，速度没兑现」。等待时间随输入线性爬升这件事，跟 SSA 的线性复杂度是一致的；官方那个 10.28 秒更像是特定 batch 和缓存条件下的最好情况。

顺带一提，同一批测试里 DeepSeek V4.1 Flash 在 128K 的首 token 是 4.8 秒、512K 是 13.3 秒，输出 128–130 tokens/s——比 Savant 快，但长上下文能力只到 1M。

## 账怎么算

纯按 token 单价，Savant 在超大输入时更便宜：塞满 4M 只要 **$0.40**，同样的量在 DeepSeek 峰时约 $1.20、谷时约 $0.60。输出侧 $0.50 也低于 DeepSeek 的 $0.60–$1.20。

但账单不能只看单价，有两个隐藏项：

1. **Savant 推理常开**，思考 token 按输出计费。一次「就写个小脚本」的任务，可能先烧掉几千个不可见的推理 token。
2. **缓存输入反过来了**。DeepSeek 缓存命中低至 $0.003–$0.006，Savant 是 $0.01。多轮对话、反复追问同一批文档的场景，DeepSeek 更省。

真正决定成本的是**任务形态**，不是谁单价低。这一点在下面这个实验里体现得特别清楚。

## 最有价值的一条经验：别用大窗口替代检索

评测者把 1.35M token 的 Django 源码做成了两组对照：一组通过 OpenCode 让模型自己搜索、读文件；一组把全量源码直接塞进一个 prompt，同样是 13 个问题。

- 搜索：13/13 全对，约 1 分钟，花费不到 2 美分；
- 全量塞入：10/13，约 10 分钟，输入成本约 14 美分。

三个错的全是**计数类问题**——某个文件里有多少个类、有多少个 `SECURE_` 设置、整棵树里有多少个 `Exception` 子类。读得再多，也不是数得准。这个结论对所有长上下文模型都成立：窗口大不等于该把窗口填满，能搜索的任务就让 agent 去搜索。

## 选型建议

- **日常写脚本、调试、看图改代码、私有化部署**：DeepSeek V4.1 Flash。1M 已远超绝大多数业务需求，MIT 权重能自己跑，[1017 版本在 DeepSWE v1.1 上拿到 77.0](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017)，输出也更短更省。
- **一次性通读整个仓库、几百份合同/财报做跨文档串联、超长 agent 历史**：SubQ Savant 1.4。RULER@4M 92.6、AA-LCR 84.5 是实打实的长上下文成绩，但请接受一分钟起步的等待，以及纯文本、不可私有化这两条硬约束。
- **混合路由**：DeepSeek 负责写、跑、迭代；Savant 负责全局通读，产出一份跨文件约束规范给前者执行。这不是折中，而是各花各的钱。

最后一个提醒：两家公布的基准不要直接对撞。Savant 的 DeepSWE 66.4 未注明版本，DeepSeek 报的是 DeepSWE v1.1，口径不同；Savant 的 RULER@4M 也没有其他家可比的对象，因为别家根本没有 4M 窗口。看趋势可以，当成同一把尺子就错了。

## 参考

- [Introducing SubQ Savant, an Ultra-Long Context Reasoning Model](https://subq.ai/introducing-subq-savant)
- [How SSA Makes Long Context Practical](https://subq.ai/how-ssa-makes-long-context-practical)
- [SubQ Savant 定价与基准](https://subq.ai/pricing)
- [SubQ Savant 1.4 tested: 4M-token window, speed and price（Sulat）](https://news.sulat.com/2026/12/07/subq-savant/)
- [DeepSeek Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing.md)
- [DeepSeek-V4.1-Flash 模型卡](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash)
- [DeepSeek-V4.1-Flash-1017 模型卡](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017)
- [DeepSeek-V4.1-Flash-1017 发布公告](https://api-docs.deepseek.com/news/news261017/)
