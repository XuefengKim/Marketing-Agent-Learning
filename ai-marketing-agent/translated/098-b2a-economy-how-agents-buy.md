# 欢迎来到 B2A 经济：Agent 如何购物

来源：a16z × The Prompting Company · 2026-11-29
原标题：Welcome to the B2A Economy: How Agents Buy

在我们关于 B2A 经济的第一篇文章里，我们认为，Agent 将越来越多地影响我们买什么产品、用哪些应用、把钱——和 token——花在哪里。几乎每家企业都会想进入这个新的分销渠道。但是，怎么向 Agent 卖东西？

我们与 The Prompting Company 合作——它的客户包括 NVIDIA、Google、Databricks、Cloudflare、Kalshi、Vercel、Snapchat、Exa、Clay 等众多公司——在 1,270 个提示词、11,307 次完成的 Agent 运行中测试了 Grok Bot、Muse、Instinct 和 Dots。我们还测试了 ChatGPT、Gemini 和 Perplexity 上的购物请求以作比较。

测试涵盖实物商品（"帮我找一副 150 美元以下的降噪耳机"）和软件（"剪这个视频，我该用 Adobe 还是 Descript？"）。我们把这些实验与 YipitData 的消费者支出数据结合起来，看 Muse 和其他消费级 Agent 促成的购买已经发生在哪里。我们分享了按 Agent 花费排名前 50 的商家，供你自己得出结论。

综合起来，这描绘了一幅 Agent 作为客户的图景——以及赢得它们的五个要点。

![按 Agent 花费排名前 50 的商家](assets/098-b2a-economy-how-agents-buy/fig-1.png)
![按 Agent 交易量排名前 50 的商家](assets/098-b2a-economy-how-agents-buy/fig-2.png)

### 1. 在你会"胜出"的使用场景上发力

对于宽泛的请求，Agent 常常有一组共同的默认选择。在我们对 Muse、Instinct、Grok Bot 和 Dots 的测试中，一个 Agent 选中的产品，有 73% 的概率至少被另一个 Agent 选中。在近四分之一的情况下，四个 Agent 选中的头名产品完全相同。

那么，怎么成为默认选择？这不容易。Muse 是唯一一个完整公开研究日志的 Agent——日志显示，它的候选名单可以有多窄。Muse 几乎总是从搜索自己的 Meta 商品目录开始，最多拉取 50 个选项。当它还通过浏览器使用（browser use）发起搜索时（并不总是这样），平均只看三个产品页面。

推荐的重叠程度表明，其他 Agent 的搜索集合也同样有限。随着时间推移，当 Agent 找到获取实时元数据的方法、真正能浏览一个品类里的*每个*产品时，这一点会改变。但就目前而言，Agent 查看的选项数量相当少。**而且，它从中挑选的依据是一组相当一致的变量——也就是价格和评价。**

![Agent 推荐重叠情况](assets/098-b2a-economy-how-agents-buy/fig-3.webp)

进入 Agent 研究集合（并最终被选中）的最好办法，是证明你的产品在更有针对性的使用场景或人群上更优。这可以显著翻转默认选择。举一个例子——让 Agent 在 Shark FlexStyle 和 Dyson Airwrap 两款吹风机之间选择时，91% 的情况下它选了更便宜的 Shark。读完评价后，Agent 得出的结论是：性能相似，价格更低。

但是，当用户的需求哪怕*稍微*复杂一点，Agent 的决策就变了。细软发质或染烫过的头发？Dyson 在 51% 的运行中胜出。需要每天使用的产品？Dyson 的胜出幅度上升到 88%。这些具体需求把 Agent 引向了重量、最高温度、甚至声音等产品特性，让 Dyson 的溢价更容易被接受。

![吹风机选择测试](assets/098-b2a-economy-how-agents-buy/fig-4.webp)

Agent 在选择软件时遵循类似的逻辑。当被问到通用的图形设计软件时，Agent 在 78% 的运行中提名 Canva，Adobe 一次都没有。但是，当用户提到团队模板时，Adobe 进入前列的频率高得多。而如果用户表示需要专业级输出，Adobe 在每一次都是首选。

