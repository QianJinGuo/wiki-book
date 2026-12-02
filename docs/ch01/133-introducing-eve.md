# Introducing eve

> 📊 Level ⭐⭐⭐ | 12.4KB

## Overview

Today, we are proud to introduce [eve](https://vercel.com/eve), an open-source agent framework for building, running, and scaling agents. eve is designed around the idea that building an agent should mean defining what it does without assembling all of the pieces that it needs to run in production. Instead, eve comes with production already built in:

*   Durable execution

*   Sandboxed compute

*   Human-in-the-loop approvals

*   Subagents

*   Evals

*   And more

eve is the framework that we build and run our own agents on.

Agents today are where the web was before frameworks, with everyone hand-rolling the same plumbing and nothing carrying over to the next one. [Next.js](https://nextjs.org/) ended this for the web, and eve is doing the same for agents.

## An agent is a directory

This is an eve agent.

`agent/  agent.ts                   # the model it runs on  instructions.md            # who it is  tools/    run_sql.ts               # what it can do    post_chart.ts  skills/    revenue-definitions.md   # what it knows  subagents/    investigator/            # who it delegates to  channels/    slack.ts                 # where it lives  schedules/    monday-summary.ts        # when it acts on its own`

A data analyst agent, readable at a glance

Each file describes one component of the agent, so at a glance, the tree tells you what an agent is, what it does, where it lives, and when it acts on its own.

### Create an eve agent in minutes

Every agent starts with its definition.

agent/agent.ts

`import { defineAgent } from "eve";export default defineAgent({  model: "anthropic/claude-opus-4.8",});`

Configuring the agent and its model in one file

The `agent.ts` file is where you configure the agent itself. You can define the model with one line, with provider fallbacks supported through [AI Gateway](https://vercel.com/docs/ai-gateway), and compaction, model options, and [other optional fields](https://beta.eve.dev/docs/agent-config#other-defineagent-fields) are there when you need them.

Giving your agent a job and personality is as simple as creating an `instructions.md` file, which serves as the system prompt that eve puts in front of every model call.

agent/instructions.md

`You are a senior data analyst. You answer questions about the team's data.- Prefer exact numbers to hand-waving. If you can compute it, compute it.- State the assumptions behind any number you report (date range, filters, grain).- Use the tools available to you rather than guessing. If you cannot answer from  the data, say so plainly.`

The agent's identity and standing rules, prepended to every model call

You create files for what your agent does, like `post_chart.ts` and `revenue-definitions.md` for tools and skills, and eve wires them into a working agent without any boilerplate or plumbing to manage. You can just focus on what your agent does instead of how it does it.

## Why we built eve

We had built agents for years at Vercel, [v0](https://v0.app/) among them. But once coding agents made building one something anyone could do, everyone did. We shipped hundreds of agents and internal apps, and it looked like a productivity revolution.

But underneath it, every team was building and rebuilding the same plumbing before their agent could do anything, and none of it carried over from one use case to the next. Each agent was designed for a different task, but they all had the same needs, and the same structure kept emerging to meet them. Agents have a shape.

eve is that shape made into a framework. Every generation of software earns its abstractions once enough people have built the same thing the hard way, and agents are there now.

## Batteries included

## 深度分析

### "Agents have a shape"：抽象时机的判断哲学

Vercel 团队在生产环境中运行 agent 多年（v0 是其中之一），当编码 agent 把"造一个 agent"的门槛降到人人可及之后，他们短期内上线了数百个 agent 和内部应用——表面上是生产力革命。但拆开来看，每个团队在 agent 真正干活之前，都在重复搭建同一套基础设施，且这些工作无法从一个用例迁移到下一个：任务各异，需求相同，结构却反复独立涌现。文章把这个观察压缩成一句话——"Agents have a shape"，而 eve 就是把这个 shape 固化成的框架。

这句话背后是一个可迁移的判断：**每一代软件只有在足够多的人用困难的方式重复构建同一件事之后，才"挣得"它的抽象**。Web 在手写 plumbing 的阶段停留多年才等到 Next.js；文章认为 agent 正处在同一个位置——人人手搓同样的管道，没有东西能延续到下一个项目。这给了一个实用的诊断信号：判断一个领域是否到了框架化时机，看的不是技术是否可行，而是**重复度**——当同一种结构在互不相干的团队里独立涌现时，标准化的收益才开始大于自建的成本。反过来说，在重复度不足的领域强行抽象，得到的往往是过早固化、很快被绕开的错误接口。

### 目录即架构：agent 的全部维度映射进一棵文件树

eve 的核心设计是把 agent 的七个正交维度各分配一种文件类型：agent.ts 定义模型（一行声明，支持经 AI Gateway 做提供商回退），instructions.md 定义"它是谁"，tools/ 定义"它能做什么"，skills/ 定义"它知道什么"，subagents/ 定义"它委托给谁"，channels/ 定义"它活在哪里"，schedules/ 定义"它何时自主行动"。开发者只需创建文件，eve 负责把它们装配成可运行的 agent，没有样板代码和管道要维护。

这种设计的深层价值是**可读性即架构文档**：文章给出的示例是一个数据分析 agent，目录树本身就是能力边界的完整声明——不读一行代码就能回答四个问题：这个 agent 是什么、能做什么、出现在哪里、什么时候会自己动手。这是"约定优于配置"在 agent 领域的落地：目录位置承担了语义，配置量被压到接近零。它还有一个隐含收益——agent 的变更就是文件 diff，code review、版本控制、权限审批可以直接复用 Git 的既有工作流，而不必为 agent 状态发明新的审计机制。

instructions.md 值得单独一提：把系统提示词从代码里分离成独立文件，意味着"人格与规则"的迭代不再触碰代码路径。示例中的规则——"优先精确数字而非含糊其辞""报告任何数字时声明假设（日期范围、筛选、粒度）"——这类行为约束放在 markdown 里，非工程角色也能参与修订，agent 的治理从纯工程问题部分变成了文档问题。

### "Batteries included"：生产原语才是真正的护城河

文章对 eve 差异化的表述很克制：不是更聪明的 prompt 模板，而是"agent 在生产中需要的一切随框架出厂"。具体拆开是四层：

- **持久会话**：agent 会等人、调慢系统、一跑数天甚至数周。eve 把每次对话建成带检查点的 durable workflow，会话可以在崩溃或重新部署后从断点精确恢复，而不是从头再来。
- **每个 agent 一个沙箱**：agent 生成的代码默认视为不可信，被隔离在与控制它的 harness 分离的安全上下文里；沙箱后端是适配器——部署时跑 Vercel Sandbox，本地跑 Docker、microsandbox 或 just-bash。
- **人工审批**：任意动作可配置为需要批准，agent 在该点暂停等待，且等待期间不消耗任何计算，获批后从原处继续。
- **连接即文件**：一个 connection 是指向 MCP server 或 OpenAPI 兼容 API 的文件；模型永远看不到连接的 URL 和凭据，认证由框架代理，交互式 OAuth 与令牌刷新内置。

"等待不消耗计算"这个细节最值得琢磨：它意味着检查点式持久执行不只是容错手段，而是把"agent 挂起等人类"从昂贵的轮询状态变成免费的休眠状态——human-in-the-loop 由此从折衷方案变成可以随意加密的默认设计，审批密度不再受成本约束。同理，"模型不见凭据"把安全边界从提示词层下沉到架构层：不是约束模型别泄露，而是让敏感数据根本不进入模型上下文。外加渠道只是小适配器文件（同一 agent 可出现在 Slack、GitHub 等入口，渠道间还能交接）和每次运行产出可回放的 trace，这些原语共同体现同一个框架哲学：**能用运行时保证的，就不要靠约定或提示词去求**。

### 范式对比与文章未回答的问题

与 Claude Code 的 "CLAUDE.md + 工具发现" 单文件范式相比，eve 的目录范式把多 agent、多渠道、定时任务当作一等公民——subagents/ 和 schedules/ 目录的存在意味着编排与时间维度被写进了文件结构本身，更适合长生命周期、多入口的生产 agent；单文件范式则更贴合个人深度任务场景。文章另一个值得注意的修辞是 Next.js 类比：它不只是宣传话术，也是一个可检验的赌注——押注 agent 的 shape（会话持久、沙箱、审批、子 agent、eval）是稳定的领域结构而非阶段性实现细节。如果 shape 漂移，框架约定反而会成为枷锁。文章没有回答的问题同样重要：eval 内置究竟保证可记录还是保证质量、框架锁定的迁移成本有多大、抽象层泄漏时的逃生舱在哪里。这些是在采用任何"batteries included"框架之前应实际压测的点，而不是读完发布文案就该相信的部分。

## 实践启示

1. **用目录结构定义 agent 能力边界**：不要把 agent 的所有配置塞进一个文件——用 eve 的目录范式将 instructions、tools、skills、subagents 分离到独立文件中。这提高了可读性、可测试性和团队协作效率。

2. **评估 agent 框架时，优先检查"生产原语"内置程度**：持久执行（durable execution）、沙箱计算（sandboxed compute）、人工审批（human-in-the-loop）这三个能力是否框架原语，决定了 agent 从原型到生产需要多少额外工程投入。

3. **用 instructions.md 定义 agent 的"人格"**：eve 的 instructions.md 模式（系统提示词作为独立文件）比在代码中硬编码 system prompt 更灵活。建议为每个 agent 维护一个 instructions.md，定义其角色、规则和行为边界。

4. **子 agent 作为目录而非配置**：eve 将 subagents 作为目录（每个子 agent 是一个完整的 agent 目录）的设计，使得子 agent 可以独立开发、测试和版本控制。这比在父 agent 配置中内联子 agent 定义更可维护。

5. **关注 Vercel 的 agent 生态演进**：eve 作为 Vercel 的 agent 框架，与 Next.js、AI Gateway、v0 形成完整的 agent 开发-部署-运行生态。如果你在 Vercel 生态内构建 agent，eve 应该是首选框架。

→ [原文存档](https://vercel.com/blog/introducing-eve)

---
## 关联
- 相关概念: [Harness Engineering](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/harness-engineering-framework.md)
- 相关: Agent 架构

---
