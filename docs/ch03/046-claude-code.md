# Claude Code 命令完全指南

> 📊 Level ⭐⭐⭐⭐ | 15.4KB

## 概述
Claude Code 命令系统化指南——5 分类（会话/模型/权限/扩展/高阶）+ 分阶段优先级 + 速查表。核心理念：命令不是拿来背的，知道什么时候用、为什么用才关键。

## 五大类命令体系
### 第一类：会话与上下文管理
最基础也最常用，直接决定日常体验。
| 命令 | 用途 | 关键区别 |
|------|------|---------|
| `clear` | 彻底清空重开 | 不适合日常整理，适合"重开一局" |
| `compact` | 压缩上下文，保留主线 | 比 clear 更该高频使用 |
| `context` | 可视化查看上下文状态 | 先看状态，再决定怎么收 |
| `resume` | 恢复之前的会话 | 减少重复铺垫 |
| `rewind` | 回退到之前的节点 | 精细化回退，非全盘重开 |
| `recap` | 一句话阶段性收口 | 长任务节点整理进度 |
> 最容易被低估的是 `compact`——很多人一乱就 `clear`，但更稳的做法是先想：这个任务是该重开，还是该瘦身。

### 第二类：模型、推理强度与成本
解决"让谁、用什么状态来做"的问题。
**核心判断：执行型 vs 判断型**

- **执行型任务**（改明确代码/修定位清楚的 bug/补实现细节）→ 优先效率
- **判断型任务**（分析链路/多方案取舍/排查原因）→ 优先能力
| 命令 | 用途 |
|------|------|
| `model` | 选谁来做 |
| `effort` | 这件事要不要多想（明确则收低，复杂往上拨） |
| `status` | 确认当前模型/账号/连接状态 |
| `cost` | 看成本、计划用量、活动统计 |
| `stats` | 看 Token 结构、时间维度、代码改动量、活动分布 |

### 第三类：权限、安全与排障
解决"为什么该能做但做不成"的问题。
**三层权限体系：**
1. **permissions** — allow/ask/deny 三类规则，deny 优先级最高
2. **auto mode** — 运行时尽量少打断，不替代 permissions 静态边界
3. **sandbox** — 减少确认的同时保留执行边界
**三层分清楚：**

- **permissions**：哪些能做、哪些要问、哪些禁止
- **auto mode**：哪些调用可以自动放行
- **sandbox**：即使执行也只在边界内（项目目录内文件/网络）
| 命令 | 用途 |
|------|------|
| `permissions` | 管理 allow/ask/deny 规则 |
| `doctor` | 先体检再排障（刚配置完不好使时用） |
| `debug` | 开启调试日志，把问题卡在哪一层看清楚 |
| `sandbox` | 项目目录内连续执行，减少确认保留边界 |
| `security-review` | 涉及权限/数据/文件/外部输入时补安全检查 |
| `fewer-permission-prompts` | 基于历史使用记录，把低风险高频确认沉淀成 allowlist |

### 第四类：扩展能力
把 Claude Code 从"临时问答工具"变成"可复用工作流工具"。
**判断标准：**

- 长期事实 → `memory`
- 操作流程 → `skills`
- 专门角色 → `agents`
- 固定时机自动执行 → `hooks`
- 连接外部系统 → CLI + skill（MCP 优先于没有好 CLI 的情况）
- 定期重复执行 → `schedule`
| 命令 | 用途 |
|------|------|
| `memory` | 只放长期稳定信息，不要当会话垃圾桶 |
| `skills` | 把重复流程沉淀成可复用命令 |
| `agents` | 拆出专门角色（code-reviewer/debugger），主会话变协调者 |
| `hooks` | 把固定动作自动化（格式化/测试/危险命令拦截） |
| `mcp` | 没有好用的官方 CLI 时考虑；优先 CLI + skill |
| `schedule` | 把低风险重复性检查变成 routine |

### 第五类：高阶效率和工作流
长链路任务的"效率放大器"。
| 命令 | 用途 | 适用条件 |
|------|------|---------|
| `batch` | 大规模可拆分代码改造 | 范围大 + 子任务独立 + 验收标准清楚 |
| `simplify` | 功能做完后的代码收口 | 复用/质量/效率问题 |
| `loop` | 持续盯一件事（等部署/CI） | 优先用于"看"和"查" |
| `autofix-pr` | 监听 PR，CI 失败/reviewer 评论时自动修复 | 明确反馈和 CI 失败 |
| `team-onboarding` | 生成团队上手指南初稿 | 团队推广 |
| `powerup` | 交互式学习新功能 | 跟不上更新节奏时 |
| `release-notes` | 直接在 CC 里看版本更新 | 确认命令从哪个版本开始有 |

