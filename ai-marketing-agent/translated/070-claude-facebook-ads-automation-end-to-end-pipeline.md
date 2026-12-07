# Claude 操作 Facebook 广告投放全流程自动化：端到端流水线（2026）

来源：PandaWM · 2026-11-19
原标题：Claude 操作 Facebook 广告投放全流程自动化：端到端流水线（2026）

用 Claude 自动化 Facebook 广告投放全流程：Meta 官方广告 MCP 服务器、Marketing API v27.0、Claude Code 与 Agent SDK 如何分工，从建户结构、素材、上线审核到日报与预算规则，附代码与人工审核节点。

*最后更新：2026-11-16（Meta、Anthropic、OpenAI 官方文档均于当天查阅）*

很多出海团队问：**能不能让 Claude 直接操作 Facebook 广告，把投放全流程自动化？**答案是可以做到大部分，但要用对接口、分好工、留好人工闸门。2026 年 Meta 已经推出官方托管的**广告 MCP 服务器**（Ads MCP Server），Marketing API 最新版本是 **v27.0**（2026-11-04 发布，见官方 changelog），Anthropic 这边则有 Claude Code、Agent SDK 和 Messages API 的 MCP 连接器。本文把它们串成一条可落地的端到端流水线。

## 一张图看懂：Claude 在 Facebook 投放流程里做什么

| 环节 | Claude 负责 | Meta 接口 | 人工节点 |
| --- | --- | --- | --- |
| 1 需求与方案 | 读 brief、历史报表，写投放方案与命名规范 | — | 投手确认方案 |
| 2 搭建结构 | 按方案起草广告系列／组／广告 | 广告 MCP 写入工具（默认暂停）或 /campaigns、/adsets | 检查预算、受众、版位 |
| 3 素材 | 写文案初稿、整理图片清单 | /adimages 拿 hash，/adcreatives | 合规与品牌审核 |
| 4 上线 | 只生成待激活清单 | ads_activate_entity（建议禁用给 AI） | 投手在广告管理工具激活 |
| 5 日报 | 拉 Insights、写摘要与异常 | /insights、报表类 MCP 工具 | 阅读并决策 |
| 6 预算规则 | 提出调整建议 | 广告规则引擎 adrules_library | 批准后执行 |

核心原则只有一句：**AI 起草、系统暂停、人工激活**。Meta 官方文档明确写到，广告 MCP 的写入工具创建的广告系列、广告组和广告**默认是暂停状态**，AI 客户端在激活前会请求确认（工具列表）。我们建议更进一步：把「激活」这个会花钱的工具直接对 AI 禁用，由投手在广告管理工具里点。

## 四种接入方式怎么选

| 接入方式 | 适合谁 | 优点 | 注意 |
| --- | --- | --- | --- |
| Meta 广告 MCP（mcp.facebook.com/ads） | 投手、运营 | 官方托管，工具描述专为 AI 设计，写入默认暂停 | 需 ads_mcp_management 权限；规则功能为有限开放 |
| Marketing API + 自写脚本 | 技术团队 | 字段最全、可控、可测试 | 要自己处理限流、幂等、错误码 |
| Ads CLI（meta 命令） | 运维、脚本 | 命令行增删改查，支持 json 输出 | 需系统用户令牌，macOS/Linux |
| Claude Agent SDK | 产品化 | 把 Claude Code 能力嵌进自有程序，可写审批回调 | 需 Anthropic API 密钥 |

大多数团队的组合是：**日常操作走 Meta 广告 MCP**（Claude Code 或支持 MCP 的 Claude 客户端里对话即可查数据、起草结构），**批量和定时任务走 Marketing API 脚本**（由 Claude 帮你写、你来审）。如果你要把这套能力做成内部工具，再用 Agent SDK 封装。不清楚怎么连接的，先看如何将 Claude 链接到 Facebook 广告（Meta 广告 MCP 教程）。

## 流水线搭建 6 步

### 第 1 步：帐号与资产归属先理清

