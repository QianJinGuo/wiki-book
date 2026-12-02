# Amazon Nova Act is now HIPAA eligible

> 📊 Level ⭐⭐⭐ | 7.9KB

## 核心要点

- Amazon Nova Act 新增 HIPAA 合规资质，支持医疗保健机构在处理受保护电子健康信息（ePHI）时部署自主浏览器 AI Agent
- 需要签署《业务伙伴协议》（BAA）才能在 ePHI 场景使用 Nova Act
- Nova Act 基于 Model Context Protocol (MCP) 与外部工具集成，支持 Strand Agents 等框架
- 适用场景：保险理赔处理、转诊协调、重复性行政任务自动化

## 技术规格

- **服务类型**：HIPAA 合格服务（HIPAA Eligible Service）
- **集成协议**：MCP、API 调用、Strand Agents
- **适用行业**：医疗保健和生命科学（HCLS）组织
- **合规要求**：必须签署 BAA（Business Associate Agreement）

## 使用前提

1. 与 AWS 签署《业务伙伴协议》（BAA）
2. 在账户中启用 Nova Act HIPAA 配置
3. 确保所有使用 Nova Act 的工作流符合 HIPAA 要求

## 深度分析

### HIPAA eligible 资质的门槛意义：从"技术可行"到"合规可用"

文章开篇点出的痛点很具体：HCLS 组织的理赔处理、转诊协调等关键工作流长期依赖重复的手动浏览器操作，agentic AI 本可自动化，真正卡住采用的是 HIPAA 合规要求——只要 ePHI 可能出现，部署就会被搁置。 Nova Act 进入 HIPAA Eligible Services Reference 清单后，这道障碍被正式移除：只要签署了 AWS BAA，机构即可用其处理 ePHI。 BAA 因此是启用路径的第一道硬性门槛——它把法务层面的长期论证压缩成一次标准化的协议签署。

### 服务边界：浏览器执行面 + 人类监督 + 工具集成

从架构视角看，Nova Act 是一个用于构建和管理可靠 AI Agent 舰队的服务，面向生产级 UI 工作流的大规模自动化，并在适当时候升级给人类监督者。 这个 human-in-the-loop 逃生舱在医疗场景是合规设计的一部分：agent 在 payer 门户遇到异常状态时交还人类决策，比让模型自行猜测更可控。执行面上，模型能导航网站、填写表单、抽取信息并完成多步骤工作流。 集成面上，它通过 API 调用、远程 MCP 或 Strand Agents 等框架接入外部工具，工作流由自然语言与 Python 代码组合定义；官方确认其与 Strands Agents、Amazon Bedrock AgentCore、CloudWatch 和 IAM 集成。MCP 集成（参见 [Model Context Protocol Mcp](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/model-context-protocol-mcp.md)）意味着浏览器自动化不是孤岛——agent 的能力边界由工具层而非模型层决定。

### 受监管行业的用例图谱：从只读查询到多方授权流程

