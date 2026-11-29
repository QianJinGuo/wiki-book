# LLM Post-Training全景指南：从RLHF到GRPO再到AgenticRL

> 📊 Level ⭐⭐⭐ | 9.6KB

## 核心框架
**SFT教模型"说什么"**，偏好优化教模型"怎么选"，**RL教模型"怎么想"**——三者层层递进，构成完整Post-training体系。

## 训练方法演进
### SFT（监督微调）
教会模型输出的格式和风格，本质是模仿，无法超越训练数据的能力。LoRA/QLoRA只需训练0.1%~1%参数。

### RLHF（三步）
1. SFT冷启动
2. 训练Reward Model（人类偏好排序）
3. PPO优化（四模型：Policy + Reference + Reward + Critic）

### GRPO（DeepSeek 2025）
用相对排序取代Critic模型，减少30%~50%计算开销。**DeepSeek-R1**首次证明纯RL（GRPO + RLVR，不需要SFT）就能涌现推理能力（Aha moment）。

### DPO及变体（Offline）
DPO用分类损失替代RL，但无法从探索中学习。**SimPO**稳定梯度、**ORPO**处理类别不平衡、**KTO**只需Pointwise标签适用于高风险领域。

### DAPO（解决Entropy Collapse）
四大改进：Clip-Higher（放宽正样本上界）、Dynamic Sampling（过滤无区分度prompt）、Overlong Filtering（超长回答不惩罚）、Token-level Loss（按token计算）。

## 完整流水线
```
SFT冷启动 → RL推理训练(GRPO/DAPO+RLVR) → 偏好对齐(DPO/RLHF) → 拒绝采样+蒸馏
```

## 前沿方向
- **Agentic RL**：Search-R1/ReTool，从单轮问答到多轮推理+工具调用
- **Reward Model演进**：PRM（步骤评分）、Generative RM（LLM as judge）、Multi-objective RM
- **Synthetic Data**："生成-验证-训练"循环成为标准范式

## 深度分析
### SFT的能力天花板与RL的探索机制
SFT用交叉熵损失拟合高质量(prompt, response)数据对，本质是最大似然式的模仿学习：概率质量被推向训练分布里已有的写法，所以原文直接判定它"无法让模型学会超越训练数据的能力"，只能负责注入指令跟随、领域专业与多轮对话这类"数据里已有"的东西。推理能力必须交给RL——在动作空间里探索、按奖励信号调整策略。DeepSeek-R1的两条路线把这个分界演示得很干净：R1-Zero完全跳过SFT做纯RL，自发涌现自我反思、问题分解、多路径探索（"Aha moment"），回答长度随训练自然增长；正式版R1在纯RL之上补回SFT冷启动，换来的是格式规范性与可读性更优。换言之，SFT不产生新能力但决定能力的表达质量，与RL是互补而非替代关系。

### PPO四模型架构与GRPO的减法
PPO的结构性成本在于四模型架构：Policy（被训练、参与更新）、Reference（冻结，用KL散度约束策略偏移）、Reward（冻结，输出标量分）、Critic（参与更新，估算预期回报算Advantage）——两个更新、两个只推理，显存与算力都翻倍。GRPO（DeepSeek，2025）的改动只有一处：每个prompt采G个回答，用Reward Model打分后按组内相对排序计算Advantage，整个Critic被移除，节省30%~50%计算开销与显存。这条减法还牵出一条隐含主线：Reference Model的KL正则并未随架构简化而消失——DPO同样靠reference model做正则化，SimPO则干脆移除reference log-ratio换取更稳的梯度。奖励来源也同步演化：人类标注（RLHF）→AI反馈（RLAIF，Constitutional AI为代表）→可验证奖励（RLVR），DeepSeek-R1正是GRPO+RLVR的组合在数学/代码这类有标准答案域上的落地。

### 熵坍塌的连锁反应与DAPO四项修复的分工
原文把熵坍塌列为最严重的问题：随训练推进策略熵快速下降，G个回答变得几乎完全相同——这对GRPO是釜底抽薪，因为组内相对排序失去区分度，Advantage的计算基础被抽空。DAPO四项改进各对付一环：Clip-Higher对正advantage回答放宽clipping上界，保住"已被验证有效的动作附近继续尝试"的余地；Dynamic Sampling过滤全对或全错的prompt，这类prompt组内无区分度、产生不了有效梯度；Overlong Filtering把超长回答的reward设为0而非负奖励，防止策略学成"回避长回答"的奖励黑客；Token-level Loss按token而非sequence计算损失，避免长序列被过度加权。平行还有一条修复线：Dr.GRPO处理length normalization引入的length bias。两项工作共同指向同一诊断——默认的长度归一与序列级损失会系统性惩罚长回答，放大length bias。

