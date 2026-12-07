# 用 Claude Agent、Meta CLI 和 Doop 自动化 Meta 广告

来源：Doop · 2026-11-12
原标题：Automate Meta Ads with a Claude Agent, the Meta CLI and Doop

大多数付费社交广告仍然靠手工跑。每周一，总有人打开 Ads Manager，导出上周的数据，找出正在衰减的广告，给设计师写一份简报，等几天拿到新创意，上传，然后重新开始。这个循环占据了效果营销人员一周的大部分时间，而且几乎全是重复劳动。这篇文章介绍如何用三件东西自动化 Meta 广告：一个按计划运行的 Claude Agent、用于读写 Marketing API 的 Meta CLI，以及一个 Agent 在上面设计创意的 Doop 画布。

我们是为一个真实账户搭建的。SlideSpeak 向学习与发展团队销售 AI 旁白培训视频，下面每一个数字都来自他们 2026 年 8 月 12 日至 9 月 3 日的 L&D 广告系列。结果是一个按计划醒来的 Agent：查看哪些广告有效，在画布上为优胜者设计新变体，并以暂停状态暂存。什么内容上线，仍然由人审批。

## 今天的手动循环是怎样的

在自动化 Meta 广告之前，先把你要替换的循环说清楚。和任何付费社交团队聊聊，你都会听到同样的每周节奏：

1. **拉取数据。**导出每条广告的花费、展示量、CTR、频次和单次结果成本，通常看最近 7 天或 14 天。
2. **找出疲劳广告和优胜者。**持续花钱但 CTR 下滑、频次攀升的广告正在疲劳；单次结果成本低的广告是值得刷新的优胜者。
3. **写创意简报。**"用 onboarding 这个角度，试试浅色背景，再试一个更短的标题。"
4. **设计变体。**设计师按每个角度产出三到五张新图，方形和竖版都要。
5. **上传并上线。**有人在 Ads Manager 里搭建创意和广告，暂停掉表现差的，然后等待。

第一、二、五步是纯数据工作。一旦有了设计系统，第四步也是重复劳动。只有第三步需要真正的判断，而且即便在那里，判断也遵循 Agent 可以从书面规则中学到的模式。这就是这个循环如此适合自动化的原因。

## 三件工具

### Meta CLI

Meta CLI 是一个小型命令行工具，封装了 Meta Marketing API。不用手写 Graph API 请求，运行简短的命令即可。例如：

```
meta ads insights get --date-preset last_7d --fields spend,impressions,ctr,cpc,frequency,actions

meta ads creative create --name "Onboarding vertical v2" --image ./onboarding-v2.png \
  --page-id PAGE_ID --link-url <示例落地页> --call-to-action LEARN_MORE

meta ads ad create ADSET_ID --name "Onboarding v2" --creative-id CREATIVE_ID --status PAUSED
```

每条命令都支持 `--output json`，所以 Agent 可以解析结果，而不用抓取表格。正是这一个特性让 CLI 对 Agent 友好。语言模型非常擅长读 JSON 并决定下一步，非常不擅长在 Ads Manager 里点来点去。

### 用于创意的 Doop 画布

创意这一步是大多数广告自动化项目卡住的地方。生成一张随机图片很容易。产出一张符合品牌、在正确尺寸下、用正确字体、带真实产品截图、且 logo 在 Reels 安全区内的广告，则不容易。

Doop 通过给 Agent 一个共享设计画布来解决这个问题。Doop 以 MCP 服务器的形式提供，所以你把它接入 Claude Code 或 Codex 一次，Agent 就把画布当作一组工具来用：创建画框、往里面写 HTML、截图、编辑、导出。每条广告就是一个渲染真实 HTML 的画框。Agent 写标记语言，给自己的画框截图，修正间距或对比度，然后调用导出工具，导出工具会按任意比例返回一个 PNG 或 JPG 链接。这个链接直接作为创意图片传给 Meta CLI。人在同一块画布上实时看到同样的内容，所以设计评审通过在画框上评论来完成，而不是发邮件。

对 SlideSpeak，我们把现有的 L&D 广告草稿都移到了一个画布上：方形信息流帖子和竖版 Reels 版式，都基于同一份共享样式表。因为画框共享 CSS，做一个新变体意味着改一个标题和一个背景，而不是从头设计。

Meta 广告画布：右侧是 L&D 方形和竖版广告，左下角是三个 Agent 设计的新变体。

### 一个按计划运行的 Claude Agent

第三件是编排器。Claude Code 可以按计划运行，并且可以把 Meta CLI 和 Doop 都当作工具来调用。我们给它一份指令文件，描述循环、阈值和护栏。下面的第 6 步展示如何把它放到每周计划上。

## 自动化循环，分步说明

下面是 Agent 每次运行时为自动化 Meta 广告所做的事。每条命令旁边，我们注明它做的决策。

