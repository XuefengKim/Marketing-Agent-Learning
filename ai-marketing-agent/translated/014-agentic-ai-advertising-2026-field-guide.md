# 广告中的 Agentic AI：2026 实战指南（媒体购买与 AdOps）

来源：TensorOps（AdTech Lab Research）· 2026 年中
原标题：Agentic AI in Advertising: A 2026 Field Guide (Media Buying & AdOps)

此时此刻，r/PPC 上某个本地商家正在解释，Google 的"免费"投放设置如何在一周内烧掉了他 3,000 美元广告费，并问 AI Agent 是不是能做得更好。2026 年的诚实答案是：也许能做好其中一部分，但不是真正重要的那部分。这个差距——Agent  genuinely 能端到端跑通什么，和什么仍然需要一个懂业务的人——才是今年 Agent 化广告的真实故事。

炒作声很大。在 2026 年 CES 上，Agentic AI 是所有 panel 和产品发布的主导主题，各平台在主舞台上推销自主媒体购买。然而买方的热情明显低于营销声势。用一位参观完展会的人的话说，买方觉得 Agentic AI "有趣但不紧迫"。本指南试图同时守住两个事实：基础设施的转变是真实且加速的，而其中大部分仍处于早期、不均衡、有人监督的阶段。

## 什么是广告中的 Agentic AI，它与自动化有什么不同？

Agentic AI 指的是能够感知情况、推理出多步骤计划、并朝着目标采取行动、只需最少人工干预的自主系统。在广告中，一个 Agent 可能阅读投放简报、搭建广告组、设定出价和预算、生成并轮换创意、挖掘否定关键词、暂停表现不佳的广告，然后汇报回来，追求的是目标每次获客成本（CPA）这样的目标，而不是执行固定脚本。

许多管理者理解的自动化是"把我们团队今天做的动作搬到 AI 上"。但 AI Agent 能做的更多。例如，它们一次处理一百万 token 的能力，让它们可以在一遍扫描中遍历所有定位规则的可能性并选出相关的值。Agent 的优势还不止于此。

AI 系统与其它自动化不同的另一个要素，是基于记忆随时间学习和改进的能力。在经典控制系统中，我们会实现一条规则：如果每次点击成本（CPC）超过 X，就降低出价。这是一个确定性、被动的过程。定义了 2024 和 2025 年的生成式 AI 按需生产素材和文案，但每次都要等提示词。Agentic 系统是目标导向、自适应的。你告诉它们要达成什么，它们想办法做到，然后从结果中学习。行业定义大致收敛于此：使用自主和半自主 AI Agent，在最少监督下规划、交易和优化媒体。

![图 1：同一轴线上的三种模式——脚本自动化、提示生成与目标驱动 Agent](assets/014-agentic-ai-advertising-2026-field-guide/fig-1.svg)

广告这个领域特别适合 Agent。它建立在为端到端数据驱动实验而设计的接口之上，大多数决策范围有限且可逆，而事实依据（广告支出回报率 ROAS、填充率、点击率 CTR、可见度）可以在几小时或几天内衡量，而不是几个季度。一个 Agent 可以行动、看到行动是否奏效、然后调整，全部在一个下午内完成。很少有企业软件领域能提供这么紧的反馈回路。

贯穿全文的一个提醒是：Agent 的水平只取决于它底下的数据、追踪和结构。把一个复杂的 Agent 指向损坏的转化追踪和广泛匹配关键词，它会自信地朝着错误的结果优化，而且比人类更快、规模更大。那 3,000 美元的烧钱不是 Agent 能自动解决的问题；在错误的设置下，它是 Agent 可能加速的问题。

![图 6：同一个 Agent，两种基础——结果由底下的数据决定](assets/014-agentic-ai-advertising-2026-field-guide/fig-2.svg)

## AI Agent 与 Meta Advantage+、Google Performance Max 和平台内置自动驾驶有什么不同？

今天任何在媒体购买中使用 Agent 的人都会遇到这个问题：我该用哪个 Agent？自己的？平台的？

简短的答案是：Advantage+ 和 Performance Max 是强大的黑盒优化器，在单一平台的边界内运行。你自己拥有的 Agent 是一个可以跨多个平台推理、并学习你组织的秘密而不把它们分享给平台的层。

