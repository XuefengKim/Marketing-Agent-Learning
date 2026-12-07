# Meta Andromeda：用新一代个性化广告召回引擎为 Advantage+ 自动化提速

来源：Engineering at Meta · 2024-12-02
原标题：Meta Andromeda: Supercharging Advantage+ automation with the next-gen personalized ads retrieval engine

- Andromeda 是 Meta 自有的机器学习（ML）系统设计，用于广告推荐中的召回，专注于为广告主和用户带来阶跃式的价值提升。
- 该系统通过 ML 模型架构、特征表示、学习算法、索引和推理范式上的创新，借助 NVIDIA Grace Hopper 超级芯片和 Meta 训练与推理加速器（MTIA）硬件，推动了召回领域前沿 AI 的边界。
- 我们将分享 Andromeda 如何通过利用最先进的深度神经网络的力量，为召回建立高效的扩展定律，并受益于 ML、系统与硬件（NVIDIA 和 MTIA 芯片）的协同设计，从而提升性能和投资回报。

AI 在 Meta 的广告系统中发挥着重要作用，它利用机器学习（ML）的力量来预测一个人会对哪些广告最感兴趣。这既帮助人们了解自己感兴趣的企业或产品，也帮助广告主实现目标，如提升品牌知名度、获取新客户和推动销售。

召回是我们多阶段广告推荐系统的第一步。这个阶段的任务是从数千万个广告候选中筛选出几千个相关的广告候选。在接下来的阶段，更大、更复杂的排序模型会预测对用户和广告主的价值，以确定最终展示给用户的广告集合。

## 生成式 AI 驱动的广告主自动化新时代中的挑战与机遇

召回阶段之所以具有挑战性，主要是因为两个维度的可扩展性约束：广告候选的数量和严格的延迟约束。

**广告候选的数量：**召回处理比后续阶段多三个数量级的广告。预测性定向（predictive targeting）等功能能显著改善广告主的效果，但计算成本很高。Meta Advantage+ 套件持续向好的势头，通过受众创建自动化、最优预算分配、跨 Meta 各版面的动态投放和创意生成，进一步增加了符合条件的广告数量。最后，随着基于生成式 AI 的强大新工具被用于创建和优化广告创意内容，Meta 推荐系统中的广告创意数量预计将显著增长。

**严格的延迟约束：**快速选择广告对于及时投放相关广告至关重要，任何延迟都可能因为无法提供最新内容而破坏观众的体验。随着广告变得越来越动态，投放和每个人兴趣的频繁更新要求模型复杂度在近实时层面不断提升。

在如此短的时间内处理如此庞大的广告量是容量密集型工作，需要大量的优化和创新，才能在保持基础设施投资高投资回报率（ROI）的同时，扩大模型复杂度以实现更好的个性化。

## 通过行业领先的 ML 创新释放广告主价值

Meta Andromeda 是一个个性化广告召回引擎，它利用 NVIDIA Grace Hopper 超级芯片，在广告召回阶段实现前沿的 ML 创新，以提升效率和广告主表现。关键的 AI 进展包括：

### 为 NVIDIA Grace Hopper 超级芯片量身定制的深度神经网络，带来卓越性能

Andromeda 通过向观众投放更个性化的广告、最大化广告主的广告支出回报，来提升 Meta 广告系统的性能。Meta 的广告团队在 NVIDIA Grace Hopper 超级芯片上创建了一个计算复杂度更高、大规模并行的深度神经网络，以更好地学习人与广告数据之间的高阶交互。它在 Instagram 和 Facebook 应用上的部署使召回系统的召回率（recall）提升了 6%，在选定人群中广告质量提升了 8%。

### 分层索引，支撑 Advantage+ 创意带来的广告创意指数级增长

Advantage+ 自动化了预算分配、受众定向和出价调整——简化了广告系列管理，并通过为不同受众提供更多系统内广告来提升表现。

例如，此前未使用 Advantage+ 创意的广告主在开启其 AI 驱动的定向功能后，广告支出回报率（ROAS）提升了 22%。我们估计，使用图片生成的企业转化量提升了 7%。即使在早期阶段，已有超过一百万广告主使用我们的生成式 AI（GenAI）工具，在一个月内创建了超过 1500 万条广告。Andromeda 旨在通过利用召回阶段符合条件的广告数量的指数级增长来最大化广告表现。它引入了一种高效的分层索引，以扩展到大量的广告创意，赋能广告主采用 GenAI 技术。

### AI 开发效率

Andromeda 通过最小化组件和基于规则的逻辑来降低系统复杂度，从而实现端到端的性能优化。这个精简的系统提高了未来 AI 创新在召回领域的采用速度。

## Meta 新的个性化广告召回范式

在 Andromeda 之前，Meta 的召回系统只能应用有限的个性化，依赖于一个由孤立的模型阶段和大量基于规则的启发式方法组成的过程来管理庞大的广告量。这种方法阻碍了端到端优化和高效的全局资源分配以最大化性能。处理每次请求如此庞大的广告量既复杂，又耗费内存带宽，而且难以扩展，导致传统召回模型的硬件级并行度很低。这常常导致次优的性能和 AI 创新的缓慢采用。

Andromeda 代表了召回领域的一次重大技术飞跃——通过关键的 ML 和系统创新解决了上述挑战。

