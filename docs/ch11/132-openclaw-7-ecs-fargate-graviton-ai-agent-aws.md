# OpenClaw 多租户系列 #7 — 基于 ECS Fargate + Graviton 的轻量级企业 AI Agent 平台 | 亚马逊AWS官方博客

> 📊 Level ⭐⭐⭐⭐ | 13.6KB

## OpenClaw 多租户系列 #7 — 基于 ECS Fargate + Graviton 的轻量级企业 AI Agent 平台

> 系列第 7 篇。前 6 篇覆盖 EKS + K8s、AgentCore Serverless、单 Agent、Serverless 改造路径等；本篇为 **ECS Fargate 变体**——面向无 K8s 能力的 2-5 人小团队、几到几十人租户规模的轻量级方案。

## 三个独有贡献（独立 entity 价值）

1. **ECS Fargate + Graviton 变体的完整 IaC** — 与系列第 3 篇 EKS + K8s 变体形成 infra 选择双胞胎：前者托管无节点管理、后者 K8s 灵活可扩展。本文给出 Terraform 完整模板 + EFS Access Point 权限三件套 + ALB Path-Based Routing 的 per-tenant 动态生成。
2. **OpenClaw + Hermes 双 Agent 并行部署模式** — 每用户 Slot 同时包含两个互补 Agent（OpenClaw 走多渠道+Web UI、Hermes 走自进化+持久记忆+操作 AWS/EKS），通过 EFS Access Point 的 uid/gid 差异（1000 vs 10000）实现文件级隔离。
3. **四层隔离纵深防御 + Agent 驱动数据分析工作流** — 路由层 (ALB path) / 计算层 (独立 ECS Task) / 存储层 (EFS AP) / 分配层 (DDB ConditionExpression) 四层机制；实战环节用 Hermes 通过预装 kubectl/aws cli 直接管理 EKS Spark 集群跑 NYC 出租车数据分析。

## 核心方案定位

