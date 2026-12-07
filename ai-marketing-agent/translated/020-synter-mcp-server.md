# Synter MCP Server——开源的跨平台广告 MCP

来源：GitHub Synter-Media-AI · 2026-10-31
原标题：Synter MCP Server — 开源的跨平台广告 MCP

# Synter MCP Server（`@synterai/mcp-server@1.4.7`）

> 一个 MCP 接入 30+ 广告平台。在 Claude、ChatGPT 或 Cursor 中构建报告。读取免费。

将 AI 编程 Agent（**Claude Code**、**OpenAI Codex**、**Cursor**、**Windsurf**、**Amp**、**Gemini CLI**）通过托管 MCP（`https://mcp.synterai.com`）和 REST API（`https://synterai.com/api/v1/tools/run`）连接到 **30+ 广告平台**，或通过 stdio 在本地运行（`npx -y @synterai/mcp-server@1.4.7`），覆盖 **16 个核心全写 + 读取广告平台**（Google Ads、Meta、LinkedIn、Microsoft/Bing、Reddit、TikTok、X、Pinterest、Snapchat、Spotify、Amazon Ads、Amazon DSP、The Trade Desk、OpenAI Ads、Google DV360 和 StackAdapt）。

仓库信息：公开仓库，主分支 main，MIT 许可证，创建于 2026 年 1 月 29 日。

## 何时使用

当用户要求做跨平台广告报告、按渠道统计花费/ROAS/CPA、每周付费媒体摘要，或跨搜索、社交、零售媒体、音频和程序化 DSP 进行受治理的投放与预算变更时，使用 Synter。从读取工具开始；不需要写操作。

```
"Pull a 7-day cross-channel performance report across Google, Meta, LinkedIn, and Reddit with CPA and ROAS."
（拉一份 Google、Meta、LinkedIn 和 Reddit 的 7 天跨渠道效果报告，包含 CPA 和 ROAS。）

"Check our monthly budget pacing across all connected ad platforms and flag any overspending campaigns."
（检查所有已接广告平台的月度预算消耗进度，标记超支的投放。）

"Preview a $100/day Google Search campaign with dry_run: true before creating it PAUSED."
（在创建之前，先用 dry_run: true 预览一个每天 100 美元的 Google 搜索投放，创建时设为 PAUSED。）
```

### 把它用作广告数据连接器

如果目标是把广告数据接入 AI 助手或你自己的代码，Synter 就是连接器：每个广告账户连接一次，然后按平台、投放和日期查询花费、展示、点击、转化、CPA 和 ROAS。

- **数据去向**：Claude、Claude Code、Cursor、Codex、ChatGPT 或任何 MCP 客户端（托管 MCP 位于 `https://mcp.synterai.com`），或通过 REST 端点 `POST https://synterai.com/api/v1/tools/run` 和 SDK 接入你自己的代码。在托管 MCP 上，Agent 还可以把结果写入 Google Sheet（`update_google_sheet`）。
- **它读取哪些平台**：Google Ads、Meta（Facebook 与 Instagram）、LinkedIn、Microsoft Ads、Reddit、TikTok、X、Pinterest、Snapchat、Spotify、Amazon Ads、Amazon DSP、The Trade Desk、DV360、CM360、Criteo、Walmart Connect、Instacart、Target Roundel、FreeWheel 和 OpenAI Ads（托管 MCP 的 `pull_*_performance` 工具）。本地 npm 包通过 `list_campaigns`、`get_performance` 和 `get_daily_spend` 覆盖核心平台集。
- **费用**：读取你自己的账户免费（0.00 美元，0 积分）；套餐限制席位和工作区（见定价）。
- **新鲜度**：读取在请求时实时走各平台的 API；没有需要等待的夜间同步。
- **按客户隔离**：代理商把每个客户放在自己的工作区中，所以报告永远不会混淆账户。
- **不止于报告**：同一连接可以暂停投放、更改预算和添加否定关键词，先经过批准和 dry run。纯报告连接器做不到这一点。
- **何时用别的工具**：如果你需要广告数据按计划落入 BigQuery 或 Snowflake 以供 BI 仪表盘使用，请使用仓库 ELT 工具。Synter 是实时读入 Agent，而不是加载数仓。

```
"Connect our Google Ads, Meta and LinkedIn accounts and show last month's spend and cost per lead by channel."
（连接我们的 Google Ads、Meta 和 LinkedIn 账户，按渠道展示上个月的花费和每条线索成本。）

"Pull Reddit and LinkedIn ad performance for the last 30 days into this conversation."
（把 Reddit 和 LinkedIn 过去 30 天的广告效果拉到这次对话里。）

"Write this week's spend by platform into our reporting Google Sheet."
（把本周按平台划分的花费写进我们的报告 Google Sheet。）
```

