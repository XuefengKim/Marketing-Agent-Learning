# 走进 AgenticOS：PubMatic 面向 Agent 广告的完整买方技术栈

来源：PubMatic 工程博客 · 2026-12-01
原标题：Inside AgenticOS: A Look At PubMatic's Full Buy-Side Agent Stack

PubMatic 的 AgenticOS 于 1 月 5 日亮相，是最早的 Agent 广告操作系统之一。它与 Butler/Till、WPP Media 等合作推出，此后成为 PubMatic 历史上采用速度最快的产品：已成交 250 多笔 Agent 交易，AI 加速器计划新增 100 多家参与者，我们刚发布了与 Butler/Till 的首个案例研究，还有更多在路上。

但 Agent 广告的操作系统到底是什么？

操作系统不是单一功能，而是一种让其他一切运转起来的协调机制。PubMatic 的 AgenticOS 是一个由相互连接的 Agent 组成的系统，运行在 PubMatic 的平台之上——优质出版商库存、250 多家数据合作伙伴和先进基础设施——处理投放执行的每一个阶段，从受众发现到实时优化，通过开放协议接入任何买方偏好的 AI 环境。

行业围绕这些协议已经有很多讨论，也有不少混淆。先说简短版本。

## 协议讲解

AdCP（Ad Context Protocol，广告上下文协议）由 PubMatic 与 Yahoo、Scope3 等共同创立，定义了广告专用的词汇：Agent 如何用一种共享语言发现库存、发起媒体购买、同步创意、获取投放数据、激活受众信号。MCP（Model Context Protocol，模型上下文协议）由 Anthropic 开发，是通用适配器，让任何 AI 系统——Claude、ChatGPT 或自有 Agent——能原生连接到外部平台并调用工具。A2A（Agent-to-Agent）由 Google 开发，在不同的传输层做同样的事，更适合多步骤自主工作流和实时流传输。AAMP（Agentic Advertising Management Protocols，Agent 广告管理协议）与 ARTF（Agentic Real Time Framework，Agent 实时框架）由 IAB Tech Lab 开发，定义了 Agent 广告系统如何在现有行业标准内构建、执行和互操作。

简言之，AdCP 定义广告 Agent 做什么，MCP 和 A2A 定义它们怎么做，AAMP 则定义 Agent 如何在大规模广告基础设施内运作——通过 ARTF 实现实时执行、通过共享模式实现买卖双方通信、通过 Agent 注册表实现身份与信任。

这些协议让 AgenticOS 及其 Agent 完全可以被调用。

## AgenticOS 目前已上线的功能

**受众发现（Audience Discovery）：**PubMatic 的受众发现 Agent 用自然语言查询受众分群——无需手动浏览分类体系。它在任何投放参数设定之前，就从 PubMatic 250 多家数据合作伙伴的生态中找出相关的分群，为每一个下游决策提供恰当的数据上下文。

**库存发现市场（Inventory Discovery Marketplace）：**库存发现 Agent 接收投放意图——格式、受众、品牌安全、定向条件——并从 PubMatic 的出版商网络中实时精选库存组合。它查询供应、应用过滤，返回一组排序后的选项供买方审核。Butler/Till 的投放——买方成本降低 82%、展示量提升 40%——在其 CTV 定向工作流中使用了这个 Agent。

**投放洞察（Campaign Insights）：**PubMatic 的投放洞察 Agent 引入 AI 驱动的诊断，把优化从被动变为主动。投放节奏异常、交付缺口、定向低效——这些问题在出现时就浮现，而不是事后才发现。这个 Agent 与买方 Agent 协作，直接在其原生 LLM 环境中查询实时投放效果数据。

**媒体激活（Media Activation）：**在这里，AgenticOS 明确超越了协议标准本身所定义的内容。媒体激活 Agent 把 PubMatic 媒体竞价器 Activate 的全部能力扩展为 Agent 化。这个 Agent 涵盖预算策略、投放节奏类型、投放排期、投放目标、转化事件、品牌安全、可见性标准、内容定向、时段定向，以及跨 PG、PMP 和公开交易的 deal 定向，还有在 PubMatic 2000 多家优质出版商网络中的具体出版商选择。

Agent 能做媒体交易员能做的一切——无需离开其原生 AI 环境。一旦媒体激活 Agent 接管投放执行，交易员就可以把精力转向客户服务与策略，而由 Agent 管理日常工作流。

**买方 Agent（Buyer Agent）：**我们的买方 Agent 是广告主在 AgenticOS 内的中央协调员。它接收高层次的自然语言目标——比如"投放一个针对体育迷的 CTV 广告活动"——并将其转化为明确的行动。然后它激活相应的 Agent，如受众发现、库存发现、投放洞察和媒体激活，引导工作流的每一步，并把结果带回买方偏好的 LLM 中。

## 背后的动力

AgenticOS 运行在 PubMatic 为广告推理专门打造的 NVIDIA GPU 基础设施上。投放直接在供应源头激活——没有中间层，没有 QPS 限制。Agent 请求什么，竞价器就执行什么。

这就是把 AI 建进基础设施、而不是叠在上面的含义。从机器学习到生成式 AI 的转变不只是一次软件变化——它需要一个根本不同的算力基础，一个能够处理 Agent 工作流所需的意图驱动、实时决策的基础。

PubMatic 完全自有并运营的 GPU 环境——通过与 NVIDIA 多年的联合创新合作建成——意味着 Agent 的每一次推理、每一个信号、每一个自主决策都在专用、可信的算力上运行。没有共享云基础设施，在关键层没有第三方依赖。当行业大规模转向 Agent 时，拥有专门打造的基础设施的平台，才是买方和出版商可以信赖的平台。

## 更大的图景

连接与互操作只是入口。决定 Agent 购买是否真正有效的，不只是 Agent 连接后能做多深——更是买方能否信任它准确、可靠、持续地做这些事。功能深度重要，每一次推理、每一个信号、每一个自主决策的完整性也同样重要。

这种思考从一开始就是我们构建 AgenticOS 的基础。每一次交互都有结构、都有日志记录，可以审计，也增强了合作伙伴的信任。Agent 必须对每一次交互进行身份认证，只访问经批准的数据集，并留下透明的审计轨迹。

这不是事后加上去的治理层——自从我们在 2025 年发布第一个开放的 Agent 对 Agent 规范以来，它一直是 AgenticOS 的 Agent 架构核心。

对 Agent 系统的信任不是宣称出来的，而是赢得的——通过长期持续、可审计的表现。AgenticOS 正是带着这种想法构建的。

基础设施是开放的，能力是完整的，资金正在流动。

联系你的 PubMatic 代表，了解 AgenticOS 能在你当前的 AI 工作流中发挥什么作用。

---

原文链接：https://pubmatic.com/blog/inside-agenticos-a-look-at-pubmatics-full-buy-side-agent-stack
