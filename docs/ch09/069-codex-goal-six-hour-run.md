# Codex Goal Six Hour Run

> 📊 Level ⭐⭐⭐⭐ | 14.9KB

## 概述

**`/goal`** 是 OpenAI Codex CLI v0.128.0（2026-04-30）中引入的持久化目标工作流特性，使 AI Agent 能够在数小时的暂停后无缝恢复执行，而无需人工重新输入提示词。

这一特性的核心价值在于将"长时间连续任务"从"需要人工盯守的会话"转变为"预先定义好成功合约的自主运行体"——任务启动后，工程师的职责从实时监控转向提前设计（目标定义、验收标准、反模式边界）。

## 核心机制

### 持久化目标状态

`/goal` 将目标描述持久化到 app-server 的状态存储中，而非仅存在于 Codex 进程的内存里。这使得目标状态能够跨越以下场景存活：

- **终端关闭**：进程终止，但目标记录仍在 app-server
- **笔记本休眠**：数小时后唤醒，app-server 状态仍在
- **多小时暂停**：5.5 小时的暂停期间目标不丢失

### 运行时续跑（Runtime Continuation）

恢复时，Codex 不需要用户手动输入指令，而是自动注入一条 developer message，提示模型继续执行。这区别于传统的"重新运行 prompt"模式——上下文从断点处延续，而非重新开始。

### 目标生命周期工具

模型获得专用工具用于目标生命周期管理：

- `task_complete` / `TASK_COMPLETE` 信号：声明任务已完成
- 目标状态查询：查看当前目标进度
- 续跑请求：模型可主动请求继续

## 实测案例：6 小时 44 分钟连续任务

| 指标 | 数值 |
|------|------|
| **Wall time** | 6h 44min |
| **实际模型计算时间** | ~41 分钟 |
| **累计输入 tokens** | ~6.8M |
| **Cache hit rate** | ~94% |
| **上下文压缩次数** | 1 次（~6.7M tokens 触发） |
| **最终状态** | `TASK_COMPLETE` |
| **模型** | `gpt-5.5`，reasoning effort: high |

### 任务背景

- **项目类型**：TypeScript monorepo（语音面试系统，含端到端场景）
- **配置**：`approval_policy = "never"`，`sandbox_mode = "danger-full-access"`
- **Prompt 设计**：~600 words，含 XML-style 块、阅读列表、工作规则、`done_when` 合约、反模式围栏
- **Timeline**：21:19 提交 → 21:20 首轮（57s 后中断）→ 5.5 小时暂停 → ~02:50 自动续跑 → `TASK_COMPLETE`

### 关键观察

1. **模型自文档化能力**：在 artifact 中明确标注了上游 TTS 库的 first-byte timing 字段无法测量的客观限制，而非自行填补空白数据
2. **Cache 效率**：94% 的 cache hit rate 意味着上下文压缩仅触发一次，整个长任务期间上下文演进高度连续
3. **续跑无人工介入**：5.5 小时暂停后模型自动从断点续跑，无需用户输入任何内容

## 与 Claude Code Ralph Wiggum Loop 的对比

Ralph Wiggum Loop 是 Claude Code 生态中通过外部脚本和 Git history 实现长任务接力的机制。两者在设计哲学上有根本差异：

| 维度 | Ralph Wiggum Loop | `/goal` |
|------|-------------------|---------|
| **实现方式** | Shell 脚本或外部插件 | 内置于 Codex CLI |
| **状态持久化** | Git history + 磁盘文件 | App-server APIs，原生目标状态 |
| **恢复行为** | 手动重新调用 | 自动 runtime continuation |
| **上下文管理** | 每次迭代独立 fresh context | 会话内自动压缩，连续演进 |
| **推理连续性** | 迭代间无状态 | 会话内持续积累 |
| **适用模型** | Claude Code | Codex (gpt-5.5) |
| **最佳场景** | 需要"每轮新鲜眼睛"的任务 | 长时间跨度、上下文演进关键的任务 |

## 深度分析

### 1. 时间结构的不对称性：41 分钟计算撑起 6 小时 44 分钟墙钟时间

这次运行最反直觉的事实是计算与墙钟时间的比例：6h 44min 的 wall time 中，实际模型计算只占约 41 分钟——超过 90% 的时间里 agent 处于等待、暂停或空闲状态。传统会话模型把这种空闲视为失败（终端一关，会话即死），而 `/goal` 把暂停变成一等公民状态：21:19 提交目标，21:20 首轮仅运行 57 秒即被中断，经过 5.5 小时暂停后于 ~02:50 自动续跑，最终以 `TASK_COMPLETE` 收束。首轮 57 秒即失败，却没有污染 5.5 小时后的续跑——检查点化的目标状态让"中断"从灾难降级为非事件，TUI 层的 pause/resume 控件还能在不杀死进程的情况下挂起与恢复，目标状态全程可见。