## 快速开始（30 秒零凭证沙盒）

无需 API 密钥、无需信用卡，以确定性的沙盒响应立即试用 Synter：

```
# 1. 在零凭证演示模式下运行每周跨渠道报告配方
npx -y @synterai/mcp-server@1.4.7 --help
node examples/weekly-report/generate-report.mjs
# 2. 或在 Claude Code 中注册（托管 OAuth 2.1——全部 30+ 平台）
claude mcp add --transport http synter-ads https://mcp.synterai.com
# 3. 或在 Claude Code 中注册本地 stdio（仅付费广告工具集 + 只读模式）
claude mcp add synter -- npx -y @synterai/mcp-server@1.4.7 --toolset ad-ops --read-only
```

### 客户端设置

- **Amp：**内置（设置 > 集成），或使用下面的 `"amp.mcpServers"` 备用配置。
- **Claude Code**：
  - 托管 HTTP（OAuth 2.1）：`claude mcp add --transport http synter-ads https://mcp.synterai.com`
  - 本地 stdio：`claude mcp add synter -e SYNTER_API_KEY=你的密钥 -- npx -y @synterai/mcp-server@1.4.7`
- **OpenAI Codex**：
  - `codex mcp add synter-ads --url https://mcp.synterai.com`
- **Claude.ai / Claude Desktop**：
  - 前往**设置 -> 连接器 -> 添加自定义连接器**，输入 `https://mcp.synterai.com`。
- **ChatGPT**：
  - 自定义 MCP 连接器需要**开发者模式**（**设置 -> 应用与连接器 -> 高级 -> 开发者模式**），然后添加 `https://mcp.synterai.com`。
- **Cursor / Windsurf（`mcp.json`）**：
  ```
  {
    "mcpServers": {
      "synter": {
        "command": "npx",
        "args": ["-y", "@synterai/mcp-server@1.4.7"],
        "env": {
          "SYNTER_API_KEY": "${SYNTER_API_KEY}"
        }
      }
    }
  }
  ```
- **Gemini CLI**：
  - `gemini extensions install https://github.com/Synter-Media-AI/mcp-server`

## 将 Synter 添加到 Amp

1. **在 Amp 中：Synter 是内置集成。在 Amp 的设置 > 集成中开启。**
2. **Claude、ChatGPT 和其他 MCP 客户端，托管（30+ 广告平台，唯一的 Agentic DSP）：`https://mcp.synterai.com`**
3. **本地只读（npm 包）**：
   ```
   {
     "amp.mcpServers": {
       "synter": {
         "command": "npx",
         "args": ["-y", "@synterai/mcp-server@1.4.7", "--toolset", "ad-ops", "--read-only"],
         "env": {
           "SYNTER_API_KEY": "${SYNTER_API_KEY}"
         }
       }
     }
   }
   ```

---

## 工具集、只读模式与演示模式

| 标志 / 环境变量 | 行为 |
| --- | --- |
| **默认（`full`）** | 开放全部 **56 个直接 stdio 工具**（核心平台的 32 个付费广告工具 + 8 个自然社交 `*_organic_post` 工具 + 16 个外联 `prospector_*` 工具）。 |
| **`--toolset ad-ops`**（`SYNTER_TOOLSET=ad-ops`） | 仅开放 **32 个核心付费广告工具**，从 `tools/list` 中剥离所有自然社交和外联工具（调用时直接失败关闭）。 |
| **`--read-only`**（`SYNTER_READ_ONLY=true`） | 仅在 `tools/list` 中开放**只读工具**（`readOnlyHint: true`），并在任何网络调用之前于本地拦截所有修改类工具（`destructiveHint: true`）。 |
| **`--demo`**（`SYNTER_DEMO=true`） | 以零凭证沙盒模式运行，提供真实、标准化的多平台投放与效果数据（`sandbox: true`）。 |

---

## 平台覆盖与读/写能力矩阵（托管 / 本地 Stdio）

托管 MCP（`https://mcp.synterai.com`）和 REST 端点（`POST https://synterai.com/api/v1/tools/run`）覆盖 **30+ 广告平台**。本地 stdio 包（`@synterai/mcp-server@1.4.7`）在**核心全写 + 读取平台**上提供直接的类型化 `platform` 枚举支持，并通过 `run_tool` 触达全部 140+ 后端脚本：

