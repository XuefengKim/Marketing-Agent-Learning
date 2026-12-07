# Claude Agent SDK 的 Meta 广告护栏与人工审批（2026）

来源：PandaWM · 2026-11-16
原标题：Claude Agent SDK Meta Ads Guardrails & Human Approval (2026)

搭建一个能安全起草 Facebook 投放活动的 Claude Agent：can_use_tool 审批、权限规则、hook、预算上限和审计日志。

*最后更新：2026 年 11 月 16 日。Meta、Anthropic 和 OpenAI 的文档于当日核查。*

让一个 AI Agent 触碰一个在投的广告账户，是一个预算决策，而不只是一个技术决策。这篇指南讲的是**护栏**：如何搭建一个 Claude Agent，让它能通过 Meta 的广告 MCP 服务器起草 Facebook 投放活动，同时由人掌控任何会花钱的事。如果你是第一次连接 Claude，先从如何把 Claude 连接到 Facebook Ads 开始。

## 六层护栏

| 层 | 机制 | 它阻止什么 |
| --- | --- | --- |
| Meta token | 员工角色的系统用户，最小权限 | 超出指定广告账户的访问 |
| Meta 服务器 | 写入工具创建的为 PAUSED 状态；激活时先询问 | 广告意外上线 |
| 工具清单 | 允许 / 拒绝的 MCP 工具 | Agent 调用它从不需要的工具 |
| 审批 | can_use_tool 回调或 ask 规则 | 未经审阅的写入 |
| Hook | PreToolUse 预算检查 | 超过你上限的预算 |
| 审计 | 活动日志 + 你自己的日志 | 无人能解释的改动 |

## 第 1–2 层：Meta 已经强制执行的部分

Meta 的广告 MCP 服务器只支持**员工角色**的系统用户 token；管理员角色的系统用户 token 不受支持。最小权限是 `ads_mcp_management` 加上 `ads_read` 或 `ads_management`。写入工具创建的投放活动、广告组和广告为 **PAUSED** 状态，激活是一个独立的工具，会要求用户确认。设计你的 Agent 时，让它永远不需要调用那个工具。

## 第 3–4 层：Claude Agent SDK 中的审批

Claude Agent SDK 在 Python 或 TypeScript 中提供与 Claude Code 相同的 Agent 循环。它的 `can_use_tool` 回调在每次未被预先允许的工具调用之前运行，所以你可以自动批准读取、拒绝激活，并让人审批其他一切：

```
# agent.py - Claude Agent SDK (pip install claude-agent-sdk)，API key 认证
import asyncio, os
from claude_agent_sdk import ClaudeSDKClient, ClaudeAgentOptions
from claude_agent_sdk.types import PermissionResultAllow, PermissionResultDeny

READ_ONLY = {"mcp__meta-ads__ads_get_ad_accounts", "mcp__meta-ads__ads_get_ad_entities",
             "mcp__meta-ads__ads_get_ad_preview", "mcp__meta-ads__ads_get_creatives"}

async def gate(tool_name, tool_input, context):
    if tool_name in READ_ONLY:
        return PermissionResultAllow(updated_input=tool_input)

    if tool_name == "mcp__meta-ads__ads_activate_entity":
        return PermissionResultDeny(message="Activation is done by a human in Ads Manager", interrupt=True)

    if tool_name.startswith("mcp__meta-ads__"):
        print("\nAgent wants:", tool_name, tool_input)
        if input("Approve? [y/N] ").strip().lower() == "y":
            return PermissionResultAllow(updated_input=tool_input)

    return PermissionResultDeny(message="Not approved")

options = ClaudeAgentOptions(
    mcp_servers={"meta-ads": {"type": "http", "url": "<Meta Ads MCP 服务器地址>",
                 "headers": {"Authorization": "Bearer " + os.environ["META_ADS_MCP_TOKEN"]}}},
    can_use_tool=gate,          # 不要同时把受控工具列入 allowed_tools
    strict_mcp_config=True,
)

async def main():
    async with ClaudeSDKClient(options=options) as client:
        await client.query("Draft (paused) a traffic campaign for act_<AD_ACCOUNT_ID> "
                           "from brief.md, then list what you created.")
        async for msg in client.receive_response():
            print(msg)

asyncio.run(main())
```

