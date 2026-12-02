# SE-GA GUI 智能体记忆增强自进化

> 📊 Level ⭐⭐⭐⭐ | 12.6KB

> [!summary] 核心洞察
> GUI 智能体的核心矛盾是「记不住」和「学不会」——上下文窗口受限导致信息丢失，静态策略无法从经验中学习。SE-GA（ICML 2026）通过 **TTME 三层记忆**（情景/语义/经验）解决记忆问题，**MASE 两阶段训练+GRPO+Hindsight Goal-Shifting** 解决学习问题。以 Qwen2.5-VL-7B 超越 72B 基线。

## GUI 智能体的结构性矛盾

GUI 导航任务本质上是**部分可观察马尔可夫决策过程（POMDP）**：智能体无法完全观察环境状态，只能基于局部截图文本来决策。这从根本上决定了「记不住」和「学不会」的双重困境。

| 矛盾 | 原因 | 后果 |
|------|------|------|
| **记不住** | 依赖当前截图+有限上下文 | 早期关键信息被滑动丢失，误差累积 |
| **学不会** | 策略静态固化（固定数据集训练） | 无法复用过往成功经验，不能适应动态环境 |

核心矛盾：**缺乏统一机制将显式历史经验编码为隐式策略参数**

## TTME：三层记忆结构

**Test-Time Memory Extension** — 借鉴人类认知架构：情景记忆对应前额叶工作记忆，语义记忆对应颞叶结构，经验记忆则类似海马体的情景编码系统，形成完整的时间-空间-语义三维记忆框架

### 三层记忆

| 记忆类型 | 定位 | 内容 |
|----------|------|------|
| **情景记忆** | 短期工作记忆 | 前一步观察→动作→新观察，跟踪"刚才做了什么" |
| **语义记忆** | 通用规则库 | 跨任务通用交互规则（"需先登录"、"搜索在顶部"） |
| **经验记忆** | 过往成功经历 | 任务轨迹+反思总结，复用"成功经验" |

**混合检索机制：** 语义一致性 + 视觉相似性（文本+图像混合），比纯文本检索更精准定位相似历史经验

## MASE：两阶段自我进化

**Memory-Augmented Self-Evolution** — 将 TTME 经验转化为内在能力

### 第一阶段：基础能力训练

监督微调，专家轨迹行为克隆。目标：看懂屏幕、找对位置、做对动作

### 第二阶段：自我进化训练

基于 **GRPO** 算法，从交互数据中持续学习

#### Hindsight Goal-Shifting

将失败轨迹重新标注：如果前缀子序列已完成有效子目标，则将整条轨迹标注为该子目标的成功实例

> 变废为宝：失败样本转化为有价值的监督信号 

## 实验结果

Qwen2.5-VL-7B 基座，4K 轨迹训练，超越所有 72B 基线

| 基准 | SE-GA (7B) | 最佳基线 | 提升 |
|------|-----------|---------|------|
| ScreenSpot | **89.0%** | UI-TARS-72B (88.4%) | +0.6% |
| GUIOdyssey 步骤成功 | **83.9%** | — | — |
| GUIOdyssey 动作准确率 | **96.5%** | UI-TARS-72B | 超越 |
| AndroidWorld | **39.0%** | UI-TARS-7B (33.0%) | +6% |
| AndroidWorld | **39.0%** | GPT-4o (23.7%) | +15.3% |

## 深度分析
### TTME 的本质：用结构化分工替代上下文堆叠

TTME 三层记忆的设计要点不在于「记更多」，而在于「记什么、忘什么」的显式分工。情景记忆每个时间步只保留「前一步观察→动作→新观察」，主动丢弃更早历史——这是对上下文窗口受限的结构性回应：与其让早期信息被滑动窗口无意挤掉而引发连锁失败，不如主动筛选，只保留决策必需的相邻因果链。语义记忆把跨任务通用规则（需先登录、搜索在顶部）沉淀为独立层，相当于把反复出现的模式压缩进规则库；经验记忆存储过往任务轨迹与智能体自生成的反思总结，让成功路径可被索引复用。混合检索同时考虑语义一致性与视觉相似性：GUI 页面的文本描述可能相近而布局迥异，纯文本检索会召回错误先验，图像相似性提供了布局层面的二次校准。

这一分工回应了 POMDP 下「只能局部观察」的根本约束：TTME 并未消除部分可观察性，而是通过外置记忆把不可观察的历史转化为可检索的经验，比扩大上下文窗口更接近人类工作记忆的运作方式。

### MASE 两阶段耦合与 Hindsight 重标注机制

MASE 的两阶段设计存在明确依赖：第一阶段的监督微调用专家轨迹行为克隆建立「看懂屏幕、找对位置、做对动作」的基础感知-行动能力，第二阶段的 GRPO 训练才在此底座上从交互数据中持续进化。GUI 动作空间高维且奖励稀疏，跳过第一阶段直接做 RL，早期随机探索几乎无法命中有效轨迹。论文将框架概括为：TTME 维护并检索交互历史以解「记不住」，MASE 把非参数化经验编码为参数化策略以解「学不会」。

Hindsight Goal-Shifting 是第二阶段的关键设计。失败轨迹不可避免且传统做法直接丢弃；SE-GA 的处理是：若一条失败轨迹的前缀子序列已完成某个有效子目标（如成功打开应用但后续搜索失败），整条轨迹即被重新标注为该子目标的成功实例，使失败样本转化为监督信号、大幅提升数据利用率。其含义是：成功前缀携带「该子目标在该状态下可达」的结构化知识，重标注只是更换奖励归因的参照点。消融实验确认 TTME 与 MASE 的贡献均不可替代，记忆外置与参数内化缺一不可。

