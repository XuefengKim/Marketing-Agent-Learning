# ChatGPT Ads 广告机制详解：query 由 OpenAI 自己的 Agent 写，且不开放 prompt 级报表

来源：Search Engine Journal × Adweek / OpenAI 工程博客 · 2026-12-01
原标题：OpenAI Has No Plans For Prompt-Level ChatGPT Ads Reports

OpenAI 不打算向 ChatGPT 广告主提供报告，展示广告背后的提示词或推断出的意图。当 Adweek 问广告主是否可以期待这类报告时，OpenAI 应用首席技术官 Vijaye Raji 表示，他们不应该期待。

负责 OpenAI 广告系统的三位高管告诉 Adweek，ChatGPT 广告匹配的是由公司自己的 AI Agent 写出的搜索 query。广告主看不到这些 query，只能看到汇总结果。

OpenAI 的广告主基础页面解释说，Ads Manager Beta 的报告目前包括展示量、点击量、花费、点击率（CTR）、平均每次点击费用（CPC）、平均每千次展示费用（CPM）和转化。

OpenAI 的"关于这条广告"面板会告诉用户为什么看到这条广告，以及广告主会收到哪些效果数据。

## OpenAI 的系统如何写 query

OpenAI 的广告系统首先根据从对话中判断出的购买意图创建一个或多个搜索 query，这是公司由 Ritendra Datta 和 Karthik Gopalratnam 撰写的、于 10 月 21 日发布的广告工程文章中的说法。OpenAI 把创建这些搜索 query 的模型称为 orchestrator（编排器）。广告系统利用这些搜索 query 检索候选广告，过滤、评分，并挑出最优的候选广告进入竞价，以确定价格并选出胜出者。不返回任何广告在文章中被称为"一种普通的、成功的结果"。

如文章所述，如果用户先问了两天的优胜美地（Yosemite）旅行，接着又问某个鞋类品牌的新产品线，广告系统可能会创建一个代表这段对话的 query，比如"适合徒步旅行的鞋"，即便用户并没有把这两个问题联系起来。

根据文章，当广告个性化开启时，orchestrator 还会考虑"用户过去对话中的非敏感信息"。

根据 OpenAI 的用户版广告常见问题，欧洲经济区和瑞士的 ChatGPT 用户起初将无法使用个性化广告。Brooke Osmundson 在 10 月报道过这篇工程文章。

## 广告主仍然能控制什么

广告主会提供 context hints（上下文提示），说明广告可能适合出现的位置，OpenAI 表示这些提示有助于引导匹配，但并不决定匹配结果。

OpenAI 的 context hints 指南写道：

> "提示不是定向规则或投放指令。它们不能保证你的广告会出现在特定的对话、受众或场景中，也不能强制执行地理限制、排期或排除。"

基础页面还说，提示"不是精确匹配关键词"。Negative Phrases（否定短语）可以帮助符合条件的广告主限制广告的出现位置，针对"品牌自身政策特有的狭窄投放要求"。这个选项不一定对所有广告主开放。

## Google 如何报告 AI 搜索词

Google 解释说，对于某些 AI 搜索，Google Ads 报告中提供的搜索词反映的是用户的意图，而不是确切的 query。根据 Google 的广告组优先级页面，对于通过 Lens、AI Mode、AI Overviews 和自动补全进行的搜索，"报告中显示的搜索词代表了用户意图的最佳近似"。Brooke 在 5 月发布过关于 Google 更新该页面的报道。

OpenAI 的基础页面上没有列出搜索词报告。

## 为什么这很重要

ChatGPT 广告主可以知道一次投放带来了什么，但看不到带来这些结果的对话或 query。按点击付费和按转化付费的投放可以使用 OpenAI 通过 Ads Manager Beta 支持的转化跟踪。基础页面还说明，加到落地页 URL 上的 UTM 参数会在广告点击时保留。

OpenAI 建议，写 context hints 时从客户需求和场景出发，而不是罗列关键词。同时，在可用的情况下，使用 OpenAI 的产品控制按地理位置限制投放。

## 展望

OpenAI 在用户版广告常见问题中表示，它"可能会随着时间的推移探索更多测量洞察，同时继续保护用户隐私"。OpenAI 通过邮件向账户持有人发送新功能公告。请查看基础页面上的报告列表以了解更新。

---

原文链接：https://www.searchenginejournal.com/openai-isnt-planning-prompt-level-reports-for-chatgpt-ads/599126/