- 不要把受控工具放进 `allowed_tools`；预先批准的工具会跳过回调。
- `strict_mcp_config=True` 会忽略这台机器上的任何其他 MCP 配置。
- 用 API key 认证。Anthropic 不允许第三方产品用 claude.ai 登录来使用 Agent SDK。
- 把 Meta token 放在自定义环境变量里，比如 `META_ADS_MCP_TOKEN`。

## 同样的规则在 Claude Code 里

对于交互式工作的买手，Claude Code 的权限规则在 allow、ask 和 deny 列表中使用 `mcp__server__tool` 名称：

```
// .claude/settings.json - 自由读取，写入前询问，永不激活
{
  "permissions": {
    "allow": [
      "mcp__meta-ads__ads_get_ad_accounts",
      "mcp__meta-ads__ads_get_ad_entities",
      "mcp__meta-ads__ads_get_ad_preview"
    ],

    "ask": [
      "mcp__meta-ads__ads_create_campaign",
      "mcp__meta-ads__ads_create_ad_set",
      "mcp__meta-ads__ads_create_ad",
      "mcp__meta-ads__ads_update_entity"
    ],

    "deny": [
      "mcp__meta-ads__ads_activate_entity"
    ]
  }
}
```

| 界面 | 允许 | 问人 | 拒绝 |
| --- | --- | --- | --- |
| Claude Code settings.json | 读取工具 | create_*、update_entity | activate_entity |
| Agent SDK | READ_ONLY 集合 | 其他 meta-ads 工具 | activate_entity |
| Messages API MCP 连接器 | configs enabled: true | 你自己的审批步骤 | default_config enabled: false |
| PreToolUse hook | — | — | 任何高于上限的预算 |

## 第 5 层：hook 作为第二道锁

一个 `PreToolUse` hook 以 JSON 形式接收工具输入，并可以返回 `permissionDecision: "deny"` 及理由。这一个会拦截任何高于 200.00 的预算字段，无论它出现在输入的什么位置：

```
// .claude/settings.json（节选）- 一个 PreToolUse hook 作为第二道锁
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "mcp__meta-ads__ads_update_entity",
        "hooks": [{ "type": "command", "command": ".claude/hooks/budget-guard.py" }]
      }
    ]
  }
}
```

```
#!/usr/bin/env python3
# .claude/hooks/budget-guard.py - 拒绝任何高于上限的预算值（单位：分）
import json, sys

CEILING = 20000                      # 200.00，账户货币单位

def budgets(obj):
    if isinstance(obj, dict):
        for k, v in obj.items():
            if "budget" in k and str(v).isdigit():
                yield int(v)
            yield from budgets(v)
    elif isinstance(obj, list):
        for v in obj:
            yield from budgets(v)

event = json.load(sys.stdin)

if any(b > CEILING for b in budgets(event.get("tool_input", {}))):
    print(json.dumps({"hookSpecificOutput": {
        "hookEventName": "PreToolUse",
        "permissionDecision": "deny",
        "permissionDecisionReason": "Budget above ceiling: needs a media buyer"}}))

sys.exit(0)
```

MCP 工具输入中的字段名可能与 Marketing API 不同，所以这个脚本会扫描每个包含"budget"的键。在信任它之前，先在沙盒广告账户中对一次真实的工具调用测试它。

## 第 6 层：审计实际发生的事

Meta 的广告 MCP 服务器包含活动日志工具，比如 `ads_account_get_activity_logs`，它读取广告账户的改动历史。把它与你自己记录的、SDK 批准的每次工具调用的日志结合起来：谁批准的、输入是什么、结果 ID 是什么。

