# Netflix Nebula ArchRules: 跨越数千个 Java 仓库的 ArchUnit 规模化实践

> 📊 Level ⭐⭐⭐ | 13.0KB

> **Core insight**: Netflix 通过 Nebula ArchRules 插件将单仓库 ArchUnit 规则扩展为跨 polyrepo 的可共享、可版本化规则库——利用 Gradle Module Metadata 的 variant 选择机制，实现"bundled rule libraries"自动检测和执行，无需每个仓库单独配置。

## 为什么选择 ArchUnit

Netflix 采用 polyrepo 策略，拥有数万个 Java 仓库。JVM Ecosystem 团队构建 Nebula Gradle 插件套件，为这些仓库提供构建逻辑共享、标准构建方式和 artifact 发布能力。但在一次与 library backwards-incompatible change 相关的 incident 后，团队需要更好的 API lifecycle 管理工具。

ArchUnit 是流行的 OSS 库（3.5k stars, 84 contributors），用于在 JUnit suite 中强制执行"架构"代码规则。它使用 ASM（而非 AST）分析实际编译后的 bytecode，这意味着无论代码如何产生，都分析的是实际将运行的代码。这带来了三个 distinctive features：1) Works cross-language (JVM)，不依赖特定语言语法；2) 暴露 builder API 模式，写规则容易；3) 也有 lower-level API 用于编写更复杂的自定义规则。

相比 AST 工具（如 PMD），ArchUnit 分析 bytecode 而非源代码，因此代码无论用何种语言产生都能分析，且 syntactic sugar 不会隐藏应找到的代码。相比自定义规则编写，ArchUnit 提供 type-safe Java code 和 fluent API，有 IDE  guidance，可直接 unit test——而 PMD 的 XPath 规则是原始字符串，没有 IDE 支持。

## ArchRules 架构：规则库插件 + 运行插件

**ArchRules Library Plugin** 添加额外的 `archRules` source set 到 Gradle 项目。在其中可以创建实现 `ArchRulesService` 接口的类，该接口有单一抽象方法返回 `Map<String, ArchRule>`。规则和依赖不会打包到主代码，而是打包成带有 `arch-rules` classifier 的独立 Jar，发布时作为带有 `arch-rules` usage 属性的独立 variant。

**ArchRules Runner Plugin** 允许规则在代码上被评估。对于 bundled rule libraries，runner plugin 会自动检测这些规则并仅在使用该 library 作为依赖的 source sets 中运行。通过 Gradle Module Metadata 下游项目可自动发现和消费这些规则。runner plugin 为每个 source set 创建单独配置，将 `archRules` classpath 与 `runtimeClasspath` 组合，选择 `arch-rules` variant，然后用 ServiceLoader 发现规则定义。

两种规则库 flavor：**Standalone Rule Libraries** 不包含主代码，只有 archRules，用于定义针对代码的规则（如 Core Java APIs 或 OSS 库）或通用规则（如"不要使用标记为 @Deprecated 的代码"）；**Bundled Rule Libraries** 同时包含主代码和 archRules，推荐使用这种方式，因为 runner 能自动检测并只在使用该 library 的 source sets 中运行规则。

## 案例：API Lifecycle 注解追踪

解决原始问题——library 作者如何知道下游项目是否错误使用了他们的 API——团队用 ArchRules 构建了追踪平台。Library 作者编写 ArchRules 来检测注解使用情况，范围限定在他们 library 的 package 内。例如检测"package 外不应使用 deprecated API"的规则：任何 residing outside of the library's package 的类都不应依赖 deprecated 类，或访问 deprecated target。

Netflix 内部 Nebula standard Gradle wrapper 和 plugin suite 在每个项目的 main-branch CI build 上自动启用 ArchRules runner，并向内部 Developer Portal 发送自定义 reporter。这样 library 作者可以轻松看到所有下游消费者使用其 experimental、deprecated 或非 public API 的报告，知道哪些项目会受到影响。

## 规模与效果