### 第 1 步：拉取数据

Agent 按周查询每条在投广告的数据，以便比较趋势而非快照。

```
meta --output json ads insights get --ad-id 120251667412300734 \
  --since 2026-08-12 --until 2026-09-03 --time-increment weekly \
  --fields spend,impressions,ctr,cpc,frequency,actions,cost_per_action_type
```

以下是主要 L&D 信息流广告返回的数据：

| 起始周 | 花费 | CTR | CPC | 频次 | 购买 |
| --- | --- | --- | --- | --- | --- |
| 8 月 12 日 | $151 | 1.40% | $2.48 | 2.35 | 1 |
| 8 月 19 日 | $124 | 1.15% | $1.91 | 2.69 | 7 |
| 8 月 26 日 | $224 | 1.21% | $2.20 | 2.74 | 1 |

像营销人员那样读它。CTR 卡在 1.2% 附近，频次每周都在爬，同一批人反复看到同一张图。购买量在第二周冲高后又回落到 1。这就是一支曾经有效、现在正在耗尽的创意的样子。

### 第 2 步：给每条广告分类

Agent 用写在一个纯文本文件里的规则，把广告分成三类：

- **优胜者：**单次购买成本排在前三分之一，频次低于 3，CTR 周环比持平或上升。
- **疲劳：**花费高于广告系列中位数，CTR 比上周下降超过 20%，或频次高于 3。
- **数据不足：**窗口期内花费低于 $100 或展示量低于 1000。Agent 不动这些。

应用到这个广告系列，规则产出了这张表：

| 广告 | 花费 | CTR | 频次 | 单次购买成本 | 分类 |
| --- | --- | --- | --- | --- | --- |
| L&D 信息流（方形） | $570 | 1.23% | 3.40 | $63 | 疲劳，但仍是优胜者 |
| L&D 竖版（Reels） | $87 | 1.63% | 3.85 | 暂无 | 数据不足 |

有两点很显眼。第一，信息流广告是唯一产生购买的广告，单次 $63，所以这个角度值得刷新而不是替换。第二，竖版广告几乎没花什么钱，所以 Reels 版位对这个受众还没有经过测试。

不过，版位 breakdown 讲了一个更清晰的故事。Instagram Reels 的 CTR 是 2.68%、CPC $0.85，是这个广告系列中所有版位里最好的，但只花了 $25。Facebook 信息流花了总计 $670 中的 $514，CTR 1.28%、CPC $2.14。人类有三周时间注意到这一点。Agent 一次运行就发现了。

因为规则写在文本文件里，营销人员不用碰代码就能改规则。这很重要。Agent 的价值在于一致性，而一致性来自人事先达成共识的规则。

### 第 3 步：在画布上写简报

对每个优胜者，Agent 写一份简短的创意简报：哪个角度有效、它跑在什么版式上、以及变体的两三个假设。它在设计之前把简报作为一条笔记发到 Doop 画布上，这样审核者可以在画框旁边读到推理过程。根据上面那次运行，简报是这样写的：

> 信息流广告仍在转化，但频次已超过 3，CTR 卡在 1.2% 附近。用同一个"你的幻灯片已经完成了工作"的角度，刷新出两个新的方形变体。另外，竖版广告投放不足，而 Instagram Reels 是这个广告系列中单次点击最便宜的版位，$0.85 一次点击。为 Reels 广告组制作三个新的竖版变体，并给它花钱的空间。

### 第 4 步：在 Doop 上设计变体

Agent 复制优胜画框，按简报中的一条改动应用上去，并截图。然后它对照一份清单检查图片：文字放得下、对比度过关、logo 避开 Reels 字幕栏和头像区。如果有问题，它就编辑并重新检查。只有通过后才导出 PNG。

这个自我检查循环就是演示与可用之物之间的区别。竖版广告是最常见的失败：标题落在字幕栏后面，或者 logo 藏在头像区下面。清单在人类看到之前就把这两点都抓住了。

正在投放的 Reels 广告，频次 3.85，旁边是 Agent 根据简报设计的三个变体。

### 第 5 步：暂存，不上线

最后，Agent 把每张 PNG 作为创意上传，并在目标广告组中创建一个暂停状态的广告。它也会暂停疲劳广告，但前提是广告组至少保留两条在投广告。然后它在画布上发一份总结：暂停了什么、暂存了什么、为什么。

人打开 Ads Manager，审核被暂停的广告，打开喜欢的那几条。这次审批花十分钟，而不是一整个上午。

### 第 6 步：放到计划上

上面的一切都由一个提示词驱动。让它变成自动化的，是每周一在无人输入的情况下运行这个提示词。用 Claude Code 有两种做法，选择取决于你的凭证应该放在哪里。

