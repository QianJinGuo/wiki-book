# From AGI to ASI

> 📊 Level ⭐⭐⭐⭐ | 11.7KB

## 摘要

DeepMind 团队（Tim Genewein、Shane Legg、Marcus Hutter 等 14 位作者）于 2026 年 6 月发表的研究报告，系统性地探讨了从人类水平 AGI 到人工超级智能（ASI）的转换路径。报告将 Universal AI 作为理论终点，聚焦 AGI 到 ASI 的过渡——即比大型人类组织更聪明、认知能力更强的系统。报告识别了四条潜在路径，讨论了摩擦因素和瓶颈，并指出由于巨大的不确定性，不能排除 AI 进展在未来几年继续加速的可能。

## 核心要点

### 1. ASI 的定义与特征

报告将 ASI 定义为"比大型人类组织更聪明、认知能力更强的系统"。这不是 AGI 的简单递进，而是质的飞跃——ASI 需要具备超越人类集体智慧的能力，包括但不限于：跨领域知识整合、大规模协调、自主发现新范式等。理论终点 Universal AI（AIXI 框架下的最优智能体）提供了形式化基础。

### 2. 四条 AGI→ASI 路径

报告识别了四条潜在路径：

- **Scaling AGI**：通过扩大计算规模、数据规模和模型规模来提升 AGI 能力。这是当前最直观的路径，但面临物理和经济约束。
- **AI Paradigm Shifts**：通过根本性的架构创新（类似 Transformer 对 RNN 的替代）实现能力跃迁。历史上每次范式转换都带来了数量级的能力提升。
- **Recursive Improvement**：AI 系统改进自身架构、训练数据或推理流程，形成自我强化循环。这是最危险也最有潜力的路径。
- **Multi-Agent Collectives**：大量 AI Agent 大规模协作，涌现出超越单个 Agent 的集体智能。

### 3. 摩擦因素与瓶颈

报告详细讨论了可能延缓或阻止 ASI 出现的摩擦因素：
- **计算瓶颈**：物理硬件限制、能源成本、芯片供应链
- **数据瓶颈**：高质量训练数据的稀缺、数据质量退化
- **算法瓶颈**：当前范式可能存在根本性限制
- **社会摩擦**：监管、公众态度、国际竞争
- **Alignment 约束**：安全要求可能限制能力发展的速度

### 4. 关键洞察：渐进式变革 vs 阶跃式变革

报告提出一个重要观点：AGI 引入社会可能不会带来单一的"变革时刻"，而是**一系列由 AI 驱动的跨领域科技进步所引发的渐进式社会变革**。这一洞察挑战了"AGI 时刻"的流行叙事，暗示社会适应过程可能比预期更渐进但更广泛。

### 5. 开放研究问题

报告列出了 ASI 路径上的关键开放问题：
- Self-modifying architectures 的安全性
- Constitutional AI 的规模化可行性
- 跨 Agent 协作的 emergent behavior 可预测性
- Alignment window（AGI 到 ASI 过渡期的监管窗口）设计
- 能力评估的新 benchmark 需求

## 深度分析

### 核心论证结构：一条被形式化锚定的连续谱

先拆解报告的论证骨架：它不直接预测 ASI 何时到来，而是先锚定机器智能连续谱（continuum of machine intelligence）的两端，再讨论中间的过渡机制。一端是 Universal AI——报告称其"在理论上已被充分理解"，为整场讨论提供形式化根基；另一端是 ASI，报告刻意用"比大型人类组织更聪明、认知能力更强"来定义，而非"比单个人类更聪明"。这个定义暗含一个判断：组织认知能力来自分工、协调与知识积累，而非单个人的智力，ASI 门槛本质是集体规模的比较基准。这也解释了为什么四条路径中有一条是 multi-agent collectives——若参照系是组织，超越组织的智能未必需要单个系统先达到超人水平。

### 四条路径的机制差异与不对称的证据负担

四条路径并非并列选项，其作用机制和时间结构差异很大：