自动化只能跑在**企业自有或已获授权**的业务管理平台（BM）、广告帐户、主页和像素上。新户可以按 Meta 广告管理工具教程的结构先手动建好；不要使用买来、租来或共享的帐户，风险见 FB 三不限户、BM 广告户能买吗？买号风险。

### 第 2 步：建系统用户、发最小权限令牌

在 Meta Business Suite → 设置 → 用户 → 系统用户里创建系统用户，把它加到你的应用和要操作的广告户、主页、像素上，再生成令牌。注意两个官方细节：**广告 MCP 只支持「员工（Employee）」角色的系统用户令牌，管理员（Admin）角色的系统用户令牌无法访问**；令牌至少需要 `ads_mcp_management` 加 `ads_read` 或 `ads_management`（Get started）。令牌只放环境变量或密钥管理服务：

```
# .env  (add .env to .gitignore; never commit or paste tokens into a prompt)
META_API_VERSION=v27.0
META_AD_ACCOUNT_ID=act_<AD_ACCOUNT_ID>
META_PAGE_ID=<PAGE_ID>
META_SYSTEM_USER_TOKEN=<redacted>
```

### 第 3 步：在 Claude Code 里接入 Meta 广告 MCP

Meta 官方给出的 Claude Code 命令如下（需要你自己的 Meta 开发者应用，并添加「Create & manage ads with ads MCP server」用例）：

```
# Claude Code: add Meta's hosted ads MCP server with your own Meta app ID (OAuth, PKCE)
# Fix the callback port and register http://localhost:8080/callback in your Meta app.
claude mcp add --transport http --client-id <META_APP_ID> --callback-port 8080 \
  meta-ads https://mcp.facebook.com/ads          # never pass --client-secret
claude mcp login meta-ads    # or run /mcp inside Claude Code to sign in
claude mcp list              # should show: Connected
```

如果你没有自己的 Meta 应用，Meta 也提供了不需要自建应用的「Meta ads AI connectors」接入方式，具体以 Meta 官方说明为准。代理商或服务商若要管理其他企业的数据，Meta 要求应用提交审核，申请 `ads_mcp_management` 的高级访问（Meta 开发者博客）。

### 第 4 步：用权限规则把「花钱」锁住

Claude Code 的权限规则支持精确到 MCP 工具名（格式 `mcp__服务器名__工具名`），可以设成「读取放行、写入询问、激活禁止」（Claude Code 权限）：

```
// .claude/settings.json - read freely, ask before writes, never activate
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

如果你的 BM 已开通 Meta 的「广告 MCP 规则」（目前为有限开放），还可以在 Meta 侧再加一道锁，比如拒绝 AI 把预算一次提高 20% 以上，详见 Claude Agent SDK guardrails for Meta ads automation。

### 第 5 步：先跑一个暂停状态的试点

在 Claude Code 里用自然语言下指令，例如「按 brief.md 为 act_xxx 起草一个流量广告系列，美国，每日预算 50 美元，全部保持暂停，完成后列出 ID 和预览链接」。Claude 会调用 `ads_create_campaign`、`ads_create_ad_set`、`ads_create_creative`、`ads_create_ad`，再用 `ads_get_ad_preview` 生成预览。投手核对后在广告管理工具里激活。

需要批量、可重复执行时，让 Claude 帮你写 Marketing API 脚本。下面是我们常用的最小客户端，内置退避重试和幂等键（Meta 支持在创建广告系列、广告组、广告、创意时传 `X-Client-Idempotent-Key`，7 天内重试不会重复创建，见 Idempotent requests）：

```
# meta_api.py - minimal Marketing API client (Python 3.10+, pip install requests)
import os, time, json, uuid, requests
API = "https://graph.facebook.com/" + os.environ.get("META_API_VERSION", "v27.0")
TOKEN = os.environ["META_SYSTEM_USER_TOKEN"]          # from env / secret manager only
ACT = os.environ["META_AD_ACCOUNT_ID"]                # e.g. act_1234567890
THROTTLE = {4, 17, 613, 80000, 80003, 80004, 80014}   # rate-limit codes in Meta's docs