Meta Advantage+ 在你提供预算和目标后，自动完成定位、版位、创意测试和出价，而 Google 走了不同的方向。Google Performance Max 把搜索、展示、YouTube、Gmail 和地图库存统一在素材组和转化信号之后。然而，它仍然是其平台的辅助工具。内置的顾问工具离 Agent 又近了一步。Google 的 Ads Advisor 和 Analytics Advisor 直接在 Google Ads 和 Google Analytics 内推出，不只是展示建议；它们能发现问题、修正设置、并用自己的决策逻辑执行优化，由人来批准或指挥。这些是朝着执行方向缓慢靠近的对话式副驾驶，重要的是，它们仍然受 Google 生态系统的约束。

不要把这些工具看作竞争，而应把它们看作你 Agent 在两个维度上的伙伴。你的 Agent 将是跨平台的，通过 API 和新协议跨生态系统读写，而不是生活在某一个平台内。在某些情况下，它们会直接与平台的 Agent 合作。

![图 2：自主权的边界——Agent 拥有循环，关键决策仍交给人](assets/014-agentic-ai-advertising-2026-field-guide/fig-3.svg)

## 媒体购买与 AdOps 领域 AI Agent 的最新水平如何？

2026 年中真正的最新水平是"真实的基础设施、早期的部署，以及关于标准的激烈争论"。两件事同时在发生。

首先，Agentic 能力正在被嵌入整个广告技术链：从需求方平台（DSP）到供应方平台（SSP），再到试图治理它们标准机构。这不是一次单一的产品发布，而是整个生态系统的协同冲刺。

其次，花钱的人保持务实。Razorfish 的首席创新与社交官描述了 CES 上的主流情绪，称 Agentic 体验"不可避免但渐进"、"还没到黄金时间"。IAB Tech Lab 的首席执行官说得更直白，预测会出现"几次错误启动"，并警告实际采用"将需要多年的市场实验、标准化和跨平台、代理商与出版商的对齐"。调查反映了这种犹豫：大多数广告专业人士把准确性和透明度问题列为把方向盘交给 Agent 的首要障碍。

所以前沿是真实的，但崎岖。最具体的进展集中在三个领域：经人工批准执行的原生平台 Agent、排查故障和优化收益的供应方 Agent，以及让买卖双方 Agent 能够彼此对话的协议层。

### 2026 年哪些公司和产品在为广告构建 AI Agent？

2026 年的严肃活动集中在已经掌握数据和 API 的平台和 DSP/SSP，以及在它们之上做实验的控股公司。代表性样本如下：

在平台和需求侧，Google 如前所述，在其产品内推出了 Ads Advisor 和 Analytics Advisor，并为其 Ads API 发布了开源 MCP 服务器。Amazon 把 DSP 和广告控制台合并为统一的 Campaign Manager，内置 AI Agent，并开放了一个封闭测试版 MCP 服务器，让外部 Agent 可以接入其广告平台。Yahoo 的 DSP 在 2026 年 1 月的 CES 上嵌入了一个 Agent "智能层"，并把产品组织成三区维恩图：Yours、Mine 和 Ours。Yours 是伙伴侧：带上你自己的 Agent 和你自己的数据，通过 MCP 或直接 API 集成接入 Yahoo。Mine 是 Yahoo 侧：生活在 DSP 内的原生 Agent，处理激活、故障排查和受众发现。Ours 是重叠区，也是真正有趣的区域——跨越双方的定制 Agent 到 Agent 流程，每次执行都有人工审批关口。这个框架在 Yahoo 之外也有用：2026 年大多数企业级发布都会是这个维恩图的某种版本，因为没有严肃的买方愿意把全部推理都放进单一平台的围墙里，也没有严肃的平台愿意在没有握手的情况下把执行交给外部 Agent。Viant 推出了 Outcomes，一个围绕其"Lattice Brain"构建的"完全自主的广告产品"，无需用户干预即可做出优化决策，定位为迈向自主 DSP 的一步。

![图 4：Yahoo DSP 框架三区维恩图——Yours、Mine 和 Ours](assets/014-agentic-ai-advertising-2026-field-guide/fig-4.svg)

