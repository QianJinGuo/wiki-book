# AI Agent 的迁移与现代化 — 使用 Amazon Bedrock AgentCore 将 OpenClaw 从单机改造为多租户 Serverless 架构 第六篇 | 亚马逊AWS官方博客

> 📊 Level ⭐⭐⭐ | 11.8KB

## 概述
AI Agent 的迁移与现代化 — 使用 Amazon Bedrock AgentCore 将 OpenClaw 从单机改造为多租户 Serverless 架构 第六篇 by awschina on 08 5月 2026 in Migration Transfer Services Permalink Share 摘要：基于 AWS 示例项目，展示如何将 OpenClaw 迁移为基于 Amazon Bedrock AgentCore 的多租户 Serverless 架构。全系列 6 篇，涵盖 Replatform 与 Refactor 两种策略。本篇为第六篇：清理资源与总结展望，删除部署资源、迁移前后对比回顾，以及进一步探索方向。 目录 01 十、清理资源 02 十一、总结与展望 十、清理资源 部署完成后，建议删除所有资源避免持续产生费用。 第一步：删除 AgentCore Runtim

## 核心技术
Amazon Bedrock AgentCore、Strands Agent SDK、OpenClaw、MCP Server、OpenClaw、Amazon Bedrock

## 来源
> [AWS China Blog 原文](https://aws.amazon.com/cn/blogs/china/using-amazon-bedrock-agentcore-openclaw-multi-6/)

## 深度分析
**这是 OpenClaw 从单机到多租户 Serverless 架构迁移系列文章的第六篇，也是收尾篇**。前五篇分别覆盖了迁移策略（Replatform vs Refactor）、架构设计、租户隔离、运行时配置等，本篇聚焦于资源清理与整体复盘。这六篇系列构成了一套完整的"AI Agent 现代化改造方法论"，从评估、设计、落地到收尾清理。
**Replatform 与 Refactor 两种策略代表了不同的现代化路径**。Replatform 是将现有系统迁移到托管服务（如把 EC2 上的 OpenClaw 迁到 AgentCore），保留应用架构不变；Refactor 则是借迁移机会重新设计架构，利用云原生特性（如多租户 Serverless）。前者风险低、周期短；后者收益大但复杂度高，选择取决于业务优先级、团队能力和时间窗口。

### 六维对照表：混合策略是"按维度"分配的，不是"按项目"分配的
原文最有价值的产出是一张迁移前后对照表，六个维度逐一标注了策略：运行环境从 VPS 单进程 gateway 换成 AgentCore Runtime 的按会话 microVM（Replatform）；用户隔离从共享进程与文件系统改为"每用户独立 microVM + STS 限定范围临时凭证"（Refactor）；数据持久化从本地 ~/.openclaw/ 改为 S3 工作区同步、按用户前缀隔离（Refactor）；安全、监控、扩缩容三维整体走 Replatform：VPC/KMS/Guardrails/Secrets Manager 托管组合、CloudWatch Dashboard + X-Ray + Token 统计、按会话自动扩缩。

这张表揭示了一个容易被忽略的判断粒度问题：混合迁移的决策单位不是"整个项目选一种策略"，而是"每个维度单独评估"。原文的分界线清晰：托管服务能直接替换的（运行环境、安全、监控等）走 Replatform，必须重新设计架构的（多租户隔离、数据持久化、消息路由）才走 Refactor。对照这张表，真正需要改造的只有隔离和持久化两处，其余四维都是"换托管实现、不动应用逻辑"，工作量可控。

值得注意的是，隔离维度的改造与 Runtime 的 Per-Session microVM 模型强绑定：单进程共享文件系统的安全边界，被"一会话一微型虚拟机 + 限时临时凭证"取代，隔离能力由运行时层而非应用层提供。Runtime 隔离模型详见 [AgentCore Runtime 深度解析](https://github.com/QianJinGuo/wiki-public/blob/main/entities/amazon-bedrock-agentcore-runtime-deep-dive-and-scenario-analysis.md)，池化共享与租户独占的取舍见 [AgentCore 多租户池模型](https://github.com/QianJinGuo/wiki-public/blob/main/entities/shared-infrastructure-isolated-tenants-pool-model-multi-tenancy-with-amazon-bedrock-agentcore.md)。

### 清理阶段的"长尾资源"：IaC 的删除并不对称
收尾流程给出了明确的顺序依赖：先执行 `agentcore destroy --agent openclaw_agent` 删除 Runtime，再执行 `cdk destroy --all` 一次性删除全部 8 个 CDK Stack——顺序颠倒会因依赖关系导致删除失败。但真正值得注意的是第三步：S3 桶、KMS 密钥、DynamoDB 表等资源设置了 RETAIN 保留策略以防误删数据，Stack 删除后它们会原地保留，必须逐个到控制台手动清理：S3 用户文件桶（先清空再删）、openclaw-identity 与 TokenUsageTable 两张表、openclaw/secrets 别名下的 KMS 密钥、ECR 镜像仓库、Secrets Manager 的 openclaw/* Secret、/openclaw/* 与 /aws/bedrock/* 日志组。

这里有个运维层面的结构性事实：IaC 让"创建"完全自动化，但"删除"因安全默认值（RETAIN、KMS 密钥 7-30 天排队期）而是半自动的。清理成本并非迁移专属——任何采用 IaC 加数据保护默认策略的体系都会在生命周期末端遇到这段"长尾"。结论：RETAIN 资源应在创建时就登记进清理清单，而非等 Stack 删完才发现还剩计费资源。

### 延展旋钮：Serverless 成本模型的三类调节参数
"进一步探索"部分实际是一张后续路线图，其中三个成本旋钮尤其有信息量：cdk.json 里的 session_idle_timeout（缩短空闲超时以减少 microVM 运行时间）、subagent_model_id（让子代理使用更便宜的模型）、daily_token_budget（更严格的预算告警）。三者分别作用于会话时长、模型档位和用量上限三个正交维度，说明 Serverless 多租户的成本优化是架构参数问题，而非单机时代"VPS 月费固定"式的商务问题。

能力延展方面，项目预留了 Slack、Discord、WhatsApp 的 Secret 槽位，Router Lambda 已内置 Slack HMAC 签名验证；Guardrails 规则可在 guardrails_stack.py 中按行业调整，含 PII 处理在 ANONYMIZE 与 BLOCK 间的动作选择；已有用户的 ~/.openclaw/ Markdown 文件（MEMORY.md、USER.md 等）可直接上传到 S3 用户桶对应前缀迁移；多区域部署为每个区域设独立工作目录与 TARGET_REGION，Dashboard 名带区域后缀避免冲突。这些设计点表明，方案在收尾时已把"迁移后的演进"当作一等公民。

### 方法论的可迁移性：7R 框架在开源 Agent 上的落地
收尾篇把整个系列提炼为五条可复用经验：用 7R 框架分析开源项目迁移策略；AgentCore Runtime 以 Per-Session microVM 实现多租户隔离；用 CDK 编排多 Stack 实现基础设施即代码；混合策略在关键维度针对性改造、复用已有应用逻辑；工作区数据（MEMORY.md、USER.md 等）从本地磁盘到 S3 的持久化路径。

这套方法论不限于 OpenClaw。任何"单机单进程 + 本地状态"的开源 Agent 都面临同样四步：按维度评估、区分可替换与需重构、用 IaC 编排部署、清理时处理 RETAIN 长尾。六维对照表可当评估模板复用。若按会话 microVM 成本模型与负载特征不匹配，系列之外还有 ECS Fargate 路线对照实践（[OpenClaw 第七篇：ECS Fargate Graviton](https://github.com/QianJinGuo/wiki-public/blob/main/entities/openclaw-multi-7-ecs-fargate-graviton.md)）以及 microVM 与 Lambda 的取舍分析（[Lambda microVM 与 AgentCore 对比](https://github.com/QianJinGuo/wiki-public/blob/main/entities/lambda-microvms-vs-bedrock-agentcore-ai-agent-comparison.md)）可供交叉参考；OpenClaw 本体架构见 [OpenClaw 架构](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/openclaw-architecture.md)，系列上一篇见 [第五篇](https://github.com/QianJinGuo/wiki-public/blob/main/entities/using-amazon-bedrock-agentcore-openclaw-multi-5.md)。

## 实践启示
1. **迁移前做充分的架构评估**：参考系列文章第一篇的评估框架，明确当前系统的瓶颈、迁移目标、团队能力和时间窗口，再决定采用 Replatform 还是 Refactor。
2. **多租户设计要考虑"隔离"的多个层次**：不仅仅是计算和存储的隔离，还包括权限、成本、监控等。建议在设计阶段就将隔离作为核心需求而非事后添加的约束。
3. **建立资源生命周期清单**：每次部署新资源时，记录其用途、创建时间和预期保留期限。这可以大幅简化后续的清理工作，也能避免"无人知道这个资源是否还在使用"的困境。
4. **迁移完成后立即清理过渡资源**：不要等到季度审计时才想起来清理。迁移过程中的临时资源（如过渡数据库、测试用的 Bedrock 实例）如果不及时清理，会持续产生费用。
5. **保留迁移过程的文档**：

   - 本系列文章本身就是很好的复盘素材，可以作为团队知识沉淀
   - 包括踩坑记录、配置决策、测试结果等
   - 这些文档对后续的架构演进和新人 onboarding 都有价值
6. **关注成本监控的持续性**：多租户 Serverless 的成本模型与单机部署有显著差异。建议在迁移完成后建立租户级别的成本监控，及时发现异常消费模式。

## 相关实体
- [AI Agent 的迁移与现代化 — 使用 Amazon Bedrock AgentCore 将 OpenClaw 从单机改造为多租户 Serverless 架构 第三篇 | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/using-amazon-bedrock-agentcore-openclaw-multi-3.md)
- [AI Agent 的迁移与现代化 — 使用 Amazon Bedrock AgentCore 将 OpenClaw 从单机改造为多租户 Serverless 架构 第四篇 | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/using-amazon-bedrock-agentcore-openclaw-multi-4.md)
- [AI Agent 的迁移与现代化 — 使用 Amazon Bedrock AgentCore 将 OpenClaw 从单机改造为多租户 Serverless 架构 第一篇 | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/using-amazon-bedrock-agentcore-openclaw-multi-1.md)
- [CI&T基于 Amazon Bedrock AgentCore 与 OpenClaw 的企业级智能运维最佳实践 | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/ci-t-based-on-amazon-bedrock-agentcore-openclaw-enterprise-intelligent-operations-best-practices.md)
- [AI Agent 的迁移与现代化 — 使用 Amazon Bedrock AgentCore 将 OpenClaw 从单机改造为多租户 Serverless 架构 第六篇](https://github.com/QianJinGuo/wiki-public/blob/main/entities/ai-agent-的迁移与现代化-使用-amazon-bedrock-agentcore-将-openclaw-从单机改造为多租户-serverless-架构-.md)

→ [原文存档](https://aws.amazon.com/cn/blogs/china/using-amazon-bedrock-agentcore-openclaw-multi-6/)

- [当 AI Agent 学会"忘记"：Amazon Bedrock AgentCore Memory 的记忆哲学" | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/when-ai-agents-learn-to-forget-amazon-bedrock-agentcore-memory-philosophy.md)

---
