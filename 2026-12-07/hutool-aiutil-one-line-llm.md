---
title: Hutool AIUtil 能省多少：一行代码调大模型，以及它刻意不做的事
date: '2026-12-07 14:28:00'
categories:
  - 技术笔记
tags:
  - Java
  - Hutool
  - 大模型
  - AIUtil
author: ww
abbrlink: 6e6cf09b
permalink: posts/hutool-aiutil-one-line-llm/
---

Hutool 的 AI 封装叫 `AIUtil`，`AIUtil.chat(config, prompt)` 能把一次大模型调用压成一行。这一行的确省事，但它到底省掉什么、又在哪儿停住，值得把 API 摊开看一遍。下面的事实来自 Hutool 官方文档、5.8.48 的 Javadoc 和 Maven Central 元数据。

## 它是什么，什么时候出现的

`hutool-ai` 是 5.8.38 加入的模块，[5.8.38 的 Release Notes](https://newreleases.io/project/github/chinabugotech/hutool/release/5.8.38) 里写的是「【ai】增加 hutool-ai 模块，对 AI 大模型的封装实现（pr#3937@Github）」，发布日期 2025-05-13。

[Maven Central 的 hutool-ai 元数据](https://repo1.maven.org/maven2/cn/hutool/hutool-ai/maven-metadata.xml)显示版本从 5.8.38 起步，最新是 **5.8.48**（元数据最后更新 2026-10-09），`hutool-all` 同步在 5.8.48。只想要 AI 能力，单独引这一个模块就够，不必拉全量 `hutool-all`：

```xml
<dependency>
    <groupId>cn.hutool</groupId>
    <artifactId>hutool-ai</artifactId>
    <version>5.8.48</version>
</dependency>
```

## 一行长什么样

官方 [AIUtil 文档](https://doc.hutool.cn/pages/AIUtil/)给的最短示例：

```java
String chat = AIUtil.chat(
    new AIConfigBuilder(ModelName.DEEPSEEK.getValue())
        .setApiKey("your key")
        .build(),
    "写一首赞美我的诗");
```

多轮对话传入消息列表，`Message` 有 `role` 和 `content`：

```java
List<Message> messages = new ArrayList<>();
messages.add(new Message("system", "你是财神爷，只会说“我是财神”"));
messages.add(new Message("user", "你是谁啊？"));
String chat = AIUtil.chat(config, messages);
```

再往下走一层，可以拿具体厂商的服务接口，调用通用对话之外的东西。以 DeepSeek 为例，[DeepSeekService 文档](https://doc.hutool.cn/pages/DeepSeekService/)里有 `beta()`、`models()`、`balance()` 三个方法，分别对应测试模型、列模型、查余额：

```java
DeepSeekService svc = AIUtil.getAIService(config, DeepSeekService.class);
System.out.println(svc.balance());
```

配置项的完整面在 [AIConfig Javadoc](https://plus.hutool.cn/apidocs/cn/hutool/ai/core/AIConfig.html)：`apiKey`、`apiUrl`、`model`、`additionalConfig`（可以塞 `temperature`、`max_tokens` 这类透传参数），以及 `timeout`/`readTimeout`（5.8.39 起）和 `proxy`（5.8.42 起）。

## 支持面：7 个厂商枚举，便捷方法按版本陆续补齐

[ModelName 枚举](https://plus.hutool.cn/apidocs/cn/hutool/ai/ModelName.html)里有 7 个值：`HUTOOL`、`DEEPSEEK`、`OPENAI`、`DOUBAO`、`GROK`、`OLLAMA`、`GEMINI`。但 `AIUtil` 上对应的便捷 getter 不是同一批加的：

- DeepSeek、豆包、Grok、OpenAI：5.8.38 就有；
- `getHutoolService()`：5.8.39；
- `getGeminiService()`：5.8.43；
- Ollama：有 `OllamaConfig`、`OllamaService` 和 `ModelName.OLLAMA`，**没有** `AIUtil.getOllamaService()`，得用 `AIUtil.getAIService(config, OllamaService.class)` 拿。

版本差异在[官方模块概述页](https://doc.hutool.cn/pages/ai/)里也能看出来——它只写了「支持 DeepSeek、OpenAI、Grok 和豆包等主流 AI 大模型」，Gemini 和 Ollama 都没提，`/pages/OllamaService/` 这个文档地址干脆是 404。文档落后于代码，选版本时别只看概述页。

## 它替你省掉的

- HTTP 客户端、鉴权头拼装、JSON 编解码；
- 各家不一样的请求体和响应结构（OpenAI 系、豆包、Gemini 的字段并不一致）；
- 服务发现：[AIServiceFactory](https://doc.hutool.cn/pages/AIServiceFactory/) 用 Java SPI 加载 provider，想接新厂商就实现 `AIServiceProvider`，在 `META-INF/services/cn.hutool.ai.core.AIServiceProvider` 里注册，`getServiceName()` 对上配置里的 `modelName` 就行；
- 配置的链式构造，[AIConfigBuilder](https://doc.hutool.cn/pages/AIConfigBuilder/) 的 setter 全部返回 `this`。

这几件事自己写一遍大概两三百行，还要为每个厂商写一遍。AIUtil 把它们收成一个静态类，这是它真正的价值。

## 它刻意不做的

核心接口 [AIService](https://doc.hutool.cn/pages/AIService/) 只有两个方法：`chat(String prompt)` 和 `chat(List<Message>)`，同步返回整段字符串。由此可以推出它没有的东西：

- 对话侧没有流式输出（厂商服务接口另有回调式方法，比如掘金那篇[实测文](https://juejin.cn/post/7569083501258686473)里 Ollama 的 `generate(prompt, callback)`）；
- 没有 tool calling、RAG、会话记忆管理、重试与限流、成本统计、链路追踪；
- 超时和代理可配，但重试、降级、多 key 轮询得自己在外面包一层。

这些不是缺陷，是定位。它替掉的是 OkHttp + Jackson 那层胶水，不是 Spring AI 或 [LangChain4j](https://github.com/langchain4j/langchain4j) 那层框架。要做流式聊天窗口、函数调用、带记忆的多轮会话，就直接上框架，别在 `AIUtil` 上搭脚手架。

## 适合什么场景

- 内部工具、脚本、定时任务里做总结、分类、改写，一次调用拿结果；
- 已经在用 Hutool 的后台系统想加一个「AI 生成」按钮，不想为此引入整套框架；
- 需要在几个厂商之间切换，但只用到最简单的一问一答。

反过来，如果需求清单里出现「打字机效果」「让模型调我们自己的接口」「记住上一轮聊了什么」，这篇的结论就不适用了。

## 一个绕不开的问题：供应链

2025 年 2 月，Hutool 的仓库从开源组织 Dromara 迁到贵州不够科技（chinabugotech）名下，贡献者被大量移除、README 被修改。[腾讯云社区的一篇文章](https://cloud.tencent.com/developer/article/2692516)把 Hutool 和后来的 Alist、LNMP 放在「开源投毒案例」里讲；GitHub 上也有 [issue #3964](https://github.com/chinabugotech/hutool/issues/3964) 在讨论同一件事。

这些是社区争议和第三方报道，目前没有公开证据把具体问题指到 `hutool-ai` 这个模块上，Hutool 方面也没有公开承认过相关指控。但对使用者来说，动作是一样的：锁版本、升级时看 diff、有内网仓库就留一份自己的镜像。这不是针对某个项目，引入任何被收购的开源依赖都该这么办。

## 小结

- `hutool-ai` 5.8.38 引入，当前最新 5.8.48；`AIUtil.chat(config, prompt)` 确实是「一行」；
- `ModelName` 有 7 个厂商，但 `AIUtil` 的便捷方法按 5.8.38 / 5.8.39 / 5.8.43 分批补齐，Ollama 只能走 `getAIService`；
- 它省掉的是 HTTP、鉴权、编解码、厂商差异和 SPI 注册，这些是实打实的胶水；
- 它不做流式、函数调用、记忆、重试和可观测性，这些交给 Spring AI / LangChain4j；
- Hutool 归属变更带来的争议属于供应链审查范畴，与模块功能无关，但同样是决策的一部分。

## 参考

- [Hutool AI 模块概述](https://doc.hutool.cn/pages/ai/)
- [AI封装-AIUtil](https://doc.hutool.cn/pages/AIUtil/)
- [AI配置Builder-AIConfigBuilder](https://doc.hutool.cn/pages/AIConfigBuilder/)
- [AI核心服务-AIService](https://doc.hutool.cn/pages/AIService/)
- [AI核心工厂-AIServiceFactory](https://doc.hutool.cn/pages/AIServiceFactory/)
- [DeepSeek服务-DeepSeekService](https://doc.hutool.cn/pages/DeepSeekService/)
- [AIUtil Javadoc (5.8.48)](https://plus.hutool.cn/apidocs/cn/hutool/ai/AIUtil.html)
- [AIConfig Javadoc (5.8.48)](https://plus.hutool.cn/apidocs/cn/hutool/ai/core/AIConfig.html)
- [ModelName Javadoc (5.8.48)](https://plus.hutool.cn/apidocs/cn/hutool/ai/ModelName.html)
- [Maven Central: cn.hutool:hutool-ai](https://repo1.maven.org/maven2/cn/hutool/hutool-ai/maven-metadata.xml)
- [Hutool 5.8.38 Release Notes](https://newreleases.io/project/github/chinabugotech/hutool/release/5.8.38)
- [被卖的 Hutool 出 AI 模块了！它如何让 Java 调用大模型变得如此简单？](https://juejin.cn/post/7569083501258686473)
- [软件供应链之开源投毒案例](https://cloud.tencent.com/developer/article/2692516)
- [hutool issue #3964](https://github.com/chinabugotech/hutool/issues/3964)
- [LangChain4j](https://github.com/langchain4j/langchain4j)
