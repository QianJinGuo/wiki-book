# 给 Openclaw瘦身-利用Nova MME 和 S3 Vector实现Skill按需召回 | 亚马逊AWS官方博客

> 📊 Level ⭐⭐⭐ | 13.4KB

## 概述
给 Openclaw瘦身-利用Nova MME 和 S3 Vector实现Skill按需召回 by awschina on 19 3月 2026 in Artificial Intelligence Permalink Share 摘要：本文介绍一种针对 OpenClaw 的智能Skills召回方案，基于 Amazon Bedrock Nova Multimodal Embeddings 和 Amazon S3 Vector，通过向量语义检索实现skill按需召回，将每次对话注入的技能描述 Token 降低约 90%，并提升响应速度。 目录 01 一、背景概述 02 二、解决方案 03 三、模块设计详解 04 四、效果对比 05 五、总结 06 六、相关资源 一、背景概述 随着 OpenClaw 的生态日趋丰富，越来越多开发者为自己的 OpenClaw 实例配置了大量 Skills 来扩展能力边界。然而，一个容易被忽视的问题随之浮现：当skill数量从个位数增长到数十甚至上百个时，每次对话都将全部技能描述注入到 System Prompt 中，造成了显著的 Token 浪费和成本攀升。 1.1 OpenClaw 的 Skills 机制 OpenClaw 采用 AgentSkills 规范的技能目录结构。每个技能是一个包含 SKILL.md 文件的目录，通过 YAML frontmatter 定义名称、描述和元数据。OpenClaw 从三个位置加载技能，当同名技能存在时，按以下优先级覆盖（从高到低）： Workspace Skills：位于工作空间目录下的 skills/ 目录，优先级最高 Managed Skills：位于 ~/.openclaw/skills/，跨工作空间共享 Bundled Skills：随 OpenClaw 安装包内置 当存在可用技能时，OpenClaw 会在 System Prompt 中注入一段紧凑的 XML 列表： available_skills skill name feishu-doc /name description Feishu document read/write operations... /description location ~/.openclaw/extensions/feishu/skills/feishu-doc/SKILL.md /location /skill !-- 更多 skills... -- /available_skills 根据 OpenClaw 官方文档，这段列表的 Token 开销是确定性的，其计算公式为： 总字符数 = 195（基础开销）+ 每个 Skill 的（97 + name 长度 + description 长度 + location 长度） [图1] 模型在识别到相关技能后，通过 read 工具按需加载对应 SKILL.md 的完整内容来获取详细指令，当技能数量增长到 30、50 甚至更多时，仅技能列表本身就会产生可观的 Token 消耗。一个直观的例子：当用户说"帮我查飞书文档"时，System Prompt 中注入了天气查询、音乐播放、邮件管理等 50 个技能的描述，其中只有 feishu-doc、feishu-wiki、feishu-drive 这 3 个与请求相关。这意味着绝大部分技能描述 Token 被浪费了。 二、解决方案 本文介绍一种针对 OpenClaw 的智能Skills召回方案ISS (Intelligent Skill Selection)，基于 Amazon Bedrock Nova Multimodal Embeddings 和 Amazon S3 Vector，通过向量语义检索实现skill按需召回，将每次对话注入的技能描述 Token 降低约 90%，并提升响应速度。其中： Amazon Nova Multimodal Embeddings ：提供高质量的文本向量化能力，将技能描述和用户查询映射到 1024 维向量空间，支持语义级别的相似度计算。单次嵌入生成延迟约 150ms，按调用计费，无需维护独立的嵌入服务。 Amazon S3 Vector ：作为向量数据的持久化存储层，无需管理向量数据库实例或索引，S3 作为全托管对象存储自动处理可用性和持久性。每个技能的向量以 JSON 文件形式存储，包含技能元数据和 1024 维嵌入向量。客户端在运行时加载向量并在本地执行余弦相似度计算。 整体架构图如下： [图2] ISS Hook在 `message:preprocessed` 事件（消息预处理完成后、发给 Agent 前）拦截消息 Nova MME 模型将用户消息转为向量 检索skills，在客户端计算余弦... [truncated]