def call(method, path, params=None, data=None, idem_key=None, tries=5):
    headers = {"X-Client-Idempotent-Key": idem_key} if idem_key else {}
    for attempt in range(tries):
        r = requests.request(method, f"{API}/{path}", headers=headers, timeout=60,
                             params={**(params or {}), "access_token": TOKEN} if method == "GET" else None,
                             data={**(data or {}), "access_token": TOKEN} if method != "GET" else None)
        for h in ("X-Business-Use-Case-Usage", "X-Ad-Account-Usage", "X-FB-Ads-Insights-Throttle"):
            if h in r.headers:
                print(h, r.headers[h])                    # log usage, back off early
        body = r.json()
        err = body.get("error")
        if not err:
            return body
        if err.get("code") in THROTTLE or r.status_code >= 500:
            time.sleep(min(60 * 2 ** attempt, 900))      # exponential backoff
            continue                                     # same idem_key -> no duplicates
        raise RuntimeError(json.dumps(err))
    raise RuntimeError("rate limited: giving up, try later")

def key(run_id, name):
    """Stable idempotency key per object, so a retry never creates a duplicate."""
    return str(uuid.uuid5(uuid.NAMESPACE_URL, f"{ACT}/{run_id}/{name}"))
```

### 第 6 步：接上日报和预算规则

每天用 `claude -p` 以只读权限跑一次摘要，把结果发给投手；预算调整交给 Meta 自带的广告规则引擎或人工批准后执行：

```
# read-only daily summary, no write tools allowed
claude -p "Use meta-ads to summarise yesterday's spend, CTR, CPC and results by campaign \
for ad account act_<AD_ACCOUNT_ID>. Flag anomalies. Do not change anything." \
  --allowedTools "mcp__meta-ads__ads_get_ad_entities,mcp__meta-ads__ads_insights_anomaly_signal" \
  --output-format json > summary.json
