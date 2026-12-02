# Octop Memory：五环节可配置记忆库与'库提供原子能力、宿主决定产品策略'边界

> 📊 Level ⭐ | 4.8KB

## Octop Memory：五环节可配置 Agent 记忆库

## 一句话结论

腾讯 Octop 多智能体框架的记忆子系统，把"记得住、查得准、改得对"拆成**五环节可配置流水线**（写入→提炼→晋升→召回→存储维护），元边界一句话：**"库提供原子能力，宿主决定产品策略"**——何时传入对话、何时提炼、选哪种召回，全部由宿主按生命周期编排。核心设计：证据（RawEvent）与结论（AtomCard）分层留存，候选（Candidate）经治理门禁才晋升正式记忆，冲突不静默抹除而是有序替代+完整审计（Journal）。

## 一、写入：被动留存 × 主动保存双路

**被动留存**（capture_turn→RawEvent）：零打扰全自动沉淀，入口内置清洗（过滤过短噪音/剥离召回回显/剔除运行时报错/掩码密钥），把干净现场证据留给提炼与溯源。**主动保存**（memory_save 工具）：按事实/偏好/决策/任务类型直写正式记忆、跳过后台提炼——适合不想全量记录闲聊、只锁定关键结论。**双路协同**：Agent 调 memory_save 即时锁定"v2 新接口用 JSON，旧接口保持原样"立即生效；宿主后台 capture_turn 静默留存整段讨论——日后追问"当时为什么这么定"有据可查。用户手动维护的 USER.md/MEMORY.md 是始终生效的最高优先级基准。

## 二、提炼：RawEvent→Candidate 可控节奏

从原始事件整理候选并记录引用关系（可溯源），并行提取 Episode（经历与情绪）。触发四档：回合后（最快入候选）/空闲（可配等待时长）/周期（按间隔集中）/按需（平时只留存，会话结束或手动时提炼）。深度可控：增量游标跳过已处理、max_candidates、max_tokens、是否刷新实体页 EntityPage、抽候选与刷页面分别用 light/heavy 模型（密集讨论先用轻量提候选，空闲再集中整理实体页）。

## 三、晋升：治理门禁与冲突审计

Candidate 须过晋升流水线才成为原子记忆 AtomCard、挂载记忆树（root→branch→leaf）：**自动晋升**=价值评估→证据核验→实体归属消歧→重复合并→新旧冲突检查→采纳/合并/拒绝/挂起；**冲突不静默抹除**——旧记忆有序标记"已替代"并保留完整审计轨迹 Journal。**人工审批**：关闭自动晋升或证据冲突挂起时候选停在待审区——典型 catch：模型把"仅限 v2 新接口"简化成"所有接口统一 JSON"，人审时点开关联原始事件原话核对适用范围。reconcile_manual_documents 以手动文档为最高优先级，冲突普通记忆自动停用转待审。Agent 主动保存默认直写正式记忆，高风控业务可统一接入候选审核流。

## 四、召回与 RAG 三问

召回按主被动双策略：宿主被动预取（提前补入关键记忆）vs Agent 主动查证（按需查阅留存证据）。把"光有 RAG 不够"归为三问：①找到的是用户明确要求/助手临时建议/工具当时返回结果（来源分级）；②结论能否回到留存对话或结果核对（可溯源性），只适用部分的条件有没有在整理时被丢掉（边界保留）；③新旧决定冲突时下一次协作沿用哪条（冲突治理）。

## 与相关实体的关系

- [Octop Team Mode 对比 SuperAgent](https://mp.weixin.qq.com/s/5r_EhRzdgRgzg8kWmZDyRQ)：同框架前篇讲多智能体协作形态，本篇讲记忆子系统——互补。
- [Anthropic Claude Managed Agents Platform 2026](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-claude-managed-agents-platform-2026.md) 与 mozhi always-on 版：Anthropic 五模块的 Memory 模块讲"存什么"（4 类文件），本篇讲"怎么治理"（写入/提炼/晋升/召回流水线+审计）——存取治理层互补。
- [Claude Code 7 Layer Memory Architecture](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-7-layer-memory-architecture.md)：Claude Code 七层记忆是单 Agent 上下文内分层；Octop 是多宿主共享记忆库的治理架构。
- Harness Engineering："库提供原子能力、宿主决定产品策略"是 harness 边界原则在记忆域的实例化。

→ [原文存档](https://mp.weixin.qq.com/s/kebx-kk_R8GoLQclPcv3_A)

---