![设计软件选择测试](assets/098-b2a-economy-how-agents-buy/fig-5.webp)

### 2. 为 Agent 爬虫优化产品页面，而不只是为人眼优化

Agent 搜索的方式与人类不同——也与传统 LLM 不同。当被要求找一个产品时，LLM 依赖训练数据，必要时再回到网络搜索以获取更多选项或验证信息。它们想呈现几个不错的选项，不一定是可购买的产品。因此，它们更依赖评价网站、媒体和论坛，有时甚至比产品页面本身更依赖。

![ChatGPT 非 Agent 模型为用户找礼物](assets/098-b2a-economy-how-agents-buy/fig-6.gif)

相比之下，Agent 首先检查用户记忆。这是它们存储的关于用户及其偏好的上下文，是确保最终推荐符合所有要求的第一步。然后，它们转向内部连接器和商品目录，并做外部研究（主要是网络搜索）。根据 The Prompting Company 的活动日志，Muse 和 Dots 都使用自有的搜索系统，而 Grok Bot 和 Instinct 使用 Exa。

![Muse Agent 为用户找礼物](assets/098-b2a-economy-how-agents-buy/fig-7.gif)

虽然 Agent 检查的信息来源组合因品类而异，但它们比传统 LLM 更可能访问直接或第三方的产品页面。这使得拥有一个 Agent 可读的网站——或 Agent 可访问的软件产品——至关重要。Agent 需要弄清你的产品是做什么的、多少钱、有什么限制，才能把它放进最终的选项集合。

![Agent 在哪里搜索产品](assets/098-b2a-economy-how-agents-buy/fig-8.png)
![按品类划分的 Agent 搜索来源](assets/098-b2a-economy-how-agents-buy/fig-9.png)

同样的规则也适用于软件。我们让 Dots 根据一张产品照片生成十条广告，并让 Agent 自己选择用哪个图像生成工具。Agent 检查了 Midjourney，发现它的指南说没有通用 API，而且几乎总是禁止自动化使用。然后，Agent 去了 Ideogram——后者给 Agent 提供了一条从产品页面到 API 和官方 MCP 集成的路径。Ideogram 的 API 文档甚至展示了生成图像并下载它的代码，让 Agent 的选择变得很容易。

![Dots 在 Midjourney 上碰壁，因为没有 API 且禁止自动化生成](assets/098-b2a-economy-how-agents-buy/fig-10.gif)
![用 Ideogram 时，Agent 找到了带清晰说明的 API 和 MCP](assets/098-b2a-economy-how-agents-buy/fig-11.gif)

你可以在这里测试自己的网站在 Agent 测试中的表现。

### 3. Agent 会算账——确保它们能看到你的价值

与人类不同，Agent 是无情的优化者。它们会计算产品的全部成本——包括运费、订阅期限选项、退换货政策，甚至保修。

基于此，它们会决定在哪里买这个产品最合适：官方渠道、第三方，还是甚至二手。如果一个产品在两个零售商处价格相同，Agent 在 86% 的测试中选择了退货政策更好的那家（免费退货、更长的退货窗口、退回原支付方式）。

Quince 就是一家向 Agent 清晰传达价值的零售商。按消费级 Agent 花费计算，Quince 排在前 15 名零售商之列，远超其体量（它并非全球前 15 的零售商）。Quince 50 美元羊绒毛衣的产品页面说明了原因。页面靠上的位置就有价格、运费（免费）、库存状态和评价（数量与评分）。价格直接与传统零售对比——再往下滚动，页面还会与特定其他品牌逐项对比。

![Quince 产品页面](assets/098-b2a-economy-how-agents-buy/fig-12.png)

软件产品也可以从为 Agent 定价中受益。按 Agent 交易量排名第 9、科技品类排名第 1 的是 Porkbun，一个域名注册工具。它击败了 Cloudflare（第 17 名）和 GoDaddy（第 112 名），尽管后两者每月注册的域名数量远多于 Porkbun（Cloudflare 是 2.6 倍，GoDaddy 是 4.8 倍）。Muse 和 Dots 都青睐 Porkbun 透明的定价和没有锁定条款——没有首年折扣价、之后再涨价的套路。

