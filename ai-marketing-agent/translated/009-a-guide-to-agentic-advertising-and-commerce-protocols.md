# 指南：Agent 广告与商务协议的新世界

来源：Adweek · 2026-05-28
原标题：A Guide to the New, Wide World of Agentic Advertising and Commerce Protocols

在过去一年半里，全球领先 AI 实验室的推理模型变得更加复杂、更善于遵循指令，并能够完成多步骤流程。这导致了对 AI Agent 的需求激增——Agent 是能够代表用户自主执行 10 步以上流程的机器人。

Agent 正在接管互联网。去年，根据 Human Security 的研究，自动化流量较前一年激增 23.5%，是人类流量增速的八倍。零售网站的涨幅尤其大，根据 Adobe 的数据，2026 年第一季度来自 AI 来源的流量同比增长近 400%。

从历史上看，Agent 无法连接到外部服务器或完成商业交易——管道根本不存在。为了让 AI Agent 无需现有 API 或定制集成就能连接到外部工具和数据源，Anthropic 于 2024 年末建立了 Model Context Protocol。MCP 由 Linux 基金会监管，此后已成为 Agent 与工具兼容性的事实技术标准；它是通用适配器，让 Agent 能够跨越网络、在不同环境中工作。自 MCP 亮相以来的一年半里，出现了一大批技术标准——其中许多由 MCP 赋能——旨在促进 Agentic 广告与商务。品牌、代理商、平台和出版商对 Agentic 广告与商务表现出日益增长的兴趣，理论上它可以让人们更简单地驾驭碎片化的程序化生态系统，并带来更高效、更透明、更具成本效益的交易。但标准的爆炸式增长让人很难跟上。以下是一份关于一些领先技术标准及其差异的简单指南。请注意，这份清单绝非详尽无遗，来自各行业参与者的广告与商务标准还有一个长尾。

## 基础设施层

### Model Context Protocol（MCP）

MCP 由 Anthropic 于 2024 年 11 月推出，现由 Linux 基金会管理，是使各类 AI Agent 能够连接到外部技术、数据和服务的基础标准。它的工作方式是将一个 MCP 客户端（通常是基于主流大语言模型构建的 Agent）与本地数据源或远程服务器连接起来，让它们说同一种语言。

### Agent2Agent Protocol（A2A）

A2A 由 Google 于 2025 年 4 月推出，与 MCP 一样普遍可及，现由 Linux 基金会管理。然而，A2A 不是帮助 Agent 连接外部技术和数据，而是 Agent 与 Agent 交互的通用标准。它允许 Agent 连接和通信，而无需暴露各自的内部逻辑、记忆或技术规格。A2A 获得了主要 SaaS 厂商的广泛支持，包括微软、亚马逊云科技（AWS）、SAP、Salesforce 和 IBM。A2A 构建在多种流行标准之上，包括 HTTP、SSE 和 JSON-RPC。

## Agentic 广告协议

### Ad Context Protocol（AdCP）

AdCP 由包括 Yahoo、PubMatic 和 Optable 在内的组织联盟于 2025 年 10 月创建——由 Scope3 首席执行官兼 AppNexus 联合创始人 Brian O'Kelley 领导——是一个开源协议，允许 Agent 之间相互通信，并在不同广告平台上规划、谈判和执行媒体购买。AdCP 构建在 MCP 之上，旨在标准化 Agentic 数字广告交易。该标准现在由独立的行业组织 AgenticAdvertising.org 监管。

### Agentic RTB Framework（ARTF）

ARTF 由 IAB Tech Lab 于 2025 年 11 月设计，作为 AdCP 的替代方案，体现了 Agentic 媒体购买的不同方法。AdCP 为 Agent 提供了一种与平台谈判广告活动的共享语言，而 ARTF 则寻求更新实时竞价的基础设施，以容纳 Agent 和更高效的标准媒体购买。它通过提供一个容器化框架来实现这一点，让 Agent 能够在现有的 SSP 和 DSP 环境中运行，但承诺更低延迟的拍卖。

IAB Tech Lab 产品执行副总裁兼首席运营官 Shailley Singh 在该框架推出时向 ADWEEK 解释说："它既在对实时竞价基础设施进行早就该做的现代化改造，也在为 Agentic 世界打开与供应链交易的大门。"

此后，ARTF 成为 IAB Tech Lab 更广泛的 Agentic Advertising Management Protocols（AAMP）的基石，该计划包含一系列用于连接买卖双方技术、Agentic 护栏和 Agent 注册系统的 Agentic 协议。

### Agentic Audiences（前身为 User Context Protocol）

Agentic Audiences 最初由 LiveRamp 于去年推出并捐赠给 IAB Tech Lab，UCP（后更名为 Agentic Audiences）提供了一个框架，让 Agent 以隐私安全的方式交换用户级数据。利用该基础设施，一个 Agent 可以与另一个 Agent 对话并交换身份和上下文信号——本质上是关于用户是谁、在做什么、以及如何回应给定内容的信息——而无需暴露用户的敏感数据。

Agentic Audiences 不交易关于用户的大量数据集，而是让 Agent 使用压缩的机器可读 embedding，这使得数据的解读更快、能耗更低。该框架是 IAB Tech Lab AAMP 的一部分。它已与 OpenRTB 和 Prebid 集成，以帮助推动行业采用。

### Agentic Mobile

Agentic Mobile 由 CloudX 创建，后捐赠给 IAB Tech Lab 并并入 AAMP，它将 Agentic 数字广告交易的逻辑转化为移动端。

