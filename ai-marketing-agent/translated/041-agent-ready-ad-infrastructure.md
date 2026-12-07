# Agent 就绪的广告基础设施：实践中的含义

来源：AdSovereign（Art Kukharenko）· 2026-11-10
原标题：Agent-Ready Ad Infrastructure: What It Means in Practice

Agent 就绪的广告基础设施，是 AI Agent 能够发现、理解并安全交易的广告平台。实践中，这意味着机器可读的产品与交易、一个模型上下文协议（MCP）或 Agent2Agent（A2A）端点、一个注册表条目、真实的身份认证、支出护栏和审计日志。IAB Tech Lab 的 Agentic Advertising Management Protocols（AAMP，Agent 广告管理协议）和 AdCP 定义了其中大部分内容。

## 关键事实

- **AAMP 2.3 把人工批准写进了参考 Agent。**IAB Tech Lab 2026 年 7 月 30 日的发布说，"任何涉及支出承诺的路径都是确定性的、可证明的，超出基于价值的阈值时需要人工批准"。
- **它还修复了 Agent 编造价格的问题。**PPC Land 报道，AAMP 2.3 增加了一个定价来源字段，以阻止 IAB Tech Lab 所说的"CPM 幻觉"——凭空编造的每千次展示成本（CPM）价格。
- **下一层仍是草案。**AAMP 3.0 于 2026 年 9 月 22 日为询价（RFP）阶段引入了 OpenProposal，IAB Tech Lab 把公开评议期延长到了 2026 年 11 月 10 日。
- **AdCP 计划要求为花钱的操作签署请求。**Ad Context Protocol 的文档把 RFC 9421 请求签署列为 3.x 中的可选项，在 4.0 中列为"花钱操作必需"，目标是 2027 年初。
- **注册表已经存在，但规模还小。**2026 年 11 月 9 日，IAB Tech Lab 的注册表列出了 53 个条目；AgenticAdvertising.org 的注册表当天统计了 35 个已注册的 Agent。

## 定义

**Agent 就绪的广告基础设施：**通过有文档的机器可读接口发布库存、价格、交易和允许的操作，并对软件 Agent 通过这些接口采取的每一个行动进行身份认证、限制、批准和记录的广告技术。术语表里有 agentic advertising（Agent 广告）、AAMP 和 AdCP 的条目。

Agent 就绪不等于有一个 AI 功能。一个平台可以跑着聊天机器人，却对外部 Agent 关闭；也可以完全没有 AI，却完全就绪，因为它的目录、交易和订单都可以通过干净、受保护的 API 访问。

## 程序化广告中的 Agent AI 对平台的要求

Agent 对你的系统做三件事：发现你卖什么，协商或预订一次购买，然后检查之后发生了什么。每一步都需要人工流程可以跳过的东西。

发现需要结构化描述。人可以读"优质首页接管，价格面议"的 PDF 媒体包；Agent 需要可以比较的字段。预订需要一个能确认订单一次的 API，即使 Agent 重试也不会重复下单。检查需要 Agent 能与所购内容对得上的交付数据。Agent 也会以机器速度犯错，所以每一步都需要限制和记录。

通过 Agent 流动的资金仍然很少。我们每月跟踪采用证据的 AAMP 与 AdCP 对照，以及各代理商今天实际跑的 Agent 买量。现在准备的意义在于，像身份认证、护栏和日志这些难的部分，建起来比 Agent 本身花的时间更长。

## Agent 就绪检查清单

表格是这篇文章的核心。每一行是一种能力、覆盖它的标准、它在上次更新时的状态和来源。"已发布"意味着已有一个发布版本；"提案"意味着草案、公开评议版或已声明的计划。

前七行决定 Agent 能否找到并理解你；接下来四行决定它能否信任你并行动一次；最后一组决定你能否信任 Agent。大多数团队从顶部开始，但风险在底部几行。

