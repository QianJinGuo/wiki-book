# ChatGPT Dreaming V3：长期记忆架构级重构（时效 75.1% / 偏好 71.3% / 算力 -80%）

> 📊 Level ⭐⭐⭐⭐ | 20.1KB

## ChatGPT Dreaming V3：长期记忆架构级重构

> 原文存档：[原文存档](https://mp.weixin.qq.com/s/-k71aRS38kiZexsyFU3JGw)

OpenAI 2026-06-05 凌晨正式推出 **Dreaming V3**——ChatGPT 真正意义上的长期记忆架构，**架构级重构**（不是功能小更新）。三个核心数据：时效正确率 9.4% → **75.1%**；偏好跟随成功率 31.4% → **71.3%**；维护算力 **-80%**（5 倍削减）。把大模型从短期记忆对话工具 → 长期记忆个人助手方向推了一大步。

## 记忆进化三阶段

| 阶段 | 时间 | 核心机制 | 关键数据 |
|------|------|----------|----------|
| **保存记忆 V1** | 2024-04 | 手写便签：你明确告诉它记住什么 | 时效正确率 **9.4%**（基本瞎猜） |
| **Dreaming V0** | 2025-04 | 自动从聊天历史提取上下文 | 时效正确率 **52.2%**（仍有一半出错） |
| **Dreaming V3** | 2026-06-05 | **架构级重构**（异步进程 + 向量聚类 + 分层摘要 + 长期偏好数据库） | 时效 **75.1%**（可被信任水平） |

## Dreaming V3 核心架构

**后台异步进程**（关键设计）：
- 当 ChatGPT 处于**空闲状态**，后台启动**异步进程**
- 进程用**向量相似度**对历史对话**聚类**
- 碎片化聊天**压缩、去重**
- 通过**分层摘要**归档到**长期偏好数据库**
- GPT 不用每次回忆聊天记录，而是用"**不断更新的个人档案**" 

**vs V0 旧架构**：V0 是给旧架构打补丁（提取能力有限 + 时效性差）；V3 是**新架构**（向量聚类 + 异步处理 + 分层摘要）。

## 3 大核心能力提升

### 1. 时效性自动感知

**经典失败案例**：用户上海出差 → 旧系统推荐上海外卖 → 回北京一周后再问同一问题 → 旧系统**还是推荐上海外卖**（错把"我去了上海"理解为"我在上海"）。

**V3 解决方案**：
- 后台感知**时间流逝**
- 自动把记忆状态从"**正在进行**"切换为"**已经结束**"
- 起点切回当前实际位置（**北京望京** → 楼下烧烤 + 附近川菜馆）

**量化数据**：

| 架构 | 时效正确率 |
|------|------------|
| V1 保存记忆 | 9.4% |
| V0 Dreaming | 52.2% |
| **V3 Dreaming** | **75.1%** |

### 2. 偏好跟随（3 大长期偏好精准命中）

**用户三个长期偏好**（分散在过去一整年零散对话里）：
1. 喜欢野生动物摄影
2. 对空调温度要求特别高
3. 在拥挤的酒吧里偏爱安静的晚餐

**旧系统输出**：万能攻略（滨海湾 / 圣淘沙 / 小贩中心）——"**像一本给游客看的通用手册**"。

**V3 输出**：
- 圣淘沙直接砍掉（跟摄影不搭）
- 早上活动排在**鸟类天堂和植物园**
- 中午塞进**带冷气的云雾森林**（空调偏好）
- 晚餐一律换成**能预订座位的餐厅**（跳过小桌小贩中心）

**量化数据**：

| 架构 | 偏好跟随成功率 |
|------|----------------|
| 旧系统 | 31.4% |
| **V3 Dreaming** | **71.3%**（翻一倍多） |

### 3. 算力砍 5 倍 — 工程死结破解

**计算灾难根源**：
- 每次开新对话 → 后台**重新检索庞大的历史向量数据库**
- 维护数亿用户、跨越多年时间线的动态记忆
- **之前为什么只对 Plus/Pro 开放**：不是 OpenAI 不想给免费用户，是**撑不住**

**V3 工程突破**：把维持这套记忆系统所需的计算量**硬生生砍了约 5 倍**，**降幅高达 80%**。

**战略结果**：
- 从"**只有付费用户才配拥有**" → "**推向所有用户的标配**"
- **长期记忆从此从奢侈品变成了基础设施** 

## 新功能：记忆摘要（用户可控索引表）

**记忆摘要**功能让用户像翻数据库索引表一样：
- 查看 ChatGPT **到底记住了哪些信息**
- **添加** 记忆
- **修改** 已有记忆
- **删除** 错误记忆

**意义**：不用在几百条聊天记录里翻找"它哪次记错了什么"，**一个页面就能完成对自己知识库的编辑**——**对隐私和数据控制的意义，不下于记忆本身的技术突破**。

## 战略意义：有状态 AI 才是数字员工

> "去年一整年 AI 圈都在卷推理模型，比谁更会想。但再聪明的模型，如果每次对话都从零开始，本质上也只是一个**随时准备跑路的临时工**。"

**核心断言**：
- **无状态 AI 永远承接不了高价值的复杂工作流**
- 没人会把核心资产托付给一个**随时失忆的助理**
- 就像没人会把公司的重要客户交给一个**永远记不住上次聊了什么的销售**

**金句**：「Dreaming V3 带来的**有状态能力，是大模型从聊天玩具走向数字员工的入场券**。」

## 可用性

- **现在**：Plus 和 Pro 用户已开放
- **未来几周**：推送到更多国家，以及免费用户、Go 用户 

## 与现有实体差异化

**本实体关注"OpenAI Dreaming V3 新架构 + 量化数据"**（架构级重构 / 时效 75.1% / 偏好 71.3% / 算力 -80% / 个人助手定位）。

- [Anthropic Dreaming Claude Managed Agents Ovz5V7Jjkqdksu9Xmxwt8W](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-dreaming-claude-managed-agents-ovz5v7jjkqdksu9xmxwt8w.md) — **同名 "Dreaming" 不同应用场景**：Anthropic 面向 Agent 后台（Developer-facing，整理 memory store 让 Agent 越用越聪明）；OpenAI 面向个人用户长期记忆（Consumer-facing，整理 ChatGPT 用户偏好）。**两者技术路径相似（异步整理）但目标受众完全相反**。
- Chatgpt Memory — 10KB 旧版 ChatGPT Memory 概览（2026-04 写入），覆盖 V1 自动/手动记忆机制。本实体是**V3 新架构**补充——形成"V1/V0/V3 三阶段演进 + 量化数据 + 工程突破"完整时间线。
- [Agent Memory Architecture](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-memory-architecture.md) / [Agent Memory Architecture Ruofei](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-memory-architecture-ruofei.md) / [Agent Memory Architecture Past Influence Future Ruofei](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-memory-architecture-past-influence-future-ruofei.md) — 若飞系列：Agent 记忆架构深度分析（双视角 / 五模块 / 几何级数据增长等）。本实体是**OpenAI 官方视角的 ChatGPT 端到端**消费者记忆实现。
- [05 11 The Great Memory Panic Of 2026](https://github.com/QianJinGuo/wiki-public/blob/main/entities/05-11-the-great-memory-panic-of-2026.md) — 5-11 memory 供应链恐慌（与本话题同名 "memory" 但实际是 DRAM 内存供应链），**不同主题**，仅做反例参照。
- [Agentmemory Coding Agent Local Memory](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agentmemory-coding-agent-local-memory.md) / [Agentmemory Source Analysis Coding Agent Local Memory](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agentmemory-source-analysis-coding-agent-local-memory.md) — AgentMemory Coding Agent 本地记忆。本实体是 OpenAI 云端 ChatGPT 端到端记忆，对比形成"云端 vs 本地"记忆路径。

## 相关主题

- 长期记忆架构 — Ai Memory Architecture Deep Dive
- 个人助手 / Agent 状态 — [Personavlm Personalized Memory](https://github.com/QianJinGuo/wiki-public/blob/main/entities/personavlm-personalized-memory.md)
- 算力优化 — [Harness Engineering Comprehensive Guide Conardli](https://github.com/QianJinGuo/wiki-public/blob/main/entities/harness-engineering-comprehensive-guide-conardli.md)
- 2026-06-05 开发者期待 GPT 5.6 — [Chatgpt默认模型大升级Gpt 55 Instant正式上线新增记忆来源功能](https://github.com/QianJinGuo/wiki-public/blob/main/entities/chatgpt默认模型大升级gpt-55-instant正式上线新增记忆来源功能.md)（同 ChatGPT 系列）

## 深度分析

### 时间状态机：从"存事实"到"管状态"的范式跃迁

上海出差案例的真正教训不是"AI 记性差"，而是传统记忆系统只存命题（"用户要找外卖"），不存状态（"出差正在进行 / 已经结束"）。旧系统把"我去了上海"固化成"我在上海"——记忆条目没有生命周期，一旦写入就永久为真。

两个译本对同一机制的描述互补。51CTO 译本强调后台感知时间流逝、把记忆状态从"正在进行"自动切换为"已经结束"——这是一个隐式状态机模型：每条带时间语义的记忆都要被后台进程重新评估、改写或降权。 新智元译本则把这个动作具体化为"记忆改写"：把"你将在 7 月去新加坡"改写成"你 2026 年 7 月去过新加坡"——旅行结束它知道，你回家了它也知道。这说明 V3 的记忆单元不是静态 KV 对，而是带时态的可变对象，归档进程承担了类似数据库 TTL 与状态迁移的职责。

量化曲线印证了难度梯度：9.4% 接近瞎猜，V0 的 52.2% 约等于抛硬币，75.1% 才跨过"可被信任"的门槛。 时间感知很难靠单次检索解决——它要在数亿用户、跨年的时间线上持续维护动态状态，这正是它必须搭在空闲期异步进程上的原因。两个译本的测试场景也有分工：上海/加州外卖案例测时间状态切换，水下摄影 SKU 案例测事实召回精度（82.8%：有记忆版直接报出水下摄影器材的具体 SKU 兼容性验证）——"记得住、用得对、跟得上时间"三场大考对应三种不同的失败模式。

### 偏好类型学：显式指令、硬约束与隐式模式的分层抽取

新智元译本最有分析价值的细节，是把"偏好"拆成三类：明确指令（别再提 Stan）、个人约束（我吃素）、隐性偏好（住旧金山附近 → 推荐围绕湾区）。 这个分类暗含三种不同的抽取难度：显式指令只需忠实记录但容易过期；硬约束可靠但用户很少每次重申；隐性偏好不会被说出口，只能从长期行为模式里聚类出来——这正是向量聚类相对关键词匹配的不可替代之处：它捕获隐式偏好模式，而非显式声明的事实。

新加坡行程案例可以读成一次"偏好组合求解"：三条偏好（野生动物摄影 / 对空调温度要求高 / 拥挤酒吧里偏爱安静晚餐）分散在过去一整年的零散对话里，V3 的输出不是逐条复述偏好，而是在每个决策点做不同类型的推理——砍掉圣淘沙是过滤（与摄影不搭），清晨排鸟类天堂和植物园是排序，中午塞进带冷气的云雾森林是硬约束满足，晚餐换成可订位餐厅是软偏好折衷。 旧系统输出"像一本给游客看的通用手册"，说明它只完成了检索、没有完成个性化求解。

用户侧的翻译是"不用每次开新对话都自我介绍一遍"。这句话的产品含义比字面更大：当偏好跟随率从 31.4% 升到 71.3%，onboarding 的性质变了——个性化不再是用户要主动"教"出来的资产，而是系统默认携带的出厂能力。

### 算力经济学：5 倍削减如何把记忆从付费墙变成基础设施

工程死结的根源在检索模式：每次开新对话都要在后台重新检索庞大的历史向量数据库，算力开销巨大。 "长期记忆一直是 Plus/Pro 专属"的真相不是产品策略，而是成本撑不住。

V3 把维护计算量砍掉约 5 倍（-80%），这一刀砍的不只是账单，而是商业模式：新智元称之为"最容易被忽略但商业上最致命的数字"——正是这一刀让给数亿免费用户开记忆从赔本买卖变成可行生意。 连锁反应是 Plus/Pro 记忆容量翻倍、免费/Go 用户陆续获得 dreaming 记忆、新增记忆摘要页面。

记忆是随使用时间累积的资产：一旦对十亿级用户免费，迁移成本就不再是"换个 UI 习不习惯"，而是"要不要扔掉攒了两年的个人档案"。付费墙保护收入，免费记忆墙保护留存——后者远更难攻破。这就是"长期记忆从奢侈品变成基础设施"的真正战略分量。

### 双源叙事对比：技术解读、"做梦"框架与记忆作为 ASI 前置条件

两个译本报道同一场发布、核心数据完全对齐，但叙事分层不同，合并后恰好构成三层解读。51CTO 译本偏技术机制与工程量化，并给出最完整的战略论证：无状态 AI 承接不了高价值复杂工作流——"每次对话都从零开始"的模型只是"随时跑路的临时工"；有状态能力才是大模型从聊天玩具走向数字员工的入场券。 它还有一句收束：Agent 要被真正委以重任，前提是拥有长期、可伸缩且能自我修正的记忆基础——其中"能自我修正"正是记忆摘要功能（查看/添加/修改/删除）在产品侧的落点。

新智元译本补上了 51CTO 没有的两个叙事层："做梦"的心智占位（把后台异步整理翻译成用户可感知的拟人隐喻），以及把 Dreaming V3 定位为 ASI 第一块拼图——在其表述里，从 AGI 到 ASI 缺的不只是更大参数和更多算力，还有"在时间中持续学习、持续自我更新"的能力。 这与 51CTO 的"数字员工"论证在逻辑上同构：都是把记忆从一项功能重估为智能的前置条件。

一个数据卫生提醒：两源对 2025-04 那一代的命名不一致——51CTO 译本称 Dreaming V0，新智元表格写作 dreaming V1，机制描述（后台进程翻阅历史合成）一致，应为同一代产品的译名漂移，引用时需注明来源口径。 与 Chatgpt Memory 的 V1 时代概览对读时，也应以时间线而非产品名为准。

## 实践启示

- **重新设计用户 onboarding 流程**：当 AI 能自动记住用户偏好后，"首次对话自我介绍"不再是必要步骤。产品设计应假设用户已有记忆档案，直接进入任务完成模式，而非引导用户重复自我介绍。参考 [Personavlm Personalized Memory](https://github.com/QianJinGuo/wiki-public/blob/main/entities/personavlm-personalized-memory.md) 的个性化 memory 设计思路。 

- **评估内部知识管理工具的记忆能力**：如果你的 AI 助手在跨会话中持续推荐"过时"或"不相关"的信息，说明缺乏时间感知和偏好跟随机制。可以对比 Ai Memory Architecture Deep Dive 中的架构评估框架，检查是否有类似 Dreaming V3 的异步向量聚类层。 

- **用"状态机"视角审视 AI 的记忆时效性**：不要假设 AI 知道"现在"是什么时间。对于需要地理位置、时间上下文的任务，主动在对话中嵌入时间戳比依赖系统自动感知更可靠——尤其在旅行、健康、金融等时效敏感场景。 

- **监控偏好跟随成功率作为产品核心指标**：31.4% → 71.3% 的跃升说明偏好跟随率是衡量 AI 记忆系统成熟度的关键北极星指标。产品迭代中应持续追踪该指标，并与 [Agent Memory Architecture](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-memory-architecture.md) 中的评估框架对标，识别记忆系统的瓶颈所在。 

- 为 AI 记忆系统设计数据导出和删除功能**：当用户对 AI 记忆拥有完整读写权限成为标配时，竞品需要在数据透明性上跟进。参考记忆摘要功能的实现逻辑，为企业版产品设计合规的"记忆审计"和"记忆清除"接口。 

## 第 2 来源：新智元 ASI启示录 中文译本（2026-06-07）

> → [第 2 原文存档](https://x.com/OpenAI/status/2062567556524003631)

新智元 ASI启示录 2026-06-07 发布的中文译本，报道**同一场 OpenAI Dreaming V3 官方发布**（sha256 完全不同，URL 不同：`y4jKo6GnBMd4RWOYgXBknA` vs `-k71aRS38kiZexsyFU3JGw`），核心数据（71.3% 偏好跟随 / 5 倍算力削减 / 三场大考 / 时间感知）完全对齐。**新智元译本的独特贡献**：

- **「做梦」叙事框架独占**：把 Dreaming 翻译为"做梦"并贯穿全文（"ChatGPT 也会「做梦」了"），是**用户心智占位**——比 51CTO 直译"Dreaming V3"更易传播，本质是同一技术概念的两个传播策略。
- **"三场大考"场景更具体**：51CTO 译本用"上海出差外卖"举例时间感知，新智元用"水下摄影玩家 + 索尼 A1 II + Nauticam NA-A1II 防水壳 + Backscatter Mini Flash 3 / Inon Z-330 闪光灯"验证**具体 SKU 兼容性**——更接近"私人器材顾问"的产品定位叙事。两案例**互补不冲突**：上海外卖测时间感知，水下摄影 SKU 测事实召回精度。
- **ASI 路线图铺垫独有**：新智元把 Dreaming V3 包装为"**ASI 第一块拼图**"——"缺的不只是更大参数、更多算力，还有在时间中持续学习、持续自我更新的能力"——这是 51CTO 译本完全没有的**战略叙事层**，给 OpenAI 后续 ASI 路线图埋下伏笔。新智元作为 OpenAI 长期跟踪者（参见 `[Openai Codex Super Computer Network Xinzhiyuan](https://github.com/QianJinGuo/wiki-public/blob/main/entities/openai-codex-super-computer-network-xinzhiyuan.md)`、`[Claude Pilled Phenomenon Xinzhiyuan 2026](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-pilled-phenomenon-xinzhiyuan-2026.md)`），这种叙事连贯性是单源报道无法复现的。
- **"三级跳"时间线稍详细**：给出 2024-04 → 2025-04 → 2026-06 三个时间点，与 51CTO 译本对齐但增加了对 V1 "saved memories 会过期、帮倒忙"的细节描述——为后续"为什么必须升级到 dreaming"的论证提供更细的时间线锚点。

**两源叙事收敛度对比**：51CTO 偏技术解读（架构机制 + 工程突破量化），新智元偏战略叙事（"做梦"框架 + ASI 拼图）。**两个叙事角度合并后形成"Dreaming V3 = 技术架构升级 + 商业范式重构 + 战略路线图占位"的三层解读**，比单源覆盖更立体。**不创建新 entity，不 skip——合并到本实体的"第 2 来源"章节**，是同源不同公众号译本的标准处理模式（参考 web-content-reviewer 2026-06-04 同源不同公众号 pitfall）。

## 相关实体

- [MOC](https://github.com/QianJinGuo/wiki-public/blob/main/moc/openai-developer-ecosystem.md)

→ [原文存档](https://mp.weixin.qq.com/s/-k71aRS38kiZexsyFU3JGw)

---
