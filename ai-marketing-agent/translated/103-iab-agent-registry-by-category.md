# IAB Tech Lab Agent Registry：按类别列出每一个 Agent 和 MCP Server

来源：Mixpeek · 2026-12-01
原标题：IAB Tech Lab Agent Registry: every agent and MCP server, by category

## 什么是 IAB Tech Lab Agent Registry？

IAB Tech Lab Agent & MCP Server Registry 是 IAB Tech Lab 的公开目录，收录为广告而建的 AI Agent 和 MCP Server，地址在 registry.iabtechlab.ai。每条记录会写明 Agent 的名字、背后的公司、协议（MCP 或 A2A）、部署方式（远程、本地还是私有）、类别、端点，以及注册表在它上面发现的工具。任何人无需登录即可浏览；注册或更新一个 Agent 需要一个 IAB Tech Lab Tools Portal 账户。它是 IAB Tech Lab 的 AAMP Agentic 广告工作的一部分，注册表本身也被列为一个 MCP Server。

**快照：2026-12-01。**下面每一个数字和每一行都来自该日期注册表自身的 API。本页每月刷新。

## 注册表数据总览

- **59 个 Agent**，来自 **50 家公司**。
- **协议：**58 个 MCP Server，1 个 A2A Agent（Kintsugi）。
- **部署：**56 个远程，2 个私有（PMG Alli Buyer Cloud Agent、Optable Audience Agent），1 个本地（Google Ads MCP）。
- **成熟度：**34 个标注为 GA（正式可用），22 个 beta，3 个 alpha。
- **注册表报告的验证标志：**46 个通过域名验证，49 个通过端点检查，16 个通过 GPP 验证。
- **工具：**注册表在 57 个 Agent 上发现了工具，总计 1,884 个。最大的几个是 TikTok for Business MCP（379 个）、HYPD AI Ads & Analytics（114 个）、HyperMindZ Campaign Orchestrator（111 个）、Mixpeek MCP Server（104 个）、Meta Ads MCP（97 个）和 AdMesh MCP（91 个）。
- **有多条记录的公司：**Corleh（5 条）、Amazon（3 条，每个区域一个）、Lupon Media（3 条）和 Burt Intelligence（2 条）。

| 类别 | Agent 数量 |
| --- | --- |
| Ad Server（广告服务器） | 10 |
| Supply-Side Platform（供应方平台） | 9 |
| Data Provider（数据提供方） | 7 |
| Publisher（出版商） | 6 |
| Analytics（分析） | 5 |
| Demand-Side Platform（需求方平台） | 5 |
| Measurement & Attribution（测量与归因） | 3 |
| Other（其他） | 3 |
| Ad Exchange（广告交易平台） | 2 |
| Data Management Platform（数据管理平台） | 2 |
| Order Management System（订单管理系统） | 2 |
| Agency（代理商） | 1 |
| Consent Management（同意管理） | 1 |
| Creative Management（创意管理） | 1 |
| Customer Data Platform（客户数据平台） | 1 |
| Identity Resolution（身份解析） | 1 |

注册表的筛选器还提供 Advertiser（广告主）、Data Clean Room（数据洁净室）、Email Marketing（邮件营销）和 Personalization（个性化），这些类别在 2026-12-01 时没有任何 Agent。

## 广告 Agent 最好的 MCP Server 是哪些？

这取决于 Agent 要做的工作，而且大多数 Agent 需要不止一个。用广告平台自己的 Server 在该平台上跑投放，用一个买方或卖方 Agent 做交易，再用一个单独的 Server 处理广告展示的内容。以下是 2026-12-01 时注册表针对每项工作的记录，以及在每个上面发现的工具数量：