**方案 A：云端 Claude Code routine。**Routine 是按计划运行的云端会话。每次运行都在一个全新的沙箱中启动，检出一个你指定的仓库，所以 Agent 对上周没有任何记忆，一切都从仓库和画布中读取。你可以在终端用 `/schedule` 创建，或者在 claude.ai/code/routines 创建。需要的部件：

- 一个小型仓库，里面有指令文件、分类规则和一份 `run.md` 提示词。
- 在 routine 环境中安装 Meta CLI，并把 `ACCESS_TOKEN` 和 `AD_ACCOUNT_ID` 设为那里的环境密钥，绝不放进仓库。
- 把 Doop 连接器挂到 routine 上，这样 Agent 可以读写画布上的画框。
- 一个 UTC 的 cron 表达式。太平洋时间周一 08:00 是 `0 15 * * 1`。最小间隔是一小时，远比一个广告账户需要的频率高。

提示词就是整份工作描述。我们的很短，因为指令文件和规则承载了细节：

```
Run the weekly Meta ads loop on Doop canvas ID: XXXXXXXXXX.

1. Pull last 7 days and the 7 before for every active ad with the Meta CLI.
2. Classify each ad with rules.md and write the table as a note on the canvas.
3. For each winner, write a brief on the canvas, then design up to 3 variants
   as new frames next to it, matching the existing frames' style. Export each
   frame with the Doop export tool, which returns a PNG URL.
4. Pass each PNG to the Meta CLI as a creative and create a PAUSED ad in the
   winner's ad set. Pause fatigued ads only if the ad set keeps 2 active ads.
5. Post a summary note: what you paused, what you staged, and why.

Never change budgets or bids.
```

提示词引用的规则文件同样是纯文本。这是我们的全部内容：

```
# rules.md — how to classify an ad (7-day window vs the 7 days before)

Ignore: spend < $100 or impressions < 1000 in the window.

Winner:   cost per purchase in the top third of active ads,
          frequency < 3, CTR flat or up vs previous week.

Fatigued: spend above campaign median AND
          (CTR down > 20% vs previous week OR frequency > 3).

Everything else: hold, no action.

Limits: max 5 new creatives per run. Never touch budgets or bids.
New ads are always created PAUSED.
```

**方案 B：本地 cron 加 headless Claude Code。**如果你更愿意把 token 留在自己控制的机器上，就用 cron 以 print 模式运行 Claude Code。设置文章里的 allowlist 意味着它不会因为权限提示而停下来：

```
# crontab -e
0 8 * * 1 cd ~/meta-ads-agent && claude -p "$(cat run.md)" >> runs.log 2>&1
```

Codex 同理，把 `claude -p` 换成 `codex exec` 即可。代价是，周一早上处于睡眠状态的笔记本会跳过这次运行，这就是我们改用云端 routine 的原因。

无论哪种方式，Agent 的产出都不是一条没人读的聊天消息，而是一组画布上的笔记和画框，以及 Ads Manager 里的一组暂停广告，两者都在你打开笔记本时等着你。

## 值得加上的护栏

没有限制的自动化是烧预算的捷径。如果你自动化 Meta 广告，你需要硬性限制。下面是我们定下来的几条：

- **绝不改预算。**Agent 创建和暂停广告，不碰每日预算或出价。
- **限制每次运行的创意数量。**每周五个新创意足够测试。更多会稀释花费、拖慢学习。
- **要求最小样本量。**展示量少于 1000 的广告不参与分类。
- **上线保留人工。**每个新广告都以暂停状态开始。这是我们拒绝自动化的唯一一步。
- **把每个决策记录在画布上。**简报和分类表就在画框旁边，所以一个月后任何人都能审计某次运行。

## 这对营销团队改变了什么

每周循环照常进行。但团队现在把时间花在真正重要的两件事上：制定规则和审批创意。Agent 在任何人登录之前处理数据拉取、分类、每个变体的初稿和上传。

对 SlideSpeak 来说，区别在于：手工操作三周上线两支创意，而现在每个周一都能暂存新变体。对一家跑二十个账户的代理商来说，同样的循环在周一早上跑二十次，每份简报和每个画框都在客户能打开的画布上。

同样的模式在广告之外也适用。我们的营销设计自动化指南把它应用到印刷品、Photoshop 文件和本地版本上，设计审批流程指南则讲变体就绪时应该通知谁。

## 自己试试

1. 安装 Meta CLI，运行 `meta auth status` 确认你的 token 和广告账户。
2. 创建一个 Doop 画布，把现有的广告设计移上去，让它们共享一份样式表。
3. 在文本文件里写下你的分类规则。一开始严格一点。
4. 把上面的循环作为指令文件交给 Claude Code，并按第 6 步放到每周 routine 上。
5. 每周一审核被暂停的广告，随着经验积累放宽规则。

如果你想更详细地了解 Agent 如何在画布上设计，可以读"AI Agent 如何使用 Doop"。

---

原文链接：https://doop.design/blog/automate-meta-ads-claude-agent
