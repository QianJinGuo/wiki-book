# Anthropic puts Claude agents on a meter across its subscriptions

> 📊 Level ⭐⭐⭐ | 11.4KB

## 核心要点
- **代理使用量追踪** — 不再仅基于 token 计费，而是追踪 AI 代理执行的操作数量、完成任务数和操作复杂度
- **订阅分层** — 多层订阅计划，允许企业选择匹配其使用模式的计划
- **成本可预测性** — 订阅模式提供基础可预测性，弥补纯使用量计费的波动性
- **企业级聚焦** — 定价模型主要面向企业客户

## 技术洞察
**AI 代理计费的范式转变**：
这篇文章的核心洞察是：**从 token 计费到 agent-aware 计费的转变**。

传统 AI API 定价：按输入/输出 token 计费

新型 Agent 定价：追踪代理执行的操作、任务完成数、操作复杂度

这种定价模式反映：
1. **AI 能力成熟** — 从简单文本生成到复杂多步骤任务执行
2. **价值衡量变化** — 一个完成复杂研究的代理比一个简单问答更有价值
3. **商业模式创新** — 为企业客户提供更可预测的成本结构
市场影响：可能为 AI 代理服务商业化设立新标准

→ [原文存档](https://www.infoworld.com/article/4171274/anthropic-puts-claude-agents-on-a-meter-across-its-subscriptions.html)

## 相关实体
- [刚刚Opus 4.7发布，相比4.6核心变化，与Claude Code搭配最佳实践](https://github.com/QianJinGuo/wiki-public/blob/main/entities/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践-v2.md)
- [Anthropic最危险路线图曝光: 无限记忆、多智能体! 硅谷AI终局仅剩双雄决顶](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic最危险路线图曝光-无限记忆多智能体-硅谷ai终局仅剩双雄决顶.md)
- [Anthropic 长时运行 Agent 架构：对抗式设计 + 合同谈判 + 审美量化](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-long-running-agent-adversarial-architecture.md)
> ai agent platforms topic map（已删除）

- [Claude Managed Agents 开发者指南](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-managed-agents-developer-guide.md)
- [Claude Code 大型代码库最佳实践 — Anthropic 企业级部署指南](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-large-codebase-enterprise-deployment.md)
- [Anthropic 官方 Agent Harness 平台：Claude Managed Agents 完整指南](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-官方-agent-harness-平台claude-managed-agents-完整指南.md)
- [Introducing Claude for Small Business](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-for-small-business.md)
- Introducing Claude for Small Business
- [Xero Announces Integration with Anthropic's Claude](https://github.com/QianJinGuo/wiki-public/blob/main/entities/xero-announces-integration-with-anthropics-claude.md)
- [Anthropic 首次揭秘下一代 Claude 怎么造](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-claude-next-gen-alex-infoq.md)
- [Anthropic Claude Managed Agents 平台正式发布](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-claude-managed-agents-platform-2026.md)
- [Claude Managed Agents 官方 Harness 平台指南](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-claude-managed-agents-guide.md)
- [Anthropic Computer Use 最佳实践](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-computer-use-best-practices.md)

## 深度分析
**从 Token 计费到 Agent-Aware 计费：计量对象、成本模型与企业采纳约束**

### 一、计量对象的变化：从"资源消耗"到"操作与任务"
原文指出：与仅基于 token 的传统 API 定价不同，agent 计费追踪三个新维度——操作数量、完成任务数、操作复杂度。 计量锚点由此从"消耗了多少计算资源"转向"代理完成了什么"。

**推断**：这一转变的深层含义是定价逻辑从成本加成走向价值锚定。token 是供给侧的成本度量，衡量厂商推理开销；"任务完成数"是需求侧的价值度量，衡量用户获得的业务产出。计量单位切换意味着收入模型从"批发算力"演进为"按成果收费"，更接近咨询、审计等专业服务的计费传统而非传统 SaaS。但价值度量也引入新争议：什么算"一次操作"、复杂度如何量化、失败任务是否计费——原文未展开，有待观察。

### 二、订阅分层叠加用量计量：混合定价结构的出现
原文描述的新结构包含多个订阅层级，各层设有不同代理能力上限，企业按自身使用模式选择计划。 原文同时强调：用量计费引入可变成本，而订阅提供了纯用量模式缺乏的基线可预测性。

**推断**：合起来看，实际是"订阅兜底 + 层级内计量"的混合模式，而非二选一。这与云计算从纯按量计费发展出预留实例、节省计划的路径相似——都在可变成本灵活性与预算可预测性之间找均衡。对厂商，订阅基线锁定稳定收入、超量保留按量弹性；对企业，订阅层是预算上限之锚，异常波动不会直接穿透财务模型。层级间"能力上限"差异（原文措辞）则是向上销售杠杆。

### 三、代理工作负载形态：token 计费为何在多步任务下失真
原文将这次定价变革归因于 AI 从简单文本生成演进为复杂多步骤任务执行。

**推断**：多步骤代理工作负载的资源消耗形态与单轮问答截然不同。长程代理运行包含数十次工具调用、反复的上下文组装与自我纠错循环，token 消耗呈长尾分布：同一业务任务，实现质量不同的代理可能消耗相差一个数量级的 token，而产出价值相同。纯 token 计费由此产生两个扭曲：低效代理反而带来更高收入，厂商缺乏优化效率的动机；客户为代理的内部试错付费，却难以在预算中解释这笔成本。原文方向与此一致——agent-aware 计费把计量点后移到任务/操作层，等于把代理实现的效率风险转回厂商承担，即定价权与风险承担的对调。

### 四、席位制到消费制光谱上的中间形态
**推断**：软件定价光谱：永久授权 → 席位订阅 → 用量计费 → 成果计费。传统 SaaS 的席位制成立，是因为使用强度与人数大致成正比；代理不是人——一名员工可能驱动多个代理昼夜运行，也可能一周只用一次。席位制无法捕捉这种强度差异，纯用量制又牺牲预算可预测性。原文所述"带能力上限的多层订阅 + 用量计量"正落在光谱中间：保留订阅的销售外壳与财务可预期性，内核已是消费制计量逻辑。由此推断，这大概率成为代理产品的主流定价形态，同时回应 CFO 的预算确定性与业务方的弹性诉求。

### 五、企业采纳的现实约束
原文明确该定价模式主要面向"想要代理能力、但不想要纯 token 定价不可预测性"的企业客户。

**推断**：企业采纳仍面临几层原文未展开的约束：
1. **计量透明度** — 企业采购要求账单可解释。当"操作复杂度"缺乏公开换算标准时，财务难以审计，可能拖慢采购决策
2. **预算归属** — 代理消费跨团队流动，订阅容量如何分配到业务线，需要新的内部结算（chargeback）机制
3. **治理与可观测性** — 计量单位变为操作/任务后，企业需重建监控体系、追踪各团队代理调用模式才能优化支出；这与 [Claude Code 大型代码库最佳实践 — 企业级部署](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-large-codebase-enterprise-deployment.md) 的治理与可观测实践相互呼应
4. **锁定效应** — 订阅与能力上限绑定单一厂商平台，多厂商组合的成本比较更复杂，谈判筹码随之改变

### 六、价值栈重分配与竞争动态
**推断**：从 token 计费转向 agent 计费将重塑代理技术栈的价值分配——上游模型提供商经订阅获得更稳定收入，下游代理框架、工具链提供商需重新寻找价值定位，否则其价值可能被平台层的计量与订阅吸收。原文从市场层面判断：这一创新可能为代理服务商业化设立新标准，并影响 OpenAI、Google 等竞争者。

**推断**：定价竞争历来比模型能力竞争更"粘"——企业把预算流程、采购合同、内部结算建立在某种计费结构上后，切换成本迅速固化。若 agent-aware 订阅先被企业市场接受，跟随者将被迫提供对等计量结构，行业可能快速收敛到相似的订阅分层形态；反之，"复杂度"等维度若无共识，各家口径不可比会抬高企业评估成本。哪条路径成立，取决于头部厂商能否形成事实上的计量标准。

### 原文事实与本文推断的边界
- **原文明确陈述**：跨订阅层级的代理用量计量；追踪操作数/任务数/操作复杂度；多层订阅与能力上限；订阅提供基线可预测性；主要面向企业客户；并可能影响 OpenAI、Google 等竞争者；定价变革反映 AI 向多步骤任务执行的成熟
- **本文推断**：价值锚定与专业服务计费类比、混合定价类比云承诺折扣、工作负载长尾与效率风险转移、席位制到消费制光谱定位、计量透明度/预算归属/锁定效应等采纳约束、价值栈重分配、计量标准收敛与碎片化两种路径

相关脉络：[Anthropic Claude Managed Agents 平台正式发布](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-claude-managed-agents-platform-2026.md) 与 [Claude Managed Agents 开发者指南](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-managed-agents-developer-guide.md)——平台化与计量化是同一场代理商业化的两面；[Introducing Claude for Small Business](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-for-small-business.md) 展示同一逻辑向低价位层的延伸。

## 实践启示
**对于企业 AI 负责人**

- **重新评估 AI 代理投资回报** — 从 token 消耗转向任务完成数来衡量 AI 代理价值，更贴近业务价值评估标准
- **选择匹配订阅层级** — 评估组织内 AI 代理的使用密度和复杂度，选择最能控制成本的订阅计划
- **建立代理使用治理** — 追踪不同团队/业务线的代理调用模式，优化整体 AI 支出
**对于 AI 开发者**

- **设计代理时考虑效率** — 在代理架构设计中纳入"操作效率"指标，一个高效代理意味着更低的用户使用成本
- **关注代理可观测性** — 代理执行的操作数、任务完成率将成为新的核心指标，需要纳入监控体系
- **多代理协作场景** — 当多个代理协作时，理解各自订阅层级的计费逻辑对于成本控制至关重要
**对于 AI 行业观察者**

- **订阅制可能成为 Agent 产品主流** — 继 OpenAI 的 ChatGPT 订阅之后，Anthropic 的代理订阅可能是 AI 商业化的下一个里程碑
- **关注标准化进程** — 如果 agent-aware 计费成为行业标准，将加速企业 AI 代理的大规模采用

---