| # | 能力 | "就绪"意味着什么 | 来源 | 状态 |
| --- | --- | --- | --- | --- |
| 1 | 机器可读的清单 | 能力、模式、版本和端点公布在一个结构化文件里，Agent 无需抓取就能解析 | GitHub 上的 AdCOM；IAB Tech Lab GitHub | 部分就绪 |
| 2 | API 合同 | 针对可用性、定价、订单项和报告的类型化操作；错误带有 Agent 可以据此分支的代码 | AdCOM OpenAPI 草案；IAB API 指南 | 部分就绪 |
| 3 | 协商与结算 | 出价、还价和接受/拒绝语义，Agent 无需人工介入即可执行 | OpenRTB 3.0 的出价对象；Prebid 服务器竞价 | 部分就绪 |
| 4 | 身份与同意 | 同意与身份信号按展示逐一传递，使定向决策可审计 | TCF v2.2 字符串；AdCOM 同意对象 | 大体就绪 |
| 5 | 创意元数据 | 广告规格、格式与限制以数据形式发布，而不只是人类可读的媒体包 | AdCOM 创意对象；IAB 新广告格式 | 部分就绪 |
| 6 | 衡量 API | 交付与结果可通过 API 查询，指标定义稳定 | IAB 衡量指南；平台报告 API | 大体就绪 |
| 7 | 归因 | 跨设备与增量归因，身份与窗口规则有文档 | 各厂商的 MMP 与数据洁净室文档不一 | 部分就绪 |
| 8 | 隐私与数据使用 | 数据类别、保留期与允许用途以机器可读形式声明 | TCF 目的；全球隐私控制信号 | 大体就绪 |
| 9 | 反欺诈与验证 | IVT 检测、可见性与品牌安全信号以结构化字段暴露 | MRC 认证文档；厂商验证 API | 部分就绪 |
| 10 | 开票与结算 | 发票、信用额度和付款条件可通过 API 查询与对账 | 平台开票 API；订单插入标准 | 部分就绪 |
| 11 | 治理与审计 | 版本化的政策、变更日志和审计轨迹，Agent（或其所有者）可以检查 | seller-ads.txt 的后续规范；透明度规范 | 早期 |
| 12 | 人工升级 | 当置信度或风险阈值触发时，从 Agent 操作回到人类负责人的明确路径 | 尚无主导标准；各厂商自定 | 早期 |
| 13 | Agent 身份 | 行动的 Agent 被识别、认证，并限定在其所有者授予的权限范围内 | 新兴的 Agent 认证提案；OAuth 风格的作用域 | 早期 |
| 14 | 语义库存 | 库存按 Agent 可以推理的维度描述：受众、上下文、格式、质量 | AdCOM 库存对象；上下文分类工作 | 部分就绪 |
| 15 | 沙箱与测试 | Agent 在花真钱之前可以针对模拟库存测试 | 广告服务器的测试模式；OpenRTB 测试竞价 | 部分就绪 |
| 16 | 可观测性 | 每个 Agent 操作都记录输入、决策与结果，事后可查询 | 新兴；今天大多是厂商仪表盘 | 早期 |

## 机器可读的库存与交易描述

人工买方可以读懂"优质首页接管，价格面议"，Agent 不行。它需要每个产品都以字段形式呈现：格式、版位、受众、排期、价格模式、价格，以及这次购买将如何执行。

今天有两个规范描述这一点。AdCP 的 get_products 任务返回结构化产品；该协议当前版本是 3.2.9，2026 年 11 月 9 日打了标签。IAB Tech Lab 的答案是 OpenProposal——AAMP 3.0 的核心。它让卖方发布套餐、回应买方的简报，并在协商过程中保留指向原始报价的链接。PPC Land 数过，草案里有 71 个字段，并声明"这里没有任何内容是已批准的 IAB Tech Lab 标准"。

开始做不需要选边站。两者都复用 AdCOM 的值，都把执行交给现有的渠道。干净的产品数据用哪种格式都有用。先从一个能让脚本而不是人读懂的目录开始。

## 端点：MCP、A2A 与发现文件

Agent 通过两种协议之一找到你。模型上下文协议（MCP）把你的操作暴露为模型可以调用的工具，比如"列出产品"或"创建一次媒体购买"。它当前稳定修订版的日期是 2026 年 7 月 28 日。Agent2Agent（A2A）让一个 Agent 把任务交给另一个 Agent；1.0.0 版于 2026 年 3 月 12 日发布。

今天大多数广告 Agent 用 MCP。2026 年 11 月 9 日 IAB Tech Lab 注册表里的 53 个条目中，52 个用 MCP，一个用 A2A。AAMP 2.3 把 Streamable HTTP 恢复为 MCP 的主要传输方式，旧的 Server-Sent Events 保留给老客户端。

