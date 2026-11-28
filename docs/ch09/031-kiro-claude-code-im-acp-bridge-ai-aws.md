# 让 Kiro 和 Claude Code 响应 IM 消息：用 ACP Bridge 打造异步 AI 编程工作流 | 亚马逊AWS官方博客

> 📊 Level ⭐⭐⭐ | 10.0KB

## 概述
让 Kiro 和 Claude Code 响应 IM 消息：用 ACP Bridge 打造异步 AI 编程工作流 by awschina on 17 3月 2026 in How-To Permalink Share 摘要：AI 编程助手如 Kiro CLI、Claude Code 能力日益强大，但使用场景局限于本地终端，难以满足移动办公和团队协作需求。本文介绍 ACP Bridge——一个将本地 CLI 编程助手通过 ACP 协议暴露为 HTTP 服务的桥接工具，结合 OpenClaw Gateway 和 AWS 基础设施，实现从 Discord 消息触发异步 AI 编程任务的完整闭环。 目录 01 一、背景 02 二、挑战：本地 CLI 工具的协作困境 03 三、技术背景： ACP 协议与 OpenClaw 04 四、整体架构 05 五、安全注意事项 06 六、核心模块解析 07 七、

## 核心技术
Kiro CLI、Kiro IDE、Kiro MCP Skills、Amazon Bedrock、Claude Code、Amazon Bedrock