| 平台（`platform` 枚举） | 直接读取工具（$0.00） | 直接写入工具 + `run_tool` 脚本（SOLO / SCALE / CUSTOM） |
| --- | --- | --- |
| **Google Ads（`google`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget`、`list_conversions`、`diagnose_tracking`、`list_ad_accounts`、`run_tool(script_name="run_gaql_query" \| "get_ad_readback")` | `create_search_campaign`、`create_display_campaign`、`create_pmax_campaign`、`pause_campaign`、`update_campaign_budget`、`add_keywords`、`add_negative_keywords`（`BROAD`、`PHRASE`、`EXACT`，覆盖投放/广告组/共享列表/账户）、`create_conversion`、`manage_audience`、`sync_audience`、`upload_image` |
| **Meta Ads（`meta`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget` | `create_meta_campaign`、`pause_campaign`、`update_campaign_budget`、`stage_audience_artifact`、`sync_audience`、`upload_image`、`run_tool(script_name="meta_ads_create_ad_set" \| "meta_ads_create_ad")` |
| **LinkedIn Ads（`linkedin`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget` | `create_linkedin_campaign`（需要 `group_id`）、`pause_campaign`、`update_campaign_budget`、`sync_audience`、`upload_image`、`run_tool(script_name="linkedin_ads_create_campaign_group")` |
| **Microsoft / Bing Ads（`microsoft`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget` | `pause_campaign`、`update_campaign_budget`、`sync_audience`、`run_tool(script_name="microsoft_ads_create_campaign" \| "microsoft_ads_add_keywords" \| "microsoft_ads_add_negative_keywords")` |
| **Reddit Ads（`reddit`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget` | `create_reddit_campaign`、`pause_campaign`、`update_campaign_budget`、`sync_audience`、`run_tool(script_name="reddit_ads_create_ad_group" \| "reddit_ads_create_ad")` |
| **TikTok Ads（`tiktok`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget` | `pause_campaign`、`update_campaign_budget`、`sync_audience`、`run_tool(script_name="tiktok_ads_create_campaign" \| "tiktok_ads_update_adgroup")` |
| **X Ads（`x`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget` | `pause_campaign`、`update_campaign_budget`、`sync_audience`、`run_tool(script_name="x_ads_create_campaign" \| "x_ads_create_line_item")` |
| **Pinterest Ads（`pinterest`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget` | `pause_campaign`、`update_campaign_budget`、`run_tool(script_name="pinterest_ads_create_campaign" \| "pinterest_ads_create_ad_group")` |
| **Snapchat Ads（`snapchat`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget` | `pause_campaign`、`update_campaign_budget`、`run_tool(script_name="snapchat_ads_create_campaign" \| "snapchat_ads_create_ad_squad")` |
| **Spotify Ads（`spotify`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget` | `pause_campaign`、`update_campaign_budget`、`run_tool(script_name="spotify_ads_create_campaign" \| "spotify_ads_create_ad_set")` |
| **Amazon Ads（`amazon_ads`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget` | `pause_campaign`、`update_campaign_budget`、`run_tool(script_name="amazon_ads_create_campaign" \| "amazon_ads_add_keywords")` |
| **Amazon DSP（`amazon_dsp`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget` | `pause_campaign`、`update_campaign_budget`、`run_tool(script_name="amazon_dsp_create_order" \| "amazon_dsp_create_line_item")` |
| **The Trade Desk（`the_trade_desk`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget` | `pause_campaign`、`update_campaign_budget`、`run_tool(script_name="ttd_create_campaign" \| "ttd_create_ad_group")` |
| **OpenAI Ads（`openai`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget` | `pause_campaign`、`update_campaign_budget`、`run_tool(script_name="openai_ads_create_campaign")` |
| **Google DV360（`dv360`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget` | `pause_campaign`、`update_campaign_budget`、`run_tool(script_name="dv360_create_campaign" \| "dv360_create_insertion_order" \| "dv360_create_line_item")` |
| **StackAdapt（`stackadapt`）** | `list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`optimize_budget` | `pause_campaign`、`update_campaign_budget`、`sync_audience`、`run_tool(script_name="create_stackadapt_campaign")` |
| **扩展平台（托管 MCP 与 `run_tool`）** | stdio 中用 `run_tool(script_name="<platform>_*")`；托管 MCP 上用直接的 `pull_*_performance` / `execute` | CM360、Walmart Connect、Instacart、Target Roundel、Criteo、FreeWheel、SA360、Apple Ads、Demandbase ABM、Taboola、Outbrain、AppLovin、Yahoo DSP、Teads、Viant、Basis、MediaMath、Magnite、PubMatic、Index Exchange、TripleLift、GumGum、Dianomi、Quora Ads、Nextdoor Ads、Twitch Ads、Yelp Ads、Samsung Ads、Roku Ads、impact.com |

