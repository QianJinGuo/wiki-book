# Computer Use 45x More Expensive Than Structured APIs

> 📊 Level ⭐⭐⭐⭐ | 14.2KB

## 核心要点

- **价值评分**: 8 | **置信度**: 9 | **产品**: 72
- Vision agent（计算机视觉 Agent）与 API agent 在同一 admin panel 任务上的成本对比
- Computer Use 方案比结构化 API 调用贵 **45 倍**
- 核心洞察：「必须"看见"才能行动的 Agent，永远需要为视觉感知付出代价」

## Benchmark 数据详解

Palash Awasthi 在 Reflex 平台上的系统评测提供了精确的成本对比数据：

| 指标 | Vision Agent (Computer Use) | API Agent |
|------|----------------------------|-----------|
| **步数/调用数** | 53 steps | 8 calls |
| **Token 消耗** | 551K tokens | 12K tokens |
| **延迟** | ~17 min | ~20 sec |
| **Haiku 变体** | — | 8 sec / 10K tokens |

**成本差距**: 45x

这个 45 倍的成本差异主要来自三个因素 ：

1. **视觉感知开销**：每一步都需要截图、图像编码和视觉模型理解
2. **任务长度**：53 步 vs 8 步，Vision Agent 需要更多交互回合
3. **Token 密度**：图像数据的 token 消耗远高于文本/结构化数据

## 核心洞察解析

> "An agent that must see in order to act will always pay for the seeing."

这句话揭示了 Computer Use 范式的根本性代价 。

当 Agent 需要通过视觉理解 UI 才能执行操作时，它必须：

1. **捕获界面状态** → 截图 → 编码为图像 token
2. **理解当前状态** → 视觉模型推理 → 理解 UI 元素和位置
3. **定位目标元素** → 在编码的图像中找到可交互的组件
4. **执行操作** → 模拟点击/输入 → 等待 UI 变化
5. **验证结果** → 再次截图 → 确认操作效果

每一步都增加了延迟和 token 消耗。而 API Agent 直接调用结构化接口，省去了中间的视觉转换层 。

## 架构启示

### 何时选择 Computer Use

Computer Use 的高成本并非没有场景价值 ：

- **缺乏 API 的遗留系统**：没有可用 API 的老旧 Web 应用
- **需要视觉理解的复杂 UI**：验证码、验证码、动态渲染的组件
- **API 不完整的第三方服务**：仅提供 Web UI 的 SaaS 工具
- **快速原型验证**：在开发 API 封装之前的快速自动化方案

### 何时选择 API Agent

结构化 API 调用在以下场景具有压倒性优势 ：

- **延迟敏感场景**：8 秒 vs 17 分钟，在实时交互中不可接受
- **成本敏感场景**：45 倍成本差异在大规模部署时是决定性因素
- **精度要求高的操作**：API 调用避免了视觉识别可能带来的定位错误
- **可编程访问已存在**：已有 REST/GraphQL API 的系统

### 混合策略

最佳实践往往是**分层架构** ：

```
┌─────────────────────────────────────────────┐
│              Orchestration Layer            │
│         (Agent 任务规划与决策)                │
└──────────────────────┬──────────────────────┘
                       │
        ┌──────────────┴──────────────┐
        ▼                             ▼
┌───────────────────┐      ┌───────────────────┐
│   API Agent       │      │  Computer Use     │
│   (首选，低成本)    │      │  (备选，高保真)     │
│   8 calls / 12K   │      │  53 steps / 551K  │
└───────────────────┘      └───────────────────┘
```

当 API Agent 失败或遇到无法通过 API 完成的操作时，降级到 Computer Use 作为兜底方案。

## 深度分析

### 成本结构拆解：45 倍乘积是如何构成的

把同一个 admin panel 任务的成本拆开看，45 倍不是单一因素，而是两个乘数的复合：

- **步数乘数 ≈ 6.6 倍**：53 steps vs 8 calls。视觉 Agent 每完成一个业务动作都要走"截图 → 理解 → 定位 → 执行 → 再截图验证"的完整循环，业务意图被 UI 交互粒度稀释成几十个回合；API Agent 一个调用直接对齐一个业务意图。
- **单位步 token 密度乘数 ≈ 6.9 倍**：551K/53 ≈ 每步约 10.4K tokens，而 12K/8 = 每 call 1.5K tokens。图像编码是主因——一张截图即便压缩后也要消耗数千 token，且每步的截图都是新证据，必须整体进入上下文。

两者相乘 6.6 × 6.9 ≈ 45.9，与实测的 45 倍几乎吻合。这个分解直接给出降本杠杆的形状：**杠杆必须是乘积式的**。只优化截图压缩（压低密度乘数）而不减少交互步数，最多收回约 6 倍；数量级的差距来自把 53 步折叠回 8 个调用。

延迟维度被放大得更厉害：约 17 分钟对约 20 秒，相差约 51 倍，超过 token 之比。因为每步之间还夹着 UI 渲染等待与界面稳定时间——这部分墙钟成本不出现在 token 账单上，却直接决定实时场景的可用性上限。Haiku 变体能压到 8 秒/10K tokens，说明密度乘数有模型层面的压缩空间，但步数乘数纹丝不动。

### 为什么"看见"的边际成本无法摊薄

"An agent that must see in order to act will always pay for the seeing" 的经济学含义是：视觉感知成本按步线性累积且**不可跨步摊销**。三点结构性原因：