### 用于召回的最先进的深度神经网络

Andromeda 通过设计一个具有次线性推理成本的高度定制化深度神经网络，能够高效地扩展召回模型，使模型容量实现有意义的增长（10000 倍），从而增强个性化。人们的兴趣与广告提供的产品和服务之间的复杂潜在关系，通过先进的交互特征和新算法被捕捉，进一步提升了推荐的相关性和准确性。

该设计针对 AI 硬件进行了优化，最小化了内存带宽瓶颈，并实现了高度并行、计算密集的召回模型的高性能。GPU 预处理用于特征提取，所有预计算的广告 embedding 和特征都存储在 Grace Hopper 超级芯片的本地内存中。这种方法解决了传统的扩展约束——有限的 CPU 到 GPU 互连带宽、沉重的内存 IO 开销和低 GPU 利用率——并能够高效处理更大规模的多样化特征输入。

### 分层索引，实现高效且可扩展的召回

Andromeda 将广告组织到一个多层分层索引中，通过只关注最相关的节点来减少推理步骤。分层索引与召回模型联合训练，使索引表示与神经网络对齐；与常用的双塔神经网络或近似最近邻搜索相比，这同时提升了精度和召回率。

分层结构化神经网络提供了次线性的推理成本，使召回模型能够扩展到高得多的容量，从而在实现更高性能的同时，高效处理更大数量的广告并保持高召回准确率。

### 模型弹性

Andromeda 通过实现敏捷高效的资源分配来提升整体系统 ROI。分段感知（segment-aware）设计利用更高复杂度的模型来服务高价值广告分段，以最大化 ROI。它根据可用资源实时自动调整模型复杂度和推理步骤，从而实现更可扩展的召回系统。与分层结构化神经网络相结合，模型弹性进一步将模型推理效率提升了 10 倍。

### 经过优化的召回模型

Andromeda 通过模型架构、特征、学习算法和推理范式上的创新，显著提升了召回模型的指令级和线程级并行度。该模型采用低延迟、高吞吐、内存 IO 感知的 GPU 算子构建，利用深度核融合（deep kernel fusion）和先进的软件流水线技术。这最小化了核调度开销，避免了重复的 HBM-SRAM 内存 IO 瓶颈，并减少了对低算术强度模块的依赖。

与依赖专家设计特征的传统召回模型不同，Andromeda 利用 NVIDIA Hopper GPU 的大规模并行计算能力，动态地实时重建潜在的用户-广告交互信号，与此前基于 CPU 的组件相比，特征提取延迟和吞吐量都实现了 100 倍以上的提升。此外，该芯片的高带宽 CPU-GPU 互连为广告召回推理提供了强大动力，使其能够处理每次请求海量的广告，从而更快、更高效地投放相关且个性化的广告。这项工作使端到端模型推理的每秒查询数（QPS）提升了 3 倍以上。

## 推进广告召回领域的最先进水平

Andromeda 通过在召回阶段整合能够优化和提升个性化能力的 AI，显著增强了 Meta 的广告系统，并提升了广告支出回报。利用与 NVIDIA Grace Hopper 超级芯片协同设计的深度神经网络的分层索引解决方案，有助于应对创意指数级增长带来的可扩展性挑战，同时在严格的延迟和容量 ROI 预算下提供最佳体验。Andromeda 借助 Advantage+ 自动化和 GenAI 的快速行业采用，为我们的广告主、使用我们产品套件的人们以及 Meta 创造价值。

展望未来，Andromeda 的模型架构预计将过渡到支持自回归损失函数（autoregressive loss function），从而带来更高效、更快速的推理解决方案，提供更多样化的广告候选集合。广告多样性的增加可以改善人们的广告体验，并推动更好的广告主效果。

将 Andromeda 与 MTIA 以及未来几代商用 GPU 集成，将继续推动召回扩展的边界——进一步提升广告主表现，并实现我们估计的模型复杂度再增长 1000 倍。

### 致谢

*我们要感谢 Habiya Beg、Zain Brohi、Wenlin Chen、Yan Dong、Chunli Fu、Uday Garikipati、Golnaz Ghasemiesfeh、Xingfeng He、Akshay Hegde、Liquan Huang、Liuhan Huang、Kamran Izadi、Santosh Janardhan、Karthik Jayaraman、Changkyu Kim、Santanu Kolay、Ilia Lewis、Wenqian Li、Xiaotian Li、Rocky Liu、Paolo Massimi、Kexin Nie、Sandeep Pandey、Uladzimir Pashkevich、Alexander Petrov、Varna Puvvada、Hang Qu、Melanie Roe、Vibha Sinha、Yan Shi、Matt Steiner、Alisha Swinteck、Bangsheng Tang、Jim Tao、Sunay Vaishnav、Arunprasad Venkatraman、Vidhoon Viswanathan、Sasha Vorontsov、Minghui Wanghan、Fangzhou Xu、Nathan Yan、Tak Yan、Yang Yang、Qing Zhang、Fangyu Zou，以及所有为 Meta Andromeda 的成功做出贡献的人。*

---

原文链接：https://engineering.fb.com/2024/12/02/production-engineering/meta-andromeda-advantage-automation-next-gen-personalized-ads-retrieval-engine/