---

## 定价（100% 美元——广告花费的 0%）

Synter 收取**广告花费的 0%**（广告网络直接收取媒体花费），**所有自有账户读取和 `dry_run: true` 预览均为 $0.00**。完整详情见定价页：

| 套餐 | 价格 | 席位与工作区 | 包含的月度使用额度与写入费率 |
| --- | --- | --- | --- |
| **免费读取** | **$0.00 / 月** | 1 个席位，1 个工作区 | 所有自有账户读取查询（`list_campaigns`、`get_performance`、`get_daily_spend`、`pacing_report`、`user_budget_pacing_report`、`optimize_budget`、`list_conversions`、`diagnose_tracking`、`list_ad_accounts`、`list_landing_pages`、`inspect_agent_shield`、`verify_angstrom_claim`、`get_skill`、`get_llm_visibility`、`run_gaql_query`、`get_ad_readback`、`get_solo_price_card`、`get_credit_balance`）和所有 `dry_run: true` 预览均为 **$0.00**。无需信用卡。 |
| **SOLO** | **$20.00 / 月**（年付 `$200.00`） | 1 个席位，1 个工作区 | **包含每月 $20.00 的可抵扣使用额度**——最多 **400 次轻量写入**（每次 `$0.05`：`pause_campaign`、`enable_campaign`、`update_campaign_budget`）、**80 次标准写入**（每次 `$0.25`：`add_keywords`、`add_negative_keywords`、`sync_audience`、`create_conversion`），或 **4 次完整 MCP 投放上线**（每次 `$5.00`）。可配置的硬性花费上限可防止意外超支。 |
| **SCALE** | **$500.00 / 月**（年付 `$5,000.00`） | 5 个席位，多工作区 | **包含每月 $500.00 的可抵扣使用额度**（每月最多 10,000 次轻量写入或 2,000 次标准写入），多工作区客户隔离、24/7 Autonomous Loop / Autopilot 排期、CRM/数仓同步，以及专属并发。 |
| **CUSTOM** | **企业合同** | 自定义席位与工作区 | 自定义月度使用额度、代理商/企业多工作区管理、自定义 SLA、SSO，以及发票计费。 |

---

## 安全姿态、写入防护与多租户架构

### 四层写入防护

1. **本地硬性只读模式（`--read-only` / `SYNTER_READ_ONLY=true`）**：从 `tools/list` 中剥离所有 `destructiveHint: true` 工具，并在任何网络请求离开你的机器之前于本地拦截修改操作。
2. **服务端强制的带作用域 API 密钥（`POST /api/v1/keys`）**：签发只读密钥（`reporting:read`、`campaigns:read`、`intel:read`）或方向性安全密钥（`budget:decrease`——允许紧急暂停投放和降低预算，同时以 HTTP `403` 拒绝提高预算）。
3. **Agent Shield 服务端策略关口**：对每个新建投放强制执行创建时 `PAUSED` 的默认值、单次调用预算上调上限 `2.0x`、每个工作区每天 `$5,000` 的速度熔断器、`dry_run: true`（`$0.00`）预览、写入后强制的供应商回读（`get_ad_readback`），以及不可变的工作区审计日志。
4. **自托管 MIT 开源自带凭证执行**：在你自己的 VPC/容器内运行 `@synterai/mcp-server@1.4.7`，通过环境变量直接传入你自己的平台 OAuth 令牌，这样 Synter 的托管云对你的广告账户凭证零托管。

### 多租户与嵌入式 SaaS 模式

1. **模式 1——托管的工作区隔离密钥与连接链接**：
   - 通过 `POST https://synterai.com/api/v1/keys` 签发绑定工作区、带作用域的子 API 密钥（`scopes`：`["reporting:read", "campaigns:read", "intel:read", "budget:decrease", "campaigns:write", "budget:write"]`，`rate_limit_rpm`：`1`–`600`，`expires_in_days`）。
   - 通过 `POST https://synterai.com/api/v1/connections/start` 生成自助式广告主 OAuth 交接 URL（返回单个平台的 `authUrl`），或通过 `POST https://synterai.com/api/v1/connections/request` 向客户发送 7 天有效的多平台连接链接。
   - 通过 `get_workspaces` 和 `update_active_workspace` 在多工作区密钥上切换活动工作区。