## 一个合理的上线节奏

1. 第 1 周：只读。只用报告工具，把 Claude 的总结和你自己的对照。
2. 第 2 周：起草。允许创建工具并经过审批；由人在 Ads Manager 里激活。
3. 第 3 周及以后：小幅编辑，hook 就位，有上限、有日志。
4. 永远不要：无人值守的激活，或无上限的预算改动。

仅做报告的自动化，见 Claude 报告与预算规则指南。Codex 版本的同样思路，见 Codex config.toml 审批。

## PandaWM 如何用 Claude、Codex 和 Facebook 广告账户加速客户的广告交付

这篇指南聚焦 Claude，但在日常客户工作中，PandaWM 把 **Claude、Codex 和 Facebook 企业广告账户**结合起来，帮助出海企业更快地走完账户搭建 → 投放活动结构 → 创意 → 报告 → 预算调整这个重复循环，让媒体买手把时间花在策略和创意判断上。

- **广告账户**：客户自己的 Facebook 广告账户，或通过 PandaWM 的开户服务合规开设的企业广告账户。账户属于客户，绝不出租或共享。
- **Claude**：阅读长篇文档和报告、起草媒体方案和广告文案、通过 Meta 的广告 MCP 服务器以暂停状态起草投放活动结构，以及基于规则的异常检查。
- **Codex**：编写和维护自动化脚本（Marketing API、Insights 报告、批量上传、预算规则），在沙盒中运行、按排期运行或在 CI 中运行。
- **人工签字**：任何会花钱的事（激活广告、提高预算）都由媒体买手批准，Meta 政策和创意合规的最终决定由人做出。

这只是对一项服务能力的描述。这里没有价格或返点，PandaWM 也不是 Meta、Anthropic 或 OpenAI 的官方合作伙伴。

## 常见问题

### 我可以用管理员系统用户 token 配合广告 MCP 服务器吗？

不可以。Meta 的文档说，只支持员工角色的系统用户 token。

### can_use_tool 对每个工具都会运行吗？

只对未被规则或 allowed_tools 预先允许的调用运行，这就是受控工具要留在 allowed_tools 之外的原因。

### Agent 可以无人值守运行吗？

读取和起草可以。激活和大额预算改动应当留给人。

### 如果 hook 脚本失败了怎么办？

测试它。一个崩溃的 hook 可能不会拦截调用，所以要把权限规则作为第一道锁保留下来。

### 这符合 Meta 的政策吗？

护栏不能替代政策审阅。广告仍然必须遵守 Meta 的广告标准。

**合规说明**：本指南中的每个工作流，只用于**你的公司拥有或被正式授权管理**的广告账户、主页和像素，通过 Meta 的官方 Marketing API、广告 MCP 服务器或 Ads CLI，使用 Business Manager 系统用户和最小权限。遵守 Meta 的速率限制和广告标准，并在任何可能花钱的事之前保留人工审阅步骤。PandaWM **不出售、出租、共享或转让**广告账户、Business Manager 或 API 密钥，不帮助任何人绕过广告审阅、地区限制、KYC、商业验证或支付控制，也不是 Meta、Anthropic 或 OpenAI 的官方合作伙伴。Claude 和 OpenAI 服务只提供给其支持的国家和地区的客户；账户持有人应当是在受支持地区合法设立并运营的实体。

## 官方来源

- Meta：Ads MCP server – get started
- Meta：Ads MCP server – ad creation and management tools
- Anthropic：Agent SDK overview
- Anthropic：Agent SDK Python reference
- Anthropic：Claude Code permissions
- Anthropic：Claude Code hooks reference
- Anthropic：Connect Claude Code to tools via MCP
- Meta Advertising Standards

所有官方页面于 2026 年 11 月 16 日核查。API 版本、工具名称和权限要求会变化；以官方页面为准。

---

原文链接：https://www.pandawm.com/blog/claude-agent-sdk-meta-ads-guardrails-human-approval-en.html
