# AdCoEvo：协同进化的多 Agent 广告投放系统

来源：arXiv 2610.19454 · 2026-11-28
原标题：AdCoEvo: A Co-Evolving Multi-Agent Advertising Delivery System

作者：Tianzhu Hu、Hang Yu、Zeyuan Zhao、Zeyu Pan、Huan Luo、Chun Gan、Mingzhe Cao、Liubin Wang、Mingming Li、Jiao Dai、Jizhong Han、Songlin Hu

代码：github.com/jd-opensource/AdCoEvo

## 摘要

数字广告是平台触达潜在用户、推动业务增长的重要手段。广告投放是连接营销目标与实际回报的核心环节。现有方法在出价、预算分配等单个任务上实现了部分自动化，但整体协调仍依赖人工操作，难以支撑大规模运营。它们也常常无法达到最优效果，个人经验难以转化为可复用的运营能力。此外，随着广告市场变化，广告投放系统需要及时更新策略，才能在动态市场中保持有效。为了实现整个广告运营流程的自动化、提升对市场变化的适应性，我们提出 AdCoEvo——一个协同进化的多 Agent 广告投放系统。具体来说，系统通过角色分工，把不同时间尺度、不同运营粒度的投放决策连接起来。诊断结果指导下一周期的账户规划与策略调整。多 Agent 系统根据实际投放结果更新模型参数，通过规划、调整与诊断之间的相互反馈不断改进投放策略，从而实现协同进化。实验表明，相对于基于规则的运营基线（Rule），AdCoEvo 使广告主价值提升 14.02%，同时将单次获客成本降低 7.07%。与参数固定的多 Agent 系统相比，AdCoEvo 使广告主价值提升 3.96%、单次获客成本降低 1.24%，表明协同进化可以带来更大的投放回报。

## 1 引言

数字广告是平台触达潜在用户、推动业务增长的重要渠道。把营销目标转化为回报，需要在预算约束下持续做出高质量的广告投放决策 [1]。如图 1 左侧所示，现有的投放工作流仍高度依赖运营人员的手动配置和基于经验的判断 [2]。随着运营规模扩大，有限的人力和响应速度使这种方式难以扩展，也常常无法达到最优效果 [2]。运营人员积累的经验也难以转化为可复用的运营能力，供后续投放使用。

先前的工作已经实现了单个任务的自动化，例如出价 [3, 1] 和预算分配 [4, 5, 6]，但整体广告运营仍依赖人工协调。最近，大语言模型 Agent 开始承担整个广告投放流程的决策。AdPilot 采用 Reflector–Actor（反思者–执行者）工作流：先根据当前指标和历史趋势生成诊断，再基于该诊断做出投放决策，并通过一系列后训练步骤提升 Agent 能力 [2]。

为整个投放流程训练策略，需要把业务反馈与具体决策联系起来。预算规划和广告单元调整会持续影响后续投放，其效果需要通过累积回报来评估；投放后的诊断则通过下一周期的规划与调整发挥作用。因此，按运营职责组织多 Agent 协作，还需要根据每个决策的影响范围和反馈时机来构建训练信号，并在反馈结算后安排角色更新，使模型在持续投放中协同进化。

与此同时，广告投放市场并非静态：不断变化的竞价环境可能导致历史策略与当前条件不匹配，需要及时更新投放策略 [3, 7]。除了自主执行，我们还需要研究多 Agent 系统如何利用持续的业务反馈来调整策略、通过协作共同适应市场变化。

为了实现整个广告投放流程的自动化、提升对市场变化的适应性，我们提出 AdCoEvo——一个协同进化的多 Agent 广告投放系统。如图 1 右侧所示，系统通过为账户级预算规划、广告单元投放策略调整和周期末诊断分别设置职责，把不同时间尺度、不同运营粒度的决策连接起来。诊断结果指导下一周期的账户规划与策略调整。离线训练后，系统利用已结算的反馈，每周期轮换更新一个角色，同时保持其他角色的参数固定。更新后的策略在下一周期生效。通过联合执行，它改变了其他角色遇到的投放状态和训练反馈，这些角色在后续轮换中调整自己的策略。我们把这种跨周期的相互适应称为协同进化。

实验表明，AdCoEvo 在两种环境中都提升了广告主价值（ADV）并降低了单次获客成本（CPA）。ADV = 对有效展示求和（tCPA × pCVR），其中 tCPA 是目标单次获客成本，pCVR 是预测转化概率 [8]；CPA = 总花费 / 总转化数 [9]。与参数固定的多 Agent 系统相比，协同进化可以带来更大的投放回报。

我们的主要贡献如下：

1. 我们提出 AdCoEvo，一个协同进化的多 Agent 广告投放系统，通过跨不同时间尺度与运营粒度的角色分工，把账户预算规划、广告单元投放策略调整和投放后诊断连接起来，实现跨周期的自主投放。
2. 我们为持续广告投放开发了一个协同进化框架，其中多 Agent 系统利用已结算的业务反馈更新策略，并在决策相互影响的过程中共同适应投放变化。
3. 我们在不同市场序列上验证了系统的投放效果，并比较角色组合、训练阶段和角色更新方案，分析角色协作、运营能力发展和协同进化带来的收益。

## 2 相关工作

### 2.1 广告投放

广告投放研究主要集中在单个任务的自动化上。自动出价已经从预算约束下优化出价函数 [1]，发展到用强化学习 [10, 11] 或生成式建模 [12] 做序列决策。RTBAgent 把专家知识和对过往经验的反思纳入出价决策 [13]。AdComB 联合优化预算分配与出价 [5]，HiBid 则用分层机制把跨渠道预算与渠道内出价连接起来 [4]。AuctionNet 通过流量生成与竞价交互来评估自动出价 [14]。

AdPilot 通过基于当前状态和历史记忆的 Reflector–Actor 工作流，支持端到端的自主广告投放。后训练进一步提升了它的投放决策 [2]。AdCoEvo 把运营职责组织为具有独立策略的角色。周期末诊断指导下一周期的账户规划与策略调整，而已结算的反馈则在持续投放中支持角色策略更新。

### 2.2 多 Agent 协作

多 Agent 系统的核心优势是把复杂流程分解为职责明确的角色。角色针对不同的目标和上下文，再通过交互做出集体决策。已有研究把互补角色与任务分解应用于复杂问题求解和工作流自动化，支持单 Agent 难以独立完成的多步骤任务 [15, 16, 17, 18, 19]。

当前的多 Agent 系统研究通过标准化工作流、动态任务分配和运行时监督来组织角色协作 [17, 20, 21, 22, 23]，也通过联合执行轨迹、角色评估或交互奖励来训练模型，以提升协作决策能力 [24, 25]。我们的工作聚焦于广告投放任务中多 Agent 系统的协作与持续进化。

### 2.3 Agent 强化学习

Agent 强化学习（Agentic RL）利用环境交互的反馈来优化多步骤决策与工具使用策略 [26, 27, 28]。例如，ReTool 利用工具调用结果来改进何时以及如何调用工具 [29]，AgentFlow 利用多轮轨迹来改进规划策略 [30]。MARTI 利用多 Agent 交互轨迹做分布式训练更新 [31]。

我们通过交替强化学习持续更新角色策略，聚焦持续投放中角色之间的相互适应。训练信号反映每个角色的影响范围和反馈时机。跨周期的诊断与随后的联合执行，让每个角色的策略更新塑造其他角色后续决策与学习的反馈。

## 3 问题建模

我们把持续广告投放建模为序列决策，在预算与调整次数约束下，以价值生成和转化成本为目标。

### 3.1 投放决策建模

在投放过程中，系统在每个账户内规划广告单元预算，并根据当前状态调整控制 tCPA。底层固定出价器（fixed underlying bidder）利用这些设置对单个流量机会出价。在周期结束时，系统根据已结算的结果生成诊断指导，为下一周期的账户规划与策略调整提供依据。

按时间顺序为系统策略 π 下的决策编号。决策 i 使用当前可观测的信息：

$$u_{i}\sim\pi(\cdot\mid h_{i}) \tag{1}$$

- 决策信息 $h_{i}$ 由当前决策类型及其可观测的投放状态、历史执行记录和已结算的反馈组成。历史诊断指导是这些信息的一部分，为后续的账户规划与策略调整提供依据。
- 决策输出 $u_{i}$：一个账户的广告单元预算分配、控制 tCPA 和诊断指导。

### 3.2 业务目标与约束

系统用 ADV 和 CPA 衡量投放决策的业务结果，分别反映价值生成与转化成本。设 $\mathcal{A}$ 为受控账户集合，$\mathcal{U}_{a}$ 为账户 $a$ 的广告单元集合。周期 $e$ 内所有受控账户的总 ADV 为：

$$F_{e}=\sum_{a\in\mathcal{A}}\sum_{j\in\mathcal{U}_{a}}d_{a,j}q_{e,a,j} \tag{2}$$

