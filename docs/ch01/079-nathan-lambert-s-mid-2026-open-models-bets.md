# Nathan Lambert's Mid-2026 Open Models Bets

> 📊 Level ⭐⭐⭐ | 17.3KB

> **Core insight**: 闭源模型的"能力差距"在 2025 下半年至今**没有按训练算力差距比例扩大** — 开放权重阵营在标准 benchmark 上保持紧密追赶。但 RL 主导训练 + 真实使用反馈 + 经济持续能力将决定下一阶段分化。

## Nathan Lambert 的 13 个可证伪预测（2026 春季）

Interconnects 主编 Nathan Lambert 2026 年春季综合 10+ 篇前文，列出对开放权重生态的 13 个明确预测。这些都是**有明确时间窗口的可证伪命题**，不是"中国会赶超"或"开源必胜"的简化叙事。

### 能力差距与生态动态

1. **闭源顶级模型在 2025 H2 至今**没有**按训练算力差距比例扩大对开放模型的领先优势**。这是一个反直觉的发现：考虑到算力差距应该是 5-10x，能力差距却维持在较小范围。

2. **开放模型实验室在标准 benchmark 上技术能力极强**。这反映"人才 + 足够算力"的平衡 — 不是算力主导。

3. **中国开放权重实验室在 benchmark 关注度上略高于美国闭源同侪**，部分原因：
   - Distillation 工具（见 Nathan 自己的实证分析：[How much does distillation really matter](https://www.interconnects.ai/p/how-much-does-distillation-really)）
   - 资金叙事需要（"赶上 frontier"是融资和 adoption 关键）
   - 监管对 distillation 的限制（如果出现）**不会决定能力平衡** — 只是参数之一

4. **闭源模型在"难以量化"的质量上领先** — robustness、handling novel challenges、knowledge worker 直接助手场景。这才是 Claude Code / Cursor 等 agent 时代闭源拉开差距的地方。

### 经济持续能力（2026 关键变量）

5. **开放 vs 闭源 benchmark 竞赛本质是"经济持续力"游戏** + fast-following，**直到市场结构收缩**。预期 **Chinese 开放权重实验室在 2026 下半年率先面临资金困难** — 困难会通过 3-9 个月后的能力轨迹变化显现出来。

6. **RL 主导训练时代把"真实场景分布"作为能力提升的关键因素**。Claude Code / Codex 等 agent 工具直接处理用户真实工作是关键差异点。闭源可通过**在线 RL 直接利用用户反馈**（参考 [Cursor Real-time RL for Composer](https://cursor.com/blog/real-time-rl-for-composer)）。

7. **开放模型在"重复性自动化任务"中 API 市场份额将持续增长** — 新的 AI-native 应用、商业后台自动化等。成功将驱动**领域特定、高效开放模型**投资（[The next phase of open models](https://www.interconnects.ai/p/the-next-phase-of-open-models)）。

### 监管、安全与生态反向力

8. **禁止某些类型开放模型的呼声会持续但实际上不可能执行**。训练强 AI 模型（次 frontier 级）成本相对大规模部署很小 — 如果美国禁止超过某 compute 阈值的开放模型，其他主权实体会训练并发布，且会以**更少监管**进入美国市场。

9. **开放模型影响力的"二阶导"已转向，美国将缓慢在 2027 年初重获开放模型采用指标上的优势**（中国 velocity 减速然后反转需要时间）。标志事件：
   - Google Gemma 4（"wild success"）
   - Nvidia Nemotron
   - Arcee AI（[all-in on open models](https://www.interconnects.ai/p/arcee-ai-goes-all-in-on-open-models)）

10. **随着更强闭源模型发布，会有更多"安全冲击"声称开放权重版本永远不应存在** — 类似 Claude Mythos 反应。这会激起对开放模型的**繁琐监管**。

11. **长期看主权实体 + 现有权力结构意识到"即将到来的超强大 AI 工具不能落入一两家公司手中"**，会**增加对开放模型的长期兴趣**。开放模型被视作**不同的治理范式**。

12. **新的开放模型资金结构会出现** — 当利益相关者意识到**对单一盈利公司智能访问的依赖是不可靠的**。

13. **本地 agents、OpenClaw 等个人 agent 代表一个对开放模型使用的大型、目前被忽视的市场**。这是某种"暗物质" — 有广泛、巨大的潜力影响开放对闭源平衡。

## 关键论点：经济 > 能力

Nathan 的核心论点：

> "The reality is complex. Only real AI revenue begets more investment, eventually that'll be linked to the ability to keep improving models at a rapid rate. Economic realities have not yet impacted scaling open models, as a general category."

**长期轨迹是经济问题，不是能力问题**。简单的"中国必超美国"叙事（NYT 等媒体常用）有更多分发，但现实更复杂。**真实 AI 收入 → 更多投资 → 模型快速改进能力**，这条链是决定性因素。

## 三个独到洞察

1. **"RL 训练时代 = 真实使用分布 = 闭源主导"**（预测 6）— 这是把"agent 工作流"和"开放 vs 闭源"动态直接挂钩的关键洞见，**比简单的"benchmark 比较"更前瞻**。

2. **"Chinese labs 资金压力 3-9 个月延迟可见"**（预测 5）— 具体的时间窗口把经济学转化为可观察的能力指标，是 Nathan 的方法论特点。

3. **"本地 agent 是开放模型的暗物质市场"**（预测 13）— 把 OpenClaw / personal agents 视为开放模型的关键增长点（而闭源主导 SaaS agent）。这呼应我们 openclaw-multi-7 (ECS Fargate variant) 的观察。

## 关联与延伸

- **同主题 deep entity**：
  - [How Far Behind Are Open Models 2026](https://github.com/QianJinGuo/wiki-public/blob/main/entities/how-far-behind-are-open-models-2026.md) — 能力差距量化
  - [Chinese Ai Lab Insights Nathan](https://github.com/QianJinGuo/wiki-public/blob/main/entities/chinese-ai-lab-insights-nathan.md) — Chinese labs 深度分析
  - [How Harnesses And Post Training Close The Open Weight Bug Finding Gap 20260606](https://github.com/QianJinGuo/wiki-public/blob/main/entities/how-harnesses-and-post-training-close-the-open-weight-bug-finding-gap-20260606.md) — 训练后差距分析
- **方法论文**：
  - Nathan 的 [open-models-in-perpetual-catch-up](https://www.interconnects.ai/p/open-models-in-perpetual-catch-up) — 能力差距基础
  - [How much does distillation really matter](https://www.interconnects.ai/p/how-much-does-distillation-really) — distillation 实证
- **Agent 时代背景**：[Opus 4 7 Launch Claude Code Best Practices Wechat](https://github.com/QianJinGuo/wiki-public/blob/main/entities/opus-4-7-launch-claude-code-best-practices-wechat.md) — Claude Code 是闭源主导 RL 时代的样本

## 上线状态与发布信息

- **作者**：Nathan Lambert（Interconnects AI 主编，AI2 / Allen Institute 前研究科学家）
- **发布日期**：2026-04-15
- **原文链接**：[interconnects.ai/p/my-bets-on-open-models-mid-2026](https://www.interconnects.ai/p/my-bets-on-open-models-mid-2026)
- **引用方式**：13 个预测都有明确时间窗口（"later this year", "early 2027"），是**可证伪命题**而非纯观点

## 深度分析

### 1. 13 个预测的可证伪性分级：哪些能被什么时候证伪

13 条可证伪强度不均等，可分四档（"later this year"、"early 2027" 等时间窗口是分级依据）：

**强可证伪、时间明确**：预测 5（Chinese 开放权重实验室率先遭遇资金困难）给出双重时间线——资金压力 "as soon as later this year"（2026 下半年），再经 3-9 个月延迟反映为能力轨迹分化，2027 年年中即可裁决。预测 9（美国 2027 年初重获 adoption 指标优势）是硬时间点，Gemma 4、Nemotron、Arcee AI 是前导信号。预测 1（闭源模型自 2025 下半年至今未按算力差距扩大能力边际）是过去时态陈述，今天就能用 benchmark 数据核验。

**事件型可证伪**：预测 8（禁令实际无法执行）的证伪条件：某辖区有效禁止超阈值开放模型且无境外替代发布；预测 10（更强闭源模型引发安全冲击）可按事件计数——Claude Mythos 式反应是否随更强模型发布增多。

**持续观察型**：预测 2（成熟 benchmark 持续紧跟）、6（闭源在真实 agent 分布上拉开）、7（开放模型在重复性自动化任务的 API 份额上升）没有单一截止日，靠连续追踪累积证据。

**弱可证伪**：预测 11、12 周期太长、判据太软；预测 13（本地 agent"暗物质"市场）最弱——Lambert 自己承认这是 "to date, mostly ignored" 的市场，连度量口径都不存在，几乎无法证伪。

### 2. 经济 > 能力：论题的真实结构

Lambert 的结构性事实：需求与供给脱钩。需求端有大量个人、组织、主权实体需要开放模型；供给端完全由经济学决定——"哪些商业策略支撑开放发布"在 mid-2026 仍悬而未决。这解释了他为何拒绝"中国必将赶超"式简单叙事：能力追赶只是表象，底层是"真实 AI 收入 → 更多投资 → 持续快速改进模型的能力"这条经济链。经济现实尚未真正冲击开放模型的扩展——2026 春季的追赶是在"账单未到期"状态下取得的。

推论：open vs closed 的 benchmark 竞赛本质是"经济持续力 + fast-following"的游戏，直到市场结构收缩——谁先缺钱，谁的能力轨迹先变形。他把第一个压力点放在 Chinese 开放权重实验室身上，并给出资金困难 → 能力轨迹的 3-9 个月传导延迟，这是把经济学转化为可观察指标的桥。注意一层内部张力：Chinese 实验室对 benchmark 的额外关注（预测 3）本身就是融资叙事的产物，所以追赶强度反而是资金压力的领先指标；distillation 不是万灵药，对其监管变化也不会决定能力平衡。

### 3. mid-2026 的开源-闭源动态：benchmark 平面之下的双层分化

Raw 最关键的经验观察是反直觉的：尽管训练与研究算力差距明显，顶级闭源模型在 2025 下半年至今并未拉开能力边际；开放实验室在成熟 benchmark 上技术极强，反映"人才充足 + 算力足够"的平衡而非算力碾压。但 Lambert 同时给出另一半：闭源模型在难以量化的品质上更 robust、对全新挑战更通用——这些品质恰恰是现有 benchmark 捕捉不到的，只在"用户每天抛出新问题"的知识工作者助手场景才显形。

因此 mid-2026 的真实图景是双层分化：benchmark 平面上双方贴身，benchmark 之下闭源正用 RL 时代的新杠杆构筑隔离带。RL 主导训练后，"分布是否贴近真实使用场景"成为能力持续提升的关键——Claude Code、Codex 这类处理用户真实工作的 agent 是闭源侧的分布优势，且可通过在线 RL 从用户反馈学习（例：Cursor）。开放阵营的地盘在另一端：重复性自动化、AI-native 应用、业务后台自动化，其成功会反过来驱动领域特定、高效开放模型的投资。两个阵营各自强化自己的分布。

监管与安全侧是第三层：禁令无法落地，因为训练次 frontier 强模型相对大规模部署成本很小，单边禁止只会让其他主权实体训练并以更少监管进入美国市场；更强闭源模型会周期性触发"开放权重版本永远不应存在"的安全冲击，而主权实体对"超强大 AI 不能落入一两家公司之手"的担忧又长期利好开放模型。压制与刚需两股反向的力同时作用，这是他把全文关键词刻意定为 "complex" 的主因。

### 4. 什么会证明 Lambert 错了

- **预测 1/2 被证伪** = 2026 年间闭源在标准 benchmark 重新且持续拉开差距：能力分化重新由算力主导，"经济决定论"失去前提。
- **预测 4 被证伪** = 开放模型在知识工作者助手场景达到闭源同级 robustness：闭源"难以量化优势"护城河消失，分化图景瓦解。
- **预测 5 被证伪** = 2026 年底 Chinese 实验室未现资金困难，或 2027 年中能力轨迹未见分化：动摇"经济 > 能力"整条论题链。
- **预测 8 被证伪** = 某辖区有效禁止开放模型且无境外替代供给：监管执行力远超其判断。
- **预测 9 被证伪** = 2027 年初美国 adoption 指标未回升、中国 velocity 未减速："二阶导已转向"判断错误。
- **预测 6 被证伪** = 开放实验室通过共享轨迹数据或社区侧在线 RL 补齐真实使用分布差距（后训练证据可对照 [How Harnesses And Post Training Close The Open Weight Bug Finding Gap 20260606](https://github.com/QianJinGuo/wiki-public/blob/main/entities/how-harnesses-and-post-training-close-the-open-weight-bug-finding-gap-20260606.md)）。

反向确认信号：2026 下半年头部 Chinese 实验室出现明确融资收缩，3-9 个月后 benchmark 节奏放缓——同时坐实预测 5 与经济传导链。

### 5. 相关 entity 交叉验证

- [Nathan Lambert Claude Mythos Open Weights](https://github.com/QianJinGuo/wiki-public/blob/main/entities/nathan-lambert-claude-mythos-open-weights.md)：预测 10 的前史，安全冲击模式的现成样本。
- [How Far Behind Are Open Models 2026](https://github.com/QianJinGuo/wiki-public/blob/main/entities/how-far-behind-are-open-models-2026.md)：预测 1 的量化底座，能力差距怎么测。
- [Anthropic Vs Dow Open Models Power Equilibrium 2026](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-vs-dow-open-models-power-equilibrium-2026.md)：预测 11 的展开，主权实体与公司权力均衡。
- [Interconnects The Inevitable Need For An Open Model Consortium](https://github.com/QianJinGuo/wiki-public/blob/main/entities/interconnects-the-inevitable-need-for-an-open-model-consortium.md)：预测 12 的展开，新资金结构。
- [Chinese Ai Lab Insights Nathan](https://github.com/QianJinGuo/wiki-public/blob/main/entities/chinese-ai-lab-insights-nathan.md)、Notes Inside China Ai Labs Lambert：预测 3/5 的中国实验室侧观察。
- [Gemma 4 And What Makes An Open Model Succeed](https://github.com/QianJinGuo/wiki-public/blob/main/entities/gemma-4-and-what-makes-an-open-model-succeed.md)：预测 9 的前导信号之一。

## 实践启示

### 1. 跟踪 Lambert 的预测验证时间线
标记 "early 2027" 为验证节点，回顾他的预测是否被证实。这为开源模型策略的调整提供了自然的检查点。

### 2. 开源模型选型：关注窄域能力而非通用 benchmark
如果 Lambert 的预测正确，开源模型在窄域（代码、特定任务）可能更快追上闭源。选型时优先评估窄域能力而非通用 benchmark。

### 3. 研究：建立开源-闭源差距的追踪仪表板
用标准化的 benchmark 定期对比开源/闭源模型在通用和窄域能力上的差距，为策略决策提供数据支撑。

### 4. 投资者：关注训练效率而非参数规模
如果推理成本是瓶颈，投资训练效率（更少参数达到同等能力）比投资更大参数规模更有价值。

### 5. 政策制定者：用可证伪预测替代直觉
邀请领域专家提供可证伪的预测（明确时间线+指标），而非泛化的安全/乐观声明。Lambert 的模式值得复制。

## 关键引用

> "It's surprising that the top closed models did not show a growing capability margin over open models, based on compute differences for training and research, especially in the second half of 2025 and through today."

> "The RL dominated training era has increased the relevance of distribution to real-world use-cases as a key factor in continued capabilities improvements."

> "I expect Chinese open-weight labs to face funding difficulties first, as soon as later this year. Funding difficulties will be seen in different capability trajectories 3-9 months later."

> "Local agents, OpenClaw, and other personal agents represent a large, to date, mostly ignored market for open model usage. It is a sort of dark matter, with pervasive, massive potential for influence on the balance of open-to-closed models."

→ [原文存档](https://www.interconnects.ai/p/my-bets-on-open-models-mid-2026)

---