## 分阶段优先级
**第一优先级**（直接影响日常体验）：`compact`、`permissions`、`model`、`effort`
**第二优先级**（有反馈地使用）：`context`、`stats`、`cost`、`doctor`、`debug`
**第三优先级**（用深）：`skills`、`hooks`、`agents`、`sandbox`
**第四优先级**（看场景）：`mcp`、`schedule`、`batch`、`autofix-pr`

## 核心理念
> Claude Code 最值得学的，不只是怎么问，还有怎么用。命令不是拿来背的，知道什么时候该用哪个、为什么用它、用完能解决什么问题，才关键。
不要为了"高级"而高级——先解决真实问题，再选择合适命令。

## 深度分析

### 决策树视角：五类体系回答五个不同的问题

五分类表面上是功能归类，实质上是一棵按顺序追问的决策树。会话与上下文管理回答"当前的对话状态还值不值得继续"——速查表把"会话聊乱了"的第一反应设计为先 `context` 查看、再 `compact` 瘦身、最后才 `clear` 重开，这个排序本身就是一条"先观测、后收缩、最后丢弃"的决策链，而非三个并列选项。模型与成本类回答"派谁、用多大力气"，其中 `effort` 的原则被明确写成"不是越高越好"，而是随任务明确度调节——核心不是"选最强模型"，而是能力与任务难度匹配。权限类回答"边界在哪、问题卡在哪一层"；扩展类回答"什么值得沉淀下来"；高阶类回答"单点效率如何放大为批量产出"。把追问顺序与四阶段优先级对照，可以看到一条清晰的成熟路径：先管住日常体验（`compact`/`permissions`/`model`/`effort` 被列为第一优先级），再建立反馈回路（`context`/`stats`/`cost`/`doctor`/`debug`），然后进入沉淀（`skills`/`hooks`/`agents`），最后才是场景化自动化（`mcp`/`schedule`/`batch`）。命令学习曲线的合理形状因此是"由内向外"：先管好单次会话的体验与成本，再谈工作流建设。这与 [Claude Code 架构解析](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-architecture.md) 对分层设计的理解互为印证。

### 上下文即资源：从"重开一局"到"经营存量"

会话类命令的细节透露出把上下文当作有成本资源来经营的态度。`clear` 与 `compact` 的区别被概括为"彻底清空重新开始"与"压缩上下文保留主线"，且后者"比 clear 更该高频使用"——上下文不是无限缓冲区，而是丢掉就难恢复的存量资产。`rewind` 与 `recap` 补全了这条时间轴：前者提供"精细化回退而非全盘重开"的节点级撤销，后者用一句话摘要做阶段性收口。四个命令合起来看，实际提供了三层粒度的上下文操作——查看（`context`）、收缩（`compact`）、回退/归档（`rewind`/`recap`）——只有细粒度手段全部不适用时，`clear` 这种破坏性操作才合理。这种"先诊断再动手"的次序，与 [Claude Code Prompt/Context/Harness](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-prompt-context-harness.md) 讨论的上下文工程问题同源，也与 [Claude Code Subagent 上下文卫生](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-subagent-context-hygiene.md) 的卫生实践互补：上下文管理不是一次性清理动作，而是贯穿任务全程的持续经营。

### 三层权限模型：确定性规则、运行时策略与物理兜底的分工

权限类拆分体现了清晰的正交设计。第一层 `permissions` 管理 allow/ask/deny 三类规则，deny 优先级最高——把最保守的判断压在规则引擎最底层，保证危险操作永远无法被运行时策略"放行"。第二层 auto mode 被刻意定位为"运行时尽量少打断，不替代 permissions 静态边界"，"不替代"三字是关键：它是打断频率策略，不是边界的来源，二者正交而非替代。第三层 sandbox 是物理兜底——"减少低价值确认，同时保留执行边界"，即使放行，执行也被限制在项目目录与有限网络内。更值得注意的是 `fewer-permission-prompts`：它基于历史使用记录把低风险高频确认沉淀成 allowlist，说明这套权限体系被设计成可从使用数据中自适应收敛，而非一次配置后永远静态。横向的 `security-review` 在涉及权限、数据、文件、外部输入时补一轮检查；纵向排障按"先体检再排障"用 `doctor` 诊断配置、用 `debug` 定位问题卡在哪一层。这套"三层加一横一纵"的结构，与 [Agent 沙箱](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agent-sandbox.md) 和 [Agent 安全架构](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agent-security-architecture.md) 中的分层安全模型属于同一设计范式。

