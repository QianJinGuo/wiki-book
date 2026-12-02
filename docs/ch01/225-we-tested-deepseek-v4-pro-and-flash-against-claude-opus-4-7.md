# We Tested DeepSeek V4 Pro and Flash Against Claude Opus 4.7 and Kimi K2.6

> 📊 Level ⭐⭐⭐ | 9.4KB

## 核心要点

- Well-structured technical benchmarking
→ [原文存档](https://blog.kilo.ai/p/we-tested-deepseek-v4-pro-and-flash)

## 相关实体
- We Tested DeepSeek V4 Pro and Flash Against Claude
- [We Tested DeepSeek V4 Pro and Flash Against Claude Opus 4.7 and Kimi K2.6](https://github.com/QianJinGuo/wiki-public/blob/main/entities/wetesteddeepseekv4proandflashagainstclau.md)
- DeepSeek-V4深度拆解：一篇论文同时做了五件大事
- [ds4c deepseek v4 antirez](https://github.com/QianJinGuo/wiki-public/blob/main/entities/ds4c-deepseek-v4-antirez.md)

- [deepseek-v4深度拆解一篇论文同时做了五件大事](https://github.com/QianJinGuo/wiki-public/blob/main/entities/deepseek-v4深度拆解一篇论文同时做了五件大事.md)

- [MOC](https://github.com/QianJinGuo/wiki-public/blob/main/moc/evaluation-benchmarks-extended.md)
## 深度分析
### 评测方法论：同一把尺子上的可比性设计
这次评测最大的价值不在分数本身，而在测试载体的设计。DeepSeek V4 Pro 与 V4 Flash 于 2026 年 4 月 24 日以 MIT 许可同期发布，是 V3 之后的首个新架构，也是首个双档位开源权重产品线（Pro 旗舰 + Flash 轻量，架构层拆解见 Deepseek V4）。评测方没有为它们单独出题，而是复用此前 Claude Opus 4.7 vs Kimi K2.6 一战用过的同一份 FlowGraph 规范：一个包含 20 个端点、持久状态、租约管理、重试与事件流的工作流编排后端，比常见编码基准重得多，目的就是把模型推到能力边界。这与 [Agent Evaluation Benchmark Frameworks](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/agent-evaluation-benchmark-frameworks.md) 中"用基础设施级负载而非 CRUD 脚手架测真实能力"的思路一致。
方法层面的关键洞察是**表面代码覆盖率与路径内正确性之间的系统性差距**。若只看模型自己的总结，两份 DeepSeek 实现会比实际更接近 Opus 4.7；只有直接代码审查加上针对隔离 SQLite 数据库的定向复现，才暴露出隐藏问题：Pro 的测试套件全部通过但 TypeScript 构建失败，Flash 的测试套件则因 setup 脚本强制重置数据库报错而根本没跑起来。
### 评分结果：差距的位置比差距的大小更重要
总成绩：DeepSeek V4 Pro 得 77/100、花费 $2.25，正好落在 Opus 4.7（91）与 Kimi K2.6（68）之间；DeepSeek V4 Flash 得 60/100、整个运行只花 $0.02——这是该测试从未见过的价格点，但其构建失败、输出缺少关键部件。
差距的位置比大小更有信息量：Pro 与 Opus 的差距集中在构建质量与租约处理两个维度；Flash 则低于 Kimi K2.6，几乎每个类别都被扣分。
横向看，开放权重模型与前沿专有模型的"表面覆盖差距"已经收窄，真正拉开距离的是租约恢复、跨 run 调度、过期租约拒绝这类硬代码路径内部的正确性——差距仍在，但也在收敛——对选型的直接含义是：把开源权重模型放在首过草稿位、把专有旗舰留给恢复与协调关键路径的分工，正在成为可操作的默认。
### 成本经济学：Flash 开创新价格档位，Pro 被折扣反转
V4 Flash 是全场最便宜的模型：输出 token 价格不到 Kimi K2.6 的 1/14、约为 Opus 4.7 的 1/89。DeepSeek 同时在 2026 年 5 月 31 日前对 V4 Pro 打 75% 折扣，折后输入约 $0.036/M、输出 $0.87/M，双轴均低于 Kimi K2.6；官方还把全系列输入缓存价格永久降到原来的十分之一。
按"每分成本"换算，Flash 比 Kimi K2.6 便宜约 30 倍、比 Opus 4.7 便宜约 100 倍。分数虽低，但绝对金额小到同一任务跑三、四次对比不同尝试仍比一次 Kimi K2.6 运行便宜——这让"多次采样取最优"的策略在经济学上首次可行，相当于把重试预算从成本负担变成默认参数。
Pro 的成本结论取决于折扣时点：本次 $2.25 是官方折扣生效前跑出的；按 75% 促销价，同样的运行约 $0.55，绝对成本低于 Kimi K2.6 而分数高 9 点。Flash 在原价下也大幅便宜于既有预算档（Gemini 3.1 Flash Lite、Claude Haiku 4.5）：60/100 本身不构成使用理由，但成本构成理由——对能接受粗糙首过加人工复审的任务，$0.02/次改写了性价比公式。
### 失败模式谱系：恢复与协调仍是最难的部分
Pro 的失分高度集中且与 Kimi K2.6 同谱。其一是租约过期处理：心跳时强制执行租约过期、完成时却不执行，过期 worker 仍能对已不拥有的步骤拿到 200 并标记成功，而 Pro 自己的 README 明言过期后不得完成，实现与文档自相矛盾。其二是调度逻辑：claim 一次只检查一个候选，撞上已达并行上限的 run 就整体放弃返回空——两个 run 共享队列复现时，B 有更高优先级任务却拿不到，生产环境中就是队列里有活而 worker 集体闲置。其三是构建完整性：npm test 通过但 npm run build 失败，TypeScript 配置不发射编译产物而 package.json 却期望 npm start 运行它，按 README 在干净检出上拿不到可用服务器。
Flash 的问题集中在公共 API 层。规范要求的入口端点 /workflows/key/:key/runs 被挂在 /runs/key/:key/runs 下，对规范路径的请求直接 404，README 却写着规范路径；测试直调内部函数而不走 HTTP，从测试套件视角一切正常、从真实客户端视角系统入口缺失。恢复逻辑同样有洞：过期步骤一次性载入后逐个处理，若首个过期步骤耗尽重试并判负父 run，同批次后续步骤仍可能被提升为"待重试"而非"阻塞"。
复现实验印证了恢复缺陷的形态：同一 run 内两个过期步骤，步骤 a 正确判死、父 run 正确判败，步骤 b 却停在 waiting_retry，轮询 worker 仍会为一个已失败的 workflow 执行它。Opus 4.7 有相关的多过期租约 bug，Kimi K2.6 干脆漏掉了实时事件流——**争用下的恢复是所有模型首次通过时最难做对的部分**。Flash 还继承与 Pro 相同的过期租约完成 bug，并把校验收窄到只接受 JSON 对象，规范允许的数组/字符串/数字输入一律 400。但工具调用是另一条轴线：Flash 在 Kilo CLI 中读文件前先读、在合理时机装依赖跑测试、未卡死在重试循环，避开了低价模型典型的参数格式错误、幻觉路径与失控循环。
综合判定：Pro 是 Kimi K2.6 的实用升级——失败形态相同但结构更干净、规范级缺口更少，折扣生效后价格与质量双优；Flash 开创了此前不存在的价格档位，适合"粗糙首过 + 人工审查"的流水线；而在涉及时间、恢复与移动部件协调的复杂逻辑上，只有 Opus 4.7 保持了仅 1 个可复现 bug 的记录。

## 相关查询

- [DeepSeek 模型技术优势与 Agent 开发选型](https://github.com/QianJinGuo/wiki-public/blob/main/queries/deepseek-model-technical-advantages-agent-development-considerations.md) — DeepSeek V4 技术优势、训练方法、推理成本与 Agent 开发场景选型

## 实践启示
### 对于 AI 应用开发者的建议
1. **不要仅依赖测试通过率**：DeepSeek V4 Pro 的测试套件通过了，但构建失败 ^。在使用模型生成的代码前，必须进行端到端验证。
2. **关注边界条件**：租约管理、过期处理、并发调度等基础设施逻辑是模型最容易出错的地方 ^。生产部署前必须进行针对性测试。
3. **考虑成本效益权衡**：DeepSeek V4 Flash 的工具调用可靠性出人意料地好，在 Kilo CLI 中表现稳健，没有迷路、参数格式错误或幻觉文件路径 ^。对于可以接受粗糙首次通过加人工审查的场景，$0.02 的价格改变了经济学计算 ^。

### 对于模型选择决策者
1. **Claude Opus 4.7 仍然领先**：在涉及时间、恢复或协调的复杂逻辑上，只有 Opus 4.7 保持低错误率 ^
2. **DeepSeek V4 Pro 是 Kimi K2.6 的实用升级**：评分高 9 点，per-token 列表价格更低，产生的大致相同的失败模式，但结构更清晰、规范级差距更少 ^
3. **利用促销活动**：DeepSeek 的 75% 促销（截至 2026 年 5 月 31 日）显著改变了成本比较，使 DeepSeek V4 Pro 在绝对成本上低于 Kimi K2.6 ^

### 对于 AI 工程团队
1. **建立专门的评测规范**：使用基础设施级工作负载（而不是简单 CRUD）来评估模型的真实能力边界 ^
2. **实现多模型冗余策略**：DeepSeek V4 Flash 的 $0.02 成本使得同一任务多次尝试的策略在财务上可行 ^
3. **投资代码审查自动化**：鉴于所有模型在边界条件下的失败模式相似，需要建立自动化的边界条件测试套件 ^

---
