# Claude Code 源码拆解：从启动到多 Agent 扩展层

> 📊 Level ⭐⭐⭐ | 13.8KB

## 八大模块
1. **入口三段式**：分流→进程初始化→会话准备，进程/交互状态分离
2. **REPL 控制台**：不是消息展示器，而是汇总能力面+归并事件流的运行时控制面
3. **Query Loop 状态机**：prefetch→budget→compact→stream→tool→write-back 闭环，维护跨迭代状态
4. **Tool Runtime**：四段式执行（解析→校验→权限→执行），横切问题（校验/并发/错误/回填）收敛统一
5. **Permission System**：四层权限模型（规则→运行时判定→交互→沙箱隔离），可解释的执行链
6. **Task Runtime**：统一任务抽象（pendingMessages/isBackgrounded/retain），子Agent先任务后智能体
7. **扩展层**：MCP/Skills/Plugins统一翻译为内部对象，外部动态/内部稳定
8. **总架构**：三条主干链路（控制链/执行链/任务链）+扩展层

## 核心架构原则
- **复杂度分层**：边界→启动层，连续运行→Query Loop，行动协议→Tool Runtime，风险治理→Permission，长时执行→Task Runtime，平台增长→扩展层
- **三条主干链路**：控制链（定边界+推理）、执行链（Tool→Permission→sandbox→副作用）、任务链（后台/子Agent/远程统一生命周期）
- **外部可以热闹，内部必须收敛**

## 关键设计对比
| 模块 | 常见错误 | Claude Code 做法 |
|------|---------|----------------|
| 启动层 | 一个大main拉起全世界 | 三段式分流，复杂度前置 |
| REPL | 薄输入框+消息列表 | 运行时控制台，能力面汇总 |
| Query Loop | 单次模型调用 | 状态机，跨迭代状态维护 |
| Tool Runtime | 简单函数签名 | 带schema/校验/权限/并发/回填的受控协议 |
| Permission | 弹窗机制 | 四层可解释执行链+沙箱隔离 |
| 多Agent | prompt分工 | 统一任务抽象，生命周期管理 |

## 相关维度的深度分析
- **[Claude Code Prompt Context Harness](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-prompt-context-harness.md)**（飞樰）侧重 Prompt 模块化/Harness 安全/多 Agent 体系
- **[Claude Code Agent Engineering](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-agent-engineering.md)**（SooKool）侧重 StreamingToolExecutor/主循环/压缩/小模型/Hook
- **[Openclaw Architecture](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/openclaw-architecture.md)**（800行轻量架构）与 Claude Code 同体系但更精简
- **[Agent Skill Writing](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-skill-writing.md)** Skill 编写规范对应 Fat Skills 理念
- **[Hermes Agent](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/hermes-agent.md)** Hermes 的 Self-Evolving 与 Claude Code 架构的关系

