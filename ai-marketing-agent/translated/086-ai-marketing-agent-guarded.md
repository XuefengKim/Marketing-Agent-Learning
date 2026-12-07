# AI 营销 Agent 实际在做什么，以及如何搭建一个有防护的 Agent

来源：SitePoint（Sophie Marks）· 2026-11-24
原标题：What an AI Marketing Agent Actually Does, and How to Build a Guarded One

AI 营销 Agent 是一个把语言模型与真实工具（如 CRM、广告平台 API 或 CMS）配对、让它朝着目标工作而不是遵循固定脚本的系统。这就是核心思想。许多被贴上 Agent 营销标签的东西，要么是这个循环的包装，要么是换了个新名字的定时任务。

本文用代码层面的语言拆解其机制，走过一个带测试的最小有防护 Agent 循环，并给出一个框架，用于决定什么自己搭建、什么购买、什么要远离任何自主系统。产品能力变化很快，请核查每个厂商的最新文档。

## 核心要点

- **Agent 是目标、工具集与循环。**模型在运行时选择下一个动作，而不是遵循你事先写好的分支。
- **护栏属于代码。**花费上限、白名单与审批阈值绝不能依赖提示词。
- **原型是容易的部分。**验证、重试、日志与评估才是花去数周的地方。
- **让自主程度与可逆性匹配。**让 Agent 做可逆、可衡量的工作，不可逆的动作保留人工监督。
- **把厂商的说法当作说法。**要求看日志，并在自己的数据上测试。

## 这个术语承载了太多含义

过去几年里，许多营销功能被改了名字。邮件序列、线索评分与广告系列工具现在常常被描述为 Agent。诚实的问题是，某个产品是真正的架构转变，还是加了聊天框的营销自动化。两者都存在：有些系统运行感知-推理-行动循环并动态选择工具，有些则是 if/else 分支加一个模型写主题行。

## 目标、工具、循环

剥离营销语言，Agent 有三个部分：

- **目标**，用自然语言表达，或作为可衡量的指标。
- **工具集**：模型被允许调用的函数，每个函数由模式（schema）描述。
- **循环**，一直运行到目标达成、触及上限或人工介入。

推理步骤是一次模型调用。你把当前状态、目标与可用工具传给它，它以文本或结构化的工具调用请求回应。你的代码执行调用，把结果反馈回去，再次询问。OpenAI 的函数调用指南把这描述为你的应用与模型之间的对话，这是大多数 Agent 框架底层的原语。

把它与 cron 任务对比。cron 任务运行一条规则，比如每天早上暂停点击率低于阈值的广告。它无法决定本周单次获客成本比点击率更重要。Agent 可以，因为分支由模型在运行时根据数据选择，而不是由你在编写时选择。一个有用的测试是：如果你能在系统运行之前画出完整的决策树，它就是自动化；如果路径取决于模型在看到数据之后做出的决定，它就是 Agent。

## 循环，分阶段看

- **感知。**从广告平台的报告端点、CRM webhook 或数据库读取当前状态。普通代码，不涉及模型。
- **推理。**一次模型调用，包含目标、状态、过去行动的摘要，以及 Agent 可能使用的每个工具的模式。
- **行动。**模型返回结构化的工具调用。你的代码对照模式与护栏验证参数，然后执行。
- **观察。**捕获结果，包括失败。限流错误或验证错误是下一步的信息。
- **更新记忆。**记录行动与结果，让 Agent 不重复自己。
- **重复或停止。**循环直到目标达成、达到迭代上限，或护栏升级给人工处理。

第二步与第三步依赖函数调用：工具用带类型参数声明，模型返回匹配的参数。Hugging Face 的函数调用指南展示了相同的模式。要跨系统连接工具，Model Context Protocol 是一个把 LLM 应用与外部数据源和工具集成的开放协议。你不再需要为每个 CRM 与广告账户写适配器，而是把 MCP 客户端指向一个以可发现的模式暴露这些工具的服务器。

## Agent 行为在营销工具中的体现

**线索评分与路由。**Agent 读取 CRM 状态，用查询丰富它，给线索打分，并写回负责人与下一步行动。当它根据缺失的内容选择调用哪些丰富工具时，就是 Agent 行为；当分数是固定模型输出再接入一条规则时，就不是。

**广告创意生成与测试。**Agent 根据品牌输入生成变体，启动结构化测试，读取效果数据，并把预算移向有效的方向。这是最清晰的闭环反馈之一，因为结果信号是数值化且快速的。

IBM 关于营销中 AI Agent 的概述描绘了类似的演进：从一端的脚本化聊天机器人，到另一端决定、设计工作流并使用函数调用的 Agent。大多数产品处于两者之间。

## AI Agent 与营销自动化

厂商有时会模糊这条线。从外部也能分辨的四个标准：