| Agent 做什么 | 注册表中的 MCP Server（发现的工具数） |
| --- | --- |
| 在广告平台上跑投放 | TikTok for Business MCP（379）、Meta Ads MCP（97）、Amazon Ads MCP（62，每个区域一个 Server）、Google Ads MCP（2，在你自己的机器上运行） |
| 买媒体 | Lupon Ads Buying Agent（42）、Bedrock DSP Agent（6）、Adform MCP Server（5）、Corleh DSP Agent（5）、UNICORN Qualified Ads MCP（4） |
| 卖库存 | Equativ MCP（84）、BidMachine Seller Agent（42）、Lupon Sales Agent（16），以及另外六个 SSP Agent、六个出版商 Agent 和 Pubx 的 AdCP Seller Agent（15） |
| 规划受众 | Narrative MCP Server（50）、NanoQ Agentic Media Planner（39）、AudienceMix Audience Segment Discovery MCP（8）、Optable Audience Agent（4） |
| 测量与报告 | HYPD AI Ads & Analytics（114）、Pubperf MCP（33）、Burt MCP（27）、Kochava 的测量 Agent（2） |
| 理解广告和内容：视频、图片、IAB 类别 | Mixpeek MCP Server（104） |
| 找更多 Server | Agent Registry MCP（9），注册表自己的 Server |

工具数量衡量的是覆盖面。在选择之前，先读 Server 的工具列表（注册表会为每条记录展示），确认它覆盖了你的 Agent 需要的操作。

## 把 Agent 接到广告 MCP Server 上

大多数客户端通过 URL 添加远程 MCP Server。在 Claude Code 中：

它打印出了九个广告服务器 Agent，每个都带有工具数量、注册表的 `auth_required` 标志和端点，例如 `Meta Ads MCP 97 tools auth=False` 加上它的端点地址，然后是 Mixpeek 104 个工具中的前八个。`list_agents` 还可以按 `protocol_type`、`status` 和 `capability` 筛选，`search_agents` 接受自由文本 `query`。

## 注册表中的每一个 Agent，按类别排列

"发现的工具数"是注册表在该 Agent 端点上发现的工具数量。"注册表端点检查"是注册表在快照日期自身的端点健康标志；一个"否"可能意味着端点需要凭证或属于私有部署，所以把它当作需要检查的提示，而不是定论。

### Ad Exchange（广告交易平台）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| AdMesh MCP | AdMesh,Inc. | MCP | remote | 91 | yes |
| Neuron Sports Ad Exchange | Neuron Systems Inc | MCP | remote | 7 | yes |

### Ad Server（广告服务器）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| Amazon Ads MCP [Europe] | Amazon.com, Inc. | MCP | remote | 62 | yes |
| Amazon Ads MCP [Far East] | Amazon.com, Inc. | MCP | remote | 62 | yes |
| Amazon Ads MCP [North America] | Amazon.com, Inc. | MCP | remote | 62 | yes |
| Google Ads MCP | Google LLC | MCP | local | 2 | no |
| Meta Ads MCP | Meta Platforms, Inc. | MCP | remote | 97 | yes |
| Nexbid Agentic Ad Server | digital opua GmbH | MCP | remote | 19 | yes |
| Orbiads | Orbiads | MCP | remote | 1 | yes |
| Realize MCP Server | Taboola.com Ltd. | MCP | remote | 33 | yes |
| TikTok for Business MCP | TikTok | MCP | remote | 379 | yes |
| VideoEV Vehicle Media Network | VideoEV | MCP | remote | 12 | yes |

### Agency（代理商）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| PMG Alli Buyer Cloud Agent | PMG Worldwide, LLC | MCP | private | - | no |

### Analytics（分析）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| Burt MCP [EU] | Burt Intelligence | MCP | remote | 27 | yes |
| Burt MCP [US] | Burt Intelligence | MCP | remote | 27 | yes |
| Corleh Verification Agent | Corleh | MCP | remote | 5 | yes |
| HYPD AI Ads & Analytics | HYPD Advertising Intelligence GmbH | MCP | remote | 114 | yes |
| Pubperf MCP | Transfon Ltd | MCP | remote | 33 | yes |

### Consent Management（同意管理）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| Corleh CMP Agent | Corleh | MCP | remote | 5 | yes |

