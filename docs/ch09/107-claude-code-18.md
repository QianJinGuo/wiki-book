# Claude Code 18个隐藏设置

> 📊 Level ⭐⭐⭐⭐⭐ | 15.5KB

原文：Mnimiy (@Mnilax)，2026-05-23。18个设置分为三组：Claude.ai(8个)、Claude Code(7个)、API/Console(3个)。

## Claude Code 核心配置（settings.json）

### 1. enabledPlugins：禁用而非卸载
```json
{
  "enabledPlugins": {
    "formatter@acme-tools": true,
    "old-experiment@personal": false
  }
}
```
每个活跃插件加载 3K-8K token。false 保持安装但不加载，需要时用 `/plugin enable name@marketplace` 重新打开。

### 2. permissions.deny：已知 bug，需 OS 层备份
```json
{
  "permissions": {
    "deny": [
      "Read(.env)", "Read(.env.*)", "Read(**/*secret*)",
      "Bash(rm -rf:*)", "Bash(sudo:*)"
    ]
  }
}
```
**已知 bug**：deny 规则有时不生效（GitHub issue #11544）。必须配合 `chmod 600 .env` OS 层防护。

### 3. hooks.SessionStart：按分支加载 context
```json
{
  "hooks": {
    "SessionStart": [{
      "matcher": "startup",
      "hooks": [{
        "type": "command",
        "command": "cat .claude/context-$(git branch --show-current).md 2>/dev/null || true"
      }]
    }]
  }
}
```
main 分支加载 context-main.md，feat/auth 加载 context-feat-auth.md，防止 CLAUDE.md 滚雪球到 5K token。

### 4. disableAllHooks：紧急开关
```json
{ "disableAllHooks": false }
```
80% 的怪现象（莫名跑命令、会话挂起）由某个 hook 乱触发引起。出问题时切到 true 定位。

### 5. model per-project 覆盖
```json
// .claude/settings.json 在 docs 项目
{ "model": "claude-haiku-4-5-20251001" }
// infra 项目
{ "model": "claude-sonnet-4-6" }
// core-engine 项目
{ "model": "claude-opus-4-7" }
```
打开项目自动用对的模型，避免用 Opus 价格做 Haiku 1/20 成本就能搞定的事。

### 6. mcpServers enabled 标志
```json
{
  "mcpServers": {
    "github":   { "command": "...", "enabled": true },
    "postgres": { "command": "...", "enabled": false },
    "slack":    { "command": "...", "enabled": false }
  }
}
```
每个 server 吃 800-6000 token schema。12 个连接里可能只有 3 个在用，剩下 9 个每次会话消耗 25K-40K token。

### 7. cleanupPeriodDays：180 天
```json
{ "cleanupPeriodDays": 180 }
```
默认值 30 天，Dreaming 和过往对话搜索都依赖这些 transcript。改成 180 天有 6 倍信号可用，磁盘约 200MB。

## API/Console 高杠杆设置

### 8. cache_control 断点位置（最大单一成本杠杆）
```python
# 错误：断点放在用户消息后
messages = [
    {"role": "system", "content": SYSTEM_PROMPT},
    {"role": "user", "content": user_question,
     "cache_control": {"type": "ephemeral"}}
]

# 正确：断点放在稳定系统提示词后
messages = [
    {"role": "system", "content": SYSTEM_PROMPT,
     "cache_control": {"type": "ephemeral"}},
    {"role": "user", "content": user_question}
]
```
缓存读取仅需 10% 基础价格。盈亏平衡点：TTL 窗口内被读 2 次以上就划算。用 1h TTL 做跨会话不变的系统提示词。

### 9. inference_geo 数据驻留溢价
不设 inference_geo 参数可省 10%（Opus 4.7+ 在美国地区额外溢价）。仅在合规合同明确要求时才设。

### 10. Workspace 级别速率限制
每个 workspace 设账户层级的 60%-70%，留 30% 给突发需求。per-feature 上限防止一个功能把另一个饿死。

## Claude.ai 关键设置

- Memory：打开 Scope per Project 解决漂移问题
- Extended Thinking：默认设"轻量"，省 18-25% token
- Custom Styles：每个工作流配一个，是输出契约而非语气调节器
- Projects Instructions：填项目指令字段（相当于给 Claude 的 CLAUDE.md），70% 的项目都是空的
- 联网搜索引用：切到"脚注"模式，避免复制粘贴角标乱掉

## 审计脚本

```bash
#!/usr/bin/env bash
# claude-audit.sh
echo "=== 已启用插件数 ==="
jq '.enabledPlugins // {} | to_entries | map(select(.value==true)) | length' ~/.claude/settings.json
echo "=== 已启用 MCP server 数 ==="
jq '.mcpServers // {} | to_entries | map(select(.value.enabled==true)) | length' ~/.claude/settings.json
echo "=== cleanupPeriodDays ==="
jq '.cleanupPeriodDays // 30' ~/.claude/settings.json
# 目标：插件 3-5 个，MCP 3 个，cleanupPeriodDays 180
```

## 未入选设置（已排除）

- Adaptive Reasoning 开关：默认已最优，手动覆盖无显著效果
- Skill 自动激活：渐进式披露已调教很好，保持开启
- Workspace max_tokens：会毁掉代码生成场景

## 深度分析

### 配置面与文档面的缺口

这 18 个设置的清单价值首先来自一个结构性事实：settings.json 有 125+ 配置项，官方文档只覆盖其中 40 个，本文筛出的 18 个按 Claude.ai（8 个）、Claude Code settings.json（7 个）、API/Console（3 个）三层分布。 这意味着"隐藏设置"不是冷门技巧的堆叠，而是**文档覆盖率缺口里被实践检验过的成本与效果杠杆**——超过三分之二的配置项没有官方语义说明，谁在用、怎么用完全依赖社区经验的沉淀。