| 标准 | 营销自动化 | AI 营销 Agent |
| --- | --- | --- |
| 输入 | 触发器触发（表单提交、日期、标签添加） | 设定目标，例如把 CPA 控制在目标之下 |
| 路径 | 事先定义的固定分支 | 模型在运行时决定工具选择 |
| 调整 | 静态规则，直到人工修改 | 结果反馈改变下一步行动 |
| 失败 | 响亮且可预测地崩溃 | 可能自信且无声地失败 |

实践测试：给它一个没有预设工作流的目标，看它是组合出一条路径还是返回一句道歉。在运行中改变数据，检查下一步是否不同。要求查看工具调用日志，因为真正的 Agent 会产生日志。问工具调用失败时会发生什么；脚本会抛出异常，而 Agent 应该重试或重新规划。

## 什么交给 Agent

三个问题决定这一点，没有一个是关于模型有多聪明：错误能否被快速发现、行动能否被撤销、一次错误决策的代价是多少？

- **合理交给它的：**起草文案变体、总结广告系列效果、标记数据不匹配、撰写内部简报、暂停明显表现不佳的广告。
- **保留人工监督的：**跨账户的预算重新分配、法律/医疗/金融声明、定价与折扣变更、发给具名客户的消息，以及最终的品牌语调签核。

一次人工审批步骤花费几分钟。在这些领域一次无人监督的错误可能代价高得多。

## 自建还是购买

对许多团队来说，实际的答案是：搭建触及专有数据与内部系统的编排层，并评估现成工具来处理其他团队已经解决的窄而高频的任务。人们在自建时低估的不是原型（一个下午就能完成），而是之后的一切：模式验证、重试、幂等性、限流处理、提示词版本管理、成本控制、审计日志与评估工具。

| 因素 | 自己搭建 | 评估现有工具 |
| --- | --- | --- |
| 首见价值的时间 | 数周到数月 | 通常几天 |
| 持续维护 | 归你，包括 API 变更 | 归厂商 |
| 对特殊内部逻辑的适配 | 适配特殊内部逻辑 | 可能受限 |
| 最适合 | 编排与专有数据 | 高频、定义明确的任务 |

广告创意是现有工具路线的常见候选，因为量大且循环在不同业务间相似。这个领域的厂商对产品的描述各不相同，因此要比较范围、集成与定价。举一个例子，Larven 描述了一个运行 Meta 广告、从 Shopify 这样的商店拉取产品与文案、并连接到你自己的广告账户的 AI 营销 Agent。把任何此类描述都视为厂商自己的说法，在承诺之前先用自己的数据试用验证。

## 实战示例：一个有防护的预算 Agent

目标：在每日上限内控制花费，同时让模型提议预算变更。模型以函数形式注入，因此你可以接入任何厂商的函数调用 API，或用桩（stub）做测试。重要的是，每个限制都在代码中强制执行。模型提议，你的代码决定。

```python
"""一个最小的有防护 Agent 循环。模型以函数形式注入，因此你可以
换入任何厂商的函数调用 API，或用桩做测试。"""
from dataclasses import dataclass, field

@dataclass
class Guardrails:
    allowed_campaigns: set
    daily_cap: float  # 所有广告系列的每日预算总额上限
    max_change_pct: float = 0.2  # 更大的单次变更需要人工审批
    max_actions: int = 5  # 每次运行的上限

@dataclass
class State:
    budgets: dict  # campaign_id -> 每日预算
    log: list = field(default_factory=list)
    pending: list = field(default_factory=list)

def check(call, state, g):
    """返回 'run'、'approve' 或 ('deny', reason)。在代码中强制执行，绝不靠提示词。"""
    if call["name"] != "adjust_budget":
        return ("deny", "unknown tool")
    cid, new = call["args"]["campaign_id"], call["args"]["new_daily_budget"]
    if cid not in g.allowed_campaigns or cid not in state.budgets:
        return ("deny", "campaign not allowed")
    if new < 0:
        return ("deny", "negative budget")
    others = sum(v for k, v in state.budgets.items() if k != cid)
    if others + new > g.daily_cap:
        return ("deny", "daily cap exceeded")
    old = state.budgets[cid]
    if old and abs(new - old) / old > g.max_change_pct:
        return "approve"
    return "run"

def run(model, state, g):
    """model(state) -> 一个工具调用字典，或在无事可做时返回 None。"""
    for _ in range(g.max_actions):
        call = model(state)
        if call is None:
            break
        verdict = check(call, state, g)
        state.log.append({"call": call, "verdict": verdict})
        if verdict == "run":
            state.budgets[call["args"]["campaign_id"]] = call["args"]["new_daily_budget"]
        elif verdict == "approve":
            state.pending.append(call)
    return state
```

测试用一个桩代替模型。它们确认小幅变更会执行、大幅变更等待审批、每日上限与白名单得到执行、未知工具被拒绝，以及一个永不停歇的模型会被动作上限拦住且所有内容都被记录：