Netflix 正在 5000+ 仓库上运行 358 条（还在增加）规则，检测近百万问题。其中约 1000 个是"High" priority 规则（会导致 build 失败）。这使得团队能够快速洞察大型 microservices fleet，识别承载最关键技术债务的区域，从而更容易集中和优先安排工作。

ArchUnit 提供非常具体和详细的失败信息，是自动修复工具的良好输入信号。Netflix 正在探索将确定性解决方案（如 OpenRewrite）和非确定性解决方案（如 LLM）与 ArchRules 结合。配对简单的规则编写和确定性结果的 ArchUnit 与能正确解释结果以解决手头问题的自动修复工具，将是非常强大的组合。

## 关键数据/实践启示

- **ASM/bytecode 而非 AST 分析**：ArchUnit 分析实际运行代码，无视语言差异和 syntactic sugar，这对 polyglot JVM 环境至关重要
- **Gradle Module Metadata variant 选择**：通过 `arch-rules` usage 属性实现规则的独立 variant 发布和下游自动消费，无需 N+1 配置
- **Bundled Rule Libraries 自动检测**：Runner plugin 自动发现 bundled 规则并仅在使用该 library 的 source sets 中运行，实现"规则跟随 library"的精细化执行
- **ServiceLoader 自动发现**：Library plugin 自动生成 service loader registration entry，runner 通过 ServiceLoader 发现规则，无需手动注册
- **5000+ 仓库 / 358 条规则 / 近百万问题检测**：规则规模化后使技术债务可见、可量化、可优先处理
- **自动修复的未来方向**：ArchUnit 的详细失败信息 + OpenRewrite/LLM 自动修复是下一个前沿

## 深度分析

### 1. 双插件架构：规则的生产与消费分离
Nebula ArchRules 把"规则的编写与发布"和"规则的评估与执行"拆成两个独立插件，在构建层面复刻了生产者/消费者解耦。**ArchRules Library Plugin** 管生产侧：为项目新增 `archRules` source set，规则类实现 `ArchRulesService` 接口——它只有单一抽象方法，返回以规则名为键、ArchRule 为值的 Map，这个最小契约把规则定义与执行框架彻底解耦；规则代码与其依赖不进主产物，而是打成带 `arch-rules` classifier 的独立 Jar。**ArchRules Runner Plugin** 管消费侧：为每个 source set 创建独立 configuration，把 `archRules` classpath 与 `runtimeClasspath` 按 `arch-rules` variant 组合，再用 classpath 隔离的 Gradle work action 评估规则，违规结果以二进制序列化落盘供报告层消费。规则由此成为可版本化、经正常依赖解析分发的 artifact，而非各仓库复制粘贴的测试代码——这正是 ArchUnit 原生局限（设计为单仓库 JUnit 套件使用）被补齐的部分。

### 2. 规则即依赖：variant 选择与自动发现机制
整套设计的枢纽是 Gradle Module Metadata 的 variant 选择：规则 Jar 发布时以 `arch-rules` usage 属性成为独立 variant，下游项目经标准依赖解析自动发现并消费规则，几乎零手工接线——library plugin 还会自动生成 ServiceLoader 注册条目，runner 据此发现规则定义。规则库有两种 flavor：**Standalone** 只含规则不含主代码，适合为不属于自己的代码（Core Java API、第三方 OSS 库）或通用规则（如"不要使用标记为 @Deprecated 的代码"）定规矩；**Bundled** 把规则随主库一起发布，规则 scope 到该库自己的 package 和 API。Netflix 明确推荐 bundled 方式：runner 能自动检测这类规则，并只在把该库当作依赖的 source sets 中运行。这个设计把规则维护从平台团队的中央瓶颈转移给 library 作者本人——谁废弃 API，谁就顺带发布监督其使用方式的规则，治理激励被对齐到依赖图的每个节点上。

