# World Knowledge：Agent推理前先探索环境生成可迁移知识

> 📊 Level ⭐⭐⭐ | 12.5KB

论文：Training LLM Agents for Spontaneous, Reward-Free Self-Evolution via World Knowledge Exploration（Tencent + HKUST(GZ)，arXiv:2604.18131v1）

## 核心问题

当前 Agent 范式的问题：依赖人类预先设计的任务、奖励和工作流。一旦脚手架去掉，Agent 无法自我成长。

本文提出 Native Agency：让 Agent 进入陌生环境时，不等任务、不等奖励，先主动建立可复用的环境理解。

## World Knowledge

针对具体环境的结构化环境认知，以 Markdown 文档存储。可被现有 Agent 直接加载到上下文，无需修改推理框架。

关键特性：显式、可迁移、可版本化、可校验。

## 两阶段框架

### 阶段一：Native Evolution Phase（推理时/训练时均执行）

无任务、无奖励执行：
1. **Planning** → 规划探索路线
2. **Exploring** → 进入环境交互观察
3. **Summarizing** → 整理观察摘要
4. **Refining** → 压缩提炼成 World Knowledge K

### 阶段二：Knowledge-Enhanced Execution Phase

下游任务到来时，将 K 带入上下文完成任务。

行为模式转变：
- 无 K：看见网页 → 现找答案（7步仍可能答错）
- 有 K：先有环境地图 → 带地图找答案（2步答对）

## 训练：SFT + RFT 两阶段

### SFT

Teacher model（Gemini-2.5-Pro）生成高质量探索轨迹：
- 每环境 3 份候选 K，用 outcome-based reward 选最优
- Expert trajectory：平均 374.8 步，每步 3322.4 tokens

### RFT（两轮）

当前模型自探索，生成多份候选 K，用下游任务收益排序筛选。

### Outcome-Based Reward

R(K) = Success(T_E | K) - Success(T_E | ∅)

评价的是"知识最终有没有用"，而非探索过程每步打分。

## 核心数据

| 模型 | 数据 | WebWalker | WebVoyager |
|------|------|-----------|------------|
| Qwen3-30B-A3B | base | 22.04 | 41.08 |
| Qwen3-30B-A3B | +K(Ours RFT) | 40.91 | 57.44 |
| Seed-OSS-36B | base | 16.26 | 39.93 |
| Seed-OSS-36B | +K(Ours RFT) | 37.50 | 56.79 |

约 20% 绝对提升。未训练 base model 加 K 反而会拖累任务。

跨模型迁移：Qwen3-14B+K 超过未辅助 Gemini-2.5-Flash（Conference 35.6% vs 31.3%）。

## 关键工程结论

- 知识最优长度约 8k-16k tokens，过长进入收益递减（Game 域 16k-32k 为 41.56，32k-64k 反降至 40.72）
- 执行步数平均减少约 17%
- SFT + 第一轮 RFT 收益最显著，第二轮 RFT 边际化
- 高质量 K 可超越用于引导它的 teacher prompt

## 局限性

1. 训练阶段仍需下游任务监督，未完全 reward-free
2. 验证主要在网页环境，多模态 GUI/具身/代码仓库未充分验证
3. 探索成本高（平均 374.8 步）
4. World Knowledge 静态 Markdown，缺校验与动态更新机制
5. 跨环境泛化（vs 跨模型迁移）待验证

## 启发

- Agent 瓶颈未必在推理能力，而在对当前环境的结构理解
- 外部化知识可能是参数扩张之外的另一条 scaling 路径
- "训练时有奖励，推理时无奖励"范式可迁移到其他环境

## 深度分析

### 机制解析：解耦「知识生产」与「任务执行」

框架的关键是把进化与执行拆成两个独立循环。Native Evolution Phase 在无任务、无奖励、无人工验证的条件下，让 Agent 按 Planning→Exploring→Summarizing→Refining 四步自主巡游环境并产出知识 K；Knowledge-Enhanced Execution Phase 在下游任务到达时把 K 注入上下文，行为模式从「看见网页现找答案」转为「先有地图再找答案」。由于知识以 Markdown 显式记录页面结构、跳转关系与组织逻辑，可插拔、易加载，推理框架无需改动即可受益。

放进三代自进化 Agent 的谱系看，本文属 Meta-Learning-Driven 一支：经验驱动路线依赖外部奖励，本质是在教材里学习；对抗路线靠 challenger-solver 造题，工程负担重；本文把学习对象从任务经验换成环境结构本身。环境先验不随任务变化，这为「训练时结算、推理时零奖励」提供了落点：唯一的训练信号是 outcome-based reward，R(K)=Success(T_E|K)−Success(T_E|∅)，只在轨迹末端结算知识对下游任务的实际增益，回避逐步打分的过程监督难题。

### 量化证据：约 20% 绝对提升与 17% 步数下降

主实验量级可观：Qwen3-30B-A3B 在 WebWalker 从 22.04 升至 40.91，WebVoyager 从 41.08 升至 57.44；Seed-OSS-36B 的 WebWalker 提升 +21.24。效率端同步改善：加载 K 后平均执行步数下降约 17%，Organization 域从 17.96 步压至 13.92 步。成功率与步数同向优化，说明知识带来的不是更努力的搜索，而是更短的决策路径。