```python
from agent_loop import Guardrails, State, check, run

G = Guardrails(allowed_campaigns={"a", "b"}, daily_cap=200)

def call(cid, new):
    return {"name": "adjust_budget", "args": {"campaign_id": cid, "new_daily_budget": new}}

def test_small_change_runs():
    assert check(call("a", 105), State({"a": 100, "b": 50}), G) == "run"

def test_large_change_needs_approval():
    assert check(call("a", 150), State({"a": 100, "b": 50}), G) == "approve"

def test_cap_and_allow_list_are_enforced():
    s = State({"a": 100, "b": 90, "c": 10})
    assert check(call("a", 115), s, G) == ("deny", "daily cap exceeded")
    assert check(call("c", 11), s, G) == ("deny", "campaign not allowed")
    assert check({"name": "delete_account", "args": {}}, s, G) == ("deny", "unknown tool")

def test_loop_stops_at_action_limit_and_logs_everything():
    s = State({"a": 100, "b": 50})
    g = Guardrails({"a", "b"}, 500, max_actions=3)
    run(lambda st: call("a", st.budgets["a"] + 1), s, g)  # 一个永不停歇的模型
    assert len(s.log) == 3 and s.budgets["a"] == 103

def test_denied_and_pending_actions_do_not_change_budgets():
    s = State({"a": 100, "b": 50})
    g = Guardrails({"a", "b"}, 500)
    seq = iter([call("a", 150), call("a", 600), None])  # 需要审批，然后超出上限
    run(lambda st: next(seq), s, g)
    assert s.budgets["a"] == 100 and len(s.pending) == 1
```

用 pytest 运行它们。在真实部署中，模型函数会用状态、目标与工具模式调用你的厂商，然后返回解析后的工具调用。

## 这个草图的局限

- 它只处理一个工具。真实的 Agent 需要多个，比如报告、暂停广告与请求审批。
- 它把状态保存在内存中。生产系统需要持久存储与幂等动作，让重试无法把一次变更应用两次。
- 阈值是占位符。请根据你的花费与风险承受能力设定自己的上限与百分比。
- 它验证调用，但不验证数据。如果上游数字错了，Agent 会据此行动。

## 值得规划的故障模式

**失控的花费。**预算 API 即时生效，变更会累积。如果没有自己代码中的硬上限，一次推理错误就变成一笔账单。

**脏的上游数据。**过时的 CRM 记录、损坏的产品 feed 或归因错误的转化。Agent 会自信地根据错误输入行动，留下一份推理充分的错误决策审计记录。

**缺失的审计记录。**如果你无法重建 Agent 为什么行动，你就无法修复或为它辩护。德勤的《企业 AI 现状》报告称，近四分之三的公司计划在两年内部署 Agent 式 AI，而其中只有 21% 的公司报告拥有成熟的 Agent 治理模型。

## 实用的护栏

- **最小权限凭证。**每个 Agent 一个单独的 API 密钥，精确限定在它需要的范围内，绝不用共享的管理 token。
- **代码中的硬上限。**每日花费上限与每次调整的最大百分比变化，在模型之外强制执行。
- **人工介入阈值。**定义哪些动作始终需要审批。
- **记录每次工具调用。**输入、输出、错误、模型与提示词版本，附可查询的时间戳。
- **从只读开始。**以建议模式运行，把建议与你的团队会做的事对比。

## 常见问题

## 什么是营销中的 AI Agent？

一个把语言模型与真实工具配对、让它追求目标的系统。它读取状态、决定行动、执行它、观察结果，再次决定。

## 它与营销自动化有何不同？

自动化从触发器出发，遵循事先定义的分支。Agent 从目标出发，在运行时选择工具。

## Agent 能取代营销人员吗？

就现有证据而言不能。它们擅长处理高频、可衡量、可逆的工作。战略、定位与最终品牌审批仍属于人。

## Agent 在技术上依赖什么？

函数调用——工具按模式声明，模型返回匹配的参数——以及越来越多地用于连接工具的 Model Context Protocol。

## 多大的自主程度是安全的？

取决于错误被发现的速度、行动是否可逆，以及一次错误决策的代价。自动化便宜且可逆的部分；监督其余部分。

## 主要风险是什么？

错误的工具调用、失控的花费、对脏数据的自信行动，以及大规模的品牌漂移。缺失的审计记录让所有这些都更难诊断。

## 结论

AI 营销 Agent 没有听起来那么神奇：目标、一组工具与一个带限制的循环。模型的智能很重要，但它周围的系统决定了它是否安全可运行。把工具定义得狭窄，在代码中强制执行限制，记录一切，从只读开始，只有在证据支持时才扩大自主程度。

---

原文链接：https://www.sitepoint.com/what-an-ai-marketing-agent-actually-does-and-how-to-build-a-guarded-one/