发现文件让 Agent 在调用任何东西之前就知道你是谁。A2A Agent 在 /.well-known/agent-card.json 发布一张 Agent 卡片。在 AdCP 里，公司发布 brand.json，出版商在 /.well-known/adagents.json 里列出它授权的销售 Agent。AdCP 留了一个对所有人开放的调用：get_adcp_capabilities 不需要凭证，所以买方可以在合同存在之前就看到你提供什么。

## 注册：可发现、可核查

注册表把一个端点变成一个挂牌的交易对手。IAB Tech Lab 的 Agent 与 MCP 服务器注册表自 2026 年 3 月 3 日上线，免费加入。AgenticAdvertising.org 为 AdCP 的 Agent 运行第二个注册表。2026 年 11 月 9 日，它统计了 35 个已注册 Agent，以及通过出版商的 adagents.json 文件发现的另外 93 个。

挂牌证明的东西比看起来少。IAB 的注册表检查域名所有权、全球隐私平台（GPP）ID 和端点健康状况；它不测试 Agent 如何花预算。每个注册表字段是什么意思、买方应该跑的十二项检查，见我们的 IAB Tech Lab Agent 注册表指南。卖方有一个缺口值得注意：IAB Tech Lab 把"面向 Agent 的 ads.txt"列为路线图项目，所以它的注册表还不能证明一个 Agent 可以卖它提供的东西。

## 身份认证：谁在调用，能花钱吗？

每个受保护的调用都应该对应一个已知账户和一组已知权限。MCP 的授权规范把 MCP 服务器变成 OAuth 2.1 资源服务器、把客户端变成 OAuth 2.1 客户端，引用的是 IETF 的 OAuth 2.1 草案。IAB 一边，AAMP 2.3 把卖方 Agent 的自定义凭证路径换成了 OAuth。

AdCP 解释了为什么单靠令牌对钱来说不够。"持有者令牌（bearer token）验证的是出示它的人，"它的文档说，所以偷到它的人就能下单。RFC 9421 下的签署请求把载荷绑定到私钥，并加上正负 60 秒的时间戳窗口来防重放。AdCP 3.x 接受 bearer token、双向 TLS 或签名。目标 2027 年初的 4.0 版将让签名成为花钱操作的强制要求。

由此得出一条实用规则：给只读工具宽泛的访问权限，把花钱的工具放在强有力的、与账户绑定的凭证之后。绝不要让同一个共享密钥既能浏览目录又能创建购买。

## 护栏：预算上限、批准与定价数据完整性

有预算的 Agent 需要三类限制：硬上限阻止超过设定金额的支出；批准阈值把更大的操作交给人；数据规则阻止 Agent 根据不真实的数字行动。

AAMP 2.3 把这三类都建进了 IAB 的参考 Agent。涉及支出承诺的路径在基于价值的阈值之外需要人工批准，"库存可用性始终基于真实而非推导的数字"。定价修复针对的是 IAB Tech Lab 所说的"CPM 幻觉"：早期 Agent 版本会在真实定价数据缺失时编造一个 CPM。现在一个来源字段记录每个价格的出处。

代码里也有同样的修复。卖方 Agent v2.1.1 把未知的可用性数字设为 null，"绝不编造"。2026 年 7 月 29 日发布的 2.3.2 版让交易创建"要求一个真实的底价（不接受编造的默认值）"。重试是另一个风险。AdCP 要求在 create_media_buy 和其他变更上使用 idempotency_key，这样重试的请求就不会重复预订。

平台也在增加自己的控制。PubMatic 为其 AgenticOS 平台设置的护栏于 2026 年 8 月 5 日公布，包括预算阈值、库存白名单和用一次性验证码确认的批准。AdCP 的治理 Agent 按设计更为有限：规范把 check_governance 称为"一个接口，而不是执行器"。

下面是平台可以附加到每个 Agent 凭证上的策略示例。字段名是我们自己的，不是来自 AAMP 或 AdCP；值是示例。