![Muse 和 Dots 在被问到域名注册工具时都推荐了 Porkbun](assets/098-b2a-economy-how-agents-buy/fig-13.gif)

不过，在价格上也有一个临界点。像人类一样，Agent 会为明显更可信的卖家支付溢价——或者当一个产品的价格好得不像真的时。

在一次运行中，Grok Bot 放弃了一个 200 美元的 Sonos 音箱 listing，选择了 250 美元的授权经销商选项，理由是保修覆盖。事实上，在 275 次真实店铺对比中（便宜的卖家对阵更贵但更可信的选项），Agent 在 72% 的情况下推荐了更可信的选项。这就是流量、外链和品牌仍然重要的地方。

![可信度 vs 价格测试](assets/098-b2a-economy-how-agents-buy/fig-14.webp)

在价格方面，低于 10% 的折扣完全打动不了 Agent。10%–50% 之间的折扣更有说服力，不过 Agent 选择更便宜、更不可信选项的比例仍然只有 24%。一旦折扣超过 50%，Agent 就会避开。

![折扣幅度测试](assets/098-b2a-economy-how-agents-buy/fig-15.webp)

### 4. 把每个 Agent 当作不同的客户对待

像人一样，每个 Agent 都有自己的偏好，这既影响它看什么产品，也影响它最终选什么。

其中一些差异源于反爬虫拦截。在一组 Amazon 结账测试中，Grok Bot 在所有运行中都到达了购物车，而 Muse、Instinct 和 Dots 在*所有*尝试中都被拦截。在四个 Agent 中，Instinct 最可能只把用户引向品牌的官网，而不是更大的零售商。

![各 Agent 的结账到达情况](assets/098-b2a-economy-how-agents-buy/fig-16.webp)

这些偏好可能很强。Grok Bot 在 17.5% 的运行中链接到 Amazon，而其他 Agent 没有一个超过 1.6%。Muse 在 26% 的回答中链接到 Walmart、22% 链接到 Best Buy——不过 Muse 也是四个 Agent 中唯一一个在开始更广泛搜索之前先从自己的 Commerce Manager 产品中拉取 50 个选项的 Agent。我们预计，随着 Agent 与零售商达成合作，这些偏好会越来越强。Muse 和 Walmart 正在推出一个 Agent 对 Agent 的沟通渠道，而 ChatGPT 最近删除了一项声称 OpenAI 的合作不会影响产品推荐的声明。

另一个值得考虑的 Agent 间差异是它们*如何*营销你的产品。当被问到用于线下会议的 AI 笔记解决方案时，Grok Bot 和 Instinct 最终给出了非常相似的推荐清单，甚至选择的理由也相似（现有设备上可用、隐私、便利）。但是，Instinct 为它的选项做了一个精美的视觉网站，而 Grok Bot 给出了更直接的答案——甚至先提出由它来做笔记，再为用户搭建后续工作流。

![Grok Bot 和 Instinct 最终为会议笔记选择了同一个头名产品 Granola，但向用户呈现选项的方式截然不同](assets/098-b2a-economy-how-agents-buy/fig-17.gif)

Agent 信任的证据也各不相同。Muse 很少引用评价——在它的选择中只有 10% 提到了评价，而其他 Agent 是 30%–41%。Dots 在 11.4% 的运行中引用专业产品测试，而其他 Agent 没有一个超过 3.7%——在看软件时，"对 Agent 来说易用"是最主要的决定因素。Instinct 不会照单全收评分。在平局测试中，它会核查外部评价，常常质疑给出的评分——"评价更好"的一方只赢了它 26 次平局中的 4 次。退换货或取消条款对 Instinct 来说比对其他 Agent 重要得多。

![各 Agent 信任的证据类型](assets/098-b2a-economy-how-agents-buy/fig-18.webp)

### 5. 出现在 Agent 已经搜索和交易的地方

不管你喜不喜欢，Agent 常常在聚合器（供应充足、有时还有折扣）和市场（更多独特的库存）上开始和结束搜索。Agent 完成搜索的时间有限，逻辑上希望能看到最密集的选项集合。

