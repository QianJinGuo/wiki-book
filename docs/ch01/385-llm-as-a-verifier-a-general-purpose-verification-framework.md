# LLM-as-a-Verifier: A General-Purpose Verification Framework

> 📊 Level ⭐⭐⭐⭐ | 14.3KB

## 核心要点
- 提出 LLM-as-a-Verifier 框架，通过三大维度提升验证精度：评分粒度扩展（G）、重复验证（K）、标准分解（C）
- 在 Terminal-Bench 2.0 达到 86.4% 准确率（下游任务成功率），SWE-Bench Verified 达 77.8%
- 核心洞察：传统 LLM-as-a-Judge 因粗粒度评分（1-8 离散分数）导致 27% 平局率，无法区分相似轨迹
- 方法通用性强，可即插即用到任意 Agent Harness（ForgeCode、Terminus-Kira 等）
- 来自 Stanford AI Lab、UC Berkeley Sky Computing Lab、NVIDIA，2026 年 4 月发表
→ [原文存档](https://llm-as-a-verifier.notion.site/)

## 背景与动机
### 标准 LLM-as-a-Judge 的平局困境
标准 LLM-as-a-Judge 方法 prompting 模型输出一个离散分数 token（如 1-8），然后选择最高概率 token 作为最终分数。然而，在比较复杂的长周期 Agent 轨迹时，这种粗粒度评分往往给两条轨迹打相同分数（如两条轨迹都得到 4 分），导致平局无法区分。实验数据显示，LLM-as-a-Judge 在 Terminal-Bench 上产生高达 27% 的平局率（ties）。这在需要精细选择最优轨迹的场景（如代码生成、终端操作）是致命的缺陷。
LLM-as-a-Verifier 的核心思想是将"裁判"（Judge， 形成整体判断并给出决策）与"验证器"（Verifier， 确认某事的正确性，需要更细致的评估）区分开来 。验证器不是输出一个粗粒度分数，而是通过三个维度的扩展提供细粒度反馈：评分粒度、重复验证次数、评估标准分解。

## 方法论
### 三大扩展维度
LLM-as-a-Verifier 通过扩展以下三个维度实现细粒度验证 ：
**1. 评分粒度扩展（G）**：将离散分数 token 集合从传统的 8 个扩展到更多（如 20 个），使用字母而非数字作为 token 以便提取 logprob，实现连续奖励的更精确近似。公式表示为 $V_{score} = \\{v_1, ..., v_G\\}$，通过 soft-max 化的概率分布而非 argmax 单一分数来计算奖励 。
**2. 重复验证次数（K）**：对同一轨迹对进行多次独立验证（K 次），取期望奖励值以消除单次验证的偏差和噪声。$R(t, \\tau) = \\frac{1}{CK} \\sum_{c=1}^{C} \\sum_{k=1}^{K} \\sum_{g=1}^{G} p_\\theta(v_g | t, c, \\tau) \\phi(v_g)$ 。
**3. 评估标准分解（C）**：不直接估计轨迹整体质量，而是分解为多个互补因素：Specification（是否满足任务要求）、Output（输出格式是否匹配）、Errors（是否包含失败信号） 。

### 轨迹选择的轮询赛制
给定 N 条候选轨迹，通过轮询锦标赛（round-robin tournament）选择最优轨迹：对每一对 (i, j)，验证器分别计算 R(t, τ_i) 和 R(t, τ_j)，获得更高奖励的轨迹获胜，最终选择获胜次数最多的轨迹 。

### Prompt 设计要点
验证 prompt 采用结构化格式，包含任务描述、两条候选轨迹、评估标准和输出格式要求 ：
```
You are an expert [domain] reviewer. You will see a task description and two trajectories.
Evaluation Criteria: [domain specific criteria]
Task: {task prompt}
Trajectory A: {A}
Trajectory B: {B}
Carefully analyze each trajectory, then provide your final scores:
<score_A> LETTER_1_TO_20 </score_A>
<score_B> LETTER_1_TO_20 </score_B>
```
注意使用字母而非数字，使 logprob 提取不受数字 token 连续性干扰。

## 实验结果
### 主要性能指标
在 Terminal-Bench 2.0 和 SWE-Bench Verified 上，LLM-as-a-Verifier 优于 Claude Opus 4.6、GPT 5.4、Gemini 等前沿模型 。
**验证精度对比**（k=16 时）：

- LLM-as-a-Verifier：77.4%
- LLM-as-a-Judge：70.2%
**平局率对比**（k=16 时）：

- LLM-as-a-Verifier：0%
- LLM-as-a-Judge：5.4%
即使在 k=16（重复验证可减少平局）条件下，验证器仍保持 7% 的精度优势 。

### 即插即用效果
该方法可通用应用到任意 Agent Harness：ForgeCode 提升至 86.4%、Terminus-Kira 达 79.4%、Terminus 2 达 71.2% 。

### 扩展规律
验证精度随重复验证次数（1→16）和评分粒度（1→20）两个维度的扩展而持续提升 。

## 深度分析
### 1. G/K/C 三维扩展：把验证从"一次性判断"重构为可叠加的测量
框架的实质是把单次离散判断改造成测量过程：G 维把 8 档分数扩展到约 20 个字母 token，用概率分布期望替代 argmax 近似连续奖励，压缩量化误差；K 维对同一轨迹对独立重复 K 次取期望，平均掉单次偏差与噪声；C 维把"轨迹整体好不好"拆成 Specification（任务要求）、Output（输出格式）、Errors（失败信号）三个更易判断的子问题，再由统一公式 R(t,τ) 组合。 三条降噪路径相互独立，增益可叠加：k（1→16）与粒度（1→20）的单调提升说明验证精度同样遵循扩展规律，与生成侧的 [Scaling Laws](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/scaling-laws.md) 呼应——推理期的验证算力也能"买"到精度。

### 2. 验证精度与生成能力脱钩：弱模型可以选出强模型的答案
实验设置已是反直觉信号：候选轨迹采样自 Claude Opus 4.6 与 Claude Opus 4.5，验证器却只是 Gemini 2.5 Flash。 验证只需相对排序：78.9% 的 pairwise 精度足以把下游成功率从 81.8% 抬到 86.4%，无需绝对质量估计；C 维进一步降低单次判断难度——判断"路径是否符合要求"远比"哪条整体更好"容易。这与 [Verifier Paradox](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/verifier-paradox.md) 互为镜像：最强生成器并不自动是最优选择器，为验证任务单独扩展规模才是正确方向。

### 3. K 折重复的边际收益：验证器先到天花板，Judge 才需要重复
结果表揭示一个不对称：k 从 1 到 16，验证器精度仅从 74.7% 升至 77.4%（+2.7pt），Judge 却从 57.0% 升至 70.2%（+13.2pt）。soft 化期望已内嵌集成效果，G、K 降噪部分重叠，验证器更早进入收益递减区；Judge 的离散 argmax 是全有全无的赌注，重复对其修复空间反而更大。成本线性放大：K 折使调用量乘以 K，N 条候选的轮询赛还需 N(N-1)/2 次比较。工程含义：k=4 已获约 85% 增益（77.0/77.4），非极敏感场景不必堆到 k=16。

### 4. 零平局是构造性胜利，残余缺口依然真实
0% 平局率并非验证器"学会了"区分相似轨迹，而是 soft 期望输出的连续奖励几乎不可能精确相等——平局被机制消除。这是必要但非充分的胜利：两奖励值可极接近而排序仍错。残余缺口有三：约 77% 的 pairwise 精度意味着近 1/4 比较出错，轮询赛中一条错误边就可能翻转最终胜者；字母 token 假设分数必须是单 token，模型不按格式输出时 logprob 提取会退化；C 维目前固定为三因素，向 PRM/ORM 与 RL 训练管线的扩展仍停留在 roadmap。

### 5. 字母 token 与结构化标签：让概率可提取的基础设施细节
用字母（A–T）而非数字作为分数字符，规避了数字 tokenize 不连续（"10"与"1"在词表中不相邻）的问题，使 G 维粒度扩展在机械上真正可行；`<score_A>`/`<score_B>` 标签则把 top-logprobs 提取变成确定性操作。这类细节决定能否拿到完整概率分布，是复现时最易踩坑的实现位置。

## 实践启示
**1. 在代码生成 Agent 的轨迹选择中优先采用 LLM-as-a-Verifier 而非 LLM-as-a-Judge**
如果你的 Agent 系统需要从 N 条候选轨迹中选择最优执行路径，应使用 Verifier 而非 Judge。关键配置：评分粒度 ≥ 20 字母 token、重复验证次数 k ≥ 4、至少分解为 Specification/Output/Errors 三个评估维度 。当前已有的开源实现可从 GitHub 直接集成。
**2. 构建验证系统时必须处理三种失败模式：格式错误、语义错误、执行错误**
三因素分解揭示了轨迹失败的三种独立机制 ：Specification 捕获需求理解偏差（路径/命名不符）、Output 捕获格式解析偏差（输出不符合预期结构）、Errors 捕获执行过程偏差（异常/超时/崩溃）。在设计自己的验证系统时，应为每种失败模式设计独立的检测 prompt 和判断逻辑，而非用单一评分覆盖。
**3. 对于已有 LLM-as-a-Judge 的系统，平局率 >10% 是切换到 Verifier 的信号**
如果当前系统的 Judge 验证平局率超过 10%，说明评分粒度不足 ，此时应升级为 Verifier。可保留 Judge 作为粗筛层（k=1，粗粒度），用 Verifier 作为精筛层（k≥4，细粒度），兼顾效率与精度。
**4. 在 test-time scaling 场景中，Verifier 是解锁更大 compute budget 的前提**
当你计划用更多的 compute budget（如采样更多轨迹、更多 rollouts）来提升 Agent 性能时，必须先确保选择机制能区分这些轨迹 。平局率 27% 的 Judge 会导致大量 compute budget 被浪费在无法区分的轨迹上，Verifier 的引入是 test-time scaling 策略生效的前置条件。
**5. 验证器的 prompt 设计应强制包含结构化输出标签（如 `<score_A>`）**
结构化标签不仅便于后处理解析，更是实现细粒度 logprob 提取的关键 。在自定义验证系统时，应始终使用 XML-style 或 JSON-style 的标签包裹分数字段，而非依赖纯文本分数输出，否则将无法获得完整的概率分布。

## 相关实体
> [主题导航](https://github.com/QianJinGuo/wiki-public/blob/main/moc/cybersecurity-privacy.md)

- [LLM-as-a-Verifier: A General-Purpose Verification Framework](https://github.com/QianJinGuo/wiki-public/blob/main/entities/llm-as-a-verifier-framework.md)
- LLM-as-a-Verifier: A General-Purpose Verification Framework
- [LLM-as-a-Verifier: A General-Purpose Verification](https://github.com/QianJinGuo/wiki-public/blob/main/entities/llm-as-a-verifier-a-general-purpose-verification.md)
- [LLM agent脚手架如何具备自进化能力？——以hermes agent为例](https://github.com/QianJinGuo/wiki-public/blob/main/entities/llm-agent脚手架如何具备自进化能力以hermes-agent为例.md)
- SkillOS: Learning Skill Curation for Self-Evolving Agents
- [Karpathy 最新访谈：从 Vibe Coding 到 Agentic Engineering](https://github.com/QianJinGuo/wiki-public/blob/main/entities/karpathy-vibe-coding-agentic-engineering-v4.md)
- [AI Skill 测评指标体系](https://github.com/QianJinGuo/wiki-public/blob/main/entities/ai-skill-metrics-system.md)
- [Harness Engineering实践做了一个平台让AI一晚上自动评测和优化你的系统](https://github.com/QianJinGuo/wiki-public/blob/main/entities/harness-engineering实践做了一个平台让ai一晚上自动评测和优化你的系统.md)
- [在 RDS PostgreSQL 中实现 RaBitQ 量化](https://github.com/QianJinGuo/wiki-public/blob/main/entities/在-rds-postgresql-中实现-rabitq-量化.md)
- [Codeindex · 让大模型更好地理解你的代码](https://github.com/QianJinGuo/wiki-public/blob/main/entities/codeindex-让大模型更好地理解你的代码.md)
- [使用 Agent Skills 做知识库检索，能比传统 RAG 效果更好吗？](https://github.com/QianJinGuo/wiki-public/blob/main/entities/使用-agent-skills-做知识库检索能比传统-rag-效果更好吗.md)
- [Claude Code 之父最新访谈：编程已经结束、harness 将消失、Claude Code 将只有 100 行代码、loop 才是未来](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-之父最新访谈编程已经结束harness-将消失claude-code-将只有-100-行代码loop-才是未来.md)
- [MOC](https://github.com/QianJinGuo/wiki-public/blob/main/moc/reinforcement-learning-rlhf.md)

---
