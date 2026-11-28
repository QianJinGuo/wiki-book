# Introducing Claude Platform on AWS: Anthropic's native platform, through your AWS account

> 📊 Level ⭐⭐⭐ | 13.7KB

## Claude Platform experience through AWS
With Claude Platform on AWS, you work with the same APIs, features, and console experience available through Anthropic directly. This includes the [Messages API](https://platform.claude.com/docs/en/build-with-claude/working-with-messages), [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) (beta), [advisor tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool) (beta), [web search](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool) and [web fetch](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool), [MCP connector](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector) (beta), [Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) (beta), [code execution](https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool), [files API](https://platform.claude.com/docs/en/build-with-claude/files) (beta). For the full list of capabilities, see the [Claude Platform documentation](https://platform.claude.com/docs/en/home).
You access Claude Platform on AWS through familiar AWS features:

- **Authentication:** You use existing [AWS IAM credentials](https://docs.aws.amazon.com/claude-platform/latest/userguide/authentication.html) to access Claude Platform. No separate accounts or API keys to manage.
- **Billing** : Usage is billed through AWS Marketplace on a [consumption basis](https://platform.claude.com/docs/en/about-claude/pricing), so you can track and manage AI spending alongside your other AWS services.
- **Audit** : Activity is captured [in AWS CloudTrail](https://docs.aws.amazon.com/claude-platform/latest/userguide/monitoring.html), so you can monitor, audit, and investigate AI usage the same way you do for any other AWS services.
Claude Platform on AWS is operated by Anthropic, and the underlying requests and data are processed outside the AWS security boundary. This makes it well suited for teams without specific Regional data residency requirements, and complements Claude models on Amazon Bedrock, so you can access Claude through the approach that fits your needs.

## Getting started with Claude Platform on AWS
You can activate Claude Platform on AWS through the AWS Marketplace. For step-by-step instructions, see [Set up your account](https://docs.aws.amazon.com/claude-platform/latest/userguide/setup.html). After your account is activated, getting to your first API call takes three steps: create a workspace, authenticate, and call the API.

### Step 1: Create a workspace
With a [workspace](https://platform.claude.com/docs/en/manage-claude/workspaces), you can separate projects, environments, or teams while maintaining centralized billing and administration. It also serves as the primary AWS Identity and Access Management (IAM) resource for Claude Platform on AWS. You grant or deny access to specific workspaces through IAM policies using the workspace ARN.

### Step 2: Authenticate
Claude Platform on AWS supports two authentication methods: IAM with AWS Signature Version 4, and API keys. We recommend using temporary IAM credentials for setups that require a higher level of security, and API keys for exploring Claude Platform on AWS.

### Step 3: Make your first API call
You can now install the [Anthropic Client SDKs](https://platform.claude.com/docs/en/api/client-sdks#quick-installation) and make API calls:
```python
from anthropic import Anthropic
import os
client = Anthropic(
    default_headers={"anthropic-workspace-id": os.environ["ANTHROPIC_WORKSPACE_ID"]},
)
message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello!"}],
)
print(message)
```

## Claude Platform on AWS in practice
With your setup complete, you can point Claude Code, Claude Cowork, or any other API client at your workspace. After you're connected, your clients can use capabilities like web search, MCP connectors, agent skills, code execution, and file uploads through Claude Platform on AWS.
You can monitor usage in the Claude Console, including breakdowns by workspace, AWS IAM principal, and time period. AWS CloudTrail captures requests to Claude Platform on AWS, and usage is billed through AWS Marketplace.

## Conclusion
Claude Platform on AWS is available in US East (N. Virginia), US East (Ohio), US West (Oregon), Canada (Central), South America (São Paulo), Europe (Dublin), Europe (London), Europe (Frankfurt), Europe (Milan), Europe (Zurich), Europe (Paris), Europe (Stockholm), Asia Pacific (Tokyo), Asia Pacific (Seoul), Asia Pacific (Melbourne), Asia Pacific (Jakarta), Asia Pacific (Sydney).
## 相关实体
- [Introducing Claude Platform On Aws](https://github.com/QianJinGuo/wiki-public/blob/main/entities/introducing-claude-platform-on-aws.md)
- [Anthropic Claude Managed Agents Platform Launch](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-claude-managed-agents-platform-launch.md)
- [Anthropic Nla Natural Language Autoencoders Interpretability](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-nla-natural-language-autoencoders-interpretability.md)
- [Anthropic Prompt Caching Claude Code Agihunt](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-prompt-caching-claude-code-agihunt.md)
- [Aws 一周综述Aws Transform 上线一周年Aws 云端 Claude Platformec2 M3 Ultr](https://github.com/QianJinGuo/wiki-public/blob/main/entities/aws-一周综述aws-transform-上线一周年aws-云端-claude-platformec2-m3-ultr.md)

→ [原文存档](https://aws.amazon.com/blogs/machine-learning/introducing-claude-platform-on-aws-anthropics-native-platform-through-your-aws-account/)

## 深度分析

### 一、定位澄清：不是"Bedrock 上的 Claude"，而是原生平台的云分发

Claude Platform on AWS 最容易被误读为又一个模型托管入口，但它与 Amazon Bedrock 上的 Claude 模型是两种不同形态的产品。Bedrock 模式下，客户调用的是 AWS 封装后的推理接口；Claude Platform on AWS 交付的则是 Anthropic 原生平台的完整体验——与直接访问 platform.claude.com 相同的 Messages API、Claude Managed Agents（beta）、advisor tool（beta）、web search / web fetch、MCP connector（beta）、Agent Skills（beta）、code execution、files API（beta），以及同一套 console。对客户的实际意义是：agent 工具链的原生能力不再需要等待云厂商逐个"翻译"成自家 API 形态，而是随平台整体到达；AWS 是第一个提供这种原生体验的云厂商，且接入不要求任何独立的凭证、合同或计费关系。

平台运营方仍是 Anthropic，这界定了一个清晰的分工：Anthropic 负责平台本身的运行与演进，AWS 提供身份、计费、审计三条"信任轨道"。对客户而言，这更像把一个完整的平台型 SaaS 接进自己的云账号，而不是把模型搬进自己的安全边界内。

### 二、workspace 与身份模型：多租户结构被"投影"到 IAM 之上

workspace 是理解这套集成方式的核心概念，它同时承担两个角色。其一是组织分区：按项目、环境或团队隔离使用，同时保持集中的计费与管理。其二是权限原语：workspace 是 Claude Platform on AWS 在 IAM 侧的主资源（primary IAM resource），通过 IAM policy 对 workspace ARN 授予或拒绝访问，即可精确控制哪个 AWS principal 能使用哪个工作空间。

认证支持两条路径：IAM with AWS Signature Version 4 与 API keys——官方建议高安全的生产场景用临时 IAM 凭证，探索试用用 API key；SDK 侧则通过 `anthropic-workspace-id` header 把请求路由到指定 workspace。这个设计的实质是：AI 平台的多租户模型被映射到 AWS 已有的身份体系之上，SSO、权限边界、条件策略等企业既有治理机制无需改造即可覆盖 AI 用量，避免了"每个 AI 平台一套账号体系"的碎片化。这也是 [Agent Security Architecture](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agent-security-architecture.md) 中"身份是 agent 安全第一道边界"这一原则在云集成层的具体落地。

### 三、对既有 AWS 客户的改变：采购、审计、成本三条线并入现有管道

对已经运行在 AWS 上的企业，变化集中在三条管理线上。计费走 AWS Marketplace 按消费计量，AI 支出与其他 AWS 服务并列出现在同一账单中；审计上，发往 Claude Platform 的请求被 AWS CloudTrail 捕获，可沿用与任何其他 AWS 服务相同的监控与调查流程；成本归因上，Claude Console 提供按 workspace、IAM principal、时间段的用量分解，可与 CloudTrail、Marketplace 账单三方对账。

客户端兼容性让切换入口的成本接近零：Claude Code、Claude Cowork 或任意 API client 只需指向自己的 workspace，web search、MCP connectors、agent skills、code execution、文件上传等能力即随之可用，已有代码无需为接入而修改。[Claude Code Aws Bedrock Guide](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-aws-bedrock-guide.md) 记录的正是 Claude Code 在 AWS 上的接入实践，可作为落地时的对照参考。

### 四、数据边界的取舍：与 Bedrock 互补而非替代

公告明确写出了边界条件：平台由 Anthropic 运营，请求与数据的处理发生在 AWS security boundary 之外，因此适合没有严格 Regional data residency 要求的团队；对数据必须留在 AWS 边界内的场景（合规、主权、行业监管），Amazon Bedrock 仍是原生路径。这是一种少见的诚实定位——发布当天就说明了自己不适用的场景。对企业的决策含义是：选择轴心不是"哪个 Claude 更强"（模型能力相同），而是数据驻留要求与对原生 agent 工具链（Managed Agents、Agent Skills、MCP connector 等）的需求强度之间的权衡；两条路径互补，覆盖不同的合规姿态。GA 即覆盖北美、欧洲、亚太、南美的 17 个 Region，说明双方的分发野心从一开始就是全球企业市场。

### 五、结构性解读：平台竞争从模型 API 转向"体验的分发"

这次发布的深层信号是：被分发的东西不再是模型权重或推理 endpoint，而是一个完整的平台体验——agents 运行时、skills、MCP、代码执行构成的工具链整体。云厂商的角色从"模型的托管方"退到"分发与信任轨道的提供方"；Anthropic 则借助 AWS 的企业触达获得分发能力，而不必先自建 enterprise 销售渠道。在模型技术差异缩小后，分发渠道与体验一致性成为 AI 平台竞争的焦点，这一逻辑与 [Anthropic Claude Managed Agents Platform Launch](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-claude-managed-agents-platform-launch.md) 所记录的平台化路线推进相互印证；更细的平台侧背景可参见 [Introducing Claude Platform On Aws](https://github.com/QianJinGuo/wiki-public/blob/main/entities/introducing-claude-platform-on-aws.md) 与 [Managed Agents Architecture](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/managed-agents-architecture.md)。

## 实践启示
1. **企业AI采购的新范式**：通过已有的云服务合同和安全管理体系引入AI能力，无需新建独立的AI平台治理框架。IT团队可以用熟悉的AWS工具管理AI支出和审计。
2. **双轨策略选择**：需要严格数据本地化或已在使用Bedrock的企业可继续原有路径；对原生Claude Platform体验有需求且无严格数据 residency要求的企业，可选择Claude Platform on AWS。
3. **身份整合降低管理成本**：复用AWS IAM意味着AI权限管理可以纳入企业现有的身份治理体系。对于有多AI服务采购的企业，这避免了账号碎片化的问题。
4. **API兼容性保证迁移平滑**：与直接使用Anthropic平台的API完全兼容，企业可以在不修改代码的情况下切换入口，降低了迁移和试点成本。

---