1. **UI 状态是非平稳的**。每一步操作之后界面都会变化，上一步的截图立刻失效，前缀缓存无法复用视觉证据；结构化 API 的请求/响应模式高度可预测，KV cache 命中率天然更高。成本优化的两大抓手（缓存、批处理）在视觉路径上双双失效。
2. **验证环节让感知费用翻倍**。视觉 Agent 必须再次截图确认操作生效，等于每个动作支付两次"看见"的费用；API 调用的返回码就是零额外成本的验证信号。
3. **失败重试的代价不对称**。API 失败通常返回结构化错误，重试只是再发一次请求；视觉路径的失败常是"点错元素"这类静默错误，发现它需要回退数步重新观察，浪费是乘法级的。

这解释了为什么 Computer Use 适合当兜底而非默认路径：它的成本曲线对任务复杂度和 UI 不确定性都是超线性的，任务越长、界面越动态，单位产出的成本越失控。

### 混合路由的经济学：API 覆盖率决定成本曲线

分层架构（API 优先、Computer Use 兜底）的总成本不是两者的均值，而是由 **API 覆盖率** 决定的加权值：

- 若 90% 的操作走 API（成本 1x）、10% 降级到视觉路径（45x），加权平均约 5.4x；
- 覆盖率提到 95%，加权成本降到约 3.2x；
- 覆盖率 99% 时已接近 1.4x。

曲线的形状说明：**最后几个百分点的覆盖率投资回报率最高**。把一个高频任务从视觉路径迁到 API 封装（包括为它建 [MCP](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/model-context-protocol-mcp.md) Server），省下的不是一次调用，而是该任务全部未来执行量上 44 倍的差额。这把"每任务 API 调用覆盖率"从一个工程整洁度指标升格为平台级成本指标——与正文实践建议中"建设 API 封装工具和 MCP Server、支持 API 优先模板"的方向互为表里。

### 与行业趋势的关联：从 GUI 自动化到契约优先

这条 45 倍曲线是行业向"契约优先"（contract-first）转向的量化注脚。[Tool Use Patterns](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/tool-use-patterns-ai-agents.md) 强调给 Agent 稳定、可枚举、结构化的接口，本质上就是在消灭视觉感知层存在的必要；[Agentic Workflow Patterns](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agentic-workflow-patterns.md) 的任务分解思路则把"53 步 UI 操作"重组为少量带明确前置条件的 API 编排。

该文经由 TLDR AI newsletter 收录（2026-04-27 发布），源自 Reflex 平台的真实工程评测，与 [Anthropic Computer Use 最佳实践](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-computer-use-best-practices.md) 构成互补而非对立：后者承认视觉路径在无 API 场景不可替代，主张用截图降采样压低密度乘数；本文数据则表明密度乘数只贡献差距的约六分之一，步数乘数才是主战场。两个结论合起来恰好对应上文乘积式降本的两个杠杆。对 [推理优化](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/inference-optimization.md) 而言这也是一个提醒：Agent 成本优化的最大空间通常在架构层（让 Agent 少走一步），而非模型层（让每一步更便宜）。

## 实践启示

1. **架构评估**：定期审视现有技术栈，判断是否需要进行智能化升级

2. **渐进式迁移**：采用增量式方法逐步引入新能力，降低迁移风险

3. **数据基础设施**：确保数据质量和结构化程度，为 AI 层提供可靠输入

4. **团队能力建设**：培养具备 AI 时代所需技能的工程团队

## 相关实体

- [Anthropic 发布 Computer Use 最佳实践](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-computer-use-best-practices.md) — Anthropic 官方的 Computer Use 优化建议，包括截图降采样等技巧
- Codex 支持通过 Computer Use 控制桌面设备 — Codex 的 Computer Use 扩展应用
- [Claude Code Tool Design 演化](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-tool-design-evolution-anthropic.md) — Anthropic 在 Agent 工具设计上的持续演进
- [Ettin Reranker Family](https://github.com/QianJinGuo/wiki-public/blob/main/entities/introducing-the-ettin-reranker-family.md) — 高效的排序模型，可用于优化 Agent 任务路由

- [MOC](https://github.com/QianJinGuo/wiki-public/blob/main/moc/evaluation-benchmarks-extended.md)
## 相关概念

- [Tool Use Patterns in AI Agents](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/tool-use-patterns-ai-agents.md) — Agent 工具设计原则，包括 API 封装 vs 视觉感知的权衡
- [Agentic Workflow Patterns](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agentic-workflow-patterns.md) — Agent 工作流设计模式，任务分解与工具选择策略
- [推理系统优化](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/inference-optimization.md) — Token 消耗优化是推理成本控制的核心，与 Computer Use 的高开销直接相关
- [Autonomous Agent Systems](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/autonomous-agent-systems.md) — 自主 Agent 系统架构，包括感知-决策-执行的完整链路

## 实践建议

### 对于 Agent 开发者的建议

1. **优先考虑 API 封装**：在为遗留系统构建 Agent 时，首先尝试逆向工程或请求捕获来构建 API 封装层
2. **建立降级机制**：设计 Computer Use 作为 API 调用失败后的兜底方案，而非默认路径
3. **监控 token 成本**：在 Agent 框架中集成实时成本追踪，及时发现异常的视觉感知开销

### 对于平台/基础设施团队的启示

Computer Use 的高成本揭示了 Agent 部署中的一个关键指标：**每任务 API 调用覆盖率** 。

平台应该：

- 优先建设 API 封装工具和 MCP Server，降低 Computer Use 依赖
- 提供细粒度的 token 消耗仪表盘，帮助开发者识别高成本任务模式
- 支持 API 优先的 Agent 模板，预置常见 SaaS 服务的 API 封装

> [!contradiction] 参见 [Anthropic Computer Use 最佳实践](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-computer-use-best-practices.md) 持相反观点：认为 Computer Use 在某些场景下是合理选择，核心优化在于截图降采样而非完全弃用。

→ [原文存档](https://reflex.dev/blog/computer-use-is-45x-more-expensive-than-structured-apis/)

---