其中，$d_{a,j}$ 是环境提供的广告单元初始 tCPA，$q_{e,a,j}$ 是该单元在周期内有效展示的预测转化概率之和。ADV 始终用初始 tCPA 计算。控制 tCPA 的变化通过投放结果影响 ADV，而其估值基准保持固定。

设 $\bar{F}_{e}=F_{e}/|\mathcal{A}|$ 为每个账户的平均 ADV，$C_{e},N_{e}$ 为周期 $e$ 内所有受控账户的总花费与转化数。聚合 CPA 为 $C_{e}/N_{e}$。我们在预算与调整次数约束下优化这两个目标：

$$\underset{\pi\in\Pi}{\operatorname{maximize}}\left(\mathbb{E}_{\pi}[\bar{F}_{e}],-\frac{\mathbb{E}_{\pi}[C_{e}]}{\mathbb{E}_{\pi}[N_{e}]}\right) \tag{3}$$

约束条件为 $\sum_{j\in\mathcal{U}_{a}}b_{e,a,j}=B_{e,a}$（对所有 $e,a$），$b_{e,a,j}\geq 0$，$v_{e,a,j}\leq K$（对所有 $e,a,j$）。

- 策略集合 $\Pi$：策略只使用决策时可观测的信息；CPA 要求 $\mathbb{E}_{\pi}[N_{e}]>0$。
- 预算约束：$B_{e,a}$ 是账户 $a$ 在周期 $e$ 的预算，$b_{e,a,j}$ 是广告单元 $j$ 的总预算上限。广告单元之间的再分配保持账户总预算不变。
- 调整次数约束：$v_{e,a,j}$ 统计周期 $e$ 内广告单元 $j$ 已执行的有效 tCPA 调整次数；$K$ 是每个广告单元每周期最大次数。

## 4 方法

AdCoEvo 通过角色协作来组织广告投放。如图 2 上半部分所示，Planner（规划者）负责账户预算规划，Optimizer（优化者）调整广告单元投放策略，Inspector（诊断者）把已结算的周期结果转化为诊断指导，供下一周期使用。规划、调整与诊断共同构成跨周期的协作流程。

系统采用两阶段训练。第一阶段通过监督微调和离线强化学习发展运营决策能力。第二阶段如图 2 下半部分所示，在持续投放中利用已结算的业务反馈更新角色参数，实现协同进化。离线强化学习与协同进化算法分别见附录 B.2 和 C.3。

### 4.1 角色分工与协作执行

账户预算规划、广告单元投放策略调整和周期末诊断在影响范围与反馈时机上各不相同。AdCoEvo 相应地把这些职责分配给 Planner、Optimizer 和 Inspector，并为每个角色维护一个独立策略 $\pi_{\theta_{r}}$，其中 $r\in\{P,O,I\}$，$\theta_{r}$ 表示该角色的模型参数。这种组织方式把不同职责的执行记录与对应的训练反馈关联起来。Planner 和 Optimizer 一次针对一个账户及其广告单元做决策，而 Inspector 汇总所有受控账户的周期结果。

在观测 $W$ 个时间步后，Planner 利用观测到的投放效果分配账户的剩余预算，为每个广告单元输出一个比例 $\alpha_{j}$。单元 $j$ 的总预算上限为：

$$b_{j}=c_{j}^{\mathrm{pre}}+R\alpha_{j} \tag{4}$$

其中，$c_{j}^{\mathrm{pre}}$ 是广告单元 $j$ 在规划前的累计花费，$R=B-\sum_{j\in\mathcal{U}}c_{j}^{\mathrm{pre}}$ 是账户的剩余预算，$B$ 和 $\mathcal{U}$ 分别表示账户的总预算与广告单元集合。分配比例满足 $\alpha_{j}\geq 0$ 且 $\sum_{j\in\mathcal{U}}\alpha_{j}=1$。

预算规划之后，Optimizer 在剩余的每个时间步决定账户内每个广告单元是否需要调整投放策略。广告单元的动作包括 HOLD（保持）和相对初始 tCPA 的乘数调整。如果选择调整，且该单元在当前周期的有效调整次数尚未达到 $K$，Optimizer 从可用乘数集合 $\mathcal{K}$ 中选择 $\kappa_{j}$，把控制 tCPA 更新为：

$$\widehat{d}_{j}=\kappa_{j}d_{j} \tag{5}$$

其中，$d_{j}$ 是环境提供的初始 tCPA。选择 HOLD 或有效调整次数达到 $K$ 时，保留当前的控制值。

周期结算后，Inspector 汇总所有受控账户的投放效果、预算使用情况和动作记录，生成诊断指导 $g_{e}$，作为下一周期 Planner 和 Optimizer 的决策输入之一。

### 4.2 角色奖励构建

Planner 和 Optimizer 的训练反馈同时考虑价值生成与成本控制。对于对应聚合范围内的 ADV、花费和转化数 $F,C,N$，我们定义代理回报：

$$Q(F,C,N)=\frac{F-\eta(C-\rho N)}{s} \tag{6}$$

其中，$\rho$ 是结算窗口内各广告单元初始 tCPA 按转化数加权的均值；$\eta$ 是成本偏差 $C-\rho N$ 的权重；$s$ 是奖励缩放系数。

角色奖励反映每个决策的影响范围与反馈时机。Planner 协调账户的周期预算，用从观测结束到周期结束的结果评估资源分配。Optimizer 持续调整广告单元投放策略，根据价值生成与成本偏差计算逐步回报，并在训练中累积后续回报，以考虑其动作的持续影响。两种奖励都把当前账户的回报与加权的整体回报结合起来。Inspector 向下一周期的 Planner 和 Optimizer 提供诊断指导。它的奖励根据下一周期投放结果结算后、相邻周期之间整体反馈的变化来计算：

$$r_{a}^{P}=Q_{a}+\omega Q_{\mathrm{all}},\qquad r_{a,t}^{O}=Q_{a,t}+\omega Q_{\mathrm{all},t},\qquad r_{e-1}^{I}=\mathbf{w}^{\top}(\mathbf{y}_{e}-\mathbf{y}_{e-1}) \tag{7}$$

其中，$Q_{a},Q_{\mathrm{all}}$ 分别汇总当前账户和所有受控账户从观测结束到周期结束的结果；带时间下标的项使用当前步骤的增量。参数 $\omega$ 是整体奖励的权重。周期反馈向量 $\mathbf{y}_{e}$ 结合所有受控账户的标准化 ADV、转化数、CPA 约束裕度和强制 HOLD 率，权重固定为 $\mathbf{w}$。未结算的诊断不参与训练。计算细节见附录 A.1–A.2。

### 4.3 运营能力的离线发展

我们先对角色特定的演示轨迹做监督微调 [32, 33]，学习动作语义与结构化输出规范。随后离线强化学习利用投放结果作为与各角色职责对齐的训练反馈，进一步改进运营决策。

为了比较同一投放状态下的不同决策，系统固定其他角色的策略，为目标角色采样 $G$ 个候选响应，并分别执行，$J_{g}^{r}$ 表示候选 $g$ 的回报。Planner 和 Optimizer 构建留一法优势（leave-one-out advantage）[34]；Inspector 则用有诊断指导的分支的投放改进，对照无诊断指导的分支的基线回报 $J_{0}$ 来评估。候选优势为：

$$A_{g}^{r}=\begin{cases}J_{g}^{r}-\dfrac{1}{G-1}\displaystyle\sum_{k\neq g}J_{k}^{r},&r\in\{P,O\},\\[6.0pt] J_{g}^{I}-J_{0},&r=I.\end{cases} \tag{8}$$

Planner 和 Optimizer 的优势按尺度归一化，而 Inspector 保留相对于无诊断指导基线的回报差。我们记之为 $\widehat{A}_{g}^{r}$。使用 GSPO [35] 的序列级裁剪方法，我们把决策优势应用于整个响应的策略优化。对于角色 $r$ 的有效候选集合 $\mathcal{I}_{r}$，我们优化：

$$\mathcal{L}_{\mathrm{off}}^{r}(\theta_{r})=-\frac{1}{|\mathcal{I}_{r}|}\sum_{g\in\mathcal{I}_{r}}\min\!\left[\varrho_{g}\widehat{A}_{g}^{r},\,\operatorname{clip}\!\left(\varrho_{g},1-\varepsilon^{-},1+\varepsilon^{+}\right)\widehat{A}_{g}^{r}\right]+\beta\widehat{D}_{\mathrm{KL}} \tag{9}$$

其中，$\varrho_{g}$ 是当前策略相对于采样策略的长度归一化序列重要性比率，$\widehat{D}_{\mathrm{KL}}$ 衡量当前策略与固定参考策略的偏离。参数 $\varepsilon^{-},\varepsilon^{+}$ 和 $\beta$ 分别控制裁剪范围与 KL 惩罚强度。优势处理、序列比率与 KL 项的计算详见附录 B.1。

### 4.4 持续投放中的协同进化

离线训练在保持其他角色策略固定的情况下比较候选决策。在持续投放中，更新后的角色重新参与联合执行，改变后续的投放状态与业务反馈，其他角色也必须相应调整决策。AdCoEvo 借鉴 SAO 的单轨迹异步更新思想 [36]，从已结算的执行轨迹构建训练信号。