## 相关实体
- [Claude Code 源码解析：Skills/MCP/Rules 底层机制对比](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-skills-mcp-rules-source-analysis.md)
- [Claude Code Prompt 提示词体系源码解析](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-prompt-source-analysis.md)
- [Claude Code 接入自建开源模型：企业私有化与降本实践 | 亚马逊AWS官方博客](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-open-source-model-enterprise-practice.md)
- [Claude Code 设计原则与对照分析](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-architecture-analysis.md)
- [Claude Code 架构解析](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-architecture.md)
- [Claude Code 源码深度解析（13 核心机制）](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-source-deep-dive-warrior.md)
- [Boris Cherny — 从 IDE 到 Agent 控制台](https://github.com/QianJinGuo/wiki-public/blob/main/entities/boris-cherny-ide-to-agent-console.md)
- [Agent 与后端统一架构](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agent-backend-unification.md)
- [Claude Code 架构深度分析](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/claude-code-deep-architecture-analysis.md)
- [从多智能体编排到AI自主决策：资损防控体系的架构演进](https://github.com/QianJinGuo/wiki-public/blob/main/entities/从多智能体编排到ai自主决策资损防控体系的架构演进.md)
- [Hermes-Agent Kanban 实测 — 商业 CLI 作为上层 Orchestrator](https://github.com/QianJinGuo/wiki-public/blob/main/entities/hermes-agent-kanban-deep-test.md)
- [Claude Code vs OpenClaw 记忆系统 — 向量数据库必要性反思](https://github.com/QianJinGuo/wiki-public/blob/main/entities/读完-claude-code-和-openclaw-的-memory-源码我对agent记忆需要向量数据库这件事产生了怀疑.md)
- [Claude Code 架构深度解析](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-deep-architecture-analysis.md)
- 深入理解 Claude Code 源码中的 Agent Harness 构建之道
- [Agent Memory System 设计指南](https://github.com/QianJinGuo/wiki-public/blob/main/queries/agent-memory-system-design.md)
- [Agent Harness 架构](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-harness-architecture.md)
- [Anthropic 官方技能最佳实践：14 个可复用的 Agent Skills 设计模式](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-官方技能最佳实践14-个可复用的-agent-skills-设计模式.md)
- [基于多智能体架构的深度思考交易系统](https://github.com/QianJinGuo/wiki-public/blob/main/entities/构建基于多智能体架构的深度思考交易系统.md)
- [IMClaw：通过微信/飞书操控ClaudeCode/Codex/GeminiCLI/Pi Agent蜂群](https://github.com/QianJinGuo/wiki-public/blob/main/entities/imclaw通过微信飞书操控claude-code-coodex-gemini-clipi-agent蜂群.md)
- [Claude Code 源码核心机制详解](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-core-internals.md)
- Claude Code MCP Server
- [200人销售团队企业级 Agent 知识库问答系统架构设计](https://github.com/QianJinGuo/wiki-public/blob/main/queries/sales-team-agent-knowledge-base-architecture.md)
- [Agent 上下文窗口管理对比](https://github.com/QianJinGuo/wiki-public/blob/main/entities/context-window-management.md)
- [Agent Memory 系统性框架](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agent-memory-systematic-framework.md)
- [Boris Cherny 新访谈：开发工具正在从 IDE 变成 Agent 控制台](https://github.com/QianJinGuo/wiki-public/blob/main/entities/boris-cherny-新访谈开发工具正在从-ide-变成-agent-控制台.md)
- [Boris Cherny 新访谈：开发工具正在从 IDE 变成 Agent 控制台](https://github.com/QianJinGuo/wiki-public/blob/main/entities/boris-cherny-新访谈开发工具正在从-ide-变成-agent-控制台-v2.md)
- [Claude 发布官方报告，承认存在 3 处质量退化问题](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-发布官方报告承认存在-3-处质量退化问题.md)

- [Claude Code 开发负责人：为何放弃 RAG 而选择 Agentic Search](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code开发负责人-为何放弃rag而选择agentic-search.md)
- [Harness如何支撑Agent在生产环境稳定运行？](https://github.com/QianJinGuo/wiki-public/blob/main/entities/harness-production-agent-engineering-deficit.md)
- [Agent架构关键变化：Harness正在成为新后端](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-architecture-harness-new-backend.md)
- [claude-code-7-layer-memory-architecture](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-7-layer-memory-architecture.md)
- [Agent 原理、架构与工程实践](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-engineering-principles-architecture-practice.md)

- [MOC](https://github.com/QianJinGuo/wiki-public/blob/main/moc/wiki-master-map.md)
## 深度分析
### 复杂度安放：整个架构的第一命题

Claude Code 要同时支撑本地交互、headless、SDK、remote session、后台任务与会话恢复等形态。源码拆解显示它应对的方式不是把逻辑堆进一个大 main，而是先回答"这类复杂度该待在哪一层"：进程与交互状态的分离前置到三段式启动；上下文治理、失败恢复、工具回灌这类连续运行课题收进 Query Loop；工具副作用的协议化交给 Tool Runtime；风险治理交给 Permission System；长时执行交给统一 Task 抽象。这是关注点分离的具体化——每个模块只解决自己那一层的问题，不跨层兜底。[Openclaw Architecture](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/openclaw-architecture.md) 的 800 行轻量实现是同一分层思想的极简对照——关键不在代码量而在分层纪律。

### Query Loop：从模型调用循环到运行时层

最容易低估的模块是 Query Loop。它维护一组跨迭代状态（messages、toolUseContext、autoCompactTracking、maxOutputTokensRecoveryCount、turnCount 等），主循环每轮执行 prefetch → budget → compact → stream → tool → write-back 的闭环。四类原本容易散落各处的逻辑被拉回主循环正中央：长上下文治理走 snip → microcompact → collapse → autocompact 的递进降级；失败恢复为 prompt-too-long、max_output_tokens、fallback model 各留显式 runtime 路径；工具结果标准化为 user message 回灌主流；memory 与 skill 预取则藏进流式输出和工具执行的空隙。坏路径的显式设计是与"prompt 里加 if-else 兜底"的本质区别——治理是 runtime 课题，不是 prompt 技巧。[Claude Code Agent Engineering](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-agent-engineering.md) 对主循环与压缩机制的独立拆解可作交叉验证。

### 执行链：把"模型想动"变成"受控地动"

执行链串起 Tool Runtime → Permission Decision → sandbox → 副作用。Tool Runtime 用四段式（解析→校验→权限→执行）把参数校验、isConcurrencySafe 并发治理、进度上报、错误归一化、结果回填收敛为一套横切协议，甚至支持模型仍在流式输出时工具先行执行、靠状态跟踪与结果缓冲保证正确性。Permission System 则是四层模型：规则层保留来源与理由，运行时判定层（classifier/hooks/coordinator）尝试自动消化，交互层仅在必要时介入，执行隔离层把逻辑权限映射为真实的文件/网络/命令边界——auto mode 甚至主动裁剪过宽的 Bash wildcard，沙箱是 permission 的落地面而非附属物。结构化的 PermissionDecision（allow/ask/deny）让每次决策可解释、可追溯。

### 任务抽象与扩展收敛：两条"不撕裂主会话"的设计

Task Runtime 的关键洞察是**子 Agent 先是任务对象，才是智能体**：LocalAgentTaskState 用 pendingMessages、isBackgrounded、retain、evictAfter 等字段统一表达后台化、本地 subagent、in-process teammate、remote agent，前后台差别被降为调度与可见性差异。扩展层遵循同一种克制：MCP prompt 翻译为 Command、MCP tool 翻译为 Tool、Skill 只是轻量能力声明（allowedTools/whenToUse/model/hooks），坚持"外部可以热闹，内部必须收敛"——面对更多外部世界时，系统内部只说同一种语言。[Claude Code Prompt Context Harness](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-prompt-context-harness.md) 与 Claude Code Harness Deep Understanding 分别从 Prompt/Harness 与多 Agent 体系角度补充了这条扩展链路的细节。

→ [原文存档](https://mp.weixin.qq.com/s/VHVZV0rrCxYkbrxjuQzIAQ)

## 实践启示
1. **先定义执行边界，再发起第一轮推理**：启动层不把模式/边界/权限/上下文装配清楚，后面每个宿主都会偷偷长出自己的运行语义。三段式启动（入口分流 → 进程级初始化 → 会话级准备）值得借鉴。
2. **当 Agent 进入连续运行阶段，Query Loop 必须升级成状态机**：不是单次模型调用，而是 prefetch → budget → compact → stream → tool → write-back 的闭环，维护跨迭代状态（messages、toolUseContext、maxOutputTokensOverride、autoCompactTracking 等）。
3. **工具一旦开始碰副作用，工具层就必须制度化**：四段式执行（解析 → 校验 → 权限 → 执行）统一处理参数校验、并发治理、进度上报、错误归一化、结果回填。Tool Runtime 是"把自由发挥变成可交付动作"的那一层。
4. **权限系统的核心不是确认框，而是可解释的执行链**：四层权限模型（规则 → 运行时判定 → 交互 → 沙箱隔离）加上结构化的 PermissionDecision 对象（allow/ask/deny），让权限决策可追溯、可干预。
5. **多 Agent 的前提不是 prompt 分工，而是统一任务抽象**：把后台任务、子任务、远程执行统一到一张任务状态表上，子 Agent 先是任务对象（pendingMessages/isBackgrounded/retain），才是智能体。
6. **外部可以热闹，内部必须收敛**：MCP/Skills/Plugins 统一翻译成内部对象，系统内部只说同一种语言，不让扩展来源导致内部对象模型爆炸。
7. **REPL 是运行时控制台，不是消息展示器**：汇总能力面 + 归并事件流，让用户看到系统正在执行什么、为什么停下来、当前有哪些能力、后台有哪些任务。
8. **坏路径需要显式设计**：上下文治理（snip → microcompact → collapse → autocompact）、失败恢复（reactive compact、max output recovery、fallback model）、工具回灌都要有 runtime 路径，不能只靠 prompt 兜底。

---
