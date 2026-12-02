# Build a highly scalable serverless LangGraph multi-agent system

> 📊 Level ⭐⭐⭐ | 10.2KB

## Build highly scalable serverless LangGraph multi-agent systems in AWS with Amazon Bedrock AgentCore

Generative AI has rapidly evolved from experimental prototypes into systems that are expected to operate reliably in production, at scale, and under real-world performance constraints. As organizations move beyond demos and proofs of concept, they increasingly encounter challenges related to inference latency, scalability, state management, and operational visibility. Building high-performance AI agents today requires more than powerful models and demands an implementation that can deliver consistent performance, preserve context across interactions, and provide deep observability into how agents reason and behave in production.

In this post, we provide a solution to build highly scalable, serverless multi-agent generative AI systems on AWS using [LangGraph Agents](https://www.langchain.com/langgraph) as orchestrators integrated with [Amazon Bedrock AgentCore Memory](https://aws.amazon.com/bedrock/agentcore/) and [Amazon Bedrock AgentCore Observability.](https://aws.amazon.com/bedrock/agentcore/)

Our approach for building highly scalable serverless multi-agent orchestrations combines serverless technologies such as [AWS Lambda](https://aws.amazon.com/lambda/) and [AWS Step Functions](https://aws.amazon.com/step-functions/). These services can be used by developers to build LangGraph agents that scale automatically, respond to events in real time, and remove infrastructure management. This makes them ideal for dynamic, bursty agent workloads. By combining these services, you can orchestrate complex multi-tool agent workflows with durable state management, retries, and fine-grained cost control.

LangGraph's explicit graph-based execution model enables deterministic coordination, parallelism, and conditional routing between agents, making complex multi-agent workflows more straightforward to reason and debug. By separating orchestration logic from agent behavior, you can use LangGraph to add, remove, or evolve specialized agents independently while maintaining a clear, auditable execution path. This is especially valuable for production systems that require predictable behavior, extensibility, and structured control over multi-agent reasoning.

AgentCore Observability extends these capabilities by providing detailed visibility into each invocation, capturing model inputs/outputs, latency, and tool-chain metrics across distributed serverless components. Integrated memory services from AgentCore Memory enable agents to maintain short-term conversational context and long-term knowledge across sessions.

## Solution overview

Our serverless LangGraph and AgentCore based multi-agent orchestration system solution is a generative AI-powered multi-agent campaign review system that orchestrates human reviews using diverse personas that enable marketing campaigns to resonate authentically with target audiences while maintaining legal alignment and brand s

## 深度分析

### 1. 有状态图与无状态运行时的分层

LangGraph 将系统建模为有状态执行图：每个节点对应一个离散的 Agent 函数（persona 评审、合规验证、反馈合成），边定义步骤间的控制流；orchestrator 作为监督图负责路由执行、为专用 Agent 触发并行分支并聚合输出。这张有状态图运行在 Lambda 的无状态托管运行时之上，Step Functions 则补足持久状态管理与重试语义，形成"图语义在框架层、弹性与持久性在云服务层"的分工。Lambda 实例可随时回收而不丢失工作流进度，因为状态由图与外部服务承载而非进程内存——这与 [Langgraph State Machine Under The Hood](https://github.com/QianJinGuo/wiki-public/blob/main/entities/langgraph-state-machine-under-the-hood.md) 对图状态机制的分析互为印证。显式图还带来确定性协调、并行与条件路由，使复杂工作流更易推理和调试；编排逻辑与 Agent 行为分离后，可独立增删或演进专用 Agent 而不扰动可审计的执行路径。

### 2. 弹性、成本与延迟的三角权衡

Serverless 的价值集中在 bursty 负载：Lambda 自动伸缩、实时事件响应、免基础设施管理，API Gateway 把 orchestrator 能力封装为 REST 接口。按调用计费带来细粒度成本控制，但 orchestrator 与 agents 打包进同一个 Docker 镜像 引入冷启动延迟：镜像拉取与 LangGraph 初始化落在请求路径上，对三个并行 Agent 的首字节延迟有放大效应。预置并发或镜像瘦身可缓解，代价是偏离纯按用量计费——这一权衡原文未量化，落地前需实测。

### 3. 共享记忆与可观测性作为生产化前提

AgentCore Memory 承担两个用途：跨独立 Agent 运行的共享记忆，以及多轮对话的上下文与历史存储。AgentCore Observability 在 CloudWatch 内提供 traces、session count、latency、duration、token usage、error rates 的实时遥测，并支持检查执行路径、审计中间输出、定位性能瓶颈。在三分支并行的图里，一次失败可能落在任意分支，没有 span 级追踪就无法区分模型质量、工具超时与编排错误；这正是 [Llm Observability 4 Layer Model](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/llm-observability-4-layer-model.md) 分层诊断思路的用武之地。按 invocation 捕获模型输入/输出与工具链指标的观测方式，正是为跨分布式 serverless 组件的链路归因而设计。

### 4. Fan-Out/Aggregate 编排与模式可复制性

三个专用 Agent 构成典型 fan-out/aggregate：persona reviewer 从多人口视角并行产出 resonance scoring，validator 校验法律对齐与品牌准则，finalizer 聚合反馈形成可执行建议，前端轮询并增量展示结果。该结构与 [Agent Orchestration Patterns](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agent-orchestration-patterns.md) 描述的模式一致；DynamoDB persona 表把角色配置外置为数据，使图拓扑与评审策略解耦。注意原文两处把实现称作 "Strands agents"，与全文 LangGraph 叙述冲突，应视为模板改写残留，引用其架构结论时以 LangGraph 表述为准。作者将这套组合定位为可复用的企业级模式。

## 实践启示

### 1. 优先采用显式图模型管理多 Agent 依赖

在构建多 Agent 系统时，应使用 LangGraph 这类显式图执行模型而非隐式链式调用。图模型的节点-边表示使得条件路由、并行分支和执行路径审计变得直接。对于需要 deterministic 行为和可审计性的生产系统，这种显式建模方式是必要的。

### 2. 为 Agent 运行时配置多层次可观测性

生产环境部署必须包含完整的可观测性层：模型输入/输出捕获、执行路径追踪、延迟分解、token 成本追踪。AgentCore Observability 集成的 CloudWatch 指标提供了这一能力。没有这种可见性，分布式多 Agent 系统的性能瓶颈和问题根因几乎无法定位。

### 3. 利用 DynamoDB 实现 Persona Table 的跨会话持久化

方案使用 DynamoDB 存储 persona 配置数据，这为 Agent 提供了结构化的持久化存储层。在设计多 Agent 系统时，应提前规划哪些状态需要跨会话持久化（如用户偏好、角色配置），并选择合适的存储后端。DynamoDB 的键值模型适合 Agent 运行时的高频读写模式。

### 4. 设计时应考虑基础设施即代码

该方案使用 AWS SAM 进行基础设施部署，这在团队协作和可重复部署方面是关键实践。对于生产级 Agent 系统，基础设施代码化（SAM、Terraform 等）应该作为初始架构设计的一部分，而非事后补充。这确保了开发、测试、生产环境的一致性。

### 5. 评估容器化与无服务器的权衡

Docker 容器化提供了移植性但引入了冷启动问题。在选择部署架构时，如果 Agent 工作负载具有明显的波峰波谷特性，纯 serverless（Lambda）可能是更好的选择；如果需要更精细的运行时控制或长时运行任务，容器化则更合适。也可以考虑混合策略——核心编排使用容器，工具执行层使用 Lambda。

## 相关实体
- [构建基于多智能体架构的深度思考交易系统](https://github.com/QianJinGuo/wiki-public/blob/main/entities/构建基于多智能体架构的深度思考交易系统.md)
- Anthropic Multi Agent Research System
- [Scalable Voice Agent Design With Amazon Nova Sonic Multi Agent Tools And Session](https://github.com/QianJinGuo/wiki-public/blob/main/entities/scalable-voice-agent-design-with-amazon-nova-sonic-multi-agent-tools-and-session.md)
- [Netflix Real Time Service Topology](https://github.com/QianJinGuo/wiki-public/blob/main/entities/netflix-real-time-service-topology.md)

→ [原文存档](https://aws.amazon.com/blogs/machine-learning/build-highly-scalable-serverless-langgraph-multi-agent-system/)

---
