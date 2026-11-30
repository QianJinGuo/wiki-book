# 使用Amazon EMR Serverless Storage简化运维节省成本 | 亚马逊AWS官方博客

> 📊 Level ⭐⭐⭐ | 9.3KB

## 概述
使用Amazon EMR Serverless Storage简化运维节省成本 by awschina on 16 12月 2025 in Analytics Permalink Share 一、前言 我们知道Spark作业在运行过程中需要临时存储来保存计算过程中产生的Shuffle数据，具体为每个作业的配置多大的存储空间来保存Shuffle数据，在作业运行之前我们不容易评估，由于可能的数据倾斜我们可能还要为Executor配置更多的存储。由于Shuffle数据的存在，Spark DRA(Dynamic Resource Allocation)在容器中运行时没有External shuffle service(非ON YARN调度，而是在比如k8s/EMR Serverless)并不能很好的工作，因为Shuffle数据可能会被作业的其它的Stage引用，如果释放Executor会造成Shu

## 核心技术
Amazon Web Services (AWS)

## 来源
> [AWS China Blog 原文](https://aws.amazon.com/cn/blogs/china/using-amazon-emr-serverless-storage-to-simplify-operations-and-reduce-costs/)

## 深度分析
**EMR Serverless Storage 解决的是 Spark 在 Serverless 环境下 Shuffle 数据管理的核心挑战**。传统 Spark 作业运行需要配置临时存储来保存 Shuffle 数据，但在 EMR Serverless（非 YARN 调度环境，如 K8s）中，由于没有 External Shuffle Service，Spark DRA（Dynamic Resource Allocation）无法正常工作——释放的 Executor 可能被 Shuffle 数据的后续 Stage 引用，导致任务失败。
**EMR Serverless Storage 的本质是将 Shuffle 数据管理从用户配置转变为平台能力**。传统方式需要用户在作业运行前评估 Shuffle 数据规模并配置足够的临时存储，但数据倾斜等因素使得准确评估非常困难。EMR Serverless Storage 平台自动管理这些数据，按需分配和释放，用户无需操心存储配置。
**这种设计让 EMR Serverless 真正成为"Serverless"**。传统 EMR 仍然需要用户理解集群概念、实例类型、存储规划等底层细节。EMR Serverless 将这些复杂性抽象掉，用户只需要提交 Spark 作业，平台负责所有底层资源管理。这对于只想用 Spark 做数据处理而不愿运维集群的团队是重大利好。
**成本优化是 Serverless 存储的附加收益**。传统方式配置的临时存储往往是峰值需求，而实际运行中大部分时间这些存储是空闲的。EMR Serverless Storage 按实际使用计费，避免了为闲置资源付费的问题。

### 存储层成本机制：收益随 Shuffle 体量非线性放大

TPCDS-3TB 基准（105 条 SQL，相同初始资源且开启 DRA 对比）的总体数字是成本节省 15.5%、时间基本持平，但收益分布极不均匀：Shuffle 数据量在 10–100GB 的 20 条 SQL 平均省 13.32% 成本、6.5% 时间；100–200GB 的 3 条 SQL 平均省 55.16% 成本、25.35% 时间；而 10GB 以下的查询没有明显优势。背后的机制是"峰值预留 vs 按需付费"的差值：对比组每个 Executor 使用默认的 20GB 本地存储（免费但按峰值固定占用），Shuffle 体量越大，为数据倾斜和峰值预留的冗余越多，Remote Shuffle 按量计费的相对优势就越大。10GB 是这组测试得出的经验阈值，而非产品文档承诺——在自己的作业上仍需按实际 Shuffle 体量验证。

### 与自管方案的权衡：DRA 效率 vs 新增硬限制

在 YARN 上，External Shuffle Service 使 Executor 与 Shuffle 数据解耦，DRA 可以放心释放资源；在 K8s / EMR Serverless 这类非 YARN 环境中没有该服务，Spark 只能靠 shuffle tracking 加超时回收来近似，本质是保守的 GC 式策略，资源释放慢。EMR Serverless Storage（EMR 7.12+ 推出）把 Shuffle 变成与 Executor 生命周期彻底解耦的远程存储，DRA 因此可以更激进地缩容，资源更快归还、成本更快下降。这笔收益对应明确的代价清单：截至 2025-12 仅 EMR Serverless 支持（EMR on EC2、EMR on EKS 均暂不支持），单作业中间结果上限 200GB、超出直接报错，且不支持 1 或 2 vCPU 的 worker 配置——超大 Shuffle 作业和极小规格作业都落在适用范围之外。

### 运维简化的真实边界：省掉估算，换来量化

它简化的是"为未知峰值估算磁盘"这一件事，而不是所有调优。用户不再需要预估 Shuffle 规模、为数据倾斜多配存储，这是从配置负担到平台能力的转移；但迁移决策本身引入了新的分析工作——必须先量化现有作业的 Shuffle 体量才能判断是否值得迁移。文章给出的可操作路径是：通过作业的 s3MonitoringConfiguration.logUri 把 Spark event log 落到 S3，解析 SparkListenerTaskEnd 事件中的 Shuffle Read/Write 指标并按作业聚合（官方提供了并行解析脚本）；更进一步可将 Spark Event Log MCP 接入 AI CLI 工具，自动生成包含性能与 Shuffle 分析的 HTML 报告。也就是说，"无需配置存储"的前提是先建立一套 Shuffle 观测能力，这部分运维成本只是换了形态，并未消失。

## 实践启示
1. **迁移前评估作业的 Shuffle 模式**：如果现有 EMR 作业重度依赖 Shuffle，迁移到 EMR Serverless 时需要验证 Storage 模式是否满足需求。建议先在非生产环境测试关键作业的 Shuffle 行为。
2. **关注 DRA 配置的变化**：EMR Serverless 环境下 DRA 的行为可能与 YARN 环境不同。建议重新评估 DRA 配置，必要时调整策略以适应新的 Shuffle 数据管理机制。
3. **作业配置调优思路需要更新**：传统 EMR 的存储配置经验可能不适用 Serverless 环境。需要建立新的调优方法论，关注作业本身的效率而不是底层资源分配。
4. **成本监控仍然重要**：虽然 Serverless 减少了资源浪费的可能性，但 Serverless 计费模式下的成本监控和告警仍然必要。需要建立基于作业执行时间和数据量的成本基线。
5. **与现有数据湖架构的集成**：EMR Serverless Storage 需要与 S3 等对象存储配合使用。建议检查现有数据湖架构是否与 EMR Serverless 的数据路径兼容。
6. **长期来看，Serverless 是大数据平台的方向**：随着云原生技术的成熟，运维复杂度会进一步降低。建议在架构规划时考虑 Serverless 优先策略，将集群管理作为临时方案而非长期架构。

## 相关实体
- [CI&amp;T基于 Amazon Bedrock AgentCore 与 OpenClaw 的企业级智能运维最佳实践 | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/ci-t-based-on-amazon-bedrock-agentcore-openclaw-enterprise-intelligent-operations-best-practices.md)
- [AI Agent 的迁移与现代化 — 使用 Amazon Bedrock AgentCore 将 OpenClaw 从单机改造为多租户 Serverless 架构 第三篇 | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/using-amazon-bedrock-agentcore-openclaw-multi-3.md)
- [AI Agent 的迁移与现代化 — 使用 Amazon Bedrock AgentCore 将 OpenClaw 从单机改造为多租户 Serverless 架构 第六篇 | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/using-amazon-bedrock-agentcore-openclaw-multi-6.md)
- [AI Agent 的迁移与现代化 — 使用 Amazon Bedrock AgentCore 将 OpenClaw 从单机改造为多租户 Serverless 架构 第四篇 | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/using-amazon-bedrock-agentcore-openclaw-multi-4.md)
- [基于 MIG 技术在 Amazon SageMaker HyperPod 上实现 GPU 虚拟化的最佳实践 | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/gpu-virtualization-using-mig-technology-on-amazon-sagemaker-hyperpod.md)

→ [原文存档](https://aws.amazon.com/cn/blogs/china/using-amazon-emr-serverless-storage-to-simplify-operations-and-reduce-costs/)

- [AI Agent 的迁移与现代化 — 使用 Amazon Bedrock AgentCore 将 OpenClaw 从单机改造为多租户 Serverless 架构 第一篇 | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/using-amazon-bedrock-agentcore-openclaw-multi-1.md)

---