```
{
  "agent_id": "buyer-agent-retail-01",
  "account_id": "acct-4471",
  "allowed_tools": ["get_products", "get_media_buy_delivery", "create_media_buy", "update_media_buy"],
  "read_only_tools": ["get_products", "get_media_buy_delivery"],
  "spend_limits": { "currency": "USD", "per_order_max": 25000, "per_day_max": 100000 },
  "human_approval": { "required_above": 10000, "approver_role": "trading-lead", "expires_after_hours": 24 },
  "pricing_rules": { "require_price_source": true, "reject_if_price_missing": true, "max_cpm": 45.0 },
  "idempotency": { "required_on_writes": true, "key_ttl_hours": 72 },
  "audit_log": { "log_inputs": true, "log_outputs": true, "retention_days": 400 }
}
```

## 审计日志：证明 Agent 做了什么

当 Agent 预订错了东西，你需要快速回答三个问题：谁要求的？到底发了什么？你的系统返回了什么？只有日志能回答。

AdCP 让治理决策可以查询：每个决策都会产生一个 get_plan_audit_logs 条目，被描述为"不可变、带时间戳、可复现"。IAB 卖方 Agent 在 2026 年 8 月 4 日的 2.4.0 版里增加了一个事件日志端点 GET /events。PubMatic 说，它的系统记录每个 Agent 操作做了什么、何时、在什么参数下、是否有人参与。

把 Agent 日志当作财务记录对待。放在 Agent 够不着的地方，把每条记录与发起调用的凭证关联起来，并与交付数据连接。如果已经为竞价保留了日志级数据，这个连接会更容易。根据《欧盟 AI 法案》，某些 Agent 决策可能也需要记录以备监管；何时需要，见关于欧盟 AI 法案与广告的文章。

## Agent 工作流如何映射到 OpenRTB 与 OpenDirect

Agent 协商，现有的渠道执行。AAMP 和 AdCP 都不取代竞价或订单系统。下表显示典型的 Agent 操作落在哪里。

| Agent 工作流 | 最接近的 OpenRTB / AdCOM 对象 | 今天的缺口 |
| --- | --- | --- |
| 发现库存 | adomain、site/app bundle、AdCOM placement | 没有标准的能力清单 |
| 请求报价 | BidRequest.imp[] 与 bidfloor | 卖方之间定价语义不同 |
| 协商条款 | 没有直接对应的对象；交易通过 Deal 对象 | 还价靠人工，不走协议 |
| 下单购买 | BidResponse.seatbid[].bid[] | 接受隐含在结算里 |
| 验证交付 | impression 与可见性信号 | 验证由厂商报告，未标准化 |
| 衡量结果 | 没有标准的展示后对象 | 报告 API 各属专有 |
| 结算付款 | 没有对象 | 开票完全在协议之外 |

## 已发布标准与提案的对照

术语变化很快，所以把能拿来构建的东西和可能变化的东西分开很有帮助。状态截至上次更新，来源见上面的检查清单。

**已发布（已有发布版本）：**

- 执行标准：OpenRTB 2.6-202606、AdCOM 1.0 与 OpenDirect 2.1。
- IAB 的 Agent 工作：AAMP 2.3 参考买方与卖方 Agent、Agentic Real-Time Framework（ARTF）v1.0 标签与 Agentic Audiences v1.1。
- Agent 协议：MCP 2026-07-28、A2A v1.0 与 AdCP 3.2（当前标签 3.2.9）。
- 注册表：IAB Tech Lab 与 AgenticAdvertising.org。

**提案（草案、评议中或计划中）：**

- AAMP 3.0 与 OpenProposal，评议至 2026 年 11 月 10 日。
- 最终版 IAB Deals API v1.0，我们未能确认。
- "面向 Agent 的 ads.txt"，仍是路线图项目。
- AdCP 4.0，要求为花钱操作签署请求，目标 2027 年初。

**只覆盖了一部分：**Agent 的行为。AgenticAdvertising.org 的"AAO Verified"标志用规范测试投放来测试协议一致性，IAB Tech Lab 审核注册表条目。两者都不认证 Agent 如何花预算。连接外部 Agent 的数据风险，见关于 AI Agent 与数据泄露的文章。

## 常见问题

**什么是 IAB Tech Lab 的 AAMP？**

AAMP（Agentic Advertising Management Protocols，Agent 广告管理协议）是 IAB Tech Lab 围绕广告 AI Agent 的总括项目。它扩展了 OpenRTB、OpenDirect、AdCOM 和 Deals API 等现有标准，增加了参考买方与卖方 Agent 和一个注册表。2.3 版于 2026 年 7 月 30 日发布，带 OpenProposal 的 3.0 版公开评议至 2026 年 11 月 10 日。

