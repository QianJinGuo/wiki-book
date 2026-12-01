# Skill Factory：三天手搓面向Harness设计的技能工厂

> 📊 Level ⭐⭐⭐ | 8.8KB

## 背景：三种 Skill 创建方式对比
| 模式 | 核心逻辑 | 生产效率 | 代码质量 | 测试验证 | 多方案探索 | 核心缺陷 |
|------|---------|---------|---------|---------|-----------|---------|
| **模式一：人工编写** | 人脑驱动，完全依赖个人经验 | 低（天/周） | 波动大 | 无自动化闭环 | 单线程 | 效率瓶颈 & 质量黑盒 |
| **模式二：OpenClaw/Claude Code** | 对话驱动，依赖 Prompt 技巧 | 高 | 随机性强 | 无自动化闭环 | 串行迭代 | 不可控 & 缺乏工程验证 |

## 相关实体
- [Claude Code Prompt Context Harness](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-prompt-context-harness.md)
- [From Prompt To Harness Claude Official](https://github.com/QianJinGuo/wiki-public/blob/main/entities/from-prompt-to-harness-claude-official.md)
- [Claude Code Harness Deep Dive Founder Park](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-harness-deep-dive-founder-park.md)
- [Anthropic Managed Agents Scaling](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-managed-agents-scaling.md)
- [Hermes Agent Deep Dive Alibaba](https://github.com/QianJinGuo/wiki-public/blob/main/entities/hermes-agent-deep-dive-alibaba.md)

→ [原文存档](https://mp.weixin.qq.com/s/tm7M3N8f45K87YUTwERkhg)

## 深度分析

### 设计闭环：五步流水线如何把"要不要造技能"变成可验证的决策

Skill Factory 的设计闭环由技能定义、基线诊断、多路并发生成、回归迭代与质量检查五步构成，其最容易被忽视、却最具方法论价值的是第二步"基线诊断"。 绝大多数技能生产工具默认"用户要什么就造什么"，而 Skill Factory 先做两件事：裸模型评估（直接让模型执行目标任务，建立无技能基线）与 Skill 匹配分析（召回相似 skill 并执行测试问题，评估存量是否已满足需求）。只有当失败点和不确定行为被明确界定后，才确认"这是 Skill 需要解决的真实能力缺口"。这一步把技能生产从"需求驱动"升级为"缺口驱动"——它同时回答了造不造、造什么、以及用什么测试问题来验收三个问题，是整条流水线的质量源头，也避免了技能库被冗余条目稀释。

### 技能生成流水线：测试先行与多路并发的工程组合

生成环节的核心是两组正交的工程手段。其一是测试先行：流水线沿用 TDD 原则，回归迭代阶段从格式规范、复用创新、功能可用性、运行稳定性、文档规范五个维度对生成的 skill 打分，再据此生成优化版本支持下载或发布。 其二是多路并发：并行调用 3 种不同策略/模型/Prompt 模板的 Creator，作者用"一次性买三张不同号码的彩票"作比——只要其中一路生成高质量代码，整个任务就成功，以此拉高 First-Time Pass Rate。 这不是对单次生成能力的迷信，而是对 LLM 输出随机性的管理：结果不可预测，但成功概率可以通过并发结构化地放大。作者对既有方案的调研——Anthropic `skill-creator`、OpenClaw `skill-creator`、Superpowers（GitHub 138k ⭐）的 `writing-skills`——说明"多路择优"并非全新发明，真正的增量在于把它与测试验证闭环组合成完整流水线。

### Harness 集成：技能作为可插拔的生态组件而非孤立资产

Skill Factory 的产出不是一次性文本，而是面向 Harness 生态的可插拔组件：基于知流平台的 MCP / HTTP / Dify Agent 工具，生成结果可直接作为生产技能接入既有 Agent 运行时。 这决定了"面向 Harness 设计"的三重含义：输入侧以 API 接口而非纯文档定义技能边界，输出侧以工具协议接入运行时，验证侧以执行回归而非人工阅读确认质量。三条迭代方向进一步勾勒技能层的演进路径：Trace2Skill 将智能体的"隐性经验"（大量具体执行轨迹）转化为"显性知识"（结构化技能文档），关键结论是高质量技能不需要昂贵的人工编写、也不需要更新模型参数，仅靠开源小模型做轨迹分析即可提炼通用专家级能力，并基于日志沉淀可固定技能以支撑长程任务的稳定执行； SkillRL 把与环境交互产生的冗长轨迹蒸馏成紧凑、可复用的"技能卡片"，并在强化学习训练过程中让技能库与策略共同进化； 虚拟环境回归则为不能实际执行的 skill 提供模拟环境测试回路。 这三者与 [Trace2Skill Trajectory Distillation Agent Skills](https://github.com/QianJinGuo/wiki-public/blob/main/entities/trace2skill-trajectory-distillation-agent-skills.md) 的轨迹蒸馏积累、[Skill Engineering Principles](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/skill-engineering-principles.md) 的技能工程原则相互对应。

### 经验教训：三天手搓沉淀出的方法论

"三天手搓"的价值不在工期，而在作者把开发过程本身当作了方法论的试验场。AI Coding 实践一节披露的工具矩阵显示：产品功能页面详细设计用 idealab 与 Qoderwork、前端页面生成用爱码仕、Debug/优化/生成整体编码框架 demo 用灵码 aonecopilot——不同阶段绑定不同 AI 工具，而非全程依赖单一助手。 由此可提炼三条可迁移的教训。第一，验证闭环是技能系统与提示词工程的分水岭：传统模式一（人工编写）与模式二（对话 AI）共有的缺陷是"无自动化闭环"，任何技能资产若不能被测试问题反复回归验证，就只是提示词而非工程组件。第二，并发是应对随机性的结构性手段：与其反复迭代单次生成，不如并行多策略生成后择优，这一模式适用于一切高价值 AI 生成任务（代码、技能、文档）。第三，轨迹是尚未充分开采的资产：Trace2Skill 与 SkillRL 共同指向"从执行日志中蒸馏技能"的方向，任何产生大量 Agent 执行轨迹的系统，都具备沉淀组织级技能库的原材料。与 [Ai Skill Skill Creator 源码拆解](https://github.com/QianJinGuo/wiki-public/blob/main/entities/ai-skill-skill-creator-源码拆解.md)、[Superpowers Claude Code Engineering Brain Baidu Geek](https://github.com/QianJinGuo/wiki-public/blob/main/entities/superpowers-claude-code-engineering-brain-baidu-geek.md) 的单点拆解、以及 [Evaluation Harness Design](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/evaluation-harness-design.md) 的评估框架对照，Skill Factory 的独特贡献在于把基线诊断、并发生成、五维回归评分配成一个可在三天内复刻的最小闭环——这与 [Harness Engineering](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/harness-engineering.md) 中"验证闭环先于能力扩张"的判断相互印证，也呼应 [Harness As Product Surface](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/harness-as-product-surface.md) 对技能层作为产品接口的定位。

## 实践启示

**在构建 AI Agent 系统时，优先建立技能的可测试性和回归验证闭环。** Skill Factory 的核心洞察是：缺乏测试验证是模式一和模式二的共同缺陷 。对于任何 AI Agent 项目，在技能开发初期就建立测试用例和回归机制，将极大减少生产环境的随机故障和不可预测行为。

**采用"并发生成+择优"策略而非"单次生成+迭代"策略来生产关键技能。** 三路并发生成极大提高首次成功率 ，这个原则可以推广到所有重要 AI 生成任务：对高价值输出（代码、技能、产品文案）使用多模型/多策略并发生成，再通过评估器择优，而非依赖单次生成后的人工迭代。

**建立从 Agent 执行轨迹自动沉淀技能的工程管道。** Trace2Skill 的方法论适用于任何有大量 Agent 执行日志的系统 。如果你的 AI Agent 系统产生了大量执行轨迹，应该设计自动化的"轨迹→技能"提炼管道：定期分析成功执行轨迹，提取可复用的技能模式并结构化存储，形成组织级技能资产。

**在 AI 技能系统的评估中，优先关注可验证性而非模型参数规模。** SkillRL 的方向证明，强化学习环境和数据集的质量决定了哪些领域被率先攻破 。对于 AI 应用团队，与其追逐最大模型，不如投资于构建高质量的技能评估环境和垂直数据集——这些资产比模型本身更具有积累效应和护城河。

**对无法在真实环境执行的技能系统，提前规划模拟环境验证方案。** 虚拟环境回归是处理不可执行 Skill 验证难题的务实方法 。在构建涉及敏感操作（金融交易、医疗决策、生产系统控制）的 AI Agent 时，提前设计模拟测试环境，并在模拟环境中完成全部验证后再进入真实环境，是降低风险的标准工程实践。

---