### Creative Management（创意管理）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| AgenX MCP | Adzymic Pte Ltd | MCP | remote | 14 | yes |

### Customer Data Platform（客户数据平台）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| Narrative MCP Server | Narrative I/O, Inc. | MCP | remote | 50 | yes |

### Data Management Platform（数据管理平台）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| Mixpeek MCP Server | Mixpeek Inc. | MCP | remote | 104 | yes |
| Optable Audience Agent | Optable | MCP | private | 4 | yes |

### Data Provider（数据提供方）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| Affinity Answers Signals Agent | Affinity Answers Inc | MCP | remote | 2 | yes |
| AudienceMix Audience Segment Discovery MCP | Audience Mix LLC | MCP | remote | 8 | yes |
| BeamFlow Supply Chain MCP | BeamFlow.co | MCP | remote | 1 | no |
| Brand Mentality MCP | Sightly Enterprises, Inc. | MCP | remote | 10 | yes |
| Dstillery MCP | Dstillery, Inc | MCP | remote | 4 | no |
| NanoQ Agentic Media Planner | Nano Interactive Group Ltd. | MCP | remote | 39 | yes |
| Scan Supply Chain MCP | Lupon Media | MCP | remote | 6 | yes |

### Demand-Side Platform（需求方平台）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| Adform MCP Server | Adform A/S | MCP | remote | 5 | yes |
| Bedrock DSP Agent | Bedrock Platform Ltd | MCP | remote | 6 | yes |
| Corleh DSP Agent | Corleh | MCP | remote | 5 | yes |
| Lupon Ads Buying Agent | Lupon Media | MCP | remote | 42 | yes |
| UNICORN Qualified Ads MCP | UNICORN Inc. | MCP | remote | 4 | yes |

### Identity Resolution（身份解析）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| Corleh Identity Agent | Corleh | MCP | remote | 5 | yes |

### Measurement & Attribution（测量与归因）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| Agentic Omni-Channel Measurement, Attribution and MMM | Kochava Inc. | MCP | remote | 2 | yes |
| Corleh Measurement Agent | Corleh | MCP | remote | 5 | yes |
| Symitri Score for Performance Marketing | Symitri, Inc. | MCP | remote | 4 | no |

### Order Management System（订单管理系统）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| HyperMindZ Campaign Orchestrator | HyperMindZ, Inc | MCP | remote | 111 | no |
| Intersection OMS MCP | Intersection Media, LLC | MCP | remote | 40 | yes |

### Other（其他）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| AdCP Seller Agent | Pubx AI LTD | MCP | remote | 15 | yes |
| Agent Registry MCP | IAB Tech Lab | MCP | remote | 9 | yes |
| MolTrust Trust Registry | CryptoKRI GmbH | MCP | remote | 64 | yes |

### Publisher（出版商）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| Bauer Media UK Seller Agent | HBVB | MCP | remote | 7 | yes |
| Ezoic | Ezoic Inc. | MCP | remote | 21 | yes |
| Medal Agentic Sales | Medal | MCP | remote | 17 | yes |
| Radio Seoul AM 1650 Sales Agent | FM SEOUL BANG SONG, INC. | MCP | remote | 14 | yes |
| Seller Agent | Appliscale sp. z o.o. | MCP | remote | 10 | yes |
| SkyBlue Media Seller Agent (UAE & Malaysia) | SB Mobility Media L.L.C | MCP | remote | 15 | yes |

### Supply-Side Platform（供应方平台）

| Agent | 厂商 | 协议 | 类型 | 发现的工具数 | 注册表端点检查 |
| --- | --- | --- | --- | --- | --- |
| BidMachine Seller Agent | BidMachine Inc. | MCP | remote | 42 | yes |
| Equativ MCP | Equativ | MCP | remote | 84 | yes |
| GumGum MCP | GumGum, Inc. | MCP | remote | 23 | no |
| Kintsugi | THE NEXUS ENGINE LTD | A2A | remote | - | no |
| Lupon Sales Agent | Lupon Media | MCP | remote | 16 | no |
| Magnite Orchestration | Magnite CTV, Inc. | MCP | remote | 8 | yes |
| Media.net MCP | Media.net Advertising FZ-LLC | MCP | remote | 9 | yes |
| PubMatic MCP | Pubmatic, Inc | MCP | remote | 10 | no |
| Vertoz - Seller Agent | Vertoz Limited | MCP | remote | 11 | yes |

