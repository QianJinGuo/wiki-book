# LoongSuite GenAI 可观测语义规范

> 📊 Level ⭐⭐⭐ | 9.9KB

## 核心贡献
### Entry/Step Span 架构
解决 Agent 长程任务 Trace 冗长问题：Entry Span 还原原始输入，Step Span 逐轮展开 ReAct 循环。已落地 OpenClaw、QwenPaw、Hermes Agent。

### Skill 语义
gen_ai.skill.* 属性（name/id/description/version）附着在 execute_tool Span 上，实现业务功能域聚合分析。

### Token 级推理观测
业界首个 Token 级推理引擎可观测：per-token 调度时间、batch 负载、Top-K 候选分布。案例验证慢 Token 定位和精度问题定界。

### GenAI Utils
统一 Invocation + Context Manager 编程模型，插桩库只需数据提取，规范升级只改一处。支持 DashScope、Dify、AgentScope、Mem0、MCP、Agno、Google ADK、LangChain。

## 深度分析
### 为什么现有 OTel SemConv 不足以支撑 AI Agent 可观测
传统 OTel 的 Span 模型是为 HTTP 请求这类短生命周期调用设计的：一个请求一条 Span，边界清晰。Agent 的长程任务打破了这个前提——单条 Trace 动辄包含成百上千个 Span，ReAct 的每一轮都横跨模型推理、工具选择、记忆回溯等多个内部环节，扁平结构下排查者只能线性翻找。LoongSuite 的设计选择是把层次关系直接编入 Span 树：Entry Span 锚定 Agent 入口并还原用户原始输入输出，Step Span 对应每一轮 ReAct 循环（反思 → 工具调用 → 模型调用），模型调用与状态变迁作为子 Span 挂载。关键在于这套分层复用 OTel 既有的父子关系表达结构，未引入新的采集协议——任何已支持 OTel 的后端无需改造即可渲染可折叠的 Trace 树。这一思路与 [Llm Observability 4 Layer Model](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/llm-observability-4-layer-model.md) 的分层观测视角相互印证：层次化不是展示层的修饰，而是数据模型层的前置设计。对使用者而言，排查动作从“在几千个 Span 里找线索”变成 Top-down 的逐轮展开：先看 Entry Span 确认用户意图与最终输出，再定位到可疑的那一轮 Step，最后才下钻到该轮的模型或工具子 Span——检索空间随层次逐级收窄。

### Skill 作为独立观测粒度的接口设计取舍
Tool 是原子操作（send_email、query_db），Agent 是自主决策单元，Skill 则是两者之间的业务功能编排单元。LoongSuite 没有为 Skill 新增 Span 类型，而是把 gen_ai.skill.* 四个属性（name/id/description/version）附着在既有 execute_tool Span 上——这是一个刻意低调的接口决策：属性比 Span 类型便宜得多，新增 Span 类型要同时改动采集、传输、存储三端，而属性只需动埋点一处，旧的数据消费者遇到未知属性也能无痛忽略。代价是 Skill 不再拥有独立的时长与状态语义，只能通过属性聚合间接还原；但对落地速度而言这笔交换是划算的。存量系统几乎零成本获得按业务功能域聚合的能力，同一 Skill 跨多次调用、多个 Tool 的数据可聚合出 Skill 级 SLA 与耗时分布；统一属性名同时规避了各厂商自定义 Skill 模型导致的数据碎片化。四个属性中 description 与 version 尤其值得注意：前者让 Skill 在观测面板上可被非工程角色理解，后者使 Skill 变更与指标波动可以按版本对齐——上线新版本后 SLA 突降，能立刻判断是回归还是语义变更所致。

### Token 级可观测的数据量与信号保真平衡
蚂蚁构建的推理观测覆盖 vLLM、SGLang、TensorRT-LLM 多引擎并做到 Token 级 Trace，属业界首次。核心矛盾是数据量与信号保真：一个 2048 token 的输出若逐 token 全量记录，数据点规模会压垮存储与查询层。LoongSuite 的取舍是保留 per-token 调度/执行时间这一强信号——它直接对应 prefill 抢占 decode 资源等调度异常；候选分布只采 Top-K 而非全量分布；batch 负载作为聚合维度而非逐请求属性。三类指标组合恰好覆盖两类已验证案例：慢 Token 定位（指向 PD 分离架构下的资源干扰）与 BOS Token 答非所问（指向模型 badcase）。多引擎支持还意味着属性语义定义在引擎之上一层——vLLM 与 TensorRT-LLM 内部实现迥异，却对外暴露同一组 genai 属性，这正是 SemConv“统一数据语言”价值的直接体现。Top-K 截断在信息论上也是合理的：解码阶段的概率质量高度集中在头部候选，Top-K 之外的长尾对定位调度异常和 badcase 几乎没有增量信息，丢弃它换取一个数量级的存储节省，是典型的“保信号、舍噪声”工程判断。