在 `/goal` 出现之前，连续性只能靠用户侧的工程纪律近似：手工维护上下文文件、重新调用时重新注入 prompt——这正是 Ralph Wiggum Loop 一类外部编排方案的本质。`/goal` 把这套能力第一方化：目标状态存进 app-server 而非进程内存，恢复时由 runtime continuation 自动注入 developer message，用户零输入。同一件工程从用户的脚本技巧变成平台的默认行为，是基础设施成熟化的典型路径。它同时揭示了长时程 Agent 的真正稀缺资源不是算力而是连续性：为 41 分钟的模型计算维护近 7 小时的状态基础设施，表面浪费，实质是对长任务真实时间线的承认——运行节奏由人类作息决定，夜间提交、清晨收获的使用模式，只有在目标状态跨越睡眠与休眠存活的前提下才成立。同时，TUI 提供的 create/pause/resume/clear 控件让目标成为可操作的对象——用户可以在任务运行中主动暂停、查看状态或清除目标，长时程自动化因此不是"点火后失联"，而是始终可观察、可干预的受控过程。

### 2. Token 经济学：680:1 的输入输出比与单次压缩的长上下文动力学

累计 ~6.8M 输入 tokens 对比 ~10K 输出与 ~2.6K 推理 tokens，输入输出比约 680:1——典型的验证密集型工作负载：模型的绝大部分工作在读取代码库、执行端到端语音场景并核对结果，而非生成文本——模型把 token 预算花在验证与执行上，价值产出（四个通过验证的端到端语音场景）与输出 token 量并不成正比。94% 的 cache hit rate 与"压缩仅在 ~6.7M tokens 处触发一次（已近任务尾声）"互为因果：压缩极少发生，前缀 cache 才能持续命中；反之每次压缩都重建上下文前缀，cache 大面积失效。

从 [Inference Optimization](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/inference-optimization.md) 的视角看，这对长任务成本建模有直接含义：近 7 小时里模型计算以短促回合分布，而每个回合都要重读整个累积上下文——94% 的命中率让这种反复自我重锚定的边际成本接近折扣价。与"每轮迭代 fresh context"的模式对比：后者每一轮都要以全价重建对代码库的理解，理解本身无法复利；前者整个运行共享同一条持续增长、从未重建的上下文主干，设计期写入的阅读列表与工作规则在第 6 小时仍被引用。`~/.codex/config.toml` 里的 `model_auto_compact_token_limit` 因此不只是性能旋钮，而是决定"上下文资产是否保值"的关键参数——若任务结构迫使频繁压缩，长会话模式的成本优势会迅速消失。

### 3. 设计期合约如何接管运行期监督

`approval_policy = "never"` 加 `sandbox_mode = "danger-full-access"` 意味着整场 6 小时运行不存在任何运行期许可门控。风险控制并未消失，而是前移为设计期的三重围栏：`done_when` 合约提供可判定的完成判据（最终"四条目标端到端语音场景全部通过验证"即合约兑现）、反模式围栏预先声明禁止事项、阅读列表限定信息来源。~600 词的 XML-style prompt 不是任务描述，而是整个运行期的治理文件；与 `model_auto_compact_token_limit` 一起，构成设计期的三个关键旋钮——审批边界、完成判据、上下文预算全部在第一轮运行前锁定。

尤其值得注意的是模型对不可测数据的处置：上游 TTS 库的 first-byte timing 字段因库限制无法测量，模型选择在 artifact 中写入带解释的显式 null，而非填补编造数据。这种认识论上的诚实是无监督长运行可信的前提——设计期的阅读列表与工作规则不仅约束"做什么"，也在塑造"如何对待不知道的事"。supervisor→architect 转变的深层含义正在于此：运行期没有人工纠偏兜底，诚实性必须被编码进设计期的合约与围栏，而不能寄希望于运行期的临场判断。

### 4. 适用边界的风险分类学含义

五类不适场景并非泛泛的使用建议，而是一套设计期风险分类学，每一类都对应"预先冻结的合约"模式的一个隐含假设被打破：成功标准未定义——合约无从兑现；探索性工作——目标本身随认知演化，冻结的目标成为错误地图；安全关键路径——无审批门控放大单次失误的代价；外部依赖不明确——第 5 小时撞墙的风险无法在设计期消解；短任务——状态基础设施的 overhead 超过 10 分钟以下任务的全部收益。五类的共同分母是：凡终点无法预先写成可判定合约、或单次错误代价随运行时长线性放大的任务，都不适合此模式。

