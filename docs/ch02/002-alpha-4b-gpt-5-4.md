# 新程Alpha认知模型：4B参数端侧部署，群体智能以小搏大比肩GPT-5.4

> 📊 Level ⭐⭐ | 10.6KB

> 原文存档：[原文存档](https://mp.weixin.qq.com/s/ypRly7nJcT3sKkvEI46OLw)

Nextie（明日新程）推出行业首个认知模型「新程Alpha」——仅4B参数，端侧可部署，在群体智能任务上效果比肩GPT-5.4等千亿参数模型。核心思路：解耦知识与认知，凝练认知核心，强化泛化和抽象能力。

## 认知模型范式：知识≠智能

卡帕西判断"推理模型要变天"——仅需10亿参数就能构建优秀的认知核心（剥离事实记忆、只保留思考算法）。传统推理模型陷入Scaling困境：参数越大≠越聪明，反而在逻辑陷阱上频频翻车。核心转变：从"拥有知识"到"运用知识"，从"在已有知识中找答案"到"自主思考+跨域泛化"。

## 技术路线：220年学术论文+RL强化

- 梳理1800-2020年跨越220年的人类学术论文，归纳群体智能演化脉络
- 提出群体智能五维评估：视角完备性、隐含诉求满足度、辩证深度、落地实操性、决策可解释性
- 在开源推理模型上做强化学习，解耦知识与认知，训练目标=泛化+抽象
- 4B参数=黄金尺寸：大到承载思考算法，小到MacBook/具身智能端侧部署

## 三层范式转移

1. **Harness多智能体质量提升**：认知模型为Agent提供统一规划推演，多Agent从并行→协同思考
2. **算力成本断崖下降**：4B端侧运行，从烧显卡→交电费，日常场景首次经济可行
3. **Proactive场景解锁**：7×24低成本运行，Agent从Reactive→不间断自主规划执行

## 团队：小冰原班人马

- **李笛**（CEO）：小冰之父、微软亚洲工程院前常务副院长
- **曾敏**：小冰联合创始人、微软前首席研发总监
- **王文斓**：小冰前大模型与算法负责人、英特尔前架构师
- 技术传承：小冰链X-CoTA（GPT-3 2%参数实现透明思维链）→ rinna 3.6B击败Llama 65B → 新程Alpha
- 融资：天使轮创新工场+Atypical Ventures联合领投，奇绩创坛跟投；李开复+陆奇押注

## 深度分析

### 训练范式才是分水岭：认知模型与知识型推理模型的架构分叉

新程Alpha的赌注不在参数规模，而在训练目标的重新定义：在开源推理模型上做强化学习，把"记住什么"从目标函数中剥离，只强化"如何思考"——泛化与抽象。这相当于承认基础模型已经解决了知识压缩问题，剩下的瓶颈是知识的组织方式。卡帕西"认知核心"的判断（约1B参数足以承载推理算法）与此互为印证，而且两家几乎是同期独立得出同一结论：Nextie在去年12月奇绩创坛Demo Day上就提出"AI进化终点不是更大的单体大模型"，属于押注在先、兑现在后。

Scaling困境的失败模式值得细看：知识型推理模型在数学、编程等知识密集任务上表现出色，却在"200元取钱""strawberry里有几个r"这类逻辑陷阱上翻车，长程任务中错误还会滚雪球式指数放大——说明庞大的知识库并不能产生正确的推理控制流。认知模型的差异化主张正是自主思考与跨域泛化：原文用围棋九段做类比，真正掌握博弈本质的棋手换赛道打扑克也能拿世界冠军，对应的是思维策略在无关领域间的迁移，而非知识检索。

选择在开源推理模型上做RL而非从零预训练，是工程理性：不重复造模型，把全部成本押在认知凝练这一层。这与社区 [RLVR](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/rlvr-reinforcement-learning-verified-reasoning.md)、[强化微调](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/reinforcement-fine-tuning-rft.md) 的路线一致——用可验证的奖励信号改写模型行为，而不是靠堆数据重训。

### 220年学术语料的隐性方法论价值

先梳理1800-2020年跨越220年的学术论文、再定义评估维度，是整条技术路线里最容易被忽视、却可能是最关键的一步。团队没有吃互联网数据，而是从人类通过辩论、反思、挑战、投票做出更好决策的历史记录中归纳群体智能的演化脉络，进而提出五个评估维度（视角完备性、隐含诉求满足度、辩证深度、落地实操性、决策可解释性）。

这个次序有因果含义：五维不是拍脑袋定出的产品指标，而是从220年群体决策实践中蒸馏出的先验。对多智能体系统而言，这补上了长期缺失的一环——[Agent Harness](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-harness-architecture.md) 体系中各Agent的输出质量缺乏统一度量，导致复杂决策的一致性差，而五维可直接映射为Harness的决策质量门控标准。数据策略本身也是小模型路线的注脚：与其用海量低质数据换规模，不如用高信息密度语料换取认知先验，这与 模型尺寸Scaling 研究中"参数不是唯一杠杆"的判断相互呼应。

### 4B黄金尺寸的经济学：从Token账单到交电费

4B不是随手选的：大到足以承载复杂的思考算法，小到能在MacBook和具身智能设备上直接部署。这一尺寸把推理成本压低了一个数量级，从"烧显卡"变成"交电费"。原文给的对照有说服力：用常见推理大模型让机器人做家务，稍微思考就是海量Token，家庭"还不如请一个真人保姆"——成本上限直接决定了一个场景是否存在。

成本断崖的连锁反应比单点省钱更重要。Reactive Agent大部分时间闲置，因为让大参数模型7×24运行的费用不可承受；4B端侧运行后，Proactive场景首次具备规模化条件，Agent得以不间断自主规划执行。这与 [Proactive AI](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/proactive-ai-6a-framework.md) 的判断一致：主动性是被成本约束锁死的能力，而非模型能力不足。亚马逊因员工AI用量过大被迫关停内部排行榜的例子说明，即便是大厂，云端推理预算也存在硬顶。

由此可以得出一个结构性判断：参数量不构成长期壁垒，认知架构才是。4B在群体智能任务上比肩GPT-5.4的意义，不在"小模型打败大模型"这个单点结果，而在它证明同等认知质量可以用小一个数量级的部署footprint达成——这为 [端侧4B级多Agent训练](https://github.com/QianJinGuo/wiki-public/blob/main/entities/minicpm5-2b-multi-agent-edge-4b-tier-training-open-source-paperweekly-2026.md) 等后续工作提供了范式参照。

### 小冰系谱：小参数路线的第三次验证与一体化布局

把时间线拉长，新程Alpha是同一条路线的第三次验证：2023年初的X-CoTA（小冰链）用GPT-3约2%的参数实现透明思维链，并能在推理中实时获取外部信息、做行动决策；2023年底3.6B开源模型rinna击败65B Llama、登顶日本Hugging Face排行榜（参数差近20倍）；再到4B新程Alpha比肩GPT-5.4。三次迭代共享同一个内核主张——在参数与架构之间，架构优先。

团队的不变量同样清晰：从"小冰之父"李笛到曾敏、王文斓，小冰时代回答的是"一个智能体怎么聊天"，Nextie回答的是"一群智能体怎么聊天"。团子多Agent平台与新程Alpha先后落地，被定位为Harness多智能体的一体两面——让Agent长脑子（认知模型）与让Agent会合作（群体智能），互为引擎。这解释了为何一家成立仅半年的公司敢做"行业首个"：[多智能体协作](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/multi-agent-collaboration-patterns.md) 的地基在小冰时代已经铺好，Nextie是在旧地基上盖新楼。

外部时机也值得注意：Harness概念今年才被OpenAI的Harness engineering报告点燃、多智能体公司Isara获其投资后估值飙至6.5亿美元，而李笛的说法是"自2022年以来，我们一直在准备这个时刻"——不是追赶热点，而是早有预备后的延期兑现。后续泛化能力更强的8B认知模型已在训练，暗示4B只是该范式可部署性的下限证明，泛化边界仍在向上扩展。

## 相关实体

- [Agent Harness Architecture](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-harness-architecture.md)
- [Agent Self-Improvement](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-self-improvement-six-mechanisms.md)
- [Agentic AI System Architecture](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agentic-ai-system-architecture-harness-skill-mcp.md)

→ [原文存档](https://mp.weixin.qq.com/s/ypRly7nJcT3sKkvEI46OLw)

---