在周期结束时，系统结算当前的 P/O 奖励，构建周期反馈 $\mathbf{y}_{e}$。Inspector 根据投放结果为下一周期生成诊断指导 $g_{e}$。系统随后结算上一条诊断 $g_{e-1}$ 的奖励，把已结算的记录加入角色缓冲区，并按 $(P,O,I)$ 的轮换更新一个角色。其他角色的参数保持固定，新策略在下一周期生效。

#### 价值估计与策略优化

在持续投放中，系统在每个决策点只执行一个响应。因此每个角色维护一个独立的轻量价值模型 PrefixValueModel $V_{\phi_{r}}(h)$，它在响应生成之前根据输入预测一个标量回报。该模型在已结算的反馈上持续训练，为策略更新提供基线。

设 $V_{i}^{-}$ 表示本轮更新前对节点 $i$ 的价值预测。Planner 和 Inspector 从已结算的奖励中减去这个基线。Optimizer 通过 GAE [37] 结合当前步骤奖励与后续价值估计：

$$\widehat{A}_{i}^{r}=\begin{cases}r_{i}^{r}-V_{i}^{-},&r\in\{P,I\},\\[4.0pt] \operatorname{GAE}_{i}(\{r_{k}^{O},V_{k}^{-}\}),&r=O.\end{cases} \tag{10}$$

Optimizer 的后继节点按同一账户、同一周期内的决策时间排序。

优势在本轮策略优化期间保持固定。价值模型通过回归独立训练，不把梯度传回角色语言模型。对应一个决策的整个响应共享同一个动作优势。对于长度为 $L$、输入为 $h$、动作优势为 $\widehat{A}$ 的响应 $z$，我们优化：

$$\mathcal{L}_{\mathrm{co-evo}}(\theta_{r})=-\frac{\widehat{A}}{Z}\sum_{\ell=1}^{L}m_{\ell}\bar{\varrho}_{\ell}\log\pi_{\theta_{r}}(z_{\ell}\mid h,z_{<\ell}) \tag{11}$$

其中，$m_{\ell}$ 是基于当前策略与行为策略之间概率比的 token 选择掩码，$\bar{\varrho}_{\ell}$ 是梯度已截断的裁剪重要性权重，$Z=\sum_{\ell}m_{\ell}>0$ 是有效 token 数。KL 仅用于监控与触发回滚。优势估计、价值回归与更新控制的实现细节见附录 C.1–C.2。

通过随后的联合执行，更新后的策略改变了其他角色遇到的投放状态与反馈。这些角色在后续轮换中相应调整自己的策略，使系统通过协作持续进化。

### 4.5 推理时间复杂度分析

AdCoEvo 每周期的推理开销取决于模型调用次数和每次调用的成本。设 $n$ 为每周期决策点数，$|\mathcal{A}|$ 为受控账户数。Planner 在观测后每个账户调用一次，Optimizer 在观测后每个决策点每个账户调用一次，Inspector 在周期结束时全局调用一次。因此每周期模型调用数为 $O(|\mathcal{A}|n)$。

设 $L$ 为每次调用的输入与输出总长度，受每个账户的广告单元数和历史记录长度影响。对于固定模型规模和 KV 缓存，Transformer 自注意力的计算成本为每次调用 $O(L^{2})$，得到每周期推理复杂度：

$$\mathcal{C}_{\mathrm{infer}}=O\!\left(|\mathcal{A}|nL^{2}\right) \tag{12}$$

## 5 实验

我们在连续市场序列上比较 AdCoEvo 与运营基线和基础模型的投放效果与开销。消融实验考察协作、运营能力发展和诊断指导的作用。角色更新比较与市场切换实验进一步评估协同进化是否持续改进投放，预算与参数实验则检验这些收益在不同设置下是否持续。

### 5.1 实验设置

**实验环境：**实验使用 AuctionNet 模拟器 [14]，采用其官方周期长度与流量规模。环境包含 48 个可购买流量的广告单元。我们控制 12 个单元，分布在 3 个账户中，每个账户 4 个单元，全部使用 Abid 作为固定底层出价器。我们使用两个环境：AuctionNet（Sparse）和 AuctionNet（General）。前者使用公开模拟环境，其中每个受控账户的初始预算为所有单元总预算的 1/12。对于 AuctionNet（General），我们用公开的 General 数据集校准 pValue 生成尺度、广告单元预算和 CPA 约束，同时保持其他竞价机制不变。详细配置见附录 D。

**评估指标：**投放效果用 ADV、CPA 和一个综合分数衡量。对于 ADV（使用 tCPA 加权的预测转化价值 [8]），我们报告评估范围内所有受控账户总 ADV 的每周期平均值。CPA 是同一评估范围内的总花费除以总转化数 [9]。无效输出率 $\mathrm{IR}$ 是违反所需格式或动作规范的响应占比，例如解析失败、广告单元决策数错误，或 tCPA 乘数超出允许集合。每个无效响应只计一次。在与参考方法相同环境与预算下的无操作（No Operation）设置中，方法 $m$ 的综合分数为：

$$\mathrm{Score}_{m}=\frac{\mathrm{ADV}_{m}}{\mathrm{ADV}_{0}}\cdot\frac{\mathrm{CPA}_{0}}{\mathrm{CPA}_{m}}-\mathrm{IR}_{m} \tag{13}$$

其中，下标 0 表示 No Operation，其分数为 1。无效输出率在表格中以百分比报告，在公式中以小数值使用。

**对比方法：**我们使用 No Operation、Rule 和 AdPilot* 作为广告投放基线，比较不同运营决策方法的投放效果。No Operation 不做任何运营调整，Rule 使用手工设计的基于 CPA 的规则调整预算和 tCPA。AdPilot* 遵循 AdPilot 的 Reflector–Actor 工作流 [2]，由单个 Agent 根据投放诊断生成动作。AdCoEvo（Fixed）保留全部角色与诊断工作流，模型参数在评估期间固定在离线 GSPO 检查点。我们还评估了直接执行广告投放任务的代表性闭源与开源基础模型 [38, 39, 40, 41]，比较投放效果、输出有效性与运营开销。

**实现与评估：**AdCoEvo 使用 Qwen3-8B [42]，每个角色使用独立的 LoRA 参数 [43]。AdPilot* 使用相同的基座模型，遵循 AdPilot 的后训练流程 [2]，先 SFT 再 GRPO，模型参数在正式评估期间保持固定。我们设观测长度 $W=12$，每个广告单元每周期最多 $K=8$ 次 tCPA 调整。

每个实验组使用五个独立的、由 50 个连续投放周期组成的市场序列，在各方法间匹配。这些序列未用于 SFT、离线强化学习或默认参数选择。AdCoEvo 从同一个离线 GSPO 检查点独立开始每个序列。AuctionNet 每个周期重新生成市场条件，包括流量和预测转化概率，而角色策略与诊断指导在序列内延续。

### 5.2 整体投放效果

我们首先检验 AdCoEvo 是否能比源自人类经验的固定运营规则取得更好的投放结果。如表 1 所示，相对于 Rule，AdCoEvo 在 Sparse 环境中使 ADV 提升 14.02%、CPA 降低 7.07%，在 General 环境中两项指标也有所改善。人类设计的规则可以根据投放状态触发调整，但其决策逻辑是预先规定的。AdCoEvo 则利用投放反馈进行策略学习与持续更新，让模型在投放过程中积累经验。

**表 1：各市场序列的投放效果。Overall 汇总五个 50 周期序列的结果。**

