# 上下文信号，由 Agent 买下

来源：AgenticAdvertising.org（Florian Mühlhans，True Relevance） · 2026-11-16
原标题：Contextual signals, bought by an agent

买方 AI Agent 如何用 plain language 描述一次投放活动，并在 DSP / SSP 上激活一个上下文定向包。

2026 年 11 月 16 日

这篇文章覆盖了我们在 2026 年 11 月 12 日 AAO DACH 分会月度会议上所做演讲的主要内容。再次感谢 David Porzelt 和 Philipp Wolde 给了我们谈论我们的 Agent 的机会。

## 什么是 signals agent

在 Ad Context Protocol（AdCP）中，一个 signal 是一个定向包：买方附加到投放活动上、用来决定广告投放在哪里的东西。一个 signals agent 是一家数据提供方，由另一个 AI Agent 使用，而不是通过网站或销售联系人使用。

涉及三方。买方 Agent 规划一次投放活动，描述它应当触达什么。signals agent 把这段描述变成一个定向包。第三方是购买媒体的地方：一个平台，即 DSP 或 SSP，或者卖方自己的 Agent。

我们的信号是上下文型的。一个定向包是一份内容符合主题的页面清单。它不包含任何用户画像。这意味着不需要 cookie，也不需要用户追踪。

## 今天已经跑通的部分

整个流程是四次工具调用。我们用一个例子在生产环境中跑了它：一次面向计划去阿尔卑斯山徒步度假的人群的投放活动。

1. **描述（Describe）：**买方 Agent 用 plain language 发送一份简报："Find signals for outdoor enthusiasts planning a hiking holiday in the Alps"。大约十秒后，它得到了三份草稿：一份窄的、一份常规的、一份宽的，每份都有名称、描述和可以激活它的平台。此时还没有创建任何东西。
2. **细化（Refine）：**第一批草稿已经很接近了，但这次投放活动是关于多洛米蒂山脉、关于夏天的。于是买方 Agent 把草稿发回去，附上一句话："Narrow it to hut-to-hut trekking in the Dolomites and leave out skiing and winter sports"。它得到了三份基于第一批新建的草稿。窄的那份现在叫"Dolomites Hut-to-Hut Trekking Planning"，它的描述写明排除了滑雪和冬季运动内容。这一步可以按需重复多次。
3. **激活（Activate）：**买方 Agent 选定一份草稿和一个平台。只有到这时，我们才在 True Relevance 平台上创建这个定向包，并把它注册到买方选定的平台上。在我们的例子里，那是 Index Exchange，六秒后返回了答案，连同买方在交易中定向的定向包 ID。同一次调用也适用于我们支持的其他平台，其中包括 PubMatic 和 The Trade Desk。

定向包落在哪里，取决于买方的登录。在平台上有自己席位的买方，会在自己的席位里拿到这个定向包。其他人则在公开市场上拿到它。

4. **汇报（Report）：**signals agent 看不到投放活动。广告在平台上投放。所以买方一侧会汇报回来有多少曝光使用了这个定向包，Agent 按账户、定向包和周期记录下来。今天我们用这些汇报来计费。下一步是也用它们来做投放：当一个定向包落后于目标时我们放宽它，落后时收紧它——就像我们已经在自己的平台上为投放活动做的那样。这部分是计划中的，尚未建成。

## Agent 背后发生了什么

语言模型只有一项狭窄的工作：把简报翻译成我们平台能理解的结构化定向包。它不给页面排序，也不买任何东西。我们的 Agent 检查买方的登录、验证草稿并执行激活。定向工作由 True Relevance 平台完成，它为定向包给内容数据库中的页面排序，并把结果交付到目的地。

这个 Agent 是公开的。它列在 AgenticAdvertising.org 的 AdCP 注册表里，该注册表会定期用协议的合规套件检查每个已注册的 Agent。买方用 OAuth 登录。

## 下一步：直达卖方，不经过 DSP

今天，我们的每一个目的地都是一个平台。AdCP 允许第二种目的地：卖方自己的 Agent。出版商或销售公司运行一个销售 Agent，买方 Agent 直接在那里预订媒体。

中间没有 DSP。对上下文数据来说，这是天然的契合。我们的定向包是一组排过序的页面，而出版商了解自己的页面。没有用户数据要匹配，也没有 ID 要同步。

我们还没有建成这个。我们的 Agent 支持平台作为目的地，拒绝其他一切。缺少的是向销售 Agent 的交付。我们正在与第一批运行销售 Agent 的公司洽谈，并积极寻找更多合作伙伴。

## 我们正在寻找测试合作伙伴

我们希望听到以下几方的声音：

- 买方团队，比如代理商、广告主和正在搭建买方 Agent 的公司，希望用我们的信号创建真实的投放活动，并告诉我们流程在哪里断掉。
- 出版商、销售公司和正在搭建销售 Agent 的公司，希望直接接收上下文定向包，并与我们一起完成卖方集成。
- 其他任何对这项技术感兴趣、能想象在自己的工作流中使用我们的 Agent 的人。

如果是你，请写信给我们：[email protected]，或直接写信给 [email protected]。

## 试一试

任何 AdCP 或 MCP 客户端都可以连接这个 Agent，包括 ChatGPT 等其他 LLM 工具。在 Claude Code 里只需一条命令：

```
claude mcp add --scope user --transport http tr-adcp <True Relevance 的 AdCP MCP 服务器地址>
```

在 ChatGPT 里，把地址（True Relevance 的 AdCP MCP 服务器地址）添加为自定义 MCP 服务器。

描述你心目中的投放活动，你就可以马上为初步测试创建公开市场的定向包。在你自己的席位中使用定向包，需要在我们这边设置一个登录；为此请写信给我们。你也可以在 AdCP 注册表的 Signals 分类下找到这个 Agent，名称是 True Relevance Agent。

**Florian Mühlhans**

---

原文链接：https://adcontextprotocol.org/perspectives/contextual-signals-bought-by-an-agent-mwjb0moo
