# Netflix Switchboard → Lightbulb: 百万请求/秒 ML 模型路由架构演进

> 📊 Level ⭐⭐⭐ | 14.6KB

> **Core insight**: Netflix ML serving 的核心挑战是区分 model serving（端到端工作流执行）和 model inference（单一 scoring 函数），Switchboard 作为强制入口点处理 1M req/s 的上下文感知路由，但引入单点和延迟问题，最终演化为 Lightbulb（将路由元数据与实际请求路径解耦）+ Envoy 代理。

## 背景：Netflix 的模型定义

在 Netflix，ML model 的定义与 typical inference 不同。Model inference 通常只关注 `infer(features) -> score` 能力，而 Netflix 的"model"是封装了 pre-processing、post-processing、feature computation logic 和 optional ML-trained component 的 self-contained workflow。端到端执行这个工作流被称为 model serving。

这种更高层次的抽象意味着：调用服务只需提供标准请求上下文（如 userId、country、device）和相关领域上下文（如要排名的 titles 或 fraud detection 的支付交易），model 自己计算 features 并在执行流中执行 inference。客户端被屏蔽于 model selection 和 execution 之外，允许 model architecture 和 data inputs 演进而无需客户端协调。

## Switchboard：集中式路由抽象

标准 out-of-the-box API Gateway 解决方案（如 AWS API Gateway 或 standalone Service Mesh proxy）无法满足 Netflix 的需求——需要与 Netflix experimentation platform 一级集成、暴露 gRPC endpoints 到客户端、使用丰富的领域特定上下文进行路由定制。Switchboard 作为 mandatory interface 成为所有客户端访问模型的单一入口点，执行上下文感知路由并对模型输入应用配置的上下文富化。

Switchboard 提供的关键能力：1) **Common Client Abstraction**——单一联系点处理所有客户端 model needs，新 ML 应用无需新的服务依赖或客户端；2) **Context-Aware Routing**——基于用户当前 device、locale、ranking surface type 或当前 A/B test 进行路由；3) **Dynamic Traffic Splitting**——支持 canary deployment 和 experimentation 的实时流量分割；4) **Model Versioning and Lifecycle Management**——通过 shadow mode testing 和 instant rollback 管理并发 model versions。

Switchboard Rules 是 model researchers 定义与 objective 关联的模型的 主要 UX——用 JavaScript configuration 表达，通常产生 JSON 文件，主要指定：default model for a given Objective、A/B experiments 配置及其对应模型、逐步将流量转移到新模型的定制。

## Switchboard 的挑战

随着系统规模增长，Switchboard 设计暴露出三个问题。首先是**单点故障**——Switchboard 处于关键请求路径上，其故障会降级或禁用多个 ML-powered experiences，成为共享依赖。其次是**额外延迟**——Switchboard 在请求路径中添加 10-20ms 延迟（来自 serialization-deserialization 操作），这对延迟敏感客户端造成用户体验影响。第三是**客户端灵活性降低**——Switchboard 模糊了客户端请求来源的可见性，使真实流量与 artificial traffic 的日志区分困难，tenant 隔离和测试流量隔离变得复杂。

## Lightbulb：解耦式路由

Lightbulb 的核心设计原则是**将 Switchboard 的职责拆分**：把与路由相关的配置从直接请求路径中移除，同时保留 Switchboard 的关键特性。

关键设计变化：1) **从请求路径移除路由服务**——虽然路由规则变更不频繁，但保持一致性需要成本并增加可用性风险；2) **分离模型输入和请求元数据**——当请求 payload 很大时，在 Switchboard 中 deserialize 再 re-serialize 以做出路由决策是延迟和服务成本的重要来源；3) **更好的路由层隔离**——多 tenants 合并到单一路由集群存在错误传播风险和不同延迟要求的挑战。

Lightbulb 将 Switchboard Rules 针对 Objective 的配置拆分为两个不同的集合：**Model Serving Configuration**（确定请求时应使用哪个模型及其所需元数据）和 **Routing Rules**（给定要服务的模型，告诉请求应该路由到哪个 VIP）。

## Lightbulb + Envoy 数据平面

Netflix 所有 egress 通信都使用 Envoy，已经可以根据配置将请求路由到不同集群（VIP）。但 Envoy 缺少做出路由决策所需的信息，也无法在请求 body 中富化 A/B testing 模型变体所需的额外服务参数。Lightbulb 填补了这个空白。