### 沉淀逻辑：从个人工具到可演进的工作流平台

扩展类与高阶类的分界，本质是"是否产生持久资产"。扩展类按沉淀对象给出互斥的判断标准：长期事实归 `memory`（且强调"只放长期稳定信息，不要当会话垃圾桶"）、操作流程归 `skills`、专门角色归 `agents`、固定时机归 `hooks`、外部连接在优先 CLI 的前提下才考虑 `mcp`、周期任务归 `schedule`。其中 `agents` 的描述"主会话变协调者" 标志着使用形态的转变：人从操作者退到调度位。高阶命令把这种资产化推向团队与批量维度——`batch` 用并行后台 agent 配合独立 git worktree 处理大规模改造，`autofix-pr` 把 CI 失败与 reviewer 评论变成自动修复的触发器，`team-onboarding` 甚至从使用历史反推出团队上手指南。但原文同样给自动化划定了保守起点：`schedule` 要"先从读/查/汇总开始"，`loop` 优先用于"看"和"查"——自动化的第一步永远是低风险只读动作，写操作等信任建立后再上。这条"只读先行"原则是全文最可迁移的工程判断之一，与 [Agent 角色专业化](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agent-role-specialization.md) 的角色拆分思路以及 [Cat Wu: Claude Code PM 工作流](https://github.com/QianJinGuo/wiki-public/blob/main/entities/cat-wu-claude-code-pm.md) 的真实工作流实践相互印证。

## 实践启示
1. **建立成本意识：用 `cost` 和 `stats` 定期审视 Token 消耗** — 很多用户只关注功能是否达成，从不关注成本。建议每周或每项目用 `stats` 看一次 Token 结构，识别异常消耗模式，调整 `model` 和 `effort` 使用策略
2. **优先掌握 `compact` 而非动不动 `clear`** — 当上下文开始混乱时，先执行 `context` 查看状态，再决定用 `compact` 瘦身还是 `clear` 重开。这个判断习惯能显著减少不必要的上下文丢失和重复铺垫
3. **用 `skills` 沉淀重复流程而非用 `memory` 存临时信息** — 这是两个最容易被混用的命令：skills 放的是"怎么做"（流程），memory 放的是"是什么"（事实）。把 CLAUDE.md 当事实库、skills 当操作手册，分工清晰才能复用有效
4. **团队推广从 `team-onboarding` 开始，先有指南再谈规范** — 在团队内推 Claude Code 时，不要直接给规则文档，而是先生成一版基于实际使用历史的上手指南，让团队成员看到 Claude Code 已经在做的事，再讨论补充规范
5. **涉及文件/权限/外部输入的操作前，主动跑一遍 `security-review`** — 这是最少被使用但最能避免事后麻烦的命令。在执行批量修改、数据库操作、权限变更前花 30 秒跑一次，能有效拦截许多潜在问题

## 相关
- [Claude Code 架构解析](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-architecture.md)
- [Claude Code Prompt/Context/Harness](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-prompt-context-harness.md)
- [Cat Wu: Claude Code PM 工作流](https://github.com/QianJinGuo/wiki-public/blob/main/entities/cat-wu-claude-code-pm.md)

## 相关实体
- [obsidian claude code integration guide](https://github.com/QianJinGuo/wiki-public/blob/main/entities/obsidian-claude-code-integration-guide.md)
- Claude Code vs OpenClaw Agent 记忆系统对比
- [开源 AI 知识管理搭档 Obsidian + Claude Code 完整集成指南](https://github.com/QianJinGuo/wiki-public/blob/main/entities/开源-ai-知识管理搭档-obsidian-claude-code-完整集成指南-v2.md)
- [CLAUDE.md 12 条规则：Karpathy 扩展模板](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-12-rules-karpathy-extension.md)
- [两万字详解Claude Code源码核心机制](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-20000-char-source-analysis.md)
- [Claude Code Subagent 上下文卫生](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-subagent-context-hygiene.md)
- [MOC](https://github.com/QianJinGuo/wiki-public/blob/main/moc/workflow-orchestration.md)

→ [原文存档](https://mp.weixin.qq.com/s/derfnFDP1ZOP6KZx55bUdA)

---