## 核心技术
OpenClaw、Amazon Bedrock、Agentic AI、MCP、Amazon Nova、Nova Lite

## 深度分析
### 一、问题本质：确定性 Token 公式与"索引+按读"两段式结构

OpenClaw 采用 AgentSkills 规范的技能目录结构，每个技能是一个含 SKILL.md 的目录，经 YAML frontmatter 声明元数据，并从 Workspace、Managed（~/.openclaw/skills/）、Bundled 三个位置按优先级覆盖加载。当存在可用技能时，System Prompt 会注入一段紧凑的 available_skills XML 列表，其开销是完全确定的：195 字符基础开销，加上每个技能的 97 字符与 name、description、location 长度之和。这意味着全量注入的浪费随技能数 N 线性增长，且与单条技能是否相关无关——文章的例子中，用户请求"帮我查飞书文档"时注入了天气、音乐、邮件管理等 50 个技能的描述，只有 feishu-doc、feishu-wiki、feishu-drive 3 个与请求相关，绝大部分描述 Token 被纯浪费。

更关键的第二个事实是：OpenClaw 本身就是两段式设计。System Prompt 只放索引，模型识别到相关技能后，再用 read 工具按需加载对应 SKILL.md 的完整内容获取详细指令。这个结构决定了"瘦身"的本质不是提示词工程问题，而是检索问题——需要压缩的只是索引层，详细指令的按需加载链路天然保留。ISS（Intelligent Skill Selection）的全部工作正落在这一层：把"全量注入索引"换成"按查询语义召回索引"，而 Agent 侧的消费方式不变。

### 二、三模块解耦架构与两级缓存的工程考量

ISS 由三个完全解耦的模块组成，职责各自单一。模块一 vectorize-skills 是独立的 Node.js 命令行工具：扫描全部技能目录，把每个 SKILL.md 的名称、描述、关键词拼接为语义文本，调用 Amazon Bedrock Nova MME 生成 1024 维嵌入，以 JSON 格式上传 S3；它比较本地文件的修改时间与 S3 中向量对象的上传时间，跳过未修改的技能以省掉重复的嵌入 API 调用，是典型的离线预计算加增量同步设计。模块二是挂在 message:preprocessed 事件上的 ISS Hook——该事件在媒体理解（音频转写、图片描述、链接摘要）完成之后、消息发给 Agent 之前触发，时机选择保证了查询文本已定型、注入对 Agent 完全透明；handler 把召回结果构建为 available_skills XML 块，前缀拼接进 event.context.bodyForAgent。模块三 ISS Extension 封装 SkillRetriever：调用 Nova MME（amazon.nova-2-multimodal-embeddings-v1:0，GENERIC_RETRIEVAL 用途，1024 维）把用户查询向量化，从 S3 加载全部技能向量后在客户端逐一计算余弦相似度，按分数降序过滤阈值 0.2 以下的结果并取 Top-3。

延迟与成本控制落在两级缓存上：技能向量从 S3 加载后在内存缓存 10 分钟，避免每条消息都请求 S3；查询结果用 LRU 缓存（最大 100 条、TTL 1 小时），相同查询直接命中，完全跳过向量化与相似度计算。三个模块可独立开发、测试、部署，这种解耦让召回策略的迭代（换嵌入模型、调阈值）不必触碰 Hook 与 Agent 的任何代码。

### 三、S3 Vector JSON 对象存储的选型权衡

存储层是该方案辨识度最高的选型：每个技能的向量以单个 JSON 文件存于 S3，包含 skill_name、description、trigger_keywords、location、1024 维 vector 以及 version、vectorized_at 元数据，而不是引入专用向量数据库实例或索引。收益是运维面几乎归零——S3 作为全托管对象存储自动处理可用性与持久性，整个方案不引入任何需要自行运维的检索基础设施，部署与运维成本被压到最低。代价则是检索发生在客户端：SkillRetriever 每次要加载全部向量对象、在内存里逐一算余弦相似度。对文章所针对的数十到上百量级的技能库，这是可忽略的负担；但若技能规模再上一个数量级，客户端的内存与计算开销会成为新的约束，届时才真正需要服务端向量检索。