### Offline偏好优化的设计谱系与边界
DPO绕开RL循环，直接最大化preferred相对rejected的对数概率优势，靠reference model正则化防漂移；但它是offline方法，无法从自身探索中学习，提升推理能力不如online RL——这划定了它的边界：负责对齐与风格，不负责推理上限。四个变体则构成一张"数据条件→损失设计"的映射：SimPO移除reference log-ratio、梯度更稳，面向噪声数据与众包标注；ORPO在odds-space优化、处理类别不平衡，适合多语言与长尾数据；KTO按前景理论设计不对称损失，只需Pointwise好/坏标签（免去成对标注），面向法律、医疗等高风险领域。选型逻辑与RLHF→RLAIF的降本思路一致：数据质量与标注形式决定用哪把钥匙。原文的关键认知也给出折中——Online RL与Offline偏好优化各有所长，实践中通常两者结合。

## 实践启示
1. **训练路线选择**：若目标是在数学/代码等可验证领域提升推理能力，优先考虑GRPO+RLVR组合，跳过SFT冷启动；若需要对齐通用对话风格，则保留SFT作为冷启动。
2. **Entropy监控是训练稳定性指标**：在GRPO/DAPO训练中，监控策略熵变化比单纯看Reward分数更能预测训练健康度——熵快速下降通常是熵坍塌的前兆。
3. **小模型蒸馏的工程价值**：DeepSeek-R1证明大模型推理能力可蒸馏到1.5B小规模模型，这对边缘部署场景有重大实际意义。实践中可在阶段四用拒绝采样过滤高质量数据，用更少参数达到接近大模型的效果。
4. **Reward Model设计优先于算法选择**：无论是PPO/GRPO还是DPO，奖励信号质量决定了上限。在可验证领域优先考虑RLVR（可验证奖励），在开放域优先投入Generative RM的建设。
5. **混合训练策略**：实践中Online RL（PPO/GRPO）与Offline DPO通常结合使用——先用DPO建立基础能力，再用Online RL微调提升上限。纯Online训练方差大、不稳定，纯Offline则容易遇到能力天花板。

## 相关概念
- [Scaling Laws](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/scaling-laws.md) — 扩展定律与训练效率
- [Agent自我改进六条路](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-self-improvement-six-mechanisms.md) — RL训练与Agent对齐
- [百万年薪学习计划](https://github.com/QianJinGuo/wiki-public/blob/main/entities/learning-path-to-senior.md) — 学习路线参考

## 相关实体
- [百度文心大模型后训练进化（ERNIE 3.0→5.0）](https://github.com/QianJinGuo/wiki-public/blob/main/entities/baidu-wenxin-post-training-evolution.md)

→ [原文存档](https://mp.weixin.qq.com/s/jabnGpTJ8sCc7kBj11pm8A)

- [Token 退化问题：分词器与后训练数据分布失配](https://github.com/QianJinGuo/wiki-public/blob/main/entities/minimax-token-degradation-jiqia.md)
- Self Taught Rlvr
- [Llm Rl Algorithms Ppo Dpo Grpo Marl Evolution 2026](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/llm-rl-algorithms-ppo-dpo-grpo-marl-evolution-2026.md)
- [Slim Cuhk Skill Lifecycle Agentic Rl](https://github.com/QianJinGuo/wiki-public/blob/main/entities/slim-cuhk-skill-lifecycle-agentic-rl.md)
- [frontier post-training recipe review with finbarr timbers](https://github.com/QianJinGuo/wiki-public/blob/main/entities/finbarr-timbers-frontier-post-training-recipe-review-2026.md)
- [goodfire predictive data debugging：可解释性指导 post-training 数据塑形](https://github.com/QianJinGuo/wiki-public/blob/main/entities/goodfire-predictive-data-debugging-post-training-anatomy-2026.md)
- [MOC](https://github.com/QianJinGuo/wiki-public/blob/main/moc/reinforcement-learning-rlhf.md)

---