在供应侧，PubMatic 于 2026 年 1 月 5 日推出了 AgenticOS，将其定义为一个 Agent 到 Agent 的广告操作系统，广告主在自己偏好的 LLM 界面中定义目标、护栏、品牌安全要求和创意参数，由一组协调的 Agent 在这些边界内规划、执行和优化。AgenticOS 此后已被用于实时交易故障排查集成。

在代理商和广播商中，MiQ 谈到通过其 Sigma 交易 Agent 扩展 Agentic 广告购买，NBCUniversal 公开测试通过 AI Agent 销售媒体，Omnicom 确认使用 Agent 到 Agent 基础设施进行实时 Agentic 媒体购买。

关于厂商主张的一句提醒：一个平行的、更小的"AI 媒体购买"工具生态以固定月费和抢眼的 ROAS 倍数做营销。有些是有用的；许多只是平台 API 的一层薄包装。对待任何"3.8 倍 ROAS"或"70% CPA 降幅"的承诺，要像对待任何效果营销话术一样：先问方法论、基线和案例研究，再相信。

### 广告技术中有开源的 AI Agent 框架吗？

值得区分两个不同的层：通用 Agent 框架，以及广告技术专用的标准和基座。

构建 Agent 本身，团队会使用 LangGraph、CrewAI 和 AutoGen 等通用框架，并且越来越多地使用 Anthropic 的 Model Context Protocol（MCP）作为 Agent 与其所作用系统之间的连接组织。MCP 在这里格外重要，因为新兴的广告协议都建立在它之上。

广告专用的标准才是 2026 年真正有趣且有争议的地方。有一场公开辩论：Agentic 交易是需要新标准，还是应该扩展现有的程序化技术栈。"从零构建"的一方有 Ad Context Protocol（AdCP），于 2025 年底推出。它建立在 MCP 之上，定义了发现、比较和投放激活等核心任务，并且异步运行（响应可能需要几秒或几天），以便在 Agent 谈判期间留出人工批准的空间。"在已有基础上构建"的一方，IAB Tech Lab 发布了自己的路线图：Agentic RTB Framework（ARTF）、User Context Protocol（UCP），以及一个名为 Agentic Advertising Management Protocols（AAMP）的总括倡议。Tech Lab 的立场是，Agentic 执行已经是数字广告的一部分，明智的路径是把 OpenRTB 和 VAST 等既定标准"Agent 化"。

![图 3：两个存在争议的协议层共享 MCP 基座，互操作性是悬而未决的问题](assets/014-agentic-ai-advertising-2026-field-guide/fig-5.svg)

给开发者的结论是：MCP 是基座，AdCP 和 IAB 基础设施是存在争议的广告专用层，它们之间的互操作性是悬而未决的问题。TensorOps 的开源项目 YieldAgent 正试图提供一个基座，让广告技术 Agent 可以在其上开发、评估，并安全地针对真实平台运行，覆盖需求侧和供应侧 Agent。

![图 4：YieldAgent 六大支柱——领域模型、集成、限定角色、记忆、评估与人工关口](assets/014-agentic-ai-advertising-2026-field-guide/fig-6.svg)

## 自主 Agent 在广告技术中的下一步是什么，团队今天如何开始构建？

在我们看来，方向始终是 Agent 到 Agent。协议正在被构建，让买方 Agent 可以直接与卖方 Agent 谈判，而人设定策略。

对于想要现在行动的团队，这里有一条清醒的四步路径：

1. **修复基础设施：**审计追踪、转化数据和账户结构。
2. **运行一个狭窄、可逆的试点：**从预算分配或否定关键词挖掘开始，采用"仅建议"模式。
3. **实验开源层：**使用 YieldAgent 等工具作为包含护栏和预评估的路线图。
4. **在合理的地方整合商业执行：**使用原生平台 Agent 来学习和执行，但不要把策略外包给它们。

![图 5：自主阶梯——从仅建议开始，随着审计记录积累信任逐步放宽](assets/014-agentic-ai-advertising-2026-field-guide/fig-7.svg)

2026 年最有用的心智模型，是把 Agent 看作不知疲倦、快速、可审计的初级媒体购买员和 AdOps 分析师，而不是高级判断力的替代品。

---

原文链接：https://tensorops.ai/labs/research/agentic-ai-advertising-2026-field-guide