一个容易被忽略的细节：向量对象里同时保存了 trigger_keywords 字段。嵌入文本由名称、描述、关键词拼接而来，而原始关键词仍以结构化形式随向量一并存储，这为"向量相似度+关键词匹配"的混合召回预留了数据基础——纯语义召回可能遗漏表述差异大的技能，关键词通道可作兜底，且不需要重构任何存储结构。这与单次嵌入约 150ms、按调用计费的 Nova MME 特性共同构成方案的低门槛：无需维护独立嵌入服务，技能增删只触发增量向量化。

### 四、93.7% 节省的边界条件与 Prompt Cache 的反直觉效应

效果测算建立在明确的参数化场景上：50 个技能、每个技能描述平均 120 tokens（含 name、description、location 的 XML 块）。原生全量注入为 50×120+30 = 6,030 tokens，ISS 按 Top-3 召回为 3×120+20 = 380 tokens，单轮节省 5,650 tokens，即 93.7%。由于技能列表驻留在 System Prompt、每轮 API 调用都会重发，无 prompt cache 的 10 轮会话中 Token 消耗随轮数线性增长，但节省比例仍为 93.7%。文章还给出一般化规律：技能数越多，节省比例越趋近 1 - topK/N（本例 1 - 3/50 = 94%）——ISS 的收益随技能库扩张而放大，Top-K 取值则是召回精度与 Token 节省之间的直接经济旋钮。

反直觉的一点在 Prompt Cache 场景：缓存命中时按约 1/10 价格计费，原生方式的后续轮次确实受益；而 ISS 每轮用户查询不同、召回结果可能变化，system prompt 内容不一致会导致 prompt cache 无法命中，原生方式反而在 cache 场景下获得一定优势。文章判断 ISS 的绝对节省量仍然显著，且其自身开销几乎可以忽略：每轮一次 Nova MME 嵌入调用（约 $0.00002/次）加偶尔的 S3 GetObject（缓存命中后不再请求），10 轮会话额外开销约 $0.0003，仅占节省金额的 0.2%。对方案评估者的启示是：此类按需召回的净收益必须放在"是否有 prompt cache、技能规模 N、topK 取值"三个变量的联合分布下计算，单一百分比不足以支撑决策。

## 实践启示
**技术实现建议**：
1. **技能向量预计算**：在 OpenClaw 初始化阶段即对所有技能描述进行向量嵌入并上传至 S3，避免运行时重复计算。技能描述变更时触发增量更新机制。
2. **召回数量阈值设置**：ISS 方案需要在召回精度与 Token 节省之间取得平衡。建议根据实际场景测试不同召回数量（如 top-3、top-5、top-10）对任务完成率的影响，选择最优阈值。
3. **混合召回策略**：纯向量相似度召回可能遗漏语义相关但表述不同的技能。可考虑结合关键词匹配或规则匹配作为补充，确保关键技能始终能被召回。
4. **监控与告警**：建立技能召回命中率监控机制，当用户意图与召回技能匹配率下降时，及时调整向量模型或补充训练数据。
**架构演进思路**：
ISS 方案的核心思想可以泛化至其他 Agent 框架中的上下文管理场景。无论是 MCP Tools 的按需加载、Memory 的向量检索，还是 RAG 场景中的文档召回，本质上都是"如何在有限上下文窗口内高效传递最相关信息"这一问题的不同解法。随着 Agent 应用规模的扩大，这类优化技术的重要性将持续提升。

## 来源
> [AWS China Blog 原文](https://aws.amazon.com/cn/blogs/china/openclaw-leveraging-nova-mme-s3-vector-implement-skill/)

## 相关实体

→ [原文存档](https://aws.amazon.com/cn/blogs/china/openclaw-leveraging-nova-mme-s3-vector-implement-skill/)

- [Claude Code vs OpenClaw 记忆系统 — 向量数据库必要性反思](https://github.com/QianJinGuo/wiki-public/blob/main/entities/读完-claude-code-和-openclaw-的-memory-源码我对agent记忆需要向量数据库这件事产生了怀疑.md)
- [MOC](https://github.com/QianJinGuo/wiki-public/blob/main/moc/openclaw-architecture.md)

---
