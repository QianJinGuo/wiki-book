# Superpowers 6.0 SDD 评审重写：文件交接 + 多平台支持

> 📊 Level ⭐⭐⭐⭐ | 12.3KB

## Superpowers 6.0 SDD 评审重写

Superpowers 6.0（2026-06-16 发布，06-18 v6.0.3 修补）的核心主线不是新增平台或补安全策略，而是**重新设计了 AI Agent 软件工程中最贵、最容易跑偏的流程：任务后的代码评审**。

与 [术哥的反作弊视角](https://github.com/QianJinGuo/wiki-public/blob/main/entities/superpowers-6-reviewer-anti-cheating-shuge-2026.md) 互补——术哥聚焦 reviewer 隔离堵作弊路径，本文聚焦文件交接降低上下文成本 + 多平台 harness 映射。

## SDD 评审重写

### 旧版问题

5.x 每个任务后跑两个独立评审（spec-compliance + code-quality），各读一遍 diff。同一段上下文被重复消耗，controller 还要把大量 diff 塞进主会话。上下文越长，评审越容易从"检查当前任务"滑向"顺手看完整个仓库"。

### 6.0 解法：单一 Task Reviewer + 双 Verdict

每个任务只派一个 Task Reviewer，一次阅读 diff，同时给出两个裁决：

- **Spec Compliance**：需求是否满足
- **Code Quality**：质量是否过关

最终阶段仍保留 whole-branch broad review。"任务窄审"和"最终宽审"边界更清晰。

task-reviewer-prompt.md 关键约束：

- diff file 是主视图，只有能说出具体风险时才查 diff 之外代码
- 不鼓励重跑整个测试套件，只允许 focused test
- implementer report 视为未验证声明，reviewer 必须回到 diff 本身验证

核心判断：**评审的价值来自发现具体缺陷，不来自制造"我又完整检查了一遍"的仪式感**。

## 文件交接降低上下文成本

这是 6.0 中最被低估的改动——把交接材料文件化：

| 脚本 | 输出 | 作用 |
|------|------|------|
| `scripts/task-brief` | `.superpowers/sdd/task-N-brief.md` | implementer 只读当前任务，不读计划全文 |
| `scripts/review-package` | diff 包（commit list + files changed + net diff） | reviewer 读文件，不跑 git 命令 |
| progress ledger | `.superpowers/sdd/progress.md` | 长任务恢复账本，compaction 后 controller 读文件 + git log 恢复 |

效果：
- 主会话不再被每个 task 的 diff 反复挤占
- reviewer 不需要临场"还原发生了什么"
- 评审失败时修复环围绕同一个 brief 和 diff package 继续转

v6.0.3 修补：scratch 目录从 `.git/sdd/` 移到 `.superpowers/sdd/`，避开 Claude Code 对 `.git/` 的保护。

## 多平台 Harness 映射

6.0 新增 Kimi Code、Pi、Antigravity 三个 harness。核心变化：**skill 层说方法论，harness 层负责工具映射**。

| 平台 | 集成方式 |
|------|----------|
| Kimi Code | `.kimi-plugin/plugin.json` 声明 `sessionStart.skill` |
| Pi | `.pi/extensions/superpowers.ts` 注册 resources + 注入 bootstrap |
| OpenCode | 插件做 bootstrap 缓存，避免每个 agent step 重复读文件 |
| Codex | 参考文件映射到具体工具 |

skill 文本从 Claude Code 方言（Task tool、CLAUDE.md）改写为 vendor-neutral 动作描述（dispatch a subagent、your instructions file）。

→ [Coding Harness Engineering](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/coding-harness-engineering.md)
→ [Harness 作为产品表面](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/harness-as-product-surface.md)

## Visual Brainstorming 安全补强

server.cjs 增加的安全措施：
- per-session key 认证（query key 或 HttpOnly cookie）
- WebSocket origin 检查
- HTTP 响应：no-referrer、no-store、frame deny、CSP
- 文件服务拒绝 dotfile、symlink、硬链接数异常文件
- 真实路径校验仍在 content 目录内

生命周期改进：
- 项目目录复用 `.last-port` 和 `.last-token`
- 停止时检查 server instance id，避免 stale PID 误杀
- idle timeout 调整为适合长时间头脑风暴

## 效率收益

官方数据：Claude Code 和 Codex 达到相似质量时，速度约快一倍，token 花费近少一半。

收益来源：
1. 合并 spec/quality reviewer → 省一个 subagent + 一遍 diff 读取
2. 预生成 review package → reviewer 不临场跑 git
3. 更细的模型选择建议（最终 broad review 仍用最强模型）

## 升级检查清单

1. **旧 reviewer prompt**：`spec-reviewer-prompt.md` / `code-quality-reviewer-prompt.md` → 迁到 `task-reviewer-prompt.md`，适配双 verdict
2. **worktree 路径**：旧 `~/.config/superpowers/worktrees/` 退出，新路径项目内 `.worktrees/`
3. **scratch 目录**：6.0.0-6.0.2 直接升到 6.0.3+，避开 `.git/sdd` 写入问题

## 深度分析

### 评审收窄：从覆盖仪式到缺陷信号密度

旧版双评审（spec compliance + code quality）是同一份 diff 被两个 reviewer 各读一遍：同一段上下文重复消耗，评审越容易从"检查当前任务"漂移成"顺手看完整个仓库"——越开放的评审 prompt，越容易把上下文烧在低价值搜索上。6.0 把两个 verdict 合并给一个 Task Reviewer 一次阅读产出，任务窄审与最终 whole-branch broad review 的边界由此拉开。prompt 进一步收窄活动范围：diff file 是主视图，只有能说出具体风险时才查 diff 之外代码；不重跑整套测试，只在产生具体疑问时做 focused test。加上"implementer report 视为未验证声明"，评审从"我又完整检查了一遍"的姿态表演变成对缺陷的证据收集——活动范围收窄，发现问题的信号反而更干净，质量门也更难被自我说服绕过。

### 文件交接：把上下文从对话流搬进文件系统

文件化交接是 6.0 最被低估的改动——把"谁在何时需要知道什么"显式化为文件：task-brief 抽出单个任务写成 task-N-brief.md，implementer 只读当前任务；review-package 预生成含 commit list、files changed、net diff 的 diff 包，reviewer 读文件而非临场跑 git 命令；主会话不再被每个 task 的 diff 反复挤占，reviewer 也不必临场"还原发生了什么"。派发阶段由此变成流水线：controller 生成 brief → implementer 写 report → review-package 生成 diff → reviewer 双 verdict，每步都有文件作交接物，代价是流程慢一点点，换来可恢复、可审计、可复跑。评审失败时修复环围绕同一个 brief 和 diff package 继续转，而不是在 prompt 里越补越乱。v6.0.3 把 scratch 从 .git/sdd/ 移到 .superpowers/sdd/ 并写入自忽略 .gitignore，暴露了隐藏前提：Claude Code 会保护 .git/，子代理写 report 可能被挡——scratch 位置必须先摸清 harness 保护边界，再配自忽略避免污染 git status。这与 [subagent 上下文隔离](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-subagents-context-hygiene.md) 一脉相承：每个角色只加载自己需要的上下文，中间产物留在文件系统而非对话流。

### 窄审成立的前提：计划前移与可恢复账本

单 reviewer 窄审不是无条件的省法，它把缺口转移到两处基础设施。其一是计划质量前移：task reviewer 按 brief 评审，计划里没写清楚的 Global Constraints、Interfaces、Non-negotiables，不能指望 reviewer 自动脑补——评审质量的上限实际由计划阶段决定，窄审把计划从"参考"变成了"验收标准"。其二是可恢复性：上下文压缩或会话中断后，controller 读 .superpowers/sdd/progress.md 和 git log 找到第一个未完成任务继续——对多小时、多天开发是基础设施而非锦上添花。三者互为条件：没有文件化交接就没有可恢复账本，没有账本窄审后的主会话撑不住长任务——官方 eval 速度约快一倍、token 花费近少一半正是这种结构性收益：流水线省掉的是重复读 diff 与临场还原。

### Harness 分层：方法论可移植与本地服务的边界纪律

skill 层说方法论、harness 层负责工具映射的分离，让 vendor-neutral 动作描述（dispatch a subagent、your instructions file）取代 Claude Code 方言（Task tool、CLAUDE.md），由各平台 reference 映射到具体工具：Kimi 用 .kimi-plugin/plugin.json 声明 sessionStart.skill，Pi 注册 resources 并注入 bootstrap，OpenCode 做 bootstrap 缓存避免每步重复读文件。brainstorm、TDD、SDD、finish branch 由此成为可迁移的协作流程，而非单一产品的私有手册。这与 [薄 harness 厚 skills](https://github.com/QianJinGuo/wiki-public/blob/main/entities/thin-harness-fat-skills.md) 互证：方法论沉淀在 skill 层获得可移植性，平台差异被 harness 层吸收。Visual Brainstorming 补强是同一纪律在本地服务上的应用：per-session key 认证、WebSocket origin 检查、no-referrer/no-store/frame deny/CSP、拒绝 dotfile/symlink/硬链接数异常文件并把真实路径锁在 content 目录内；生命周期复用 .last-port/.last-token、防 stale PID 误杀、idle timeout 适配长头脑风暴——"临时开本地页面"被改造成有会话边界的小型服务，说明 harness 工程的边界意识不分组件大小。

## 实践启示

1. **评审设计应收窄范围而非扩大覆盖**：单一 reviewer + 双 verdict 比两个独立 reviewer 更高效。评审的价值密度（发现缺陷/消耗 token）比覆盖率更重要
2. **文件交接是 Agent 上下文管理的最佳实践**：把任务 brief、diff 包、进度账本文件化，避免主会话被中间数据挤占。每个角色只加载自己需要的上下文
3. **计划阶段的投入直接影响评审质量**：task reviewer 按 brief 评审，计划里没写清楚的边界不能指望 reviewer 自动脑补。Global Constraints、Interfaces、Non-negotiables 必须在计划中明确
4. **方法论与平台解耦是 Agent 工具链的演进方向**：用 vendor-neutral 动作描述编写 skill，通过 harness 层映射到具体平台，实现方法论可移植
5. **长任务必须有可恢复机制**：progress ledger + git log 的组合让 Agent 在中断后可以找到第一个未完成任务继续做，而非从头开始

## 相关链接

- → [术哥反作弊视角分析](https://github.com/QianJinGuo/wiki-public/blob/main/entities/superpowers-6-reviewer-anti-cheating-shuge-2026.md) — 互补视角
- → [三器合一工程化实战](https://github.com/QianJinGuo/wiki-public/blob/main/entities/ai-production-development-workflow-openspec-superpowers-gstack.md) — Superpowers + OpenSpec + gstack 串联
- → [Superpowers 工作流入门](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-superpowers-workflow-by-xinlingyuanyuanyuan.md)
- → [原文存档](https://mp.weixin.qq.com/s/IEgncvDWNxTrYcUvmV8j8A)

---
