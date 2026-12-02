# 摩擦轨迹驱动的知识库自进化：千问AI平台 adkit 体系实践（轨迹→识别→晋升→评估→自改进）

> 📊 Level ⭐ | 7.5KB

## 摩擦轨迹驱动的知识库自进化（千问AI平台 adkit 实践）

## 一句话结论

AI 研发 harness 体系（adkit+anyi_maker，40+ 工具资产）铺完后需求吞吐没涨、单需求人工介入 60 次——问题不在模型，在 harness 没给够上下文。解法是把**用户在对话中的纠正行为**变成一等数据源：4190 轮对话轨迹→1518 条摩擦点→E1-E6 晋升门禁→独立 Agent 对抗审查→PR 合入→摩擦下降的**自进化闭环**。成效：自动 PR 38、合入 15、纠正+补充摩擦日均 20+ → ≤5。元认知一句话：**"Skill、Agent、工具链会随模型迭代更新，但领域知识是永恒的。"**

## 一、摩擦分层与数据

自定义 harness 6 层框架（结合业界实践与团队业务特性，每层解决一个不同的问题），4190 轮对话中 **72% 摩擦源于 AI 缺领域知识、43% 集中在上下文管理**——"问题不在模型不会做，而在 harness 没给够上下文"。摩擦点=驱动 harness 迭代与自进化的原料。

## 二、轨迹还原：按对话轮，不按 span

span（一次 LLM/工具调用）是存储粒度不是人机交互单位；按**用户×需求**合并、把 span 重组成对话轮（1 user+0~N assistant/tool，含推理摘要/工具调用/最终输出），Metadata（req id/nickname/pair_stats）+Turns 结构化成可追踪轨迹。清洗：跨 span 窗口累积去重+脚本黑名单剥框架包裹噪音（Multica/Aflow 节点指令、chat assistant 前缀）。经验三：**"按对话轮还原贴近真实交互，不会遗漏关键上下文。"**

## 三、摩擦识别：语义判断+宁缺毋滥

逐轮语义判断而非关键词命中——"好的/确认/继续"在不同上下文既可能是推进也可能是敷衍确认后的纠正；对**用户意图/AI 行为/工具调用**三源判三类摩擦类型（类型回答"用户为什么介入"，分层回答"问题出在哪层"，两者正交）。同一个"纠正"，纠正知识引用/工具用法/工作流提示词，落点完全不同。**宁缺毋滥**：找不到明确"层/子类+摩擦类型"对应不入摩擦——"一条精准的知识比十条模糊的猜测有效"；每个优化点发布前人工最终确认，噪音多了会钝化人的注意力。

## 四、知识晋升：E1-E6 两道闸门

**第一道：E1-E6 门槛按晋升目录 AND 组合**——E1 决策性（"为什么选 A 不选 B"而非"系统有什么"）/E2 通用性（换人换项目换迭代仍成立）/E3 跨团队可复用/E4 非代码可推（隐性规则、陷阱、约定）/E5 非重复/E6 可证伪有边界。组合表：PDR=E1+E2+E6；ADR=E1+E2+E3+E4；项目规范=E2+E4+E6；模块知识=E2+E4；通用知识=E2+E4+E6。**第二道：机械校验**（脚本不依赖模型）——远端 master 关键词检索四档分检（新内容晋升/已存在跳过/疑似重复转人工/已有更高权威落点跳过或迁移；权威序：决策记录>项目规范>模块知识>通用知识>研发迭代）+编号防撞（PDR 连续编号/ADR 日期编号，占用校验自动顺延）。

## 五、质量对：模板写作+对抗审查

模板分流：决策类走 DR 模板（背景/方案选项/决策/理由/边界条件）、规范类走项目规范骨架、模块知识委托独立沉淀 skill（5 维正文+索引派生）、迭代类只归集不提炼。**独立 Agent 对抗审查五维 32 规则**：资金安全 4（金额精度与单位/幂等防重/状态机闭合与冲正/金额边界）、内容正确性 3（自洽/溯源/完备）、结构合规 11（跨文件重复/frontmatter 元组/目录结构）、可复用性 6（完整度/粒度/引用/owner/关键词/模板）、检索友好 8（标题层级/chunk 可分/摘要/术语生僻词/噪声清理）。关键设计引用 **Anthropic Evaluator-Optimizer 模式——分析和评审必须分开 context，否则就是"自己给自己盖章"**。

## 六、自进化：事件驱动+主子 issue+7×24

事件源=单群聊消息/PR 审查评论/CI 结果；**两级过滤**：Fast Path 确定性规则（黑白名单/来源范围）滤掉绝大部分噪音→Slow Path 才交给 LLM 语义判断。任务追踪基于 Multica 主子 issue 联动：主 issue 只管理不执行，子 issue 分类执行（答疑类/优化类），完成回主 issue 汇报，全部完成生成汇总——"事事有回应、件件有着落"。**7×24**：脑手分离（借鉴 Anthropic managed-agents——云端跑无状态 Agent Loop 保底在线，重状态执行环境+状态外置 Multica，daemon 关联）+Watchdog 哨兵 Agent 定时巡检（白名单筛选逐个诊断真阻塞；阶梯恢复：评论 @重试→≥3 次归类预判→平台级日志分析→钉钉人工；模型跑偏=提示词+小队指引双重约束；额度耗尽=小虎平台定时任务+内置浏览器自动提额闭环）。

## 七、成效与经验

截止 11 月：自动提交 PR 38 个、人工评审合入 15 个、**纠正+补充摩擦日均 20+ → ≤5 次/日**。四经验：①摩擦数据是最好的需求来源（1518 条中 43% 上下文管理全部来自真实纠正——"用户不会主动说知识库缺什么，但会在对话中用纠正行为暴露缺口"，比问卷可靠）；②宁缺毋滥优于多多益善；③按对话轮还原而非 span；④资产进化是螺旋上升（1518 条分批处理，每处理一批下一轮同类摩擦减少）。展望：完整 6 层体系围绕 **RSI**（递归式自我改进）持续建设，人的核心注意力与领域经验仍是自改进核心参与者。

## 与相关实体的关系

- [Anthropic Claude Managed Agents Platform 2026](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-claude-managed-agents-platform-2026.md)：脑手分离与 managed-agents 思路的**源头**（本文明确引用），本文是其在中型研发团队的知识自进化场景落地。
- [Agent Capability Library](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-capability-library.md) 与 `query-aware-rag-cost-compression-pattern`（百度 highlight）：同为"知识/检索是 Agent 效果瓶颈"论断的佐证，本文给出摩擦量化（43%/72%）。
- [Aliyun Harness Engineering Decisions Post Standardization 2026 12 01](https://github.com/QianJinGuo/wiki-public/blob/main/entities/aliyun-harness-engineering-decisions-post-standardization-2026-12-01.md)：阿里系同域互补——决策篇讲 harness 标准化后的人工决策，本篇讲 harness 体系铺完后的**自进化运营**。
- Harness Engineering：harness 6 层框架是自建分层口径，可作 harness-engineering 主实体的分层参考。

→ [原文存档](https://mp.weixin.qq.com/s/KEw1vO0rMMMxd9HxIhG7XA)

---
