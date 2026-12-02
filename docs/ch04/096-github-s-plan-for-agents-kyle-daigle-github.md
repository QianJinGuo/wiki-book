# GitHub's plan for Agents — Kyle Daigle, GitHub

> 📊 Level ⭐⭐⭐ | 11.9KB

> Latent Space 播客对 GitHub COO Kyle Daigle 的深度访谈，讨论 GitHub 在 AI Agent 时代的战略方向、内部 AI 工作流、开源生态面临的挑战，以及 Copilot 从代码补全到云 Agent 的演进路径。

→ [原文存档](https://www.latent.space/p/github)

## 摘要

这篇 Latent Space 播客访谈中，GitHub COO Kyle Daigle 分享了 GitHub 在 AI Agent 时代的全方位思考。核心主题包括：Coding Agent 带来的 1400% 提交量增长对基础设施的冲击、GitHub 内部的 AI 工作流实践（WorkIQ、MCP、微技能架构）、开源社区面临的 AI 生成代码洪水挑战、以及 Copilot 从代码补全到 CLI、桌面应用、云 Agent 的完整演进。

## 核心要点

### 1. 规模冲击：14x 提交增长

2026 年 GitHub 的 coding agent 活动增长了 1400%。2025 年全年 10 亿次提交，2026 年按当前速度将达到每周 2.75 亿次、全年约 140 亿次。GitHub Actions 从 2023 年的 5 亿分钟/周增长到 2025 年的 10 亿分钟/周，当前仍在加速。这些数字背后是基础设施从「为人类开发者的人类速度设计」到「为 Agent 的机器速度运行」的根本性转变。

### 2. GitHub 内部 AI 工作流

Kyle Daigle 详细描述了 GitHub 内部（3000 人）的 AI 实践方式：

**工具栈**：GitHub + Teams（视频）+ Slack（ChatOps）+ Email，通过 WorkIQ MCP Server 统一接入。虽然已被微软收购 8 年，GitHub 仍然使用 Slack，因为所有 ChatOps 工具链都深度集成在 Slack 范式中。

**工作方式**：核心是**向后看（looking backwards）**而非向前看。Kyle 描述的典型工作流是：让 Agent 回顾本周所有 PR、在线发布内容、Obsidian 笔记、Teams 会议记录、Slack 对话，然后综合出本周实际发生了什么，生成消息摘要推送到 GitHub Issues/Discussions 中继续讨论。

**微技能 vs 大技能**：GitHub 正在从「大型完美技能包」转向**原子化微技能**。每个微技能只做一件事（如「识别最重要的营销信息」），然后通过指令书将它们组合。大型技能包的问题是脆弱——几周后环境变化，你无法灵活调整。微技能像乐高积木，可以自由重组。

**"15 agents on Saturday"**：Kyle 描述了周末陪孩子打长曲棍球（lacrosse）时同时运行 15 个 Agent 的工作方式——这代表了 former developers in leadership 的独特优势：既有技术背景理解工具，又有业务知识定义问题。

### 3. 开源生态的 AI 洪水

Agent 生成的代码量激增带来了严重的开源治理问题：

- **Slop forks**：AI 大量生成的低质量 fork 污染生态系统
- **PR 洪水**：当大多数 PR 来自 Agent 时，维护者的审查能力成为瓶颈
- **依赖管理**：AI 是否改变了 vendor 依赖和供应链安全的格局
- **信任机制**：如何在 Agent 生成代码的世界中维持开源的信任社会契约

访谈议程把 prompt requests（类似 PR 但面向 Agent）、vouching 机制、AI 辅助审查列为待讨论的信任机制（本页所据转录片段未展开）；npm 收购后的供应链安全经验（2FA、token 失效）则作为 Agent 时代的前传被提及。

### 4. Copilot 演进路径

Copilot 正从代码补全工具演进为完整的开发平台：

- **CLI**：命令行集成
- **Desktop App**：独立桌面应用
- **Cloud Agents**：云端 Agent 执行
- **SDK**：开发者可编程接口
- **Context & Memory**：个性化规则和上下文记忆，使 GitHub「按 Kyle 想要的方式行事」

### 5. Actions 作为通用计算层

GitHub Actions 已从 CI/CD 工具演变为**通用安全 Agent 计算层**。Kyle 强调了 Actions 的任意代码执行能力和安全隔离特性，使其成为 Agent 运行时的天然选择。这与 webhooks、API 的历史一脉相承——GitHub 始终在构建「让外部系统安全执行代码」的能力。

## 深度分析

### 规模冲击与审查瓶颈

2025 年 GitHub 全年 10 亿次提交；2026 年变成每周 2.75 亿次，线性外推全年 140 亿次。同期 Actions 从 5 亿分钟/周涨到 10 亿分钟/周。 关键不在 1400%，而是它落在什么系统上：一套按"人类以人类速度提交"设计了十八年的基础设施。 提交量只是最上层信号，被挤压的是 CI 队列、数据库写入和可用性预算——访谈期间 GitHub 出现过 89.91% 可用性的公开事故。

访谈把问题收敛成三个问句：每个想法都变成一次构建时 CI/CD 跟不跟得上？slop 洪水下维护者活不活得下来？GitHub 能不能在成为 Agent 操作层的同时保住软件的社会契约？ 三者指向同一事实：生成侧吞吐可近似无限扩张，审查侧不能。提交量涨 14 倍不等于可合并价值涨 14 倍，差额堆在 PR 队列、CI 分钟和 on-call 上；周末产出的 PR 再多，交付取决于一周内有几人读完合并。

### 微技能：可组合性优于完整性

GitHub 内部从"大型、漂亮、完美"的技能包退回原子微技能。Kyle 的判断是"下载下来跑完整个工作流"的完美技能正在退场：几周后环境一变，想改一处，整个 mega-skill 就废了。 取而代之的是只做一件事的技能，例如"给定任意 MCP server，找出最重要的营销信息"，再靠一本共同维护的指令书把积木拼起来。

三个约束值得抄：单一明确语义；接口是自然语言而非编程 API；组合逻辑是可读可编辑的文本。最 magic 的是最后一点——结果不对就把技能打开，用英文改一句，行为就变了。 代价是编排责任转移给使用者：没有管线兜底，要自己定顺序、处理中间失败、定义什么叫"做好了"。而"做好了"最难标准化——同样叫 summarize，给分析师和客户的含义完全不同，这就是他说的细微变体矩阵。 原子技能失败能定位到单步，mega-skill 失败只能整体重跑——这也是 former developers 的优势：懂工具边界，又懂该拼什么。

### 向后看：综合比生成更容易被验证

Kyle 最高频的用法不是"帮我写"而是"帮我回忆"：让 Agent 过一遍当天所有 PR、所有对外内容、过去三个月的材料、Obsidian 里的相关提及，再通过 WorkIQ 的 MCP server 拉 Teams 转录和 Slack 记录，回答"本周对外信息实际上是什么"。 这是递归向后的循环：先看已发生什么，再决定下一步。

它便宜且容易被信任，因为可验证性不对称：生成新内容要逐句判断真假；综合已有上下文只需判断"有没有漏""归因对不对"，而这恰是当事人最快最擅长的。产物写回 Issues 或 Discussions 继续讨论， 摘要因此进入组织可审计的记录。

### 信任与来源：从"谁写的"到"谁担保的"

开源的社会契约建立在"人类审查人类"上。多数 PR 来自 Agent 时，三根支柱同时松动：审查者注意力成为稀缺资源；"谁写的"不再等于"谁负责的"；AI 生成的低质 fork 稀释生态信号。 议程把 slop forks、vendoring、prompt requests、vouching、AI 审查列为核心议题， 但那只是问题的形状。

能站住的方案至少要四件东西：可归属的作者身份、可审查的 diff、可执行的策略、有后果的担保。前两项是工程，后两项是制度——1400% 的增长意味着制度必须先于工程落地。

### 工具层与控制面

技能进仓库共享、CLI 或桌面 App 调用、3000 人读同一批 GitHub/Teams/Email/Slack 上下文， WorkIQ 的 MCP server 是上下文总入口， Actions 凭任意代码执行与隔离边界从 CI 工具变成 Agent 的通用计算层。 合起来是正在成形的形态：工具注册表 + 带权限的 server + 安全执行层。

难点在控制面，不在模型选择。一个人周末并行跑 15 个 Agent 时， 要回答每个 Agent 用谁的身份、能读哪些仓库、写入是否需审批、失败叫醒谁、成本记在哪。把 Agent 当"更快的我"会让身份混在一起，审计时分不清人与机器；可控做法是独立身份、独立配额与日志。

### 乐观边界

访谈最乐观的假设是 Agent 吞吐会转化为交付，但它自己给的数据不支持这个跳跃：89.91% 的可用性说明平台尚未消化现有增量；"每个想法都变成一次构建"意味着 CI 成本随想法数线性上升；微技能把编排与排错负担转给非技术使用者，而排错能力不会随 CLI 下发。 更现实的顺序是先把审查自动化、按 Agent 计量成本与权限做上去，再扩大数量，否则只会得到陡峭的 activity 曲线和平坦的 merged-PR 曲线。

注：所据转录只覆盖前二十分钟，其余章节仅有议程条目。

## 实践启示

1. **向后看的工作流设计**：AI Agent 最高效的应用可能不是「向前生成新内容」，而是「向后综合已有上下文」——回顾、总结、连接分散的信息
2. **微技能 > 大技能**：构建 AI 工作流时，优先设计原子化的微技能，通过运行时组合而非预定义管线来应对需求变化
3. **基础设施预扩容**：如果系统为人类速度设计，Agent 的使用会迅速击穿容量上限。提前规划 10-100x 的增长余量
4. **开源信任机制重构**：在 Agent 生成代码成为常态的世界中，需要新的代码来源标注、质量保证和责任归属机制
5. **按 Agent 计量与隔离身份**：为每个 Agent 分配独立凭据、配额和日志，成本与权限按 Agent 归属；共用一个 token 会让审计无法区分人与机器
6. **把审查吞吐当作优化目标**：生成侧扩容最容易也最不值钱，先投入自动分级、风险标注和可复现 CI，再扩大 Agent 数量

## 相关实体

- [Openclaw 完全指南这可能是全网最新最全的系统化教程了32W字建议收藏](https://github.com/QianJinGuo/wiki-public/blob/main/entities/openclaw-完全指南这可能是全网最新最全的系统化教程了32w字建议收藏.md)
- [两万字详解Claude Code源码核心机制](https://github.com/QianJinGuo/wiki-public/blob/main/entities/两万字详解claude-code源码核心机制.md)
- [存之有序治之有矩Agent 记忆系统的工程实践与演进](https://github.com/QianJinGuo/wiki-public/blob/main/entities/存之有序治之有矩agent-记忆系统的工程实践与演进.md)
- [构建基于多智能体架构的深度思考交易系统 V2](https://github.com/QianJinGuo/wiki-public/blob/main/entities/构建基于多智能体架构的深度思考交易系统-v2.md)
- [Harness Engineering Framework](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/harness-engineering-framework.md)
- [Agent 编排模式](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agent-orchestration-patterns.md)
- [Agent 安全架构](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agent-security-architecture.md)
- [Agent 身份可移植性](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agent-identity-portability.md)

---