这套边界与 [Codex /goal 长任务目标运行时](https://github.com/QianJinGuo/wiki-public/blob/main/entities/codex-goal-agent-runtime.md) 的状态机分析互相印证：`/goal` 的本质是把"任务的终点"提前固化为状态机中一个可判定的状态，由 `task_complete`/`TASK_COMPLETE` 信号触发收敛。凡是终点无法预先判定的任务（探索、研究、依赖外部响应的工作），强行套用只会把模型对目标的误读固化成数小时的错误执行。工具选择的判据因此不是"任务有多难"，而是"终点能否预先写成合约"。换言之，`/goal` 用运行期的零介入换取设计期的全部责任，这种交换只在终点可判定的任务上净收益为正。
## 实践启示

1. **用 `done_when` 合约替代开放式目标**：在提交长任务前，必须明确定义"任务完成"的验收标准。 `done_when` 合约不是可选的装饰，而是整个运行模式的基石。没有清晰的合约，长任务就失去了质量锚点。

2. **反模式围栏（anti-pattern fences）是质量保险**：在 prompt 中明确标注"不要做什么"与"要做什么"同样重要。 特别是对于长时间运行的任务，AI 可能在一个错误方向上走很远，反模式围栏提供了早期的干预机会。

3. **设计适合长任务累积的上下文结构**：阅读列表、工作规则、XML-style 块结构——这些 prompt 设计实践不是形式主义，而是为模型提供了长时间推理所需的参考框架。 短、模糊的 prompt 在短任务中勉强可用，但在 6 小时运行中会被上下文膨胀迅速放大缺陷。

4. **对于需要"新鲜眼睛"的任务，Ralph Wiggum Loop 更适合**：如果任务每一轮都需要重新审视代码现状（例如大规模重构中需要持续判断），每次迭代的 fresh context 反而是优点。 工具选择应基于任务性质，而非单一工具的流行度。

5. **跨模型审查时避免同一模型的盲区**：文章提到 Claude 模型写的代码让 Codex 审查，反之亦然。 不同模型的知识结构和关注点不同，交叉审查能显著提高问题发现率。在团队中建立机制让不同模型交叉审查，能利用各自模型的独特优势。

## 适用边界

`/goal` 并非所有场景的最优选择。以下情况应避免使用：

1. **成功标准未定义**：`done_when` 合约是必需的，非可选
2. **探索性工作**：早期"先摸清这个代码库"阶段受益于人工反馈
3. **安全关键路径**：认证系统、支付流程、敏感数据处理
4. **外部依赖不明确**：在第 5 小时突然撞墙的风险高
5. **短任务**：10 分钟以下的交互工作不值得引入 overhead

## 范式转变

> **Old**: Autonomous AI runs are sessions you monitor, ready to intervene when things go sideways.
> **New**: Autonomous AI runs are contracts you write upfront, then get out of the way.

这一转变将工程师角色从 **supervisor（监督者）** 重塑为 **architect（架构师）**：

- **质量决定因素前移**：Prompt 质量、成功标准、反模式围栏、阅读列表——这些在第一轮运行前就已决定最终质量
- **运行期职责极简**：任务启动后，工程师的介入频次大幅降低
- **上下文演进价值**：长时间连续运行的上下文积累是有价值的，而非需要每次"刷新"的问题

## 相关实体

- [Codex /goal：长任务Agent的目标运行时](https://github.com/QianJinGuo/wiki-public/blob/main/entities/codex-goal-agent-runtime.md) — 若飞源码级拆解，目标状态机 + completion audit 协议 + budget_limit 收束模板
- Claude Code / OpenClaw Memory 对比 — 记忆架构与 Codex 的对比参考
- [Anthropic Claude Code 大型代码库最佳实践](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-claude-code-large-codebase-best-practices-50002a089323.md) — Claude Code 在大规模代码库中的实践
- [Claude Code Session 管理 1M Context](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-session-management-1m-context.md) — 长上下文会话管理

- [MOC](https://github.com/QianJinGuo/wiki-public/blob/main/moc/openai-developer-ecosystem.md)
## 相关概念

- [Multi-Agent Systems](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/multi-agent-systems.md) — 多 Agent 协作框架
- [Production Agent Engineering](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/production-agent-engineering.md) — 生产级 Agent 工程实践
- [Inference Optimization](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/inference-optimization.md) — 推理效率优化（cache hit rate 相关）

## 原始存档

→ [原文存档](https://tectontide.com/en/blog/codex-goal-six-hour-run/)

---