文章给出的场景清单有内在梯度：跨 provider 与 payer 门户的预约安排、保险验证和先期授权；在 payer 网站查询理赔状态、提交申诉并跟踪报销；provider 间转诊的发送与跟踪；以及汇集多系统数据做合规报告。 理赔状态查询、报销跟踪属于"只读、规则明确"型任务，出错代价低，适合作为首批试点；提交申诉与先期授权则是"写入型、多方交互"任务，填错字段会触发真实业务后果，需要更强的验证层与人工复核。医疗机构可据此设计灰度路径（[Build An Agentic Ai Healthcare Claims Pipeline With Amazon B](https://github.com/QianJinGuo/wiki-public/blob/main/entities/build-an-agentic-ai-healthcare-claims-pipeline-with-amazon-b.md)）。

### 共享责任模型下的合规边界：资质不等于合规

文章反复强调共享责任模型：AWS 负责底层基础设施安全，客户仍需自行配置控制措施才能在其部署中达成 HIPAA 合规。 官方入门路径：通过 AWS Management Console 自助流程执行 BAA 并将账户指定为 HIPAA 账户；查阅 Nova Act 文档的服务专属安全配置；实施 IAM 访问策略、KMS 加密与 CloudTrail 日志等控制（[Agent Security Architecture](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agent-security-architecture.md)）；部署涉及 ePHI 的工作负载前用 Well-Architected Tool 做设计评审。 最关键的注脚是：eligibility 只表示服务按 HIPAA 要求设计为可用，配置以满足具体合规义务的责任仍在客户，公告不构成法律或合规建议。 工程约束：目前仅落地 US East (N. Virginia) 区域，跨国机构需先核对区域可用性；定价需按官方 pricing 页单独评估。

## 实践启示

### 快速启动路径

1. **前置准备**：通过 AWS Management Console 执行 BAA 签署，将账户指定为 HIPAA 账户
2. **技术验证**：在非生产环境使用测试 ePHI 数据验证 Nova Act 工作流
3. **安全加固**：部署前完成 IAM 策略审计、KMS 密钥轮换机制、CloudTrail 日志告警规则
4. **Well-Architected 自查**：使用 AWS Well-Architected Tool 进行安全 pillar 评估

### 优先自动化场景推荐

根据文章描述的适用场景，建议按以下优先级推进：

- **高价值-低风险**：保险理赔状态查询、申诉提交（规则明确、错误代价可控）
- **中价值-中风险**：预约安排、转诊协调（需要人工复核环节）
- **谨慎推进**：保险验证、先期授权（涉及多方系统交互，异常处理复杂）

### 安全与合规 checklist

- [ ] 签署 AWS BAA 并确认账户 HIPAA 配置生效
- [ ] 限制 Nova Act 对 ePHI 数据的访问范围，遵循最小权限原则
- [ ] 启用 CloudTrail 并配置异常操作告警
- [ ] 确保所有 API 调用和工具执行操作被完整审计
- [ ] 对 agent 执行的工作流进行人工监督机制设计
- [ ] 定期执行 Well-Architected 安全评估

### 集成架构建议

建议将 Nova Act 与以下 AWS 服务配合使用构建完整解决方案：

- **Amazon Bedrock AgentCore**：多 agent 编排与复杂工作流管理
- **Amazon CloudWatch**：统一监控与告警
- **AWS IAM**：精细化权限控制
- **AWS KMS**：静态数据加密与密钥管理
- **AWS CloudTrail**：操作审计与合规追溯

### 注意事项

1. **区域限制**：目前仅 US East (N. Virginia) 可用，跨国医疗组织需评估数据本地化要求
2. **合规责任**：HIPAA eligibility 不等于自动合规，医疗机构需自行确保使用方式符合 HIPAA 要求
3. **定价评估**：建议在 pilot 阶段详细评估 token 消耗成本，避免生产环境产生意外费用

## 相关实体
- [Bedrock Agentcore Coding Agent Hosting](https://github.com/QianJinGuo/wiki-public/blob/main/entities/bedrock-agentcore-coding-agent-hosting.md)
- [Real Time Voice Agents With Stream Vision Agents And Amazon Nova 2 Sonic](https://github.com/QianJinGuo/wiki-public/blob/main/entities/real-time-voice-agents-with-stream-vision-agents-and-amazon-nova-2-sonic.md)
- Prompting Amazon Nova 2 For Content Moderation
- [Evaluate Amazon Nova Sonic Voice Agent Scale No Mic](https://github.com/QianJinGuo/wiki-public/blob/main/entities/evaluate-amazon-nova-sonic-voice-agent-scale-no-mic.md)
- [Scalable Voice Agent Design With Amazon Nova Sonic Multi Agent Tools And Session](https://github.com/QianJinGuo/wiki-public/blob/main/entities/scalable-voice-agent-design-with-amazon-nova-sonic-multi-agent-tools-and-session.md)

→ [原文存档](https://aws.amazon.com/blogs/machine-learning/amazon-nova-act-is-now-hipaa-eligible/)

---