### 3. API Lifecycle 案例：从事故响应到平台化能力
起点是一次真实事故：某 library 发布了 backward-incompatible 变更，但被删代码其实已废弃多年——真正的问题不是鲁莽变更，而是 library 作者缺乏"下游谁还在用我的 API"的可见性，他们常年不知道何时能安全删除 deprecated 代码。团队先建立注解体系（@Deprecated、@Public、@Experimental，其余 API 默认视为 internal）形式化生命周期阶段，但注解本身回答不了"哪些下游项目用错了"。ArchRules 补上了闭环：作者编写 scope 到自己 package 的规则检测注解误用；内部 Nebula 标准 Gradle wrapper 在每个项目的 main-branch CI build 上自动启用 runner，自定义 reporter 把报告推送至内部 Developer Portal。作者由此确切看到哪些下游消费者在用 experimental、deprecated 或非 public API，从而有底气推进"破坏性"变更——被下游用法阻塞时也能精确定位到具体项目。价值不在单条规则，而在让"废弃→迁移→删除"的每个生命周期决策都有数据支撑。

### 4. 规模效应与自动修复路线图
358 条（还在增加）规则跑在 5000+ 仓库上，检出近百万问题，其中约 1000 个属 High priority（会导致 build 失败）。这个量级让检出结果本身变成一张 fleet 级技术债务地图——最关键债务集中的区域直接浮现，排序和集中投入有了量化依据。ArchUnit 的失败报告足够具体详细，是自动修复工具的强输入信号：Netflix 正在探索 OpenRewrite 这类确定性方案与 LLM 这类非确定性方案的组合，并把失败信息以 IDE inspections 形式呈现列入计划。检测只是便宜的一半，修复才是前沿——规则形态清晰的问题交给确定性重写，其余交给模型解释。再与 [Netflix Real Time Service Topology](https://github.com/QianJinGuo/wiki-public/blob/main/entities/netflix-real-time-service-topology.md) 的运行时拓扑观测结合，"规则定义预期架构、拓扑呈现真实架构"，即可构成检测→告警→修复验证的治理闭环。

## 实践启示

### 1. 微服务 >50 个时：引入自动化架构治理
当微服务数量超过 50 个时，人工架构审查不再可行。引入 ArchRules 类的系统自动检测违规。

### 2. 从最关键的 3-5 条规则开始
不要试图一次性定义完整的架构规则集。从最关键的可执行约束开始（如"服务 A 不能直接调用服务 B 的数据库"）。

### 3. 将架构规则纳入 CI 流水线
架构规则检测应集成到 CI 中——每次提交都验证架构约束，而非事后审查。

### 4. 定期审查规则的误报率
每季度审查告警数据：哪些规则产生最多误报？是否需要调整阈值？规则是否仍反映当前架构决策？

### 5. 结合实时拓扑图形成治理闭环
架构规则 + 实时服务拓扑 = 完整治理：规则定义预期，拓扑展示现实，差异驱动行动。

## 相关实体
- [Netflix Metadata Service Model Lifecycle Graph](https://github.com/QianJinGuo/wiki-public/blob/main/entities/netflix-metadata-service-model-lifecycle-graph.md)
- [Netflix Live Operations Human Infrastructure](https://github.com/QianJinGuo/wiki-public/blob/main/entities/netflix-live-operations-human-infrastructure.md)
- [Netflix Switchboard Lightbulb Model Routing](https://github.com/QianJinGuo/wiki-public/blob/main/entities/netflix-switchboard-lightbulb-model-routing.md)
- [Netflix Druid Interval Aware Caching](https://github.com/QianJinGuo/wiki-public/blob/main/entities/netflix-druid-interval-aware-caching.md)
- [High Throughput Graph Abstraction At Netflix](https://github.com/QianJinGuo/wiki-public/blob/main/entities/high-throughput-graph-abstraction-at-netflix.md)

## 相关引用

→ [原文存档](https://netflixtechblog.com/scaling-archunit-with-nebula-archrules-b4642c464c5a?source=rss----2615bd06b42e---4)

---