其他不太知名的标准，如 Agentic Ad Object（AdCOM 的衍生品）以及各种买方和卖方参考 Agent，也与 ARTF、Agentic Audiences 和 Agentic Mobile 一起存在于 AAMP 之中。这些属于管理层的一部分，为买卖双方 Agent 如何发现、谈判和完成订单建立规则。

## Agentic 商务协议

### Agentic Commerce Protocol（ACP）

ACP 由 OpenAI 和金融科技公司 Stripe 于去年 9 月推出，与 ChatGPT 的 Instant Checkout 功能同步上线，让自主 Agent 协助用户在聊天机器人界面内完成购买。这个开放标准提供了 AI、商家和支付系统之间的连接组织，支持支付详情验证、订单确认和购买批准。

今年 3 月，OpenAI 宣布 Instant Checkout 购买将迁移到第三方应用。现在，用户可以在 ChatGPT 体验内发现产品，但 OpenAI 不再拥有整个交易；购买将在零售商自己的网站或应用上处理。ACP 仍然将 ChatGPT 与商家连接起来。

### Universal Commerce Protocol（UCP）

UCP 于今年 1 月首次亮相，旨在支持从产品发现、价格谈判到结账和售后支持的整个购物旅程中的 Agentic 商务。它为 Agent 和技术在消费者界面、业务平台和支付技术之间的协作制定了一套通用系统。UCP 由 Google 与商务合作伙伴 Shopify、Etsy、Wayfair、Target 和 Walmart 联合创建，与多种其他 Agentic 协议兼容，包括 MCP、A2A 和 AP2。

亚马逊、Meta、微软、Salesforce 和 Stripe 都在 2026 年 4 月加入了 UCP 技术委员会。如今，UCP 毫无疑问是最占主导地位的商务协议。

### Agent Payments Protocol（AP2）

AP2 由 Google 与 Coinbase、PayPal、Mastercard、American Express 等合作创建，让 AI Agent 能够代表用户安全地交换信息并进行商务活动。它的设计让真人保持控制，通过机制验证两个事实：一是给定用户授权了某项具体购买（通过一系列加密签名的授权书确认），二是所提供的支付信息有效（在实际转移资金的基础设施合作伙伴的帮助下确认）。AP2 以任何网络或商家都能轻松验证的格式，为这两个因素提供答案。AP2 被定位为 A2A 和 MCP 的支付层附加组件。

### x402

x402 由 Coinbase 和 Cloudflare 建立，并于今年 4 月纳入 Linux 基金会管理，它是 HTTP 402"Payment Required"状态码的重新想象版本，对加密货币和 AI 友好。该标准让 AI Agent 能够使用稳定币进行支付。Agent 或人类用户无需注册账户、输入支付信息或管理 API，就可以在标准 HTTP 请求工作流内直接用稳定币支付产品或资源，主要是 USDC。它与区块链无关。

该协议的创始成员包括 Google、Mastercard、AWS、American Express、微软、Stripe、Circle 和 Fiserv。Google 于去年 9 月将 x402 集成到 AP2 中，作为默认的稳定币交易通道。

### Trusted Agent Protocol（TAP）

TAP 由 Visa 与 Cloudflare 合作于 2025 年 10 月发布，在 Agentic 商务交易的每一步中，在 Agent 与商家之间创建安全连接。它还旨在帮助商家区分代表用户工作的可信 Agent 与恶意或欺诈机器人。有了 TAP，Agent 注册后会获得与其唯一身份绑定的加密密钥；然后，对于 Agent 使用该密钥发送的每个请求，给定的商家或基础设施提供商可以检查一个可靠的注册表，以确定是哪个 Agent 发送了请求、确保其有效性，并确保该 Agent 已被授权采取行动。如果所有这些标准都满足，商家可以允许 Agent 浏览或结账。TAP 主要依赖传统的网络密码学，其中最核心的是 HTTP 消息签名。早期采用者包括 Coinbase、微软、Shopify、Stripe 和 Worldpay。

### Mastercard Agent Pay

Mastercard Agent Pay 于 2025 年 4 月宣布，作为一种支付与信任协议，类似于 AP2、TAP 和 x402。有了 Agent Pay，Mastercard 将用户的卡替换为一个为已批准的 Agentic 交互分配的唯一 token。然后，系统向商家证明真实用户授权了某项行动，并且 Agent 遵循了它收到的指令。用户保持控制，设定自己的权限和支出限额，帮助确保 Agent 只在授权决策范围内行事。该公司正在与花旗、美国银行等领先金融机构和其他全球组织合作，以使该技术更广泛可用，并于 2025 年年中与 Google 合作，使用 UCP 作为 Agentic 商务的底层通用语言。

### Agentic Merchant Protocol（AMP）

AMP 由 Agentic 商务平台 Azoma 于 3 月推出，是一个面向企业的商家协议，提供了一个集中式系统，品牌和零售商可以用它轻松建立其产品目录如何被 AI Agent 理解和处理。其思路是，虽然像 OpenAI 的 ACP 和 Google 的 UCP 这样的平台定制标准能够实现无缝的 Agentic 交易，但它们不能让品牌控制自己的产品如何被呈现或评估。至少在理论上，ACP 和 UCP 这样的系统可能会错误地给产品数据打分，甚至搞错产品信息。AMP 不是要取代这些标准，而是与它们协作，它被创建为充当品牌治理层，让商家建立关于其产品的中央真实来源，然后将其输入其他协议。

AMP 的早期采用者包括 Mars、联合利华、Reckitt 和欧莱雅。

---

原文链接：https://www.adweek.com/media/a-guide-to-the-new-wide-world-of-agentic-advertising-and-commerce-protocols/