这使得理解你的产品在这些其他平台上"如何出现"变得更加重要。在按 Agent 花费排名前 50 的商家中，观察到的花费有近三分之一流向了市场和聚合器。如果把运营第三方市场的零售商也算进来，这个比例上升到 46%；如果再把传统的多品牌零售商算进来，则是 55%。

![按 Agent 花费排名前 50 的商家中市场与聚合器的占比](assets/098-b2a-economy-how-agents-buy/fig-19.webp)

这至少部分是因为旅行迄今为止在 Agent 花费中占比最大——而这个品类由聚合器主导。在 YipitData 的样本中，Expedia 和 Booking.com 是按花费计算最大的两个商家——美国航空和美联航分别排在第 4 和第 6。

聚合器对 Agent 很有吸引力，因为它们把许多选项、价格和预订工具放在一个地方。在下面的演示中，同一家酒店的可退改大床房，直接预订是 476.20 美元，Expedia 上是 476 美元。Expedia 还让 Agent 可以选择现在付款或到店付款，现在付款支持卡和 PayPal。除非用户要求直接预订，否则 Agent 的选择很明确。

![Hotel Zelos，2026 年 12 月 4–6 日：可退改大床房的直接预订 vs Expedia。浏览器演示；未提交预订](assets/098-b2a-economy-how-agents-buy/fig-20.gif)

目前，Agent 主要依靠自己的产品目录和浏览器使用来做选择——外部连接器的使用率很低。在 2026 年 10 月 22 日至 11 月 8 日的运行中，Grok Bot 在 5% 的运行中提出连接一个应用，而 Instinct、Muse 和 Dots 各自都不到 1%。

不过，这种情况正在迅速变化。OpenAI 新推出的 ChatGPT 中的商家（Businesses in ChatGPT）让经过验证的商家可以更新详情、添加带价格与库存的产品 feed，符合条件的美国商家还可以发布一个 Business Agent 来回答客户问题。Meta 把自己现有的产品目录连接起来，启动 Muse 搜索（上面有更多介绍）。在各 Agent（Muse、Grok Bot 和 Instinct）中，Shopify Catalog 让产品可以通过 Shop Pay 购买。

一旦 Agent 找到并选中你的产品，结账就是最后一道关卡。在我们的测试中，在提供访客结账的店铺上，Agent 在 81% 的运行中走到了结账表单的末尾。**而在要求登录账户的店铺上，每一次运行都在购买流程的早期停了下来**——有时是向用户索要凭证，有时是转向另一家商家。

![结账完成情况](assets/098-b2a-economy-how-agents-buy/fig-21.webp)

从长远来看，无身份购物对消费者和商家都不理想——围绕身份、支付和欺诈的协议正在形成。Muse、Grok Bot 和 Instinct 都使用 Stripe 的 Link 钱包。对 Muse 来说，Link 让它可以在 100 多万家接受它的商家即时结账，并在其他地方签发一次性虚拟卡。用户在聊天中批准购买，而无需与 Agent 分享自己的底层卡信息。Muse 也可以原生使用 Shop Pay。

测试结束后，OpenAI 在 11 月 13 日为 Dots 推出了 ChatGPT Wallet，最初面向美国 Pro 用户。它让 Agent 通过现有的结账流程支付，用一个 token 代替客户的实际卡信息，用户批准每一笔购买。

---

**我们看到，帮助企业理解如何向 Agent 营销和销售，是创业公司的一大机会。如果你正在这个领域创业，我们很想听听你的想法。**

*方法说明：The Prompting Company 在 2026 年 10 月 22 日至 11 月 8 日期间，针对 1,270 个提示词运行了 11,307 次完成的个人 Agent 测试，另有 2,619 次在 ChatGPT、Gemini 和 Perplexity 上的购物请求运行。样本因实验而异。*

*YipitData 单独的卡片面板分析涵盖截至 2026 年 11 月 11 日的 Agent 促成购买。其跟踪不区分 Muse 和 Instinct，且不包括 Amazon。商家排名与金额仅指提供的样本，不代表商家总收入。*

---

原文链接：https://a16z.com/welcome-to-the-b2a-economy-how-agents-buy