## 如何用代码查询注册表

浏览免费，API 也免费：先请求一个匿名身份，换成一个 60 分钟的 token，然后调用 agents 路由（见注册表的 auth.md 文档）。以下代码在 2026-12-01 运行过：

token 返回时带有 `registry.read` 权限范围。`GET /api/v1/agents/<id>` 返回单个 Agent。每条记录带有 `agent_name`、`legal_name`、`protocol_type`、`type`、`category`、`status`、`endpoint_url`、验证标志，以及 `discovered_tools`（每个工具的名字和描述）。一个 Agent 也可以通过 MCP 在注册表域名下的 /mcp 路径查询注册表，使用注册表自己的 `list_agents` 工具。

## 如何在注册表里列出一个 Agent？

从注册表页面登录 IAB Tech Lab Tools Portal 并提交 Agent。注册表页面说，永久连接或注册一个 Agent 需要一个 Tools Portal 账户。条目的验证标志（域名、端点、GPP）由注册表设定，不是提交者填写的。

## Mixpeek 的位置

Mixpeek 被列为 **Mixpeek MCP Server**，在 Data Management Platform 类别中，远程部署，GA 状态，发现了 104 个工具。它的 MCP 端点位于 Mixpeek 域名下的 /mcp 路径。它索引对象存储中的视频、图片、音频和文档，让 Agent 可以分类和搜索它们，包括对照 IAB Content Taxonomy 3.1 分类。关于注册表与 IAB Tech Lab 其他 Agentic 标准的关系，见《AdCP、AAMP、ARTF 与 Agentic Audiences：各自做什么》一文。

## 更新日志

- 2026-12-01：59 个 Agent。新增 AdCP Seller Agent（Pubx AI LTD）、Lupon Ads Buying Agent（Lupon Media）、Narrative MCP Server（Narrative I/O, Inc.）、SkyBlue Media Seller Agent (UAE & Malaysia)（SB Mobility Media L.L.C）和 UNICORN Qualified Ads MCP（UNICORN Inc.）。注册表的端点检查在 Lupon Sales Agent 和 Symitri Score for Performance Marketing 上从 yes 变成了 no。Mixpeek MCP Server 上发现的工具从 98 个增加到 104 个。
- 2026-11-14：54 个 Agent。新增 AudienceMix Audience Segment Discovery MCP（Audience Mix LLC）、Radio Seoul AM 1650 Sales Agent（FM SEOUL BANG SONG, INC.）和 Vertoz - Seller Agent（Vertoz Limited）。Mixpeek MCP Server 上发现的工具从 91 个增加到 98 个，NanoQ Agentic Media Planner 从 37 个增加到 39 个，Pubperf MCP 从 32 个增加到 33 个，Medal Agentic Sales 从 16 个增加到 17 个。
- 2026-11-01：51 个 Agent。新增 Bauer Media UK Seller Agent（HBVB）和 Realize MCP Server（Taboola）。Mixpeek MCP Server 上发现的工具从 62 个增加到 91 个，MolTrust Trust Registry 从 56 个增加到 64 个，Equativ MCP 从 82 个增加到 84 个。
- 2026-10-19：首次快照，49 个 Agent。

## 常见问题

### 广告 Agent 最好的 MCP Server 是哪些？