| 方法 | 序列 1 ADV↑ | 序列 1 CPA↓ | 序列 2 ADV↑ | 序列 2 CPA↓ | 序列 3 ADV↑ | 序列 3 CPA↓ | 序列 4 ADV↑ | 序列 4 CPA↓ | 序列 5 ADV↑ | 序列 5 CPA↓ | Overall ADV↑ | Overall CPA↓ | Overall Score↑ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **AuctionNet（Sparse）** | | | | | | | | | | | | | |
| No Operation | 26,440.6 | 115.575 | 26,372.9 | 115.676 | 26,175.7 | 117.539 | 26,598.1 | 116.739 | 26,286.4 | 115.531 | 26,374.7 | 116.207 | 1.0000 |
| Rule | 28,680.3 | 104.124 | 28,333.9 | 103.629 | 28,376.6 | 105.553 | 28,537.4 | 104.623 | 28,195.3 | 103.658 | 28,424.7 | 104.315 | 1.2006 |
| AdPilot* | 28,090.3 | 118.479 | 27,012.3 | 118.847 | 27,103.3 | 120.397 | 27,046.0 | 119.133 | 26,876.5 | 118.358 | 27,225.7 | 119.040 | 1.0077 |
| AdCoEvo（Fixed） | 31,720.6 | 98.368 | 30,709.7 | 98.583 | 30,615.4 | 100.112 | 31,675.0 | 99.104 | 31,154.9 | 97.600 | 31,175.1 | 98.150 | 1.3995 |
| AdCoEvo | 32,125.4 | 96.807 | 32,350.1 | 96.217 | 32,725.4 | 98.087 | 32,341.5 | 98.220 | 32,500.9 | 96.361 | 32,408.7 | 96.936 | 1.4731 |
| **AuctionNet（General）** | | | | | | | | | | | | | |
| No Operation | 27,612.0 | 8.864 | 28,094.9 | 8.685 | 27,782.8 | 8.875 | 28,306.5 | 8.738 | 28,203.9 | 8.677 | 28,000.0 | 8.767 | 1.0000 |
| Rule | 29,917.9 | 7.199 | 30,282.6 | 7.084 | 30,244.9 | 7.266 | 30,513.2 | 7.143 | 30,147.7 | 7.077 | 30,221.3 | 7.153 | 1.3229 |
| AdPilot* | 28,688.2 | 9.122 | 28,604.6 | 8.879 | 28,223.2 | 9.147 | 28,762.7 | 8.979 | 28,336.0 | 8.806 | 28,522.9 | 8.985 | 0.9940 |
| AdCoEvo（Fixed） | 31,965.4 | 7.112 | 31,375.8 | 7.025 | 30,914.1 | 7.139 | 32,294.7 | 7.258 | 31,541.2 | 7.203 | 31,618.2 | 7.147 | 1.3852 |
| AdCoEvo | 33,164.4 | 7.069 | 33,009.5 | 6.892 | 32,507.9 | 7.068 | 33,744.4 | 6.944 | 32,334.3 | 6.975 | 32,952.1 | 6.989 | 1.4763 |

与 AdPilot* 的比较进一步考察端到端投放决策的组织方式。两者使用相同的基座模型。在评估期间两个系统的参数都固定时，AdCoEvo（Fixed）在 Sparse 中比 AdPilot* 的 ADV 高 14.51%、CPA 低 17.55%。与单个 Agent 处理投放决策相比，AdCoEvo 把运营职责分配给分别学习、相互提供反馈的角色，使它们能够围绕共同的业务目标协作与协同进化。

在两个环境的全部五个市场序列中，AdCoEvo 在所比较的方法中取得了最高的 ADV 和最低的 CPA。这些结果表明它对不断变化的市场具有适应性。

### 5.3 与基础模型的比较

我们与基础模型比较，以评估广告特定的运营能力。如表 2 所示，AdCoEvo 取得了最高的 ADV、最低的 CPA 和最高的综合分数。与整体表现最好的基础模型 GPT-5.6-Terra 相比，它使 ADV 提升 3.73%、CPA 降低 3.23%。用更小的模型，通过领域特定训练与协同进化，可以构建与投放目标对齐的运营能力，提升价值生成与成本效率。

**表 2：Sparse 中 AdCoEvo 与基础模型的投放效果、API 成本与推理延迟。粗体表示最佳结果。**

| 模型 | ADV↑ | CPA↓ | IR（%）↓ | Score↑ | 估计 API 成本 CNY/周期↓ | CNY/10K ADV↓ | 延迟 P50（秒）↓ | P95（秒）↓ | 每周期（秒）↓ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **闭源** | | | | | | | | | |
| GPT-5.6-Terra | 31,243.6 | 100.176 | 0.00 | 1.3742 | 5.733 | 1.8348 | 3.84 | 5.27 | 710.8 |
| Claude-Sonnet-5 | 31,024.5 | 100.027 | 3.22 | 1.3344 | 8.152 | 2.6275 | 9.18 | 15.30 | 1,340.0 |
| Gemini-3.1-Flash-Lite | 30,291.8 | 101.393 | 8.16 | 1.2348 | 0.683 | 0.2255 | 1.40 | 2.23 | 470.8 |
| **开源** | | | | | | | | | |
| DeepSeek-V4-Pro | 30,890.9 | 100.147 | 0.00 | 1.3591 | 0.830 | 0.2688 | 3.96 | 6.62 | 724.4 |
| Kimi-K3 | 29,055.5 | 102.191 | 8.98 | 1.1630 | 13.441 | 4.6258 | 15.33 | 82.97 | 3,346.1 |
| GLM-5.2 | 28,056.8 | 109.419 | 8.74 | 1.0423 | 1.427 | 0.5084 | 17.86 | 34.19 | 2,170.3 |
| Qwen3.5-397B-A17B | 27,152.6 | 117.737 | 11.58 | 0.9003 | 2.334 | 0.8597 | 14.49 | 26.98 | 1,709.7 |
| **AdCoEvo** | | | | | | | | | |
| AdCoEvo | **32,408.7** | **96.936** | **0.00** | **1.4731** | **0.235** | **0.0725** | **1.20** | **2.19** | **397.1** |

除了投放效果，AdCoEvo 的 API 成本也更低。根据所有角色的实际 API 使用量与相应的公开价格（成本估计使用 2026 年 9 月 1 日记录的 OpenRouter 价格），其每周期平均 API 成本为 0.235 元，比最便宜的基础模型 Gemini-3.1-Flash-Lite 低 65.59%，每 10,000 ADV 的成本为 0.0725 元。更低的 API 成本有助于广告投放的规模化。

同属 Qwen 家族的更大模型 Qwen3.5-397B-A17B 并没有取得更好的投放结果，进一步表明运营能力不能仅凭模型规模来评估。围绕广告投放任务组织决策与学习，是在单纯增大基座模型之外，平衡业务效果与运营成本的另一种有效方式。

### 5.4 消融分析

#### 5.4.1 角色组合消融

为了考察专业角色之间的协作，我们在没有领域特定后训练的情况下，构建 Planner、Optimizer 和 Inspector 的组合。如表 3 所示，仅用 Planner 会提升 ADV，但也抬高 CPA；仅用 Optimizer 会降低 CPA，但减少 ADV。两者结合仍然无法同时改善两项指标。加入 Inspector 后，相对于 Planner–Optimizer 组合，ADV 提升 4.95%、CPA 降低 9.57%。完整系统在两项指标上都优于 No Operation。

**表 3：Sparse 中无领域特定后训练时不同角色组合的 ADV 与 CPA。**

| 方法 | ADV↑ | CPA↓ |
| --- | --- | --- |
| No Operation | 26,374.7 | 116.207 |
| Planner | 26,682.1 | 125.751 |
| Optimizer | 25,004.8 | 113.410 |
| P+O | 26,243.8 | 121.240 |
| P+O+I | 27,543.2 | 109.641 |

这一变化表明，引入更多 Agent 时，单个角色的局部改进并不会简单地叠加为整体收益。预算规划与广告单元调整相互影响，需要围绕共同的投放目标协作。Inspector 把执行结果转化为诊断指导，供 Planner 和 Optimizer 使用，使两个角色都能利用先前的投放反馈修正后续决策。

#### 5.4.2 策略学习阶段消融

在保留全部角色的情况下，我们比较四种设置：领域特定后训练之前（w/o Training）、仅 SFT、随后做 GSPO 离线强化学习，以及协同进化。如表 4 所示，SFT 提升 ADV、降低 CPA；随后的 GSPO 进一步改善两项指标。即使角色分工保持不变，业务效果也随训练而提升，这表明仅靠协作结构并不能保证高质量决策；相应的运营能力也需要发展。监督演示提供初始决策能力，强化学习则利用执行结果进一步优化投放策略，使多 Agent 协作更有效地支持价值生成与成本控制。

**表 4：Sparse 中的训练阶段消融。**

| 方法 | ADV↑ | CPA↓ |
| --- | --- | --- |
| No Operation | 26,374.7 | 116.207 |
| w/o Training | 27,543.2 | 109.641 |
| SFT | 30,892.4 | 100.016 |
| GSPO | 31,175.1 | 98.150 |
| AdCoEvo | 32,408.7 | 96.936 |

与 AdCoEvo（Fixed）相比，AdCoEvo 在 Sparse 中使 ADV 提升 3.96%、CPA 降低 1.24%；在 General 中，ADV 提升 4.22%、CPA 降低 2.21%。这一改进表明，通过离线训练建立的运营能力仍有提升空间。在不断变化的广告市场中，协同进化让多 Agent 系统利用新结算的反馈持续改进策略，在已有的协作与运营能力之上带来更大的投放回报。

#### 5.4.3 协同进化消融

为了研究角色参与与轮换，我们保留全部角色，比较仅更新 Optimizer、更新 Planner–Optimizer，以及 AdCoEvo，对照 AdCoEvo（Fixed）。为了均衡角色更新次数，第一种设置每周期更新 Optimizer，第二种在各周期交替更新 Planner 和 Optimizer。

**表 5：Sparse 中不同角色更新设置下相对于 AdCoEvo（Fixed）的 ADV 与 Score 增益（%）。所有设置保留完整的角色组合。**