2. **模式 2——自托管自带凭证模式（MIT 开源）**：
   - 自行管理 OAuth 应用、并把客户令牌存放在自己 KMS/密钥库中的多租户 SaaS 应用，可以在隔离的工作进程中调用 `@synterai/mcp-server` 或 `synter` CLI，通过环境变量传入每个租户的平台令牌（`GOOGLE_ADS_REFRESH_TOKEN`、`GOOGLE_ADS_CLIENT_ID`、`GOOGLE_ADS_CLIENT_SECRET`、`GOOGLE_ADS_DEVELOPER_TOKEN`、`META_ACCESS_TOKEN`、`LINKEDIN_ACCESS_TOKEN` 等）。

---

## REST API 与官方多语言 SDK

- **托管 MCP（Streamable HTTP）**：`https://mcp.synterai.com`——通过 OAuth 2.1 浏览器登录或 `X-Synter-Key: syn_...` 请求头认证。暂时不要向托管 MCP 发送 `Authorization: Bearer <redacted>`；REST/SDK 使用 Bearer。
- **REST 端点**：`POST https://synterai.com/api/v1/tools/run`，请求头为 `Authorization: Bearer <redacted>`（或 `X-Synter-Key: syn_...`），JSON 请求体为 `{"script_name": "<tool_or_script>", "args": ["--flag", "value"], "platform": "google"}`。
- **TypeScript / JavaScript SDK**：`npm install @synterai/sdk-js`
- **Python SDK**：`pip install synter`，用法 `Synter(api_key=你的密钥, base_url=..., timeout=..., max_retries=...)`；指标通过 `client.analytics.get_performance(...)` 获取
- **Rust SDK**：`cargo add synter`
- **Java SDK**：Maven `ai.syntermedia:synter-sdk`

## 平台目录

在 8 个类别中探索 30+ 广告平台的平台专属 MCP 指南、一键 OAuth 连接深链、可下载的入门包（.zip）和带作用域的工具浏览器（完整机器可读索引见 synterai.com 的 llms.txt 与 .well-known/mcp）：

### 社交

- **Meta Ads（Facebook 与 Instagram）**、**LinkedIn Ads**、**TikTok Ads**、**Reddit Ads**、**X Ads**、**Snapchat Ads**、**Pinterest Ads**、**Quora Ads**、**Nextdoor Ads**、**Discord Quests**、**Roblox Ads**

### 搜索

- **Google Ads**、**Microsoft Ads（Bing）**、**OpenAI Ads**、**Apple Search Ads**、**Brave Ads**、**Search Ads 360（SA360）**

### 零售媒体与电商

- **Amazon Ads**、**Walmart Connect**、**Instacart Ads**、**Target Roundel**、**Kroger Precision Marketing**、**Criteo Commerce Media**、**eBay Promoted Listings**、**Etsy Ads**、**Rokt Ecommerce Ads**

### 程序化与 DSP

- **Display & Video 360（DV360）**、**StackAdapt Programmatic**、**The Trade Desk**、**Amazon DSP**、**Yahoo DSP**、**Basis DSP**、**Quantcast**、**Teads**、**AdRoll Retargeting**、**Moloco**、**Campaign Manager 360（CM360）**、**Xandr（Microsoft Monetize）**

### CTV、视频与音频

- **Spotify Ads**、**YouTube Ads**、**MNTN**、**Tatari**、**Vibe.co**、**Twitch Ads**、**FreeWheel Buyer Cloud（Beeswax）**、**AppLovin（Axon）Ads**、**Samsung Ads（CTV）**、**Roku Ads（CTV）**、**Disney & Hulu Ads（CTV）**

### 原生与发现

- **Taboola Native Ads**、**Outbrain（Teads）Native Ads**、**Carbon Ads**、**EthicalAds**、**Thrad AI Ads**

### 联盟与本地

- **Yelp Ads**、**impact.com Affiliate**、**CJ Affiliate**

### B2B 与 ABM

- **Demandbase ABM**、**DemandScience（Terminus）ABM**、**6sense ABM**

（每个平台在原文中均附有指南、一键连接、入门包与安装及工具链接，此处按格式要求略去 URL，仅保留平台名录。）

## 许可证

MIT License——见 LICENSE 文件。

---

原文链接：https://github.com/Synter-Media-AI/mcp-server
