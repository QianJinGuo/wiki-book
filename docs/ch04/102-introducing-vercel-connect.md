# Introducing Vercel Connect

> 📊 Level ⭐⭐⭐ | 11.8KB

## Overview

Giving your agents access to your tools, data, and services is what makes them useful. As agents perform deeper work across systems, authenticating and authorizing that access becomes central to your application architecture.

Today, agent access is usually granted through long-lived provider tokens stored in your environment variables, provisioned for everything your agent might need. These tokens are shared across every user, never expire, and give your agent full reach across every task, no matter how small the job.

A vault makes that token harder to steal. It doesn't make it less dangerous. The problem is what happens when the token leaks: everything it can touch is now exposed.

We built [Vercel Connect](https://vercel.com/connect) to solve this problem. Now in Public Beta, Vercel Connect replaces the stored token with runtime credential exchange. You register a connector once. When your agent has work to do, your app proves its identity to Vercel Connect and gets back a short-lived credential, scoped to the task. Everything you used the token for still works. The agent just requests access each time instead of holding it.

![Image 1: Diagram of three agents (a Support Agent, a Code Review Agent, and a Data Analyst Agent) connecting through Vercel Connect to Slack, Linear, and Snowflake.](https://vercel.com/vc-ap-vercel-marketing/_next/image?url=https%3A%2F%2Fassets.vercel.com%2Fimage%2Fupload%2Fcontentful%2Fimage%2Fe5382hct74si%2F1i9Ba8UZlv3GRk3fUKgzW5%2F548ad7b33db56629e03e3822063b6741%2FConnect_imagery_-_light.png&w=1920&q=75)![Image 2: Diagram of three agents (a Support Agent, a Code Review Agent, and a Data Analyst Agent) connecting through Vercel Connect to Slack, Linear, and Snowflake.](https://vercel.com/vc-ap-vercel-marketing/_next/image?url=https%3A%2F%2Fassets.vercel.com%2Fimage%2Fupload%2Fcontentful%2Fimage%2Fe5382hct74si%2F3UNGvCYEUyJvuPhwjKQVlC%2Ffc11d0e2eb0b39fc4f4d997ec70be145%2FConnect_imagery_-_dark.png&w=1920&q=75)

Each agent reaches its service through Vercel Connect, with its own scoped tokens and triggers.

## Register a connector once, then reuse it across projects and environments

A connector is a reusable connection between your Vercel team and a provider like Slack or GitHub. You create it once from the dashboard or the CLI, then attach it to the projects and environments that need it, with project-level access controls.

`vercel connect create slack --name mybot`

Create a Slack connector

The relationship with the provider becomes a single entity you can see and manage, not something scattered across a dozen environment variable panels where a rotation means hunting down every copy.

Your coding agent can run this setup too. Install the vercel-connect skill with `npx skills add vercel/vercel-plugin --skill vercel-connect`, and it can create and attach connectors for you.

## Request scoped tokens at runtime

With a connector in place, the agent asks for a credential only when it has work to do. The [`@vercel/connect`](https://www.npmjs.com/package/@vercel/connect) SDK returns a token you use immediately against the provider API, and no provider secret lives in your app.

app/lib/connect-token.ts

`import { getToken } from '@vercel/connect';const token = await getToken('slack/mybot', {  subject: { type: 'app' },});`

Request a token at runtime

Tokens are short-lived, with a lifetime that depends on the provider. The SDK refreshes them automatically, so you never rotate a secret by hand. That leaves one question. If your app holds no secret, what proves it's allowed to ask?

## The app proves its identity with OIDC

## 深度分析

### 从"持有秘密"到"证明身份"：认证模型的重构

文章最锋利的一句是 "A vault makes that token harder to steal. It doesn't make it less dangerous"。它把 agent 认证的核心风险从"秘密保管"重新定义为"爆炸半径"：长期 token 一旦泄露，其授权范围内的全部资源随之暴露，而这些 token 恰恰被预授权为"agent 可能需要的一切"。换句话说，vault 优化的是攻击成本（更难偷），没有优化攻击收益（偷到即全部）——问题不在存储强度，而在授权模型本身。

Connect 的回答是把认证从"持有秘密"翻转为"证明身份"：agent 平时不持有任何 provider secret，只在有工作要做时用 app 的 OIDC 部署身份向 Connect 换取短期、任务范围限定的凭证，SDK 自动刷新、无需手工轮换。凭证生命周期从"部署起无限长"压缩到"单次任务"，安全收益是结构性的：可泄露的长期秘密不再存在；单次签发的凭证即使被截获，也会在短时间内失效、只覆盖一个任务。安全边界随之从"散布在各处的环境变量"收缩到"部署身份验证链路"这一条可以由平台机制统一保护的通道上。

### Connector：把 N×M 的凭证散布收敛为可管理实体

Connector 抽象解决的是运营面问题。agent 开发中，每个应用 × 每个 provider 的组合各自持有 token，轮换一个 secret 意味着逐个找出所有副本。文章的表述很准确：provider 关系变成"一个你能看见和管理的单一实体，而不是散布在十几个环境变量面板里的东西"。一次创建、多项目/多环境复用、项目级访问控制，本质上是把"基础设施即代码"的思路应用到凭证管理——连接关系第一次成为可枚举、可审计、可批量操作的一等对象。

另一个容易被略过的信号是文章明确给出 `npx skills add vercel/vercel-plugin --skill vercel-connect`，让 coding agent 自己完成 connector 的创建与挂载。这透露了产品的隐含受众不仅是人，还有 agent 本身：当连接管理的界面是 CLI + skill，agent 就能自主完成"接入新服务"这类过去必须人工配置的操作。"agent 可操作性"正在成为 API 与基础设施设计的一个显式维度。

### 请求即策略：最小权限在请求时表达

Scope 设计中最锐利的对比是 standing grant 与单次请求：GitHub App 的 fine-grained install 已经足够窄，但它仍是"设置一次、此后一直信任"的常设授权；而 Connect 的 authorizationDetails 把限制写进每一次请求——provider scopes、installation ID、资源限制逐项声明，且"这个限制只存在于这一次请求、这一个任务"。文章的结论值得记住："Least privilege becomes the shape of the request"——最小权限不再是管理员在配置期一次性划定的静态边界，而是每次调用动态生成的形状。

对 agent 架构的含义：同一 agent 内部不同步骤可以有不同的权限需求（这步读仓库、下步开 issue），每步各自请求恰好所需的访问。权限粒度从 per-agent 细化到 per-step，agent 的任务规划器因此天然成为权限策略的生成器——这是静态 IAM 做不到的。per-user subject 再补上"身份归属"维度：把 subject 从 app 切换为具体用户，token 就以该用户的身份、在其授权范围内行事。共享 bot token 让所有用户共享同一身份与同等 reach，既是审计灾难（无法区分谁做了什么），也是越权风险（低权限用户借 agent 之手触达高权限资源）；用户级 scoping 把"代表谁行事"变成凭证的显式属性。

### 环境隔离、可撤销性与被消解的运维痛点

撤销（revocation）一段揭示了传统 token 管理最痛的运维环节：撤销一个存储 token 意味着完整轮换——铸造新 secret、更新它存在的每一处、重新部署所有依赖方；Connect 则只需 `vercel connect revoke-tokens`（可只撤自己的，也可跨全部用户与 installation 撤光）。背后有一个架构等式：凭证的撤销成本与凭证的散布程度成正比；connector 把散布收敛为单一实体后，撤销自然退化为单点操作。

环境隔离的机制同样比表面更强：connector 附着于指定项目与环境，dev/preview/production 各跑各自的 connector，各自持有独立的授权与 scope，因此"在开发环境被攻破的凭证无法在生产环境重放"。隔离发生在授权层，而不是靠"同一 secret 加环境前缀"的命名约定。

局限与保留：本文是产品发布文，没有量化数据（签发延迟、失败率），未列全 provider 覆盖清单，也未正面讨论平台绑定——OIDC 身份来自部署平台，模型的代价是可移植性。此外本 raw 存档在 revoke 一节处截断（"What revoking d..."），撤销的完整语义需对照官方文档核实。尽管如此，"runtime credential exchange + request-scoped authorization"与零信任/OIDC 的既有演进方向一致，作为 agent 认证范式的判断可信。

## 实践启示

1. **立即审计你的 agent token 存储方式**：如果你的 agent 持有长期有效的 provider token（即使在 .env 或 vault 中），评估迁移到 Connect 模式的可行性。关键指标：token 泄露后的影响范围（全权限 vs 任务限定）。

2. **用 connector 替代环境变量中的 token 管理**：为每个外部服务创建一个 Connect connector，替代散布在各处的环境变量。这简化了 token 轮换（一处管理 vs 多处更新）并提供了统一的访问审计入口。

3. **为每个 agent 任务定义最小权限范围**：Connect 的 scoped token 支持按任务限定权限。在设计 agent 工作流时，为每个任务类型定义最小权限集（如"读取 Slack 消息"vs"发送 Slack 消息"），而不是授予全权限。

4. **关注 Connect 的 provider 覆盖范围**：Connect 的价值取决于支持的 provider 数量。目前确认支持 Slack 和 GitHub，评估你的 agent 依赖的其他 provider（Linear、Notion、Snowflake 等）是否在路线图中。

5. **将 Connect 与 eve 框架结合使用**：如果你在 Vercel 生态内构建 agent，Connect + eve 是最佳组合——eve 处理 agent 编排，Connect 处理外部服务认证，AI Gateway 处理 LLM 路由。这种分层架构比单一平台方案更可维护。

→ [原文存档](https://vercel.com/blog/introducing-vercel-connect)

---
## 关联
- 相关概念: [Harness Engineering](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/harness-engineering-framework.md)
- 相关: Agent 架构

---