- **Scaling AGI**：唯一有大量近期实证支撑的路径，争议在外推有效性——compute、数据与参数的历史增益能否延伸到"组织级智能"水位（对照 Model Size Scaling 2023-2031）。
- **Paradigm shifts**：时间结构上离散且不可预测，Transformer 替代 RNN 无法从当时的 scaling 曲线外推得到。这使它成为"进展可能持续加速"的主要论据——若 AGI 后仍可能发生范式转换，加速就是概率事件而非孤例。
- **Recursive improvement**：唯一具有内生加速机制的路径——改进的产物（更强的 AI）本身就是下一轮改进的工具，这正是经典智能爆炸论证的全部权重所在。近期的实证与工程工作正在把这一概念落地（如 [AI4AI 综述的 Composition Gap 与证据阶梯](https://github.com/QianJinGuo/wiki-public/blob/main/entities/ai4ai-survey-composition-gap-recursive-self-improvement-2026.md)、[Agent 自我改进的六条路](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-self-improvement-six-mechanisms.md)）；本报告的贡献是概念性的：把 recursive improvement 从科幻叙事降格为需要摩擦分析的工程路径。
- **Multi-agent collectives**：不依赖单点突破，而依赖协调协议、分工与涌现行为；代价是新的摩擦源——大规模 agent 系统的通信开销、目标一致性与集体行为可预测性。

报告的谨慎之处在于：不裁决哪条路径会胜出，只指出四条路径可能同时推进，而各路径上摩擦的相对大小是待测量的经验问题。

### 摩擦分析的真正含义：从"会不会"到"多快"

报告最有方法论价值的动作，是把"ASI 是否可能"这个近乎不可判定的问题，替换为"沿这些路径的摩擦是可忽略还是实质性的"（negligible or substantial），并展开为一组具体的开放研究问题。这是从哲学论证转向研究纲领：不再争论智能爆炸的逻辑必然性，而是逐项测量阻力。哪些摩擦先收紧（compute、数据质量、算法限制、社会接受度、alignment 约束的相对权重），决定了过渡的形状：若实质性摩擦主导，过渡漫长且相对可控；若摩擦可忽略，持续加速就成为默认情形。摩擦清单就是这份报告留给未来几年的观测清单。

### 起飞动力学：从"单一变革时刻"到"变革序列"

报告最明确的预测性主张是：由于预测 ASI 进展的不确定性巨大，不能排除 AI 进展在未来数年继续加速；这意味着"引入人类级 AGI 造成单一变革性 step change"的图景可能不准确，更贴切的可能是"由 AI 赋能的跨领域进步与突破所引发的一系列变革性社会变化"。其实质是反对把社会冲击压缩到单一时间点：变革的载体不是 AGI 系统本身，而是 AGI 加速产出的科学与技术成果，它们各自以不同速率渗入社会。对治理而言，单一时刻图景对应"一次准备、一次应对"，序列图景则要求持续运转的多轮适应机制。

### 与主流能力增长叙事的对照

（本小节为编者对照分析，非报告原文。）与 Bostrom 式哲学路径——从"超级智能原则上可能"出发推演风险——相比，本报告的推进方式是工程化的：路径被枚举、摩擦被分类、开放问题被逐条列出。与纯 scaling-law 实证传统相比，它明确承认 paradigm shifts 这类无法从历史曲线外推的成分，在"外推派"与"相变派"之间采取折中立场。与产业界的激进时间表（如 [智谱 ASI 路线图](https://github.com/QianJinGuo/wiki-public/blob/main/entities/tangjie-zhipu-asi-internal-letter-2026.md)）相比，它把"何时"显式悬置为不可约减的不确定性。这种"折中但可操作"的立场，加上 DeepMind 同期专项资助 multi-agent AI safety 研究（[1000 万美元资助计划](https://github.com/QianJinGuo/wiki-public/blob/main/entities/investing-in-multi-agent-ai-safety-research-deepmind-2026-06.md)）的背景，可解读为：前沿实验室正把"AGI 之后会怎样"从思想实验转写为正式研究议程。

### 什么样的证据会支持或反驳这份报告

- **支持性证据**：AGI 后出现无法用 compute 扩张解释的能力跃迁（范式转换证据）；自动化研究工具的成果被人类科学家采纳比例持续上升（recursive improvement 证据）；多 agent 系统在基准任务上系统性超越任何单 agent（collective 证据）。
- **反驳性证据**：能力增长长期停滞在"单点工具"水平、始终未整合为组织级智能；摩擦（数据枯竭、能耗、监管、alignment 约束）被证明实质性且不可绕过；"一系列变革"迟迟不出现在科学产出与经济指标中。
- **框架自身的弱点（分析，属推测）**：报告以 Universal AI 作理论锚点，但 AIXI 类构造不可计算，它与工程路径之间的桥接是直觉性的而非推导性的；若"组织级智能"始终无法操作化为可测量的 benchmark，"比大型人类组织更聪明"这一定义就有退化为修辞性表述的风险。

### 治理含义：为"没有时间表的紧迫性"做准备

报告把应对定性为"全球范围的、大规模跨学科事业"，但刻意不给出时间表——这本身就是一个立场：不确定性大到"何时"无法计划，只有"何种能力"可以提前建设。从序列变革图景推出的治理需求是迭代式的：探测进展加速的监测指标（科学产出速率、AI 在科研流程中的渗透率）、可重复部署的适应政策工具，以及抓住摩擦窗口期加大对齐与安全研究的投入。"不能排除进展持续加速"的措辞，在政策语言里等价于：快速加速这一最坏情形即便概率不可估计，也应在规划中被赋予非零权重。
## 实践启示

1. **Alignment 研究的时间窗口可能比预期更短**：不能假设 AGI 到 ASI 的过渡是缓慢的
2. **Recursive self-improvement 需要新的安全框架**：传统的"关闭电源"式安全措施在 self-improving 系统面前可能失效
3. **多路径并行准备**：四条路径可能同时推进，需要跨领域的协调应对
4. **渐进式变革的政策含义**：社会需要为一系列持续的 AI 驱动变革做准备，而非等待单一"AGI 时刻"
5. **跨学科协作的必要性**：报告强调需要"massively interdisciplinary endeavour of global scope"来应对 ASI 挑战

## 相关实体

- [mira + mpa：深度原理 ai scientist 递归自训练打造材料基座模型，40 项实验全面 sota](https://github.com/QianJinGuo/wiki-public/blob/main/entities/mira-mpa-deep-principle-ai4s-40-sota.md)
- [some ideas for what comes next, may 2026 (interconnects)](https://github.com/QianJinGuo/wiki-public/blob/main/entities/some-ideas-for-what-comes-next-may-2026.md)
- [agi 之路，可能从一开始就走错了（腾讯研究院·王鹏）](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agi-之路-可能从一开始就走错了.md)

→ [原文存档](https://arxiv.org/abs/2606.12683)

---