| 维度 | EKS 方案 (系列 #3) | ECS Fargate 方案 (本篇) |
|---|---|---|
| 方案定位 | Agent as Product（大规模对外部署） | Agent as Worker（企业内部部署） |
| 架构复杂性 | 高（Kata + MicroVM + Agent Sandbox） | 低（Fargate 托管，开箱即用） |
| 运维复杂性 | 高（Self-built Stack，需 K8s 专家） | 低（Managed Stack，无节点管理） |
| 适合团队规模 | 平台工程团队 | 2-5 人应用团队 |
| 多租户隔离 | Namespace + NetPolicy + Kata Sandbox | Service 级独立 Task + SG + EFS AP |
| ARM/Graviton | 支持 | 支持（比 x86 便宜约 20%） |
| 上手时间 | 数天 | 30 分钟内 Terraform 一键部署 |

## 双 Agent 对比

| 维度 | Hermes | OpenClaw |
|---|---|---|
| 核心定位 | 越用越聪明（持久记忆+自学习） | 开箱即用（Web UI + 多渠道） |
| 持久记忆 | 三层（MEMORY/USER 冻结 + Skill 程序性 + FTS5） | Session 级 |
| 自学习 | Skills 自动沉淀（Do→Learn→Improve 闭环） | 无 |
| IM 渠道 | 微信/飞书/企微/钉钉/QQ 等 | 50+ 渠道 |
| Token 效率 | 紧凑（约低 30%） | 标准 |
| AWS 集成 | 预装 kubectl + aws cli | 无 |

选型建议：需要持久记忆和自学习 → Hermes；需要快速对话+多渠道 → OpenClaw；两者都要 → 本文方案支持并行。

## 四层隔离机制（核心实现）

1. **路由层** — ALB Listener Rule 通过 Terraform `count` 动态生成 per-slot 规则，`/i/${local.slot_ids[count.index]}/*` 路径匹配 + forward 到对应 Target Group
2. **计算层** — 每个租户独立 ECS Service + Fargate Task，独立 vCPU/内存/网络命名空间，不共享内核
3. **存储层** — EFS Access Point 三件套：per-tenant 路径 + uid/gid（OpenClaw=1000，Hermes=10000）+ POSIX 755 权限，互相不可见
4. **分配层** — DynamoDB `ConditionExpression` 原子更新，防止 Slot 分配 Race Condition

## Graviton ARM64 选型关键理由

- Fargate 托管无节点管理 + 按秒计费（省容量规划）
- Graviton 比同规格 x86 便宜约 20%
- ECR 原生多架构镜像（无需 QEMU 模拟）
- 与 ALB / CloudFront / EFS / DynamoDB 原生集成

## 系列定位

本篇是 OpenClaw 多租户系列 #7。前序核心篇章：

- **#3** EKS + K8s 变体（`raw/articles/build-multi-tenant-ai-agent-on-eks-graviton-openclaw-k8s-practice`）→ `entities/openclaw-multi-agent-team-practice-v2`
- **#4** AgentCore Serverless 变体（`raw/articles/openclaw-multi-4`）→ `entities/openclaw-multi-4` / `entities/using-amazon-bedrock-agentcore-openclaw-multi-4`
- **#6** OpenClaw 单机到多租户 Serverless 改造路径（`raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-6`）→ `entities/using-amazon-bedrock-agentcore-openclaw-multi-6`

## 核心要点

1. **小团队不要默认 EKS** — 几到几十人租户规模 + 2-5 人团队，ECS Fargate + Graviton 30 分钟内可上线，省去 K8s 学习曲线
2. **EFS Access Point 是多租户文件隔离的银弹** — uid/gid + 路径双重约束比 NetworkPolicy 简单可靠
3. **Terraform `count` + `local.slot_ids[]` 模式** — Slot 数量由变量控制，listener rule 和 access point 自动 per-tenant 展开
4. **双 Agent 并行不是冗余** — OpenClaw 覆盖即时交互面，Hermes 覆盖长期记忆+自动化操作面，uid/gid 差异天然隔离
5. **Agent 驱动数据分析验证** — Hermes 预装 kubectl/aws cli + EKS Spark 集群可让 Agent 直接做端到端数据工作流，从部署到业务验证一气呵成

## 深度分析

### 1. OpenClaw 从单机到多租户的架构演进
从工程视角看，OpenClaw 的多租户化本质上是把"单用户本地工具"的三样东西——对话状态、文件空间、模型权限——拆成按租户边界复制的资源。本方案的展开方式完全由 IaC 驱动：Slot 数量是一个 Terraform 变量（`var.slot_count`），ALB Listener Rule 用 `count` 逐个生成，路径条件写作 `/i/${local.slot_ids[count.index]}/*` 并转发到对应 Target Group；EFS Access Point 同样按 `count` 展开到 `/tenant-${local.slot_ids[count.index]}/openclaw` 与 `/tenant-${local.slot_ids[count.index]}/hermes` 两条路径。也就是说，新增一个租户不是改代码，而是改一个变量后 apply——路由、计算、存储三层的 per-tenant 资源随 `local.slot_ids` 同步生成，这种"变量驱动展开"正是单机 Docker 部署与多租户平台之间的结构性差异。 选择这条轻量化路线的出发点是：传统 K8s 多租户方案（Namespace + Operator）对团队 K8s 能力要求高，而租户规模几到几十人的企业通常没有专职平台工程团队。（Serverless 改造路径的姊妹篇见 [Using Amazon Bedrock Agentcore Openclaw Multi 6](https://github.com/QianJinGuo/wiki-public/blob/main/entities/using-amazon-bedrock-agentcore-openclaw-multi-6.md)）

### 2. Graviton 的成本效率对 AI 推理的意义
原文给出的对比数据是：Graviton (ARM64) 相对同配置 x86 性价比提升 20%-40%，在 Fargate 计价下便宜约 20%，最新一代基于 Arm Neoverse V3 的单核性能与能效比同样占优。对 AI Agent 平台更关键的是工程迁移成本几乎为零：Task Definition 里 `runtime_platform { cpu_architecture = "ARM64" }` 一行配置即可调度到 Graviton，无需修改应用代码；ECR 原生支持多架构镜像，避免了用 QEMU 模拟构建 ARM64 镜像的慢速与脆弱。对以调用 Bedrock 推理为主、训练不在本端的 Agent 工作负载，Graviton 的收益直接落在每个 Slot 的 vCPU/内存单价上——而 Slot 数量随租户线性增长，这笔差额会按租户数放大。

### 3. ECS Fargate 的无服务器运维价值
原文的 EKS vs ECS Fargate 选型表给出了清晰分工：EKS 适合"Agent as Product"的大规模对外部署（Kata + MicroVM + Agent Sandbox，需要平台工程团队），Fargate 适合"Agent as Worker"的企业内部部署（2-5 人应用团队，Service 级隔离）。Fargate 的运维价值在于三层消解：不需要管节点（每个 Task 运行在独立隔离环境，不共享内核/CPU/内存/网络接口）、不需要容量规划（按秒计费，无 Reserved Instance 与闲置节点浪费）、不需要 K8s 专家（AWS 原生栈学习曲线平缓）。原文给出的落地指标是 Terraform 一键部署 30 分钟内从零到可用——对租户规模几到几十人的场景，这套开销结构比 EKS 方案（参见 Openclaw Multi Agent Team Practice V2）更匹配。

### 4. 多租户隔离的技术与合规挑战
本方案的四层隔离把"合规要求的强边界"翻译成四个可验证的机制：路由层 ALB Path-Based Routing 保证用户 A 无法通过 URL 访问用户 B 的 Slot；计算层每个租户独立 ECS Service + Fargate Task；存储层 EFS Access Point 三重约束——per-tenant 路径、uid/gid（OpenClaw=1000，Hermes=10000，即使挂载同一个 EFS 文件系统也互相不可见）、POSIX 755 权限，其中 `posix_user` 块把挂载后的 uid/gid 映射直接写进 Access Point 定义；分配层用 DynamoDB GSI 按状态查询，Provisioning Service 通过 `ConditionExpression` 条件更新原子分配 Slot，杜绝并发 Race Condition。合规侧原文补齐了身份与授权面：Cognito OIDC 认证（支持 SSO 与第三方 IdP）、每个 Agent Task 独立 IAM Task Role 且权限收窄到 `bedrock:InvokeModel*`、EFS 静态与传输双重加密（参见 [Multi Agent Context Isolation](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/multi-agent-context-isolation.md)）。

### 5. 从"能跑"到"能商用"的鸿沟
鸿沟的具体内容可以从原文三个设计决策里读出来。其一是 Slot 内双 Agent 设计：每个用户 Slot 同时部署 OpenClaw（开箱即用、50+ 渠道、Web UI）与 Hermes（三层持久记忆、Skills 自学习、预装 kubectl/aws cli），用 uid/gid 差异做文件级隔离——商用平台必须同时覆盖即时交互面与自动化操作面，单 Agent 单机部署做不到。其二是分级安全机制：硬隔离（IAM 最小权限 + namespace RBAC，底层 Infra 物理阻断）、Human-in-the-Loop（sudo 安装软件、建删集群、产生费用的操作需人工授权）、Skill 范围内自由三级递进——"能跑"的开源工具通常只有最后一级。其三是可复现性：Skill 持久化在 EFS 上，管理员可预置到所有 Slot 实现跨租户知识复用，再配合端到端数据分析验证（自然语言 → PySpark → Spark on EKS → 报告），说明"能商用"的标准是稳定、可审计、可复用。原文同时指出演进路径：ECS 方案与 EKS 姊妹方案不互斥，可从 ECS 起步按需演进到 EKS。

## 实践启示

### 1. 评估开源 AI 工具时：检查多租户部署方案
如果你的组织需要多团队共享 AI 工具，评估其多租户部署方案——单机方案不适合生产级共享。

### 2. AI 推理工作负载：考虑 Graviton 以降低成本
对推理工作负载（非训练），Graviton 的性价比优势值得评估——尤其是 Java/Python 工作负载。

### 3. 使用 Fargate 减少运维负担
对突发性强的 AI agent 工作负载，Fargate 的无服务器模式比自管集群更经济——按需付费消除了空闲资源的浪费。

### 4. 多租户隔离：从网络层做起
多租户 AI 系统的隔离应从网络层（VPC、安全组）做起，而非仅依赖应用层权限检查。

### 5. 从小规模验证开始
不要一次性迁移到 ECS/Fargate 多租户架构——先从单租户 Fargate 部署验证，再逐步扩展到多租户。

→ [原文存档](https://aws.amazon.com/cn/blogs/china/graviton-build-enterprise-multi-tenant-ai-agent-platform-openclaw-hermes-agent-practice/)

相关 entity：[Openclaw Multi 4](https://github.com/QianJinGuo/wiki-public/blob/main/entities/openclaw-multi-4.md)、[Openclaw Multi 1](https://github.com/QianJinGuo/wiki-public/blob/main/entities/openclaw-multi-1.md)、Openclaw Multi Agent Team Practice V2、[Using Amazon Bedrock Agentcore Openclaw Multi 6](https://github.com/QianJinGuo/wiki-public/blob/main/entities/using-amazon-bedrock-agentcore-openclaw-multi-6.md)、[Openclaw Comprehensive Guide](https://github.com/QianJinGuo/wiki-public/blob/main/entities/openclaw-comprehensive-guide.md)、[Multi Agent Architecture Retail Practice](https://github.com/QianJinGuo/wiki-public/blob/main/entities/multi-agent-architecture-retail-practice.md)、[Agent Engineering Principles Architecture Practice](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-engineering-principles-architecture-practice.md)

相关 raw：[Build Multi Tenant Ai Agent On Eks Graviton Openclaw K8S Practice](https://aws.amazon.com/cn/blogs/china/build-multi-tenant-ai-agent-on-eks-graviton-openclaw-k8s-practice/)、[Using Amazon Bedrock Agentcore Openclaw Multi 6](https://aws.amazon.com/cn/blogs/china/using-amazon-bedrock-agentcore-openclaw-multi-6/)

---