| 序列 | O 增益 ADV↑ | O 增益 Score↑ | P+O 增益 ADV↑ | P+O 增益 Score↑ | AdCoEvo 增益 ADV↑ | AdCoEvo 增益 Score↑ |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.62 | 2.25 | 0.93 | 2.56 | 1.28 | 2.91 |
| 2 | 0.74 | 3.30 | 1.03 | 3.58 | 5.34 | 7.93 |
| 3 | 0.64 | 2.84 | 1.01 | 3.11 | 6.89 | 9.10 |
| 4 | 0.56 | 1.67 | 0.94 | 1.98 | 2.10 | 3.02 |
| 5 | 0.59 | 2.11 | 1.33 | 2.17 | 4.32 | 5.66 |
| Overall | 0.63 | 2.08 | 1.05 | 2.41 | 3.96 | 5.26 |

如表 5 所示，完整协同进化在全部五个市场序列中取得的 ADV 与综合分数都高于更新 Planner 和 Optimizer。总体上，ADV 进一步提升 2.88%、综合分数提升 2.78%，而 CPA 仅上升约 0.10%。这表明，在保留诊断指导的同时，让 Inspector 参与协同进化，可以在相似的单次获客成本下进一步提升广告主价值，带来更高的投放回报。

为了考察协同进化如何适应市场变化，我们在第 16 周期从 General 切换到 Sparse，在第 36 周期切回 General，比较 AdCoEvo 与 AdCoEvo（Fixed）。我们报告五个市场序列、使用五周期窗口的平均结果。如图 3 所示，AdCoEvo 在市场切换后保持 ADV 优势，并在回到 General 后逐渐恢复 CPA 的改善，表明协同进化可以提升对市场变化的适应性。

#### 5.4.4 诊断指导消融

为了考察诊断指导的作用，我们把 Inspector 生成的诊断替换为固定的统计摘要，比较两种反馈设置下的投放效果。相对于固定的统计摘要，Inspector 生成的诊断在 Sparse 中使 ADV 提升 1.61%、CPA 降低 1.55%，在 General 中相应改善 1.64% 和 1.34%。这表明，把投放结果转化为诊断指导，比仅提供统计信息更能支持后续的账户规划与策略调整。

### 5.5 预算约束与参数敏感性

为了考察 AdCoEvo 的投放收益是否依赖于特定的资源设置，我们比较不同初始预算下的业务效果。如图 4 所示，AdCoEvo 在原始预算的 60%、80% 和 100% 下都取得最高的 ADV 和最低的 CPA。即使预算降至 60%，相对于 AdCoEvo（Fixed），它仍使 ADV 提升 7.17%、CPA 降低 0.78%。更紧的预算要求系统用更有限的资源协调账户规划与广告单元调整，但 AdCoEvo 仍同时改善价值生成与成本效率。因此，协同进化在较低预算下仍保留了相对于固定离线策略的收益。

除了预算，我们还考察观测长度 $W$ 与每个广告单元每周期最大 tCPA 调整次数 $K$。如表 6 所示，默认设置 $W=12$、$K=8$ 在所比较的配置中取得最高的 ADV 和最低的 CPA。把 $W$ 从 6 延长到 12 会改善两项指标，再延长到 18 则会降低效果。更长的观测期在决策前提供更多信息，但缩短了规划与调整能够影响后续投放的时间，需要在观测与执行之间取得平衡。

**表 6：观测长度 $W$ 与调整上限 $K$ 对投放效果的影响。**

| 参数 | ADV↑ | CPA↓ | Score↑ |
| --- | --- | --- | --- |
| 观测长度 | | | |
| $W=6$ | 29,547.0 | 97.742 | 1.3319 |
| $W=12$（默认） | 32,408.7 | 96.936 | 1.4731 |
| $W=18$ | 30,649.6 | 107.914 | 1.2514 |
| 调整上限 | | | |
| $K=4$ | 31,992.6 | 97.240 | 1.4496 |
| $K=8$（默认） | 32,408.7 | 96.936 | 1.4731 |
| $K=12$ | 31,268.6 | 99.510 | 1.3845 |

把 $K$ 从 8 降到 4，ADV 下降 1.28%、CPA 上升 0.31%，但在更严格的调整约束下，效果仍接近默认配置。把上限放宽到 12 会降低 ADV、抬高 CPA，因此更多的调整机会并不一定改善效果。

## 6 讨论与结论

我们提出了 AdCoEvo，一个用于广告投放的多 Agent 系统，通过跨不同时间尺度与运营粒度的角色分工来组织投放决策，并通过运营能力的离线发展与协同进化来改进投放策略。实验表明，运营层面的决策、角色协作与后训练都有助于提升投放效果，而协同进化在离线强化学习之外带来进一步的收益。

然而，收益在不同环境中有所差异，协同进化的有效性仍需在具体投放场景中评估。运营角色的决策频率与作用范围如何影响协同进化，以及如何相应地改进优势估计与更新机制，都值得进一步研究，以帮助多 Agent 系统更有效地利用实际投放反馈。

## 附录 A 角色奖励计算

我们详细说明离线与协同进化奖励的聚合范围与参数（第 4.2 节）。

### A.1 Planner 与 Optimizer 的奖励

式（6）–（7）把当前账户与所有受控账户的各自回报结合起来。Planner 使用从观测结束到周期结束的结果；Optimizer 使用当前步骤的增量。每一项都在其范围内聚合 ADV、花费与转化数 $F,C,N$，计算缩放后的代理回报。

CPA 目标是所有单元初始 tCPA 按转化数加权的平均值。对于结算窗口 $\mathcal{W}$，设 $d_{u}$ 为单元 $u$ 的初始 tCPA，$N_{u,\mathcal{W}}$ 为其转化数。目标成本额度 $M_{\mathcal{W}}=\sum_{u}d_{u}N_{u,\mathcal{W}}$，总转化数 $N_{\mathcal{W}}=\sum_{u}N_{u,\mathcal{W}}$，得到 $\rho=M_{\mathcal{W}}/N_{\mathcal{W}}$；当 $N_{\mathcal{W}}=0$ 时，设 $\rho=0$。

Sparse 与 General 都使用这种计算。训练设置 $\eta=1$、$s=10000$、$\omega=0.2$，分别控制成本偏差权重、奖励缩放与整体奖励权重。Planner 的奖励在周期结束时结算；Optimizer 的当前步骤奖励用于附录 C.1 中的优势递归。

### A.2 Inspector 的周期级反馈

周期反馈汇总所有受控账户的价值生成、转化数、成本控制与调整执行情况。设 $F_{e},C_{e},N_{e}$ 表示周期 $e$ 的聚合 ADV、花费与转化数。式（7）中的反馈向量与固定权重为：

- $\mathbf{y}_{e}=\bigl[\widetilde{F}_{e},\widetilde{N}_{e},m_{e}^{\mathrm{CPA}},-r_{e}^{\mathrm{forced}}\bigr]^{\top}$（A.1）
- $\mathbf{w}=[1.0,0.2,0.5,0.1]^{\top}$

为得到 $\widetilde{F}_{e}$ 和 $\widetilde{N}_{e}$，我们从 ADV 与转化数中减去训练集均值 $\mu_{F},\mu_{N}$，除以相应的标准差 $\sigma_{F},\sigma_{N}$ 加上数值稳定项 $\epsilon>0$，并裁剪到 $[-3,3]$。均值与标准差在训练期间保持冻结。

CPA 约束裕度比较实际花费与目标成本额度 $M_{e}=\sum_{u}d_{u}N_{e,u}$，其中 $u$ 遍历所有受控单元，$N_{e,u}$ 统计单元 $u$ 在周期 $e$ 的转化数：

$$m_{e}^{\mathrm{CPA}}=\operatorname{clip}\!\left(\frac{M_{e}-C_{e}}{\max(M_{e},\epsilon)},-3,3\right) \tag{A.2}$$

这一分量在目标成本额度之下为正、之上为负。

强制 HOLD 率反映在达到调整上限后提出的调整请求。设 $H_{e}$ 统计因达到上限而被转为 HOLD 的 SET 请求数，$S_{e}$ 统计全部 SET 请求数：

$$r_{e}^{\mathrm{forced}}=\operatorname{clip}\!\left(\frac{H_{e}}{\max(S_{e},1)},0,3\right) \tag{A.3}$$

这一分量以负值进入反馈向量。周期 $e$ 的反馈结算后，系统把上一条诊断的奖励计算为相邻周期之间的加权变化 $r_{e-1}^{I}=\mathbf{w}^{\top}(\mathbf{y}_{e}-\mathbf{y}_{e-1})$。

## 附录 B 离线优化细节与算法

### B.1 候选优势与序列级优化

在同一个决策快照下，系统固定其他角色的策略，用行为策略 $\pi_{b}^{r}$ 为目标角色采样候选响应，并根据附录 A 中的奖励定义计算回报。Optimizer 的候选回报是同一账户从候选动作生效的步骤到周期结束的逐步奖励的无折扣总和；每个逐步奖励保留账户级与全局反馈两项。

Planner 与 Optimizer 用式（8）构建留一法优势，用组内回报标准差的指数移动平均归一化；回报方差过小的候选组获得零优势。Inspector 用每个候选分支的回报减去无诊断分支的回报。两者共享上一周期的反馈，所以它们的差异只取决于下一周期的结果。这些优势在整个离线优化过程中保持固定。