```

日报和规则的完整做法见英文篇 Claude Facebook ads reporting and budget-rule automation。

## v27.0 里需要留意的变化

- 新建符合条件的广告组若不指定 `targeting_automation.individual_setting.device`，「覆盖其他移动设备上的用户」默认开启；要保持原设备定向需显式设为 0（v27.0 changelog）。
- 创建类似受众时不再接受 `lookalike_spec.country` 和 `location_spec`。
- 创意未设置产品展示时，Meta 在高置信匹配下可能自动开启 Product showcase，可用 `degrees_of_freedom_spec` 选择退出。

这些都是让 AI 写脚本时容易踩的坑，建议写进你的 CLAUDE.md 项目说明。更多版本变化见 Meta Marketing API v27.0 更新解读。

## 速率限制：自动化最容易翻车的地方

- 同一广告户的写请求不超过 **100 QPS**；同一对象默认**每 30 秒只能改一次**。
- 同一广告组的预算**每小时最多改 4 次**，超出会被锁 1 小时；帐户花费上限**每天最多改 10 次**。
- 触发限流时看 `X-Business-Use-Case-Usage`、`X-Ad-Account-Usage`、`X-FB-Ads-Insights-Throttle` 响应头并指数退避（Rate limiting）。

## 熊猫出海如何用 Claude、Codex 和 Facebook 广告户提升客户投放效率

这篇讲的是 Claude，但在实际服务中，熊猫出海会把 **Claude、Codex 和 Facebook 企业广告户**组合起来，帮助出海企业更快完成「建户 → 搭结构 → 上素材 → 看数据 → 调预算」这一整套重复工作，把投放团队的时间留给策略和素材判断。

- **广告户**：使用企业自己的 Facebook 广告帐号，或通过熊猫出海的开户服务合规开通的企业户；帐号归企业所有，不出租、不共享。
- **Claude**：适合读长文档与报表、写投放方案和文案初稿、通过 Meta 广告 MCP 在暂停状态下起草广告结构、按规则做异常排查。
- **Codex**：适合写和维护自动化脚本（Marketing API、Insights 日报、批量上传、预算规则），在沙盒里运行并接入定时任务或 CI。
- **人工把关**：所有会花钱的动作（激活广告、提高预算）都由投手审核后执行；Meta 广告政策与素材合规由人工最终确认。

这是一项服务能力说明，不涉及任何价格或返点承诺；我们也不是 Meta、Anthropic 或 OpenAI 的官方合作伙伴。想了解开户与代投放流程，请看 Facebook 海外企业户开户与投放（熊猫出海服务页）。

## 常见问题

### Claude 能完全替代投手吗？

不能，也不建议。Claude 擅长起草、汇总和执行重复操作，但出价策略、素材判断、合规风险和花钱决策仍需要人。Meta 广告 MCP 的写入工具也默认创建为暂停状态。

### 必须会写代码吗？

不一定。只用 Meta 广告 MCP + Claude Code 对话就能查数据、起草结构；批量和定时任务才需要脚本，脚本可以让 Claude 写、技术同事审。

### 用哪个 Claude 模型？

按 Anthropic 官方模型页选择，代码里建议用环境变量配置模型 ID，方便切换；价格见 Claude API 价格。

### 中国大陆公司能直接用 Claude 吗？

Anthropic 只向支持地区提供服务，中国大陆和香港不在列表中，并对企业控制权有要求，请先看 Claude API 企业如何开通？资格自查。

### 自动化会不会导致封户？

合规使用官方接口本身不会；风险来自违规素材、频繁异常操作和使用来路不明的帐户。遵守限流、保留人工审核、只用自有帐户是关键。

**合规说明**：本文所有自动化都应只用于**企业自有或已获正式授权**的广告帐号、主页与像素，通过 Meta 官方 Marketing API、Ads MCP 服务器或 Ads CLI 接入，使用业务管理平台（Business Manager）中的系统用户与最小权限，遵守 Meta 速率限制与《广告发布标准》，并在任何会产生花费的操作前保留人工审核。熊猫出海**不出售、出租、共享或转让**广告帐号、BM 或 API 密钥，不协助规避广告审核、地区限制、KYC、企业验证或支付管控，也不是 Meta、Anthropic 或 OpenAI 的官方合作伙伴。Claude 与 OpenAI 服务仅向其支持国家／地区的客户提供，中国大陆与香港不在列表中，请由在支持地区合法设立并真实经营的主体开通并负责。

## 相关阅读

- Facebook 海外企业户开户与投放（熊猫出海服务页）
- 海外 AI Token 服务：帐号开通 + API 接入（熊猫出海）
- 用 Claude 生成并批量上传 Facebook 广告素材
- 如何将 Claude 链接到 Facebook 广告（Meta 广告 MCP 教程）
- Claude 连接 Facebook 广告常见报错排查
- Codex 操作 Facebook 广告投放全流程自动化
- MCP 安全指南：AI Agent 工具调用权限最小化
- 出海营销用哪个 AI 智能体？
- Meta Marketing API v27.0 更新解读
- Claude 自动化日报与预算规则（英文）

## 联系熊猫出海：Facebook 开户 + AI 自动化投放

告诉我们公司主体所在地、行业、目标国家、落地页链接和预计月预算，以及你想先自动化哪一段（建户结构、素材、日报还是预算规则）。我们先做资质与素材预审，再协助开通合规的 Facebook 企业广告户，并用 Claude、Codex 搭建在你自有帐号上运行的自动化流程。我们不出售、出租或共享任何广告帐号。

WhatsApp：+852 5904 8602；Telegram：@PANDA0134；微信：szcwh99

## 官方来源

- Meta: Ads MCP server overview
- Meta: Ads MCP server – get started
- Meta: Ads MCP server – ad creation and management tools
- Meta for Developers blog: ads MCP server available for developers (2026-07-16)
- Meta: Graph API / Marketing API changelog
- Meta: Marketing API v27.0 changelog
- Meta: Idempotent requests
- Meta: Rate limiting
- Anthropic: Connect Claude Code to tools via MCP
- Anthropic: Claude Code permissions
- Anthropic: Run Claude Code programmatically (claude -p)
- Anthropic: Supported regions

以上官方页面均于 2026-11-16 查阅。API 版本、工具名称与权限要求会变化，请以官方页面为准。

---

原文链接：https://www.pandawm.com/blog/claude-facebook-ads-automation-end-to-end-pipeline-2026.html