### 定量结果：机制增益在动态环境中最明显

以 Qwen2.5-VL-7B 为基座、仅 4K 条交互轨迹训练，SE-GA 在 ScreenSpot 定位精度达 89.0%，超过 UI-TARS-72B 的 88.4%；GUIOdyssey 跨应用导航达 83.9% 步骤成功率与 96.5% 动作类型准确率，后者超越 UI-TARS-72B。AndroidWorld 最能说明问题：39.0% 成功率领先 UI-TARS-7B（33.0%）6 个百分点，领先 GPT-4o（23.7%）逾 15 个百分点。

增益分布模式值得注意：ScreenSpot 是静态定位任务，7B 对 72B 仅小幅领先；动态环境的 AndroidWorld 领先幅度最大——环境一旦变化，参数量堆叠的优势减弱，「从交互中持续学习」的机制增益开始主导。论文将定位能力部分归因于分层奖励设计（点定位奖励+包围框奖励）将视觉感知与精确空间反馈绑定。

### 边界条件与潜在失效模式

论文明确承认经验记忆库持续增长会使混合检索产生显著计算开销。这与人类记忆存在结构性差异：人类有遗忘曲线自然淘汰低价值记忆，当前实现则是无差别全量检索，长期运行若不引入分层淘汰或近似最近邻检索，检索延迟将随经验积累恶化。跨平台迁移被列为未来方向，实验集中在移动端基准，结论向桌面/Web 外推需谨慎。

其次，Hindsight 重标注的有效性依赖「前缀子目标有效」的判定质量：若中间状态被误判为有效子目标，错误行为会作为成功信号写入训练数据，在自我进化循环中存在被放大的风险。第三，两阶段顺序意味着第一阶段 SFT 质量构成第二阶段 RL 的能力上界——行为克隆学不到的感知模式难以靠后续 RL 补出。

TTME 前两层对应 [情景记忆与语义记忆](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/episodic-vs-semantic-memory-agent.md) 的分工；第二阶段进化训练与 [GRPO 策略优化](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/grpo-policy-optimization-2026.md) 同源。

## 实践启示

### 1. 设计记忆系统时优先考虑检索相关性而非存储容量

TTME 的成功在于语义+视觉混合检索机制，而非简单堆叠历史上下文。在实际系统中，应在数据模型层面嵌入跨模态索引能力，使记忆检索服务于当前决策而非单纯存档

### 2. 利用失败轨迹的增量价值

传统监督学习将失败样本直接丢弃，而 SE-GA 证明部分完成的子目标具有独立训练价值。在标注成本高昂的 GUI 领域，这种自生成监督信号的方式可大幅降低数据需求，值得在更多序列决策任务中推广

### 3. 两阶段训练是平衡基础能力与自适应进化的有效范式

先通过行为克隆建立基础能力（学会看懂屏幕、做对动作），再通过强化学习持续适应（从交互中学习新模式）。这种「先固化再进化」的策略避免了纯 RL 训练的早期不稳定性，同时保留了持续学习的可能性

### 4. 记忆增强应与模型进化协同设计，而非事后补救

SE-GA 的创新不仅在于 TTME 或 MASE 各自的效果，更在于两者协同：记忆系统负责「记」，进化算法负责「学」，共同解决传统端到端训练的「记不住+学不会」困境。系统设计时应将记忆与学习视为一体两面

### 5. 小模型+强机制 > 大模型+弱机制

7B 参数模型配合精心设计的记忆和进化机制超越 72B 大模型，提示资源受限场景下应优先投资算法创新而非盲目追求模型规模。在边缘设备和部署成本敏感的应用中，这一结论具有重要实践意义

## 局限与未来方向

- 经验记忆库持续增长 → 检索计算开销
- 未来：扩大数据集、分层任务分解、跨平台迁移学习

## 相关实体
- [Hermes Agent Self Evolution Tengxun](https://github.com/QianJinGuo/wiki-public/blob/main/entities/hermes-agent-self-evolution-tengxun.md)
- [Self Learning Evolvable Agents For Cultural Tourism Info Extraction With Agentcore](https://github.com/QianJinGuo/wiki-public/blob/main/entities/self-learning-evolvable-agents-for-cultural-tourism-info-extraction-with-agentcore.md)
- Skillos Learning Skill Curation For Self Evolving Agents
- [Claude Managed Agents Self Hosted Sandbox Mcp Tunnels Enterprise](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-managed-agents-self-hosted-sandbox-mcp-tunnels-enterprise.md)
- [World Knowledge Agent Self Evolution Tencent Hkustgz](https://github.com/QianJinGuo/wiki-public/blob/main/entities/world-knowledge-agent-self-evolution-tencent-hkustgz.md)

→ [原文存档](https://mp.weixin.qq.com/s/7lIMXc0JWWrFrARszSnU5A)
- [icml 2026 position paper — transformer 图灵完备性高度依赖上下文管理 (ruc 魏](https://github.com/QianJinGuo/wiki-public/blob/main/entities/icml-2026-position-turing-completeness-context-management-ruc-wei-2026.md)
- [icml 2026 | prism: parallel residual iterative sequence mode](https://github.com/QianJinGuo/wiki-public/blob/main/entities/icml-2026-prism-parallel-residual-iterative-sequence-model.md)
- [thought-aligner：智能体行为安全新范式——可插拔思维校正层（icml 2026）](https://github.com/QianJinGuo/wiki-public/blob/main/entities/thought-aligner-shanghai-fudan-icml-2026.md)

---