策略优化使用式（9）中的序列级目标。对于候选 $g$，设 $L_{g}$ 为响应长度，$p_{g\ell}(\theta)$ 和 $p_{g\ell}^{b}$ 分别表示 token $\ell$ 在当前策略与行为策略下的条件概率。长度归一化序列重要性比率为：

$$\varrho_{g}(\theta)=\exp\left[\frac{1}{L_{g}}\sum_{\ell=1}^{L_{g}}\log\frac{p_{g\ell}(\theta)}{p_{g\ell}^{b}}\right] \tag{B.1}$$

KL 惩罚使用参考策略 $\pi_{\mathrm{ref}}$，其 token 概率为 $p_{g\ell}^{\mathrm{ref}}$。定义 $\xi_{g\ell}=\log[p_{g\ell}^{\mathrm{ref}}/p_{g\ell}(\theta)]$。k3 估计在有效响应 token 上对 $\exp(\xi_{g\ell})-\xi_{g\ell}-1$ 求平均。行为策略与参考策略在整个离线优化过程中保持固定。附录 D.2 给出裁剪范围与 KL 系数。

### B.2 离线强化学习算法

在算法 1 中，$\mathcal{S}_{r}$ 表示角色 $r\in\mathcal{R}=\{P,O,I\}$ 的决策快照集合，$\Gamma_{r}$ 把响应映射为可执行动作或诊断指导。$\mathcal{B}_{r}^{\mathrm{valid}}$ 存储有效候选的输入、响应、回报、固定优势、行为策略概率与版本，$\mathcal{B}$ 表示一个训练批次。

**算法 1 离线强化学习**

输入：SFT 参数 $\{\theta_{r}^{\mathrm{SFT}}\}$，决策快照 $\{\mathcal{S}_{r}\}$，投放环境 $\mathcal{E}$。

输出：离线参数 $\{\theta_{r}^{\mathrm{off}}\}$。

1. $\theta_{r}\leftarrow\theta_{r}^{\mathrm{SFT}}$；固定 $\pi_{b}^{r}\leftarrow\pi_{\theta_{r}}$；$\mathcal{D}_{r}^{\mathrm{off}}\leftarrow\varnothing$，对所有 $r$；
2. 对 $r\in\mathcal{R},\ \sigma\in\mathcal{S}_{r}$：
3. 从 $\sigma$ 读取 $h^{r}$；$\{z_{g}^{r}\}_{g=1}^{G}\sim\pi_{b}^{r}(\cdot\mid h^{r})$；
4. $u_{g}^{r}\leftarrow\Gamma_{r}(z_{g}^{r},h^{r})$；从 $\sigma$ 分别执行候选；按附录 B.1 计算 $\{J_{g}^{r}\}_{g=1}^{G}$；
5. 如果 $r=I$：
6. 运行无诊断的分支；用式（7）计算 $J_{0}$；
7. 结束
8. 用式（8）及其归一化规则计算并固定 $\{\widehat{A}_{g}^{r}\}$；
9. $\mathcal{D}_{r}^{\mathrm{off}}\leftarrow\mathcal{D}_{r}^{\mathrm{off}}\cup\mathcal{B}_{r}^{\mathrm{valid}}$；
10. 结束
11. 对 $r\in\mathcal{R}$：
12. 固定 $\pi_{\mathrm{ref}}^{r}$；
13. 对 $\mathcal{B}\subset\mathcal{D}_{r}^{\mathrm{off}}$：
14. 用式（B.1）与式（9）计算 $\varrho_{g}^{r}$ 与 $\mathcal{L}_{\mathrm{off}}^{r}$，更新 $\theta_{r}$；
15. 结束
16. $\theta_{r}^{\mathrm{off}}\leftarrow\theta_{r}$；
17. 结束
18. 返回 $\{\theta_{r}^{\mathrm{off}}\}_{r\in\mathcal{R}}$；

## 附录 C 协同进化更新细节与算法

协同进化使用实际执行轨迹的已结算反馈。轨迹 $\tau_{e}$ 记录输入、响应、行为策略版本、生成概率与反馈。已结算的记录在周期结束时形成 $\mathcal{D}_{e}$，角色 $r$ 的记录在 $\mathcal{D}_{e}^{r}$ 中。新诊断等待下一周期结算；排程 $k_{e}$ 在 $(P,O,I)$ 之间循环。

每个角色把新结算的记录加入自己的缓冲区 $\mathcal{C}^{r}$，并在轮到自己时选择有效记录，形成本轮的训练集 $\mathcal{B}_{e}^{r}$。已使用的记录从缓冲区移除，不再进入后续轮次；其余记录保留。更新后的角色策略在下一周期生效。

### C.1 价值基线与优势估计

每个角色独立的 PrefixValueModel $V_{\phi_{r}}(h)$ 把响应生成前最后一个输入 token 的 $D$ 维隐藏表征，通过 LayerNorm($D$)、Linear($D$, 256)、Tanh 和 Linear(256, 1) 映射为一个标量回报。分离的输入特征阻止价值模型的梯度传回角色语言模型。

每轮训练开始前，系统计算价值预测 $V_{i}^{-}$，然后计算优势与回报目标。Planner 与 Inspector 用式（10）中的 $r_{i}^{r}-V_{i}^{-}$ 作为优势，回归目标为 $\widehat{R}_{i}^{r}=r_{i}^{r}$。Optimizer 在每个账户与周期内应用 GAE，包括 HOLD 决策。

固定一个周期，设 $t_{a,i}$ 表示账户 $a$ 的第 $i$ 个决策步骤，$r_{a,i}^{O}$ 为其奖励，$\Delta_{a,i}=t_{a,i+1}-t_{a,i}$ 为到同一账户下一个节点的环境步数，$b_{a,i}\in\{0,1\}$ 为序列终止指示。递归为：

- $\delta_{a,i}=r_{a,i}^{O}+\gamma^{\Delta_{a,i}}(1-b_{a,i})V_{a,i+1}^{-}-V_{a,i}^{-}$（C.1）
- $\widehat{A}_{a,i}^{O}=\delta_{a,i}+\gamma^{\Delta_{a,i}}\lambda(1-b_{a,i})\widehat{A}_{a,i+1}^{O}$
- $\widehat{R}_{a,i}^{O}=\widehat{A}_{a,i}^{O}+V_{a,i}^{-}$

折扣因子 $\gamma=1$，GAE 参数 $\lambda=0.95$。每个账户在周期内的最后一个节点有 $b_{a,i}=1$、$\Delta_{a,i}=0$，终端自举值为零，边界优势为零。递归从不跨越账户或周期，尽管奖励包含全部账户的反馈。优势与回报目标在分批之前，基于完整的账户–周期序列计算，并在整轮中保持固定。

### C.2 价值回归与策略更新

价值模型对固定、分离的回报目标 $\widehat{R}_{i}$ 做 SmoothL1 回归，对已结算批次 $\mathcal{B}$ 中的每个节点回归损失求平均。每个角色的第一轮排程更新只更新其价值模型。后续轮次先更新价值模型，再用先前固定的动作优势更新角色策略。两个模型维护各自的优化器与优化器状态。

策略更新遵循式（11），整个响应共享同一个动作优势。设 $p_{\ell}(\theta)$ 和 $p_{\ell}^{b}$ 分别表示 token $\ell$ 在当前策略与收集该响应的行为策略下的条件概率。它们的比率为 $\varrho_{\ell}=p_{\ell}(\theta)/p_{\ell}^{b}$。选择掩码与重要性权重为：

- $m_{\ell}=\mathbf{1}\!\left[1-\varepsilon^{-}\leq\varrho_{\ell}\leq 1+\varepsilon^{+}\right]$（C.2）
- $\bar{\varrho}_{\ell}=\operatorname{sg}\!\left[\operatorname{clip}(\varrho_{\ell},1-\varepsilon^{-},1+\varepsilon^{+})\right]$

其中，$\varepsilon^{-}=\varepsilon^{+}=0.2$，$\operatorname{sg}$ 表示截断梯度，$Z=\sum_{\ell=1}^{L}m_{\ell}$ 是有效 token 数。

每次 actor 更新重新计算概率比与掩码；优势与重要性权重在反向传播期间保持固定。$Z=0$ 的响应在该次更新中跳过。与行为策略的 k3 KL 仅用于监控与回滚，不进入 actor 目标。如果 KL 超过 0.01 或保留 token 占比低于 0.4，系统从该次更新前的参数与优化器状态恢复，并停止本轮的 actor 更新。已完成的价值模型更新保留。

### C.3 持续协同进化算法

在算法 2 中，设 $\Theta_{e}^{r}$ 表示角色 $r$ 的策略参数、价值参数与优化器状态，$\nu_{r}$ 为其已完成的训练轮次数，$\widetilde{\Theta}^{r}$ 为其本轮结束时的状态。

**算法 2 持续协同进化**