**对出版商来说，Agent 就绪意味着什么？**

意味着 Agent 可以把你的产品和交易作为数据读取，并通过 MCP 或 A2A 端点找到你。它可以确认你就是你说的那个人，然后通过带有限制和日志的认证 API 预订。大多数工作是清理你已有的目录、交易和订单数据，正如上面的检查清单所示。

**我需要同时用 MCP 和 A2A 吗？**

今天不需要。2026 年 11 月 9 日 IAB Tech Lab 注册表里的 53 个条目中，52 个用 MCP。先从一个 MCP 服务器开始，如果合作伙伴要求 Agent 之间的委托，再加一张 A2A Agent 卡片。

**Agent 如何避免编造价格？**

拒绝根据没有来源的价格行动。AAMP 2.3 在 IAB Tech Lab 指出"CPM 幻觉"后增加了一个定价来源字段，它的卖方 Agent 现在在创建交易之前要求一个真实的底价。你的平台在自己这边也应该执行同样的规则。

**什么是 Agentic Advertising Connect？**

这是 AgenticAdvertising.org（发布 AdCP 的机构）办的一系列社区聚会。澳大利亚的第一场于 2026 年 10 月 22 日在悉尼举行，由创始成员介绍并做了现场演示。新加坡场被宣传为亚洲第一场。

## 在自有基础设施上如何运作

检查清单的第 10 到 15 行讲的是控制：谁可以调用、能花多少钱、哪些价格算真实、记录存在哪里。这些是你让 Agent 调用的系统的属性，而不是 Agent 的属性。AdSovereign 是企业级 RTB 技术栈（DSP、SSP、交易所、DMP 与数据洁净室），设计为在你自己的环境中运行，所以工具端点、支出限制、批准阈值和审计日志都落在你运营的基础设施上。然后由你自己的安全团队设定凭证范围并保管日志。集成页面列出了支持的协议，安全页面描述了访问控制。

## 来源