Data plane 流程：1) Lightbulb 消费包含 use-case 信息的最小请求上下文，提供路由所需的元数据映射到 Envoy 层；2) Lightbulb 将请求上下文解析为 routingKey 配置和 ObjectiveConfig（包含 model id 和其他请求特定配置）；3) routingKey 被添加到 headers 供 Envoy proxy 消费，ObjectiveConfig 参数由客户端添加到请求本身（避免请求 headers 膨胀）；4) 实际请求路由由 Envoy proxy 执行，它有将 routingKey 映射到运行模型的集群 VIP 的元数据。

因为 routingKey 在 header 中，这个决策可以以最小开销做出。这些变化保留了 Switchboard 的优势（单一集成点、从 use case 抽象 model id、上下文感知路由），同时解决了随着时间推移观察到的挑战。

## 关键数据/实践启示

- **Model serving ≠ Model inference**：Netflix "model" 是封装了 pre/post-processing 和 feature computation 的端到端工作流，这决定了 routing 抽象层的设计
- **Objective 作为解耦原语**：Objective 是 serving platform 对特定业务 use case 的枚举名称（如 ContinueWatchingRanking），解耦了客户端与具体模型
- **Switchboard Rules 的实验配置与 serving platform 代码解耦**：独立发布周期、Gutenberg 系统提供灵活 pub-sub 架构支持版本化、动态加载和轻松回滚
- **Lightbulb 将路由元数据从请求路径移除**：routingKey 进 header（轻量）、ObjectiveConfig 进请求 body（避免序列化开销），实际路由由 Envoy 执行
- **1M req/s 规模**：Netflix ML serving 平台服务数百模型类型和版本，netting 1M 请求/秒

## 深度分析

### 1. 路由决策的位置：集中式代理与元数据服务的权衡

Switchboard 与 Lightbulb 的本质分歧不在"要不要路由层"，而在**路由决策发生在请求路径的哪一点**。Switchboard 把决策做在数据路径内部：客户端请求先进入代理层，由它查询 experimentation platform 的 cell allocation、解析规则、选出模型，再把 payload 转发到目标集群。这个设计买到了最强的控制力——作为 mandatory interface 的单一入口点可以统一做上下文富化、client rate limits 和中心化并发管控——但代价是每一次请求（在 1M req/s 量级下）都要为"决策"本身付出 10-20ms 的 serialization-deserialization 税，而且决策组件自身成了全体 ML 体验的共享依赖。Netflix 之所以自建而非复用 AWS API Gateway 或 service mesh proxy，正是因为通用网关没有与 experimentation platform 的一级集成、gRPC 端点暴露和基于丰富领域上下文的定制路由能力。