训练管线同样有信息量：SFT 以 Gemini-2.5-Pro 为 teacher，每环境生成 3 份候选 K 按 outcome reward 择优，留下的 expert trajectory 平均 374.8 步、每步 3322.4 tokens；RFT 让模型自探索并以下游收益做拒绝采样，共两轮。反直觉的是，训练后的模型凭自产 K 可以超过 teacher prompt 的表现——蒸馏出的是适配自身能力边界的环境理解，而非 teacher 输出的复制品。

### 失效模式：知识何时从信号变成噪声

最有信息量的失败来自 base model：未经训练的模型即使被明确要求总结环境，产出的 K 反而拖累任务。这否定了「环境信息放进上下文就有用」的朴素假设——有效的 World Knowledge 是与模型推理习惯对齐过的决策先验，不适配的知识在长上下文中表现为注意力稀释与检索噪声。

长度维度存在清晰的甜点区：Game 域 0→8k-16k tokens 持续提升（39.71），16k-32k 进入平台（41.56），32k-64k 反而回落（40.72），关键约束是压缩质量而非信息总量。跨模型迁移进一步划定价值边界：Qwen3-14B+K 在 Conference 域达 35.6%，超过未辅助的 Gemini-2.5-Flash（31.3%），说明知识捕获的是环境结构而非模型特定技巧，可作为独立于模型的共享资产流通。

### 边界条件：范式在哪里还站不住

论文对自身边界的陈述相当克制。其一，「reward-free」仅对推理时成立，训练仍依赖下游任务成功信号，未完全脱离监督；其二，验证集中在网页环境，多模态 GUI、具身与代码仓库均未充分检验；其三，知识生产成本高（单条 expert trajectory 平均 374.8 步），性价比取决于环境复用频率；其四，静态 Markdown 缺少显式校验与持续更新，跨环境泛化（相对已验证的跨模型迁移）仍是空白。

未来路线指向三类补强：把静态文档升级为图结构的可执行世界模型、以不确定性感知与 value of information 驱动主动探索、以及带来源链接可回跳验证的证据化压缩。最后一点若落地，World Knowledge 将从经验文档演进为可审计的知识资产，与 [Agent 自改进循环](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agent-self-improvement-loops.md) 强调的记忆可校验性互相印证；而「知识独立于模型本体流通」的迁移证据，也为 [Agent 自进化六机制](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-self-improvement-six-mechanisms.md) 中的知识外置路线提供了罕见的定量支撑。
## 实践启示

1. **在 Web Agent 流水线中嵌人环境探索阶段**：参考 Native Evolution Phase 的 Plan-Explore-Summarize-Refine 循环，让 Agent 在处理下游任务前先用少量步数扫描页面结构，生成环境摘要后再执行具体任务，可显著减少执行步数和错误率。

2. **用 Outcome-Based Reward 而非过程奖励评估知识质量**：R(K) = Success(T_E|K) - Success(T_E|∅) 的设计避免了让 teacher 对探索每步打分，直接衡量"知识最终有没有用"。实践者可将此公式迁移到任何知识压缩场景，只关心下游任务收益。

3. **建立知识长度-质量帕累托曲线**：通过实验找到当前任务域的 8k-16k 最优区间，建立知识压缩预算的工程基线。过长知识引人收益递减，过短则丢失关键环境结构，平衡点是持续迭代的工程参数。

4. **设计 SFT + RFT 两阶段训练流程**：先用强 teacher 生成 expert trajectory 建立基础能力，再用模型自探索扩展知识多样性，两轮 RFT 中第一轮收益最显著，第二轮边际化——可据此控制训练成本。

5. **将 World Knowledge 视为可版本化的共享资产**：静态 Markdown 格式天然支持 Git 版本化管理，后续可引人动态更新机制（定期 re-explore + diff 合并），使环境知识随网站结构演变保持新鲜度，而非一次性生成后僵化。

## 相关实体
- [Cisco Preps For A World Of Ai Agent Coworkers Frontier Model Threats](https://github.com/QianJinGuo/wiki-public/blob/main/entities/cisco-preps-for-a-world-of-ai-agent-coworkers-frontier-model-threats.md)
- [Tencent Skill Writing Complete Playbook Jackjchou](https://github.com/QianJinGuo/wiki-public/blob/main/entities/tencent-skill-writing-complete-playbook-jackjchou.md)
- [Agent Self Improvement Six Mechanisms](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-self-improvement-six-mechanisms.md)
- [Llm Agent脚手架如何具备自进化能力以Hermes Agent为例](https://github.com/QianJinGuo/wiki-public/blob/main/entities/llm-agent脚手架如何具备自进化能力以hermes-agent为例.md)
- [Deli Auto Research Skill Deepseek](https://github.com/QianJinGuo/wiki-public/blob/main/entities/deli-auto-research-skill-deepseek.md)

→ [原文存档](https://mp.weixin.qq.com/s/LjhOh9-15SwyZ8bXt1URVQ)

---