由此推出的分析框架是按作用面分层：Claude.ai 层影响会话体验与输出契约，Claude Code 层影响每次会话的 token 预算与安全边界，API 层影响账单结构本身。三层杠杆性质完全不同，混为一谈会导致优化动作错配——比如在 API 层精修 cache_control 断点的同时，在 Claude Code 层却放任插件与 MCP 的静默消耗。

### 静默成本模型：插件、MCP 与 transcript 保留

Claude Code 层的三个设置（enabledPlugins、mcpServers、cleanupPeriodDays）共享同一个成本模型：**成本不在计算，而在上下文预算**。enabledPlugins 的关键设计是 false 表示"保持安装但不加载"，而非卸载——这让试错几乎免费，需要时可随时重新打开。 mcpServers 同理采用 enabled 标志，且每个 server 的 schema 要吃掉 800-6000 token，连接越多，每次会话的固定开销越大。

这类成本的隐蔽性在于它是**乘性的**：每个插件、每个 server 的开销按会话次数累加，却不触发任何单独的警告。cleanupPeriodDays 从默认 30 天改到 180 天揭示了同一模型的另一面——transcript 既是磁盘成本，也是 Dreaming 和过往对话搜索的信号资产，保留窗口直接决定可挖掘的历史信号量。 成本与资产在同一配置项上并存，是纯支出型配置之外的第三类形态。

### 缓存经济学：断点位置与账单结构

API/Console 层的最大杠杆是 cache_control 断点位置：放在稳定系统提示词之后而非用户消息之后，账单可降 30-90%。 其经济学逻辑是缓存命中把重复前缀的价格压到远低于全价，因此断点必须钉在**跨请求不变的内容**末端；断点放错位置等于每轮全价重算系统提示词。配套的两个杠杆同样作用于账单结构：inference_geo 不设置可省 10% 的 Opus 数据驻留溢价，仅在合规合同明确要求时才值得付出； workspace 级速率限制用 per-feature 上限防止批处理任务饿死交互式接口。

三个设置合起来构成一个"账单解剖"视角：成本不是单一总数，而是缓存命中率、地域溢价与限流策略三个独立变量，任何一个不审计都是隐性溢价。

### 失控边界与模型分层：安全、hooks 与 per-project 路由

permissions.deny 的已知 bug 是整套配置里唯一需要防御纵深思维的地方：deny 规则有时不生效，必须配合 chmod 600 的 OS 层权限作为备份防线。 结论是**声明式配置不能作为安全的唯一依托**——工具层规则与 OS 层权限必须同时成立。hooks.SessionStart 按分支加载 context 文件则是另一处双刃剑：它防止 CLAUDE.md 滚雪球，但 hook 本身是任意命令执行面，需要与 deny 一样纳入审计。

模型选择的 per-project 覆盖把成本纪律推到路由层：docs→Haiku、infra→Sonnet、core→Opus 的映射本质上承认**问题复杂度与模型价格应线性对齐**。 这与前文 Claude.ai 清单的取向一致——所有层级的共同模式是：把默认配置的隐性溢价逐项显式化，再用配置把它钉死。

## 实践启示

### 立即可行动的清单

1. **审计插件与 MCP**（5分钟）：运行审计脚本，确认活跃插件≤5个，活跃MCP≤3个。多余的立即设为false而非删除。

2. **调整 cleanupPeriodDays**（1分钟）：从30天改为180天。磁盘成本约200MB，但Dreaming和过往对话搜索的信号价值6倍于此。

3. **cache_control 断点审查**（代码相关）：检查所有API调用，确保断点放在稳定系统提示词后。这是最大单一成本杠杆。

4. **per-project model 配置**（团队协作）：为每个项目配置对应的默认模型。docs用Haiku，infra用Sonnet，core用Opus。

5. **权限双重保护**：permissions.deny 配合 `chmod 600 .env` OS层防护，deny规则有bug不能作为唯一防线。

### 中期优化方向

- **分支context策略**：实现按分支加载不同context文件的机制，防止CLAUDE.md滚雪球到5K token
- **MCP按需启用**：只保留当前项目真正需要的MCP连接，其余保持disabled状态
- **inference_geo审查**：确认是否真的需要数据驻留，除非合规合同明确要求否则不设置

### 关键警示

> **cache_control 是 30-90% 账单降幅的杠杆，但前提是断点位置正确**——放在不变的系统提示词后，而非每次变化的用户消息后。

> **permissions.deny 有已知 bug**（GitHub issue #11544），不能作为安全防线的唯一依托，必须配合 OS 层权限控制。

> **hook 机制是双刃剑**：强大的 context 加载能力伴随着失控风险，出问题时先切 `disableAllHooks: true` 定位。

## 相关实体
- [Claude Code Performance Benchmarking](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-performance-benchmarking.md)
- [打造可靠的 Ai 编程环境Claude Code Hooks 完整开发者指南 V2](https://github.com/QianJinGuo/wiki-public/blob/main/entities/打造可靠的-ai-编程环境claude-code-hooks-完整开发者指南-v2.md)
- [Claude Code Source Architecture](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-source-architecture.md)
- [Claude Code Openclaw Memory Vector Db Doubt](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-openclaw-memory-vector-db-doubt.md)
- [Skill System Design Three Way Comparison](https://github.com/QianJinGuo/wiki-public/blob/main/entities/skill-system-design-three-way-comparison.md)

---