输入：离线参数 $\{\theta_{r}^{\mathrm{off}}\}$，投放环境 $\mathcal{E}$，角色排程 $\{k_{e}\}_{e=1}^{E}$。

输出：最终训练状态 $\{\Theta_{E+1}^{r}\}$。

1. 用 $\{\theta_{r}^{\mathrm{off}}\}$ 初始化 $\{\Theta_{1}^{r}\}$；$\nu_{r}\leftarrow 0$，$\mathcal{C}^{r}\leftarrow\varnothing$，对所有 $r$；$g_{0}\leftarrow\varnothing$；
2. 对 $e=1,\ldots,E$：
3. 用 $g_{e-1}$ 执行并记录 P/O 投放，记入 $\tau_{e}$；用式（6）–（7）计算 P/O 奖励，构建 $\mathbf{y}_{e}$；
4. $z_{e}^{I}\sim\pi_{\theta_{I}}(\cdot\mid h_{e}^{I})$；$g_{e}\leftarrow\Gamma_{I}(z_{e}^{I},h_{e}^{I})$；
5. 把当前诊断作为待处理项追加到 $\tau_{e}$；
6. 用已结算的 P/O 记录初始化 $\mathcal{D}_{e}$；如果上一条诊断待处理，用式（7）结算其奖励并加入其记录；
7. $\mathcal{C}^{r^{\prime}}\leftarrow\mathcal{C}^{r^{\prime}}\cup\mathcal{D}_{e}^{r^{\prime}}$，对所有 $r^{\prime}\in\mathcal{R}$；
8. $r\leftarrow k_{e}$；从 $\mathcal{C}^{r}$ 的有效记录形成 $\mathcal{B}_{e}^{r}$；
9. 用式（10）与附录 C.1 为 $\mathcal{B}_{e}^{r}$ 计算并固定 $V_{i}^{-},\widehat{A}_{i}^{r},\widehat{R}_{i}^{r}$；
10. 把 $\mathcal{B}_{e}^{r}$ 分批；按附录 C.2 做价值回归更新 $\phi_{r}$；
11. 如果 $\nu_{r}>0$：
12. 用式（11）并按附录 C.2 的过滤与回滚，逐批更新 $\theta_{r}$；
13. 结束
14. $\mathcal{C}^{r}\leftarrow\mathcal{C}^{r}\setminus\mathcal{B}_{e}^{r}$；
15. $\nu_{r}\leftarrow\nu_{r}+1$；$\Theta_{e+1}^{r}\leftarrow\widetilde{\Theta}^{r}$；$\Theta_{e+1}^{r^{\prime}}\leftarrow\Theta_{e}^{r^{\prime}}$，$r^{\prime}\neq r$；
16. 结束
17. 返回 $\{\Theta_{E+1}^{r}\}_{r\in\mathcal{R}}$；

## 附录 D 实验实现设置

### D.1 环境配置

投放周期使用 48 个时间步、流量生成设置为 500,000 个机会，遵循 AuctionNet 的官方默认值 [14]。General 根据 AuctionNet 开源仓库中的 General 数据集校准：预测转化概率（pValue）的生成基线为 0.005，预算与 CPA 约束使用完整的 48 维配置。其他竞价机制保持不变。

对于每种环境配置，总流量、初始预算与 CPA 约束、竞争者类型构成和 pValue 生成基线在各周期保持固定。每个周期用 episode 索引重新采样预测转化概率及其变异性、周期内流量曲线，并初始化原生竞争者的随机状态，产生不同的市场条件。Sparse 与 General 都把 episode 71–320 连续切分为五个市场序列，每个序列 50 个投放周期。

### D.2 训练配置

SFT 中，每个角色使用由 DeepSeek V4 Flash 生成的 3,290 条演示轨迹。训练使用学习率 $10^{-4}$、微批次大小 8、梯度累积 2、最大总序列长度 2,560 个 token。Planner、Optimizer 和 Inspector 分别训练 4、3、3 个 epoch。

离线 GSPO 使用学习率 $10^{-5}$，训练 5 个 epoch，每个决策 4 个候选，序列比率裁剪到 $[0.8,1.2]$，KL 惩罚系数 0.1。两个阶段都使用 LoRA，秩 16、alpha 32。

协同进化使用 AdamW，actor 与价值模型的学习率分别为 $10^{-6}$ 和 $5\times 10^{-4}$。批次包含排程角色的有效已结算决策节点。有有效节点的轮次更新一次价值模型、最多更新四次 actor；附录 C.2 涵盖第一轮排程与回滚。

### D.3 推理与动作处理

持续投放期间，响应以温度 0.7 采样，关闭思考。上下文与响应上限分别为 8,192 和 512 个 token。Top-p 未明确指定。Optimizer 选择 HOLD 或 tCPA 乘数 0.5、0.6、0.7、0.8、1.0、1.2 或 1.3。

基础模型与 AdCoEvo 使用相同的角色工作流、提示词、输出格式与动作解析规则。我们在提示词中为基础模型指定所需的输出格式，不强制约束 JSON 生成。如果 Planner 解析或格式验证失败，剩余预算按广告单元初始预算的比例分配。对于 Optimizer，解析失败或决策数错误会产生四个 HOLD；每个无效乘数替换为 HOLD。评估期间，每个无效响应只计一次，无论包含多少错误。格式错误不会触发重新采样。

### D.4 基线与消融配置

AdPilot* 在一次模型调用中结合反思与动作生成。它的 SFT 演示由 DeepSeek V4 Flash 生成，SFT 与 GRPO 训练使用与 AdCoEvo 相同的训练市场。

Rule 在广告单元 CPA 不超过目标时把其预算乘以 1.1，否则乘以 0.9，然后在账户内归一化预算以保持总预算不变。对于 tCPA，CPA 超过目标 1.10 倍时用 0.7，低于目标 0.90 倍时用 1.3，否则 HOLD。无转化或调整上限耗尽时为 HOLD。这些规则不使用周期内时机或花费进度来决定何时调整。

角色组合消融在推理时省略被排除的角色。没有 Optimizer 时，执行层在整个投放中应用 HOLD，控制 tCPA 保持初始值；没有 Planner 时，每个广告单元保留初始预算上限。没有 Inspector 时，其余 Planner 与 Optimizer 角色接收当前周期的投放状态，但没有跨周期诊断指导或固定统计摘要。

## 参考文献

[1] Weinan Zhang, Shuai Yuan, and Jun Wang. Optimal real-time bidding for display advertising. In *Proceedings of the 20th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*, pages 1077–1086. Association for Computing Machinery, 2014.

[2] Shuoshuo Sun, Qi He, Xiaoting Li, et al. AdPilot: Towards fully autonomous advertising delivery via agentic reinforcement learning. In *Proceedings of the 32nd ACM SIGKDD Conference on Knowledge Discovery and Data Mining V.2*, pages 8021–8031, 2026.

[3] Zhiyu Mou et al. Sustainable online reinforcement learning for auto-bidding. In *Advances in Neural Information Processing Systems*, volume 35, pages 2651–2663. Curran Associates, Inc., 2022.

[4] Hao Wang et al. HiBid: A cross-channel constrained bidding system with budget allocation by hierarchical offline deep reinforcement learning. *IEEE Transactions on Computers*, 73(3):815–828, 2024.

[5] Alessandro Nuara, Francesco Trovò, Nicola Gatti, and Marcello Restelli. A combinatorial-bandit algorithm for the online joint bid/budget optimization of pay-per-click advertising campaigns. *Proceedings of the AAAI Conference on Artificial Intelligence*, 32(1):2379–2386, 2018.

[6] Mingxuan Song, Yusen Huo, Bohan Zhou, Shenglin Yin, Zhen Xiao, Jieyi Long, Zhilin Zhang, and Chuan Yu. DARA: Few-shot budget allocation in online advertising via in-context decision making with RL-finetuned LLMs. In *Proceedings of the ACM Web Conference 2026*, pages 40–50. Association for Computing Machinery, 2026.

[7] Lorenzo Croissant, Marc Abeille, and Clement Calauzenes. Real-time optimisation for online learning in auctions. In *Proceedings of the 37th International Conference on Machine Learning*, volume 119 of *Proceedings of Machine Learning Research*, pages 2217–2226. PMLR, 2020.

[8] Ashwinkumar Badanidiyuru. Model monotonicity in autobidding auctions: When do better predictions lead to better outcomes? In *Proceedings of the 43rd International Conference on Machine Learning*, volume 306 of *Proceedings of Machine Learning Research*, pages 4802–4819. PMLR, 2026.

[9] Google Ads. Average CPA: Definition. Google Ads Help, n.d. Accessed: 2026-10-11.

[10] Di Wu, Xiujun Chen, Xun Yang, Hao Wang, Qing Tan, Xiaoxun Zhang, Jian Xu, and Kun Gai. Budget constrained bidding by model-free reinforcement learning in display advertising. In *Proceedings of the 27th ACM International Conference on Information and Knowledge Management*, pages 1443–1451. Association for Computing Machinery, 2018.