合适的选择取决于工作。在 2026-11-14 的 IAB Tech Lab 注册表中，暴露工具最多的跑投放 Server 是 TikTok for Business MCP（发现 379 个工具）、Meta Ads MCP（97 个）和 Amazon Ads MCP（62 个，每个区域一个 Server）。买量方面，注册表列出了三个 DSP Agent（Adform、Bedrock 和 Corleh）；测量方面是 Kochava、Symitri 和 Corleh。要理解广告和内容本身，比如按 IAB 类别给视频分类或搜索创意，Mixpeek MCP Server 列出了 98 个工具，端点位于 Mixpeek 域名下的 /mcp 路径。工具数量衡量的是覆盖面，所以在选择之前，先确认 Server 覆盖了你的 Agent 需要的操作。

### 如何把 Claude 或其他 AI Agent 接到广告 MCP Server 上？

把 Server 的 URL 加到你的客户端。在 Claude Code 中是 `claude mcp add --transport http <name> <url>`，例如 Meta Ads MCP 用它在 Meta 域名下的 ads 端点，Mixpeek 用它在 Mixpeek 域名下的 /mcp 端点并附带一个 `Authorization: Bearer` API key。注册表列出了每个 Server 的端点，各厂商的文档会说明它的 Server 如何鉴权。

### 哪些 MCP Server 能把 AI Agent 接到 Google、Meta、Amazon 和 TikTok 的广告上？

四个平台都在注册表里列了一个。Meta Ads MCP、Amazon Ads MCP 和 TikTok for Business MCP 是通过了注册表端点检查的远程 Server。Google Ads MCP 是一个本地 Server，发现了 2 个工具，所以它运行在你自己的机器上，而不是托管 URL。

### 如何检查一个广告 MCP Server 是否可信？

从注册表的验证标志入手。2026-11-14 时，54 条记录中有 46 条通过了域名验证，46 条通过了端点检查，15 条通过了 GPP 验证。然后读 Server 的工具列表（注册表会为每条记录展示），并给 Agent 限定在其需要的账户范围内的凭证。端点检查失败可能意味着端点需要凭证，所以把它当作要问厂商的问题。

### 哪个 MCP Server 能让 Agent 理解视频和图片广告？

注册表中的广告平台 Server 是为跑投放而建的：预算、广告、受众和报告。Mixpeek MCP Server 索引对象存储中的视频、图片、音频和文档，所以 Agent 可以按 IAB Content Taxonomy 3.1 对它们分类，筛查品牌标识，并按画面或台词搜索。它被列在注册表的 Data Management Platform 类别中。

### IAB Tech Lab Agent Registry 里有多少个 Agent？

2026-11-14 时有 54 个，来自 46 家公司：53 个 MCP Server 和一个 A2A Agent。这个数字是该日期注册表 API 自身的 `count` 字段；2026-11-01 时是 51 个，首次快照 2026-10-19 时是 49 个。

### IAB Tech Lab Agent Registry 免费使用吗？

浏览免费，无需登录，API 按需发放匿名读取 token。注册或更新一个 Agent 需要一个 IAB Tech Lab Tools Portal 账户。

### 注册表支持哪些协议？

MCP Server 和 A2A Agent。2026-11-14 时除了一条记录外全是 MCP Server；Kintsugi 是唯一的 A2A Agent。

### 验证标志是什么意思？

注册表报告三个标志：域名验证（2026-11-14 时 54 条中有 46 条）、端点健康检查通过（46 条）和 GPP 验证（15 条）。它们由注册表设定。端点检查失败可能反映端点需要凭证，所以把它读作需要检查的事项，而不是对 Agent 的评判。

### AI Agent 能自己搜索注册表吗？

可以。注册表在自己域名下的 /mcp 路径列出了自己的 MCP Server。它用同一个 API 的匿名 token 回答，有九个工具，包括 `list_agents`（按协议、部署类型、类别、状态和能力筛选）、`search_agents`（自由文本）、`get_agent`、`verify_agent_health` 和 `get_registry_stats`。上面的 Python 示例调用的就是它。

## 资料来源

- IAB Tech Lab Agent & MCP Server Registry
- 注册表 API 鉴权（auth.md）
- IAB Tech Lab AAMP

---

原文链接：https://mixpeek.com/guides/iab-agent-registry-agents