### LoongSuite 定位：厂商增强还是上游标准
时间线本身就是策略声明：2025 年内部建模验证，2026 年才以 LoongSuite 品牌开源，明确作为 OTel GenAI SemConv 的厂商增强扩展，后续再贡献上游。先内部验证再社区提案，把标准化失败的风险前置消化在自有生产环境；品牌化运营则让迭代节奏不被上游评审周期拖住。推广机制上，GenAI Utils 的统一 Invocation 数据类 + Context Manager 是关键杠杆：插桩库只需负责数据提取，规范升级只改一处，已覆盖 DashScope、Dify、AgentScope、Mem0、MCP、Agno、Google ADK、LangChain 等 8+ 框架——框架覆盖面越广，未来向上游提案时的落地证据越充分。这套“厂商增强 → 上游标准”的渐进路径表明，Agent 可观测的标准化正从单点厂商方案走向社区共识，[Agent Observability 5 Layer Architecture](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-observability-5-layer-architecture.md) 等工作也在同一方向上收敛。风险在于厂商增强与上游规范可能分叉：一旦 OTel 上游对同一概念给出不同的属性命名，LoongSuite 就要承担映射与迁移成本——这也是“后续贡献至上游”不只是姿态而是必要动作的原因。

## 实践启示
### 对于 Agent 框架开发者
如果你的框架还未支持 Entry/Step Span 分层，当 Trace Span 数量超过 100 时就应该考虑引入。Entry Span 记录原始输入输出（prompt/response），Step Span 按 ReAct phase 组织，每个 phase 的模型调用、工具调用、状态变迁都作为子 Span 挂在对应 Step 下。这个结构让 trace 排查从 O(N) 线性扫描变成 O(log N) 目录查找。

### 对于可观测平台团队
gen_ai.skill.* 属性的落地成本极低——只需在 execute_tool Span 上附加四个字符串属性，不需要新增 Span 类型。对于已有 OTel 埋点的系统，这是一个零破坏的增量能力。平台侧可以基于 skill name 做业务域聚合，直接导出 Skill 级别的 SLA / 耗时分布，而不需要额外的业务埋点。

### 对于推理引擎团队
Token 级可观测的第一个落地点是慢 Token 定位。当一个 token 的调度时间异常高（prefill 抢占 decode 资源），在 Span 层面表现为该 token 的耗时突增。配合 batch 负载指标，可以快速判断是 PD 分离架构下的资源干扰还是模型自身的 badcase。这是定位"答非所问"BOS Token 类问题的直接手段。

### 对于规范制定者
LoongSuite 当前支持 8+ 框架的 Invocation 统一抽象值得参考——它证明了跨框架语义对齐的可行性。但要注意，Invocation 数据类的设计必须足够抽象（只提取共性字段），否则每次框架 API 变化都会导致映射断裂。建议在贡献上游前，先在3个以上不同框架上验证抽象的完备性。

## 关联实体
- [Hermes 可观测性](https://github.com/QianJinGuo/wiki-public/blob/main/entities/hermes-observability.md) — LoongSuite 已支持 Hermes Agent 插桩
- 遵循 [OpenTelemetry](https://opentelemetry.io/) GenAI SemConv 标准，LoongSuite 是厂商增强扩展
- [Harness Engineering 框架](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/harness-engineering-framework.md) — 可观测是 Harness 的关键维度
→ [原文存档](https://mp.weixin.qq.com/s/vr_wp73rqUQAZT3p_g4GVQ)

## 相关实体
- [Harness Engineering实践做了一个平台让AI一晚上自动评测和优化你的系统](https://github.com/QianJinGuo/wiki-public/blob/main/entities/harness-engineering实践做了一个平台让ai一晚上自动评测和优化你的系统.md)
- [Claude Code Agent 工程设计](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-agent-engineering.md)
- 你不知道的 Agent 原理架构与工程实践
- [Coding Harness 工程本质](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/coding-harness-engineering.md)
- [Ralph Loop 不够用：长时间 Agent 还缺这 3 件事](https://github.com/QianJinGuo/wiki-public/blob/main/entities/ralph-loop-不够用长时间-agent-还缺这-3-件事.md)

- [在 RDS PostgreSQL 中实现 RaBitQ 量化](https://github.com/QianJinGuo/wiki-public/blob/main/entities/在-rds-postgresql-中实现-rabitq-量化.md)
- [Codeindex · 让大模型更好地理解你的代码](https://github.com/QianJinGuo/wiki-public/blob/main/entities/codeindex-让大模型更好地理解你的代码.md)
- [使用 Agent Skills 做知识库检索，能比传统 RAG 效果更好吗？](https://github.com/QianJinGuo/wiki-public/blob/main/entities/使用-agent-skills-做知识库检索能比传统-rag-效果更好吗.md)
- [Claude Code 之父最新访谈：编程已经结束、harness 将消失、Claude Code 将只有 100 行代码、loop 才是未来](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-之父最新访谈编程已经结束harness-将消失claude-code-将只有-100-行代码loop-才是未来.md)

---