[11] Han Cai, Kan Ren, Weinan Zhang, Kleanthis Malialis, Jun Wang, Yong Yu, and Defeng Guo. Real-time bidding by reinforcement learning in display advertising. In *Proceedings of the Tenth ACM International Conference on Web Search and Data Mining*, pages 661–670. Association for Computing Machinery, 2017.

[12] Jiayan Guo et al. Generative auto-bidding via conditional diffusion modeling. In *Proceedings of the 30th ACM SIGKDD Conference on Knowledge Discovery and Data Mining*, pages 5038–5049, 2024.

[13] Leng Cai et al. RTBAgent: A LLM-based agent system for real-time bidding. In *Companion Proceedings of the ACM on Web Conference 2025*, pages 104–113, 2025.

[14] Kefan Su, Yusen Huo, Zhilin Zhang, et al. AuctionNet: A novel benchmark for decision-making in large-scale games. In *Advances in Neural Information Processing Systems*, volume 37, pages 94428–94452. Curran Associates, Inc., 2024.

[15] Guohao Li, Hasan Abed Al Kader Hammoud, Hani Itani, et al. CAMEL: Communicative agents for "mind" exploration of large language model society. In *Advances in Neural Information Processing Systems*, volume 36, pages 51991–52008, 2023.

[16] Qingyun Wu, Gagan Bansal, Jieyu Zhang, et al. AutoGen: Enabling next-gen LLM applications via multi-agent conversations. In *First Conference on Language Modeling*, 2024.

[17] Sirui Hong, Mingchen Zhuge, Jonathan Chen, et al. MetaGPT: Meta programming for a multi-agent collaborative framework. In *The Twelfth International Conference on Learning Representations*, pages 23247–23275, 2024.

[18] Chen Qian, Wei Liu, Hongzhang Liu, et al. ChatDev: Communicative agents for software development. In *Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*, pages 15174–15186, Bangkok, Thailand, August 2024. Association for Computational Linguistics.

[19] Wei Tao, Yucheng Zhou, Yanlin Wang, Wenqiang Zhang, Hongyu Zhang, and Yu Cheng. MAGIS: LLM-based multi-agent framework for GitHub issue resolution. In *Advances in Neural Information Processing Systems*, volume 37, pages 51963–51993, 2024.

[20] Boye Niu, Yiliao Song, Kai Lian, Yifan Shen, Yu Yao, Kun Zhang, and Tongliang Liu. Flow: Modularized Agentic Workflow Automation. In *International Conference on Learning Representations*, pages 74949–74977, 2025.

[21] Han Zhou, Xingchen Wan, Ruoxi Sun, Hamid Palangi, Shariq Iqbal, Ivan Vulić, Anna Korhonen, and Sercan Arik. Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies. In *International Conference on Learning Representations*, pages 15844–15872, 2026.

[22] Fulin Lin, Shaowen Chen, Ruishan Fang, Hongwei Wang, and Tao Lin. Stop Wasting Your Tokens: Towards Efficient Runtime Multi-Agent Systems. In *International Conference on Learning Representations*, pages 113497–113528, 2026.

[23] Weize Chen, Yusheng Su, Jingwei Zuo, Cheng Yang, Chenfei Yuan, Chi-Min Chan, Heyang Yu, Yaxi Lu, Yi-Hsin Hung, Chen Qian, Yujia Qin, Xin Cong, Ruobing Xie, Zhiyuan Liu, Maosong Sun, and Jie Zhou. AgentVerse: Facilitating multi-agent collaboration and exploring emergent behaviors. In *International Conference on Learning Representations*, pages 20094–20136, 2024.

[24] Sumeet Ramesh Motwani, Chandler Smith, Rocktim Jyoti Das, et al. MALT: Improving reasoning with multi-agent LLM training. In *Second Conference on Language Modeling*, 2025.

[25] Xiangyuan Xue, Yifan Zhou, Guibin Zhang, Zaibin Zhang, Yijiang Li, Chen Zhang, Zhenfei Yin, Philip Torr, Wanli Ouyang, and Lei Bai. CoMAS: Co-Evolving Multi-Agent Systems via Interaction Rewards. In *International Conference on Learning Representations*, pages 32373–32394, 2026.

[26] Bowen Jin, Hansi Zeng, Zhenrui Yue, Jinsung Yoon, Sercan Ö. Arık, Dong Wang, Hamed Zamani, and Jiawei Han. Search-R1: Training LLMs to reason and leverage search engines with reinforcement learning. In *Second Conference on Language Modeling*, 2025.

[27] Weihua Du, Hailei Gong, Zhan Ling, Kang Liu, Lingfeng Shen, Xuesong Yao, Yufei Xu, Dingyuan Shi, Yiming Yang, and Jiecao Chen. Generalizable End-to-End Tool-Use RL with Synthetic CodeGym. In *International Conference on Learning Representations*, pages 17733–17756, 2026.

[28] Zehan Qi, Xiao Liu, Iat Long Iong, Hanyu Lai, Xueqiao Sun, Jiadai Sun, Xinyue Yang, Yu Yang, Shuntian Yao, Wei Xu, Jie Tang, and Yuxiao Dong. WebRL: Training LLM web agents via self-evolving online curriculum reinforcement learning. In *International Conference on Learning Representations*, pages 79791–79821, 2025.

[29] Jiazhan Feng, Shijue Huang, Xingwei Qu, Ge Zhang, Yujia Qin, Baoquan Zhong, Chengquan Jiang, Jinxin Chi, and Wanjun Zhong. ReTool: Reinforcement Learning for Strategic Tool Use in LLMs. In *International Conference on Learning Representations*, pages 37909–37926, 2026.

[30] Zhuofeng Li, Haoxiang Zhang, Seungju Han, Sheng Liu, Jianwen Xie, Yu Zhang, Yejin Choi, James Y Zou, and Pan Lu. In-the-Flow Agentic System Optimization for Effective Planning and Tool Use. In *International Conference on Learning Representations*, pages 50524–50570, 2026.

[31] Kaiyan Zhang, Kai Tian, Runze Liu, Sihang Zeng, Xuekai Zhu, Guoli Jia, Yuchen Fan, Xingtai Lv, Yuxin Zuo, Che Jiang, Yuru Wang, Jianyu Wang, Ermo Hua, Xinwei Long, Junqi Gao, Youbang Sun, Zhiyuan Ma, Ganqu Cui, Ning Ding, Biqing Qi, and Bowen Zhou. MARTI: A Framework for Multi-Agent LLM Systems Reinforced Training and Inference. In *International Conference on Learning Representations*, pages 138790–138813, 2026.

[32] Long Ouyang, Jeffrey Wu, Xu Jiang, Diogo Almeida, Carroll Wainwright, Pamela Mishkin, Chong Zhang, Sandhini Agarwal, Katarina Slama, Alex Ray, John Schulman, Jacob Hilton, Fraser Kelton, Luke Miller, Maddie Simens, Amanda Askell, Peter Welinder, Paul F. Christiano, Jan Leike, and Ryan Lowe. Training language models to follow instructions with human feedback. In *Advances in Neural Information Processing Systems*, volume 35, pages 27730–27744. Curran Associates, Inc., 2022.

[33] Aohan Zeng, Mingdao Liu, Rui Lu, Bowen Wang, Xiao Liu, Yuxiao Dong, and Jie Tang. AgentTuning: Enabling generalized agent abilities for LLMs. In *Findings of the Association for Computational Linguistics: ACL 2024*, pages 3053–3077. Association for Computational Linguistics, 2024.

[34] Arash Ahmadian, Chris Cremer, Matthias Gallé, Marzieh Fadaee, Julia Kreutzer, Olivier Pietquin, Ahmet Üstün, and Sara Hooker. Back to basics: Revisiting REINFORCE-style optimization for learning from human feedback in LLMs. In *Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*, pages 12248–12267. Association for Computational Linguistics, 2024.

[35] Chujie Zheng et al. Group sequence policy optimization. arXiv preprint, 2025.

[36] Zhenyu Hou et al. Single-rollout asynchronous optimization for agentic reinforcement learning. arXiv preprint, 2026.

[37] John Schulman, Philipp Moritz, Sergey Levine, Michael I. Jordan, and Pieter Abbeel. High-dimensional continuous control using generalized advantage estimation. In *International Conference on Learning Representations*, 2016.

[38] DeepSeek-AI. DeepSeek-V4: Towards highly efficient million-token context intelligence. Technical report, 2026.

[39] Kimi Team. Kimi K3: Open frontier intelligence. arXiv preprint, 2026.

[40] Z.AI. GLM-5.2: Built for long-horizon tasks, June 2026.

[41] Qwen Team. Qwen3.5: Towards native multimodal agents, February 2026.

[42] An Yang, Anfeng Li, Baosong Yang, et al. Qwen3 technical report. arXiv preprint, 2025.

[43] Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, and Weizhu Chen. LoRA: Low-rank adaptation of large language models. In *International Conference on Learning Representations*, 2022.

---

原文链接：https://arxiv.org/abs/2610.19454
