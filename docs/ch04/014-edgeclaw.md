# EdgeClaw：端云两栖龙虾框架

> 📊 Level ⭐⭐ | 7.8KB

面壁智能联合清华大学、OpenBMB社区开源的Agent框架，主打"端云两栖"——兼顾云端模型智商与本地模型忠诚。配套发布EdgeClaw Box硬件产品。
GitHub: https://github.com/Openbmb/edgeclaw

- **云端API派**：能力强但数据裸奔 + Token成本无底洞
- **本地模型派**：数据安全但能力受限

## 相关实体
- [我用 Skillmd 做了一个简历生成器](https://github.com/QianJinGuo/wiki-public/blob/main/entities/我用-skillmd-做了一个简历生成器.md)
- [Aliyun Agentrun 2Line Integration](https://github.com/QianJinGuo/wiki-public/blob/main/entities/aliyun-agentrun-2line-integration.md)
- Computer Use 45X More Expensive Than Structured Apis
- [2 Year 25 Ai Projects Summary](https://github.com/QianJinGuo/wiki-public/blob/main/entities/2-year-25-ai-projects-summary.md)
- [Agent 从能用到管好中间差了什么](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-从能用到管好中间差了什么.md)

## 深度分析

### 架构分层：把路由决策压回端侧

EdgeClaw的整体形态可以拆成三层来看：底层是内置MiniCPM系列端侧模型的本地引擎，负责S3绝密信息的物理隔离处理，同时消化文本清洗、信息抽取这类高频琐事；中间是一层数据变换能力，把S2敏感信息（如公司名替换为匿名代号）脱敏后再上云；顶层只接收经过分级的"干净"数据，调用云端最强模型完成推理。最关键的设计选择是：数据流向的判断由端侧模型自己做出，而不是交给用户手动配置或云端网关裁定。常见的企业方案把隐私过滤做成云端代理——数据先离开边界、再决定能不能用，一旦网关被绕过或日志泄露，原始数据已经出门；EdgeClaw让"裁判"驻留在数据从未离开过的设备上，S3类数据在物理上不存在上行通道。端侧模型因此承担双重角色：既是能力最弱的执行者，又是整个安全策略的裁决者。这也解释了为什么框架要配套EdgeClaw Box硬件——两栖架构的前提是"本地那一半"必须真实存在，一体机形态把这一前提变成开箱即用的交付物，与[Pilotdeck Agent Os Openbmb Tsinghua](https://github.com/QianJinGuo/wiki-public/blob/main/entities/pilotdeck-agent-os-openbmb-tsinghua.md)把模型能力下沉到设备、框架负责编排的思路一脉相承。

### 端云切分的经济学：98/2是成本结构而非性能指标

数据质检场景给出的"本地98%+云端2%"比例，当作架构声明来读更有意义。Agent的真实调用量分布是倒挂的：抽取、去重、清洗、格式化这类低推理密度任务占据绝大多数调用，真正需要世界知识和多步推理的环节占比很小。EdgeClaw的切分依据因此不是模型能力上限，而是每一次调用的边际价值——琐事零Token消耗、断网也能干活，意味着云端算力只花在边际价值最高的地方。冷库盘点场景从另一面印证了同一逻辑：网络信号差让云端派直接"变砖"，全程离线语音+LLM反而把盘点效率提升10倍，说明本地执行不只是省钱手段，也是弱网环境下的可用性底线。对照[Local Vs Cloud Agent Deployment Strategy](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/local-vs-cloud-agent-deployment-strategy.md)里"按部署拓扑二选一"的常规讨论，EdgeClaw把切分粒度从"每个应用选一种部署"细化到了"每次调用按需分流"，端侧模型（如[Minicpm V 46 13B](https://github.com/QianJinGuo/wiki-public/blob/main/entities/minicpm-v-46-13b.md)代表的MiniCPM线）在其中承担的是成本归零的那一侧。

### S1/S2/S3分级：把部署选型问题还原成数据治理问题

S1公开数据直连云端、S2脱敏后上云、S3强制本地处理，这三条路径表面是一张路由表，实质是一份数据治理规范被编译进了运行时。其中S2最有信息量：它承认了大量数据"既非公开也非绝密"的中间态，并给出可执行的转换动作——保持语义、抹去标识。二元化的"敏感就本地"方案会把这批数据全部压到端侧小模型上，用推理质量换安全；EdgeClaw用一层脱敏变换换取这部分数据仍然享受云端智力。文章对市场两极的概括——云端派"能力强但数据裸奔+Token成本无底洞"、本地派"数据安全但能力受限"——正好界定了这个增量填补的空档。这套思路与[Agent Security Architecture](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agent-security-architecture.md)强调的"安全内建于数据流"一致：与其在系统外围加审查，不如让每条数据在架构内自带通行证，分级标准在系统设计期确定，运行期自动执行。

### 部署形态：开源框架+Box硬件+垂直场景的闭环

EdgeClaw的发布结构是"开源框架+一体机硬件"，这不是双渠道分发，而是部署模型上的互补：框架代码面向有工程能力、想自定义分级策略的团队，EdgeClaw Box则面向没有运维能力但数据绝不能出门的场景。四个商业场景（FA投研、冷库盘点、数据质检、财务审计）共享同一个部署母题：本地解析高敏原始数据、云端增强公开外部知识，数据流与智力流在两个执行环境中解耦运行——FA投研里保密BP留在本地解析、行业报告走云端召回，财务审计里秒级建索引加自然语言关联把几天的人工查阅压到分钟级。这解释了为什么"二选一是伪命题"能成立：OPC群体要的不是在两种部署之间站队，而是同一工作流内按数据敏感度动态切换调用目标。在这个视角下，框架真正的产品是那套分级路由策略本身，MiniCPM与云端大模型都是可替换的执行单元——这与[Edgeclaw Openbmb](https://github.com/QianJinGuo/wiki-public/blob/main/entities/edgeclaw-openbmb.md)中社区围绕框架而非单一模型持续迭代的走向互相印证。
## 实践启示

**在构建企业Agent系统时，优先设计数据分级路由策略，而非直接选择云端或本地模型。** EdgeClaw的三级分类（S1/S2/S3）提供了一个可复用的数据治理框架：在系统设计早期明确"什么数据可以上云、上云前需要什么处理"，比事后在安全和性能之间做权衡要高效得多。建议参考此分类标准评估企业内部的数据资产，制定相应的路由策略 。

**用本地小模型处理"过滤层"任务，将云端大模型聚焦在高价值推理环节。** 信息抽取、去重、格式清洗、摘要等任务虽然技术含量不高，但调用频率极高。使用MiniCPM类端侧模型承担这些任务，可将云端API的Token消耗压缩到整体计算量的极小比例，同时提升系统在弱网环境下的可用性 。

**在选型Agent框架时，优先考察其对混合数据场景的原生支持程度。** 传统框架要求用户在"数据安全但能力弱"和"能力强但数据外泄风险"之间做架构级选择。EdgeClaw的设计表明，真正的企业级需求是"数据不动、智力流动"——原始数据保留在本地，只有经过脱敏处理的语义/特征才上云。这一原则应作为企业选型的评估标准，而非单纯比较模型能力或部署方式 。

**针对特定垂直场景（如投研、审计、质检），建议构建"本地解析+云端增强"的Pipeline而非单一模型调用。** EdgeClaw的FA投研场景展示了这一模式的实际效果：本地负责财务BP解析（保密），云端负责行业报告召回和推理（公开）。这种Pipeline设计的核心是将数据流和智力流解耦，分别选择最优执行环境，而非用一个大模型试图解决所有问题 。

→ [原文存档](https://mp.weixin.qq.com/s/OePG4-a4ebMhElMzCQVizg)

---