Lightbulb 的解法是把"决策"与"转发"拆开：决策前置为一次轻量的元数据解析，转发交还给已有的 egress 基础设施。这个模式与 [Cursor Router Production Model Routing 2026](https://github.com/QianJinGuo/wiki-public/blob/main/entities/cursor-router-production-model-routing-2026.md) 中"路由器只做元数据判定、请求直连目标"的生产化路径同构——当路由层从数据路径退化为控制路径，延迟与可用性风险同时消失；但系统也失去了在请求路径上"顺手"完成上下文富化的能力，富化职责被迫转移给客户端，这正是权衡的真实形状：没有免费的解耦，只有责任的重新分配。

### 2. Envoy 数据平面耦合：header 与 body 的分工

Lightbulb 最精妙之处在于它对 Envoy 能力边界的精确认知。Envoy 本就承载 Netflix 全部 egress 通信，具备按配置把请求路由到不同集群（VIP）的能力——它缺的只有两样：做出路由决策所需的上下文信息，以及为 A/B 模型变体向请求注入额外 serving 参数的能力。Lightbulb 恰好只补这两样，其余全部复用。

补法上的不对称值得细看：routingKey 放进 **header**——Envoy 的路由匹配原生作用于 header，判定开销最小；ObjectiveConfig（model id 与请求级配置）由客户端放进 **body**——既避免 header 膨胀，也避免大 payload 在中间层被反序列化再序列化。这实际上重划了职责边界：Lightbulb 负责"请求上下文 → routingKey + ObjectiveConfig"的解析（控制面语义），Envoy 负责"routingKey → 集群 VIP"的映射（数据面转发），客户端负责携带模型执行参数。三层各自只持有自己需要的最小信息——这是把 Switchboard 的"上帝接口"拆解为最小知识协议的教科书案例，也解释了为什么拆分后仍能保住单点集成、model id 抽象与上下文感知路由这三个核心优势。

### 3. 运营失败模式：两代架构的因果链

从 raw 中可以还原一条清晰的失败模式因果链。第一代是 Switchboard 在请求路径上的三个显性病灶：**单点故障**（无意的 bug 或 noisy neighbor 的过量流量可能切断所有 serving host 的访问）、**10-20ms 延迟叠加尾延迟放大**（对延迟敏感的客户端直接造成端侧超时）、**真实流量与 artificial traffic 难以区分**（模型训练数据被污染，tenant 隔离与测试流量隔离需要持续的定制化 MLOps 开销）。Lightbulb 的三个设计选择与之一一对应：把路由服务移出请求路径消灭单点与 fallback 僵化，让 payload 不再穿过路由层消灭序列化成本，按 tenant 隔离路由层消灭错误传播——一个 tenant 的问题请求洪峰不再能级联拖垮其他 use case。

但解耦制造了新的失败模式：Lightbulb 从请求路径消失后，客户端成了路由逻辑的最终执行者，因此 raw 明确把 "Fallback and client-side caching in case of failures" 列入必须保留的关键特性——元数据服务不可用时，客户端必须能凭缓存的 routingKey/ObjectiveConfig 继续服务。这是解耦架构的经典代价：中心化的"宕机"被转换为分布式的"陈旧"（staleness），一致性保证从代理层的强制同步，降级为客户端缓存的新鲜度管理。

### 4. 配置分叉与通用路由问题的收敛

Objective 的规则被拆成 **Model Serving Configuration**（请求时用哪个模型及所需元数据）与 **Routing Rules**（该模型在哪个 VIP）。这次拆分把原本耦合在一套 JavaScript 规则产物里的"选什么"与"在哪"分离为两个可独立演化的配置面：模型迭代不再牵动集群拓扑，集群/VIP 迁移不再牵动研究者——它本质上是把模型生命周期管理与网络拓扑管理解耦成两个正交轴。对比 [Ibm Research Model Routing Optimization 2026](https://github.com/QianJinGuo/wiki-public/blob/main/entities/ibm-research-model-routing-optimization-2026.md) 的多目标路由优化与 [In House Llm Serving At Netflix](https://github.com/QianJinGuo/wiki-public/blob/main/entities/in-house-llm-serving-at-netflix.md) 的自建 serving 栈，行业正在收敛到同一判断：路由基础设施的核心价值是让"模型迭代速度"与"基础设施稳定性"解耦。Netflix 的 Switchboard → Lightbulb 演进为此提供了一个 1M req/s、数百模型类型规模下的完整实证路径。

## 实践启示

### 1. 多模型环境：引入路由层而非手动选择
如果你的组织使用 2+ 个 LLM，引入路由层自动化模型选择——手动选择不可扩展且容易出错。

### 2. 路由策略应反映业务优先级
成本敏感场景：默认路由到弱模型，仅对高复杂度请求升级；质量敏感场景：默认路由到强模型，仅对简单请求降级。

### 3. 用 A/B 测试验证路由策略
对比不同路由策略的成本/质量/延迟，用数据驱动调优——不要凭直觉设置路由规则。

### 4. 监控路由准确率
追踪"被路由到弱模型的复杂请求"和"被路由到强模型的简单请求"的比例——这两个指标衡量路由质量。

### 5. 模型路由是降本增效的快速胜利
在多模型环境中，路由优化通常比模型微调更快见效——先优化路由，再考虑精调。

## 相关实体
- [Netflix Metadata Service Model Lifecycle Graph](https://github.com/QianJinGuo/wiki-public/blob/main/entities/netflix-metadata-service-model-lifecycle-graph.md)
- [Netflix Live Operations Human Infrastructure](https://github.com/QianJinGuo/wiki-public/blob/main/entities/netflix-live-operations-human-infrastructure.md)
- [Netflix Nebula Archrules](https://github.com/QianJinGuo/wiki-public/blob/main/entities/netflix-nebula-archrules.md)
- [Netflix Druid Interval Aware Caching](https://github.com/QianJinGuo/wiki-public/blob/main/entities/netflix-druid-interval-aware-caching.md)
- [High Throughput Graph Abstraction At Netflix](https://github.com/QianJinGuo/wiki-public/blob/main/entities/high-throughput-graph-abstraction-at-netflix.md)

## 相关引用

→ [原文存档](https://netflixtechblog.com/state-of-routing-in-model-serving-16e22fe18741?source=rss----2615bd06b42e---4)

---