## 来源
> [AWS China Blog 原文](https://aws.amazon.com/cn/blogs/china/enable-kiro-and-claude-code-for-im-with-acp-bridge-async-ai-workflow/)

## 相关实体
- [AI 驱动的跨云网络搭建：用 Claude Code 和 Kiro CLI 实现 AWS-腾讯云 IPSec VPN 双隧道互联 | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/ai-network-claude-code-kiro-cli-implement-aws-ipsec-vpn.md)
- [开源 AI 知识管理搭档 Obsidian + Claude Code 完整集成指南](https://github.com/QianJinGuo/wiki-public/blob/main/entities/开源-ai-知识管理搭档-obsidian-claude-code-完整集成指南-v2.md)
- [打造可靠的 AI 编程环境：Claude Code Hooks 完整开发者指南](https://github.com/QianJinGuo/wiki-public/blob/main/entities/打造可靠的-ai-编程环境claude-code-hooks-完整开发者指南-v2.md)
- [使用 Kiro CLI 和 Agent Client Protocol 构建飞书 AI 聊天机器人 | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/using-kiro-cli-agent-client-protocol-build-ai-chat.md)
- [用 Kiro构建 AI：基于 AWS 基础设施快速构建企业级 Agentic AI 平台 | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/building-enterprise-agentic-ai-with-kiro-on-aws.md)
- [使用 Kiro AI IDE 开发 AWS CDK 部署架构：从模糊需求到三层堆栈的协作实战 | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/blog-03-kiro-ai-cdk-development.md)

## 深度分析
### 1. 从 acpx 的六大局限看 ACP Bridge 的设计动机

ACP（Agent Client Protocol）是专为 CLI AI Agent 设计的标准化通信协议，基于 stdio JSON-RPC 实现双向通信，支持结构化事件流（thinking / tool_call / text / status），是将本地 CLI Agent 接入更大生态的关键桥梁。OpenClaw 是一个自托管的 AI Agent 网关，可将 WhatsApp、Telegram、Discord 等即时通讯平台与 AI Agent 打通，其内置的 acpx 插件理论上可以直接在会话内调用 Kiro、Claude Code 等 ACP 工具，但文章明确列出了它的六大设计局限：所有调用均为同步模式，复杂任务会阻塞整个 OpenClaw 会话导致超时或卡死；官方 acpx 主要是 stdio 模式，CLI 工具只能与 OpenClaw 捆绑在同一台宿主机上，扩展性受限；默认 permissionMode=approve-reads，任何写操作或 shell 执行都会触发 AcpRuntimeError，在无 TTY 场景下 Claude Code 直接崩溃；没有内置任务完成推送，结果只能同步等待；子进程与 OpenClaw 会话强耦合，缺乏独立的进程池管理；没有卡住检测和自动重试机制。ACP Bridge 正是为填补这些空白而生：它把本地 CLI 编程助手通过 ACP 协议对外暴露为 HTTP 服务，部署在 EC2 上作为独立服务运行，从而将"IM 消息 → OpenClaw → HTTP 调用 → CLI Agent 执行 → webhook 回调推送 Discord"串成完整闭环 [OpenClaw 架构](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/openclaw-architecture.md)

### 2. 进程池设计：生命周期与会话完全解耦

ACP Bridge 为每个 (agent, session_id) 对维护一个独立的 CLI 子进程：相同 session 的多轮对话复用同一进程、上下文自动保持；子进程崩溃后自动重建（用户会收到提示）；空闲超过 session_ttl_hours: 24 后自动清理。进程池全局上限 max_processes: 20，单 agent 并发上限 max_per_agent: 10，防止失控的子进程耗尽宿主机资源。agent 侧配置也体现了两种接入路径的差异：kiro 以 mode: acp、command: kiro-cli、acp_args: ["acp", "--trust-all-tools"] 原生直连 stdio JSON-RPC，进程启动快、行为可预测；claude 则以 command: claude-agent-acp 走适配器接入，进程生命周期、错误恢复、崩溃重建都更复杂——多一层转换就多一个出问题的地方。这与 acpx 的本质区别在于：Bridge 侧的进程生命周期与上层 OpenClaw 会话完全解耦，可以持续运行，不受对话重置的影响——上层会话重置不再导致底层 CLI 进程被杀，长任务得以在后台存活 [长时运行 Agent 架构](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/long-running-agent-architecture.md)

### 3. 异步任务管理器、客户端调用形态与 Claude 权限自动处理

异步任务管理器（Async Job Manager）是 ACP Bridge 的核心能力：提交任务立即返回 job_id，Bridge 在后台异步执行 agent 调用，完成后通过 webhook POST 到 OpenClaw /tools/invoke（配置形如 http://openclaw-ip:18789/tools/invoke），再由 message tool 推送到 Discord。提交请求携带 agent_name、prompt、discord_target（如 user:your-discord-user-id）和 callback_meta，查询进度则 GET /jobs/{job_id}。配套的监控机制包括：每 60 秒巡查一次所有进行中的 job；超过 10 分钟未完成自动标记为 failed 并通知用户；webhook 发送失败自动重试直到成功或 job 过期。客户端 skill（acp-client.sh）提供多种调用形态：同步调用、--stream 流式实时输出、--card 生成适合 IM 展示的 Markdown 卡片，以及用 uuidgen 生成 SESSION_ID 后以 -s 参数跨两次调用维持上下文的多轮对话。针对 Claude Code 在非交互模式下频繁弹出 session/request_permission 导致进程卡住的问题，agents.py 实现了自动回复 allow_always 的逻辑（向子进程 stdin 写入 JSON 响应），彻底解决了这一 acpx 默认未处理的痛点；而 Kiro CLI 通过 --trust-all-tools 原生跳过权限确认环节，测试链路更短、行为更确定

### 4. 安全隔离与 AWS 上的生产级扩展路径

部署上 ACP Bridge 运行在 EC2（推荐 t3.medium 及以上，Python 3.12 + uv 包管理器），与 OpenClaw Gateway 分离部署——因为 OpenClaw 持有 Discord、Feishu 等平台的访问凭据，与代码执行环境同机部署存在安全风险。安全设计：IAM 最小权限仅授予 Bedrock 模型调用，DynamoDB、S3 等按需单独附加 Policy，避免宽泛授权；OpenClaw 前置 ALB 配合 Cognito 收敛公网入口，Bridge 与 CLI Agent 均在 VPC 内网不挂公网 IP；Bearer Token（支持 ${ACP_BRIDGE_TOKEN} 环境变量引用）+ allowed_ips IP 白名单（如 OpenClaw Gateway IP 与 127.0.0.1）双重认证，/health 端点免认证用于负载均衡探活，webhook 回调 token 独立配置。企业级可进一步用 AWS WAF 加固 ALB、Secrets Manager 轮换 Token、Fargate 容器化强化执行隔离。扩展方向上，当前 job 状态存于内存 dict、服务重启即丢失，自然的演进是用 DynamoDB 持久化任务队列（Table 按 job_id 主键存 status/agent_name/prompt/created_at 等属性，按需付费、自动扩展、TTL 清理），或迁移到 Bedrock AgentCore 托管运行时；应用场景覆盖手机 Discord 触发后台代码重构、PR 提交自动触发 Claude Code 分析推送频道、集成 CI/CD 的异步代码生成流水线，以及作为 OpenClaw skills 底层能力的多 Agent 编排 [Agent 安全架构](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agent-security-architecture.md)

## 实践启示
### 1. 优先选择原生 ACP 支持的工具
在 CLI AI Agent 选型时，Kiro 等原生支持 ACP 协议的工具集成成本更低、行为更可预测，应优先于需要适配器层的方案

### 2. 异步任务队列是远程协作的关键
将同步阻塞的 CLI 调用转换为异步任务提交+回调推送模式，是实现移动办公和团队协作的核心，必须在架构层面设计任务队列和结果推送机制

### 3. 安全隔离要从小处着手
OpenClaw Gateway 与 ACP Bridge 分离部署、IAM 最小权限、网络隔离（VPC 内网、无公网 IP）、IP 白名单+Token 双重认证，这些基础安全措施应在部署初期就纳入架构考量

### 4. 进程池的 TTL 和上限保证系统韧性
配置 `max_processes: 20` 和 `max_per_agent: 10` 全局进程上限，设置 `session_ttl_hours: 24` 的空闲清理机制，配合每 60 秒的 job 状态巡查和 10 分钟超时标记，是构建稳定长期运行系统的必要保障

### 5. DynamoDB 持久化是生产级扩展方向
从内存 dict 升级到 DynamoDB 持久化任务队列，利用其按需付费、自动扩展、TTL 自动清理等特性，为企业级部署奠定基础

---