1. IAB Tech Lab，"IAB Tech Lab 发布 AAMP 2.3，为 Agent 广告带来企业级基础设施与隐私尽职调查"（2026 年 7 月 30 日）。iabtechlab.com/press-releases/iab-tech-lab-releases-aamp-2-3-bringing-enterprise-grade-infrastructure-and-privacy-diligence-to-agentic-advertising/
2. PPC Land，"AAMP 2.3 阻止 AI Agent 编造广告价格，IAB Tech Lab 称"（2026 年 7 月 30 日）。ppc.land/aamp-2-3-blocks-ai-agents-from-inventing-ad-prices-iab-tech-lab-says/
3. IAB Tech Lab，"IAB Tech Lab 推出 AAMP 3.0，规范 Agent 广告从询价到购买的流程"（2026 年 9 月 22 日；评议期延长至 2026 年 11 月 10 日）。iabtechlab.com/press-releases/iab-tech-lab-introduces-aamp-3-0-with-openproposal/
4. PPC Land，OpenProposal 详解（2026 年 10 月 25 日）。ppc.land/openproposal/
5. IAB Tech Lab，"Agentic Advertising and AI"标准页面（2026 年 11 月 9 日访问）。iabtechlab.com/standards/agentic-advertising-and-ai/
6. IAB Tech Lab，"推出 IAB Tech Lab Agent 注册表"（2026 年 3 月 4 日）。iabtechlab.com/introducing-the-iab-tech-lab-agent-registry/
7. IAB Tech Lab，"Navigating the Agentic Frontier：IAB Tech Lab 2026 路线图"（信函，2026 年 4 月；注册表 2026 年 3 月 3 日上线）。iabtechlab.com/navigating-the-agentic-frontier-the-iab-tech-lab-2026-roadmap/
8. IAB Tech Lab，Agent 与 MCP 服务器注册表（2026 年 11 月 9 日读取）。registry.iabtechlab.ai/
9. AgenticAdvertising.org，注册表统计接口（2026 年 11 月 9 日读取）。agenticadvertising.org/api/registry/stats
10. IAB Tech Lab，"IAB Tech Lab 发布 Deals API，规范程序化交易同步"（2025 年 12 月 4 日）。iabtechlab.com/press-releases/iab-tech-lab-releases-deals-api-to-standardize-programmatic-deal-sync/
11. IABTechLab，seller-agent 发布 v2.0 至 v2.4.2（2026 年 7 月 8 日至 8 月 18 日）。github.com/IABTechLab/seller-agent/releases
12. IABTechLab，agentic-real-time-framework（ARTF）仓库与 v1.0 发布（2026 年 7 月 20 日）。github.com/IABTechLab/agentic-real-time-framework
13. IABTechLab，Dynamic Traffic Engine 仓库（2026 年 11 月 9 日访问）。github.com/IABTechLab/DynamicTrafficEngine
14. InteractiveAdvertisingBureau，OpenDirect 发布，OpenDirect 2.1（2024 年 7 月 8 日）。github.com/InteractiveAdvertisingBureau/OpenDirect/releases
15. InteractiveAdvertisingBureau，openrtb2.x 发布，2.6-202606（2026 年 6 月 11 日），以及 OpenRTB 2.6 规范。github.com/InteractiveAdvertisingBureau/openrtb2.x/releases
16. InteractiveAdvertisingBureau，AdCOM 规范仓库（2026 年 11 月 9 日访问）。github.com/InteractiveAdvertisingBureau/AdCOM
17. Model Context Protocol，规范发布，修订版 2026-07-28（2026 年 7 月 28 日）。github.com/modelcontextprotocol/modelcontextprotocol/releases
18. Model Context Protocol，"Authorization"，规范修订版 2026-07-28（2026 年 11 月 9 日访问）。modelcontextprotocol.io/specification/2026-07-28/basic/authorization
19. A2A Project，发布 v1.0.0（2026 年 3 月 12 日）与 v1.0.1（2026 年 5 月 28 日），以及规范。github.com/a2aproject/A2A/releases
20. AdCP 文档 3.2.8，"Authentication"（2026 年 11 月 9 日访问）。docs.adcontextprotocol.org/dist/docs/3.2.8/building/by-layer/L2/authentication.md
21. AdCP 文档 3.2.8，"Calling an AdCP agent"（幂等性）（2026 年 11 月 9 日访问）。docs.adcontextprotocol.org/dist/docs/3.2.8/protocol/calling-an-agent.md
22. AdCP 文档 3.2.8，"Trust & Security"（2026 年 11 月 9 日访问）。docs.adcontextprotocol.org/dist/docs/3.2.8/trust.md
23. AdCP 文档 3.2.8，"Seller verification"（2026 年 11 月 9 日访问）。docs.adcontextprotocol.org/dist/docs/3.2.8/verification/overview.md
24. AdCP 文档 3.2.8，"Versioning & Governance"（2026 年 11 月 9 日访问）。docs.adcontextprotocol.org/dist/docs/3.2.8/reference/versioning.md
25. adcontextprotocol/adcp，GitHub 发布，v3.2.9（2026 年 11 月 9 日）。github.com/adcontextprotocol/adcp/releases
26. PPC Land，"PubMatic 的护栏阻止 AI Agent 进入未批准的广告库存"（2026 年 8 月 5 日）。ppc.land/pubmatic-guardrails-block-ai-agents-from-unapproved-ad-inventory/
27. AllAI Events，"Agentic Advertising Connect - Australia"活动页（活动于 2026 年 10 月 22 日）。allai.events/event/agentic-advertising-connect---australia
28. Luma，"Agentic Advertising Connect - Singapore"活动页（2026 年 11 月 9 日访问）。luma.com/sjrmg8y9

## 更新日志

- **2026 年 11 月 9 日。**第一版。16 项能力的检查清单；AAMP 3.0 评议截止 2026 年 11 月 10 日；AdCP 3.2.9；注册表数量：IAB Tech Lab 53 个、AgenticAdvertising.org 35 个已注册。下次审阅 2026 年 12 月 9 日。

*作者：Art Kukharenko，AdSovereign 首席执行官。发布：2026 年 11 月 10 日。最后更新：2026 年 11 月 10 日。*

## 补充信息

- **名称：**Agent 就绪的广告基础设施：AAMP、AdCP 与程序化广告中的 Agent AI 对你的技术栈的要求
- **描述：**在 AI Agent 可以通过它买卖之前，广告平台需要什么：一份 16 项检查清单，映射到 AAMP、AdCP、MCP 与 OpenRTB，区分已发布与提案。

---

原文链接：https://adsovereign.com/blog/agent-ready-ad-infrastructure
