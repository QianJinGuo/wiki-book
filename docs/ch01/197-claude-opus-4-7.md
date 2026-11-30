# Claude Opus 4.7 并不是一次全面升级，甚至部分能力大幅衰退

> 📊 Level ⭐⭐⭐ | 9.9KB

Claude Opus 4.7 并不是一次全面升级，甚至部分能力大幅衰退。
昨晚 Opus 4.7 上线，全网又炸了。
我仔细看了下官方博客 https://www.anthropic.com/news/claude-opus-4-7
编程：SWE-bench Pro 从 53.4% 涨到 64.3%，这是 Claude 的主战场，新模型不可能退步的。
办公任务：OfficeQA Pro 从 57.1% 干到 80.6%，简单理解就是让它处理 Excel 和 Doc 这些文件更靠谱了。

## 相关实体
- [From Prompt To Harness Claude Official](https://github.com/QianJinGuo/wiki-public/blob/main/entities/from-prompt-to-harness-claude-official.md)
- [Anthropic Claude Code Large Codebase Best Practices 50002A089323](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-claude-code-large-codebase-best-practices-50002a089323.md)
- [Claude Code开发负责人 为何放弃Rag而选择Agentic Search](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code开发负责人-为何放弃rag而选择agentic-search.md)
- [Anthropic Claude Managed Agents Platform 2026](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-claude-managed-agents-platform-2026.md)
- [刚刚Opus 47发布相比46核心变化与Claude Code搭配最佳实践 V2](https://github.com/QianJinGuo/wiki-public/blob/main/entities/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践-v2.md)

→ [原文存档](https://www.anthropic.com/news/claude-opus-4-7)

- [突发Anthropic拿下马斯克Colossus 1全部算力Claude要放开用了](https://github.com/QianJinGuo/wiki-public/blob/main/entities/突发anthropic拿下马斯克colossus-1全部算力claude要放开用了.md)
- [anthropic 最新播客：如何打造下一代 claude](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-building-next-claude.md)

- [MOC](https://github.com/QianJinGuo/wiki-public/blob/main/moc/prompt-engineering-guide.md)
## 深度分析

### 能力此消彼长：一次以长上下文为代价的定向升级

把官方公布的数字摆在一起看，4.7 的升级轮廓非常清晰：这是一次资源高度集中的「定向增强」，而不是均匀铺开的全面迭代。涨的部分集中在三个主战场——编程（SWE-bench Pro 从 53.4% 涨到 64.3%，这是 Claude 长期投入的主战场，官方不可能让它退步）、办公文档处理（OfficeQA Pro 从 57.1% 干到 80.6%，处理 Excel 和 Doc 这类文件明显更靠谱）和视觉（图像分辨率上限从 1568px 拉到 2576px，XBOW 安全视觉测试从 54.5% 冲到 98.5%，接近满分，是这次升级最能打的地方）。跌的部分同样集中：MRCR v2 长上下文检索在 256k 下从 91.9% 掉到 59.2%，1M 下更是从 78.3% 直接回到 32.2%。要注意这种退步不是小数点级别的波动，而是接近腰斩的塌方——把整本书、整个代码仓库塞进去问问题的用法基本不可用了。网页搜索侧也在小幅后退（BrowseComp 从 83.7% 掉到 79.3%），而且 Anthropic 自己承认做深度网页搜索时 4.6 的 scaling curve 更好，等于官方亲口把 deep research 场景判给了旧版本。这种「此消彼长」揭示了一个模型优化规律：当训练资源被明确投向特定能力轴时，其他能力轴完全可能成为牺牲品；官方 benchmark 的取舍本身就是产品优先级的宣言，对开发者还有一个容易忽略的推论：视觉分辨率上限从 1568px 提到 2576px，意味着模型能看清更密集的屏幕截图和图表细节，这正是屏幕操作类 Agent（GUI automation）的基础能力——识别按钮、表格、代码 diff 里的细小元素。XBOW 接近满分与「屏幕操作类 Agent 直接上 4.7」的推荐互相印证，说明视觉增强主要是为 Agent 场景服务的，而不是为了看图聊天。

### 指令遵循增强：Agent 可预测性的红利与 prompt 兼容性风险

4.7 最容易被忽略的变化是指令遵循能力大幅增强，官方甚至重点提醒：直接用旧 prompt 切 4.7 可能产生意外结果——以前模型会「脑补」你的意思，现在它直接照做。这条变化对 Agent 系统的影响比任何单项 benchmark 都深远。一面是红利：更强的字面执行意味着 Agent 行为更可预测，提示词写了什么就做什么，减少了模型自作主张带来的不确定性，这对需要稳定复现的生产链路是实打实的收益。另一面是风险：历史上大量 prompt 是在模型「会脑补」的前提下写成的，充满隐含期望、模糊指代和「你应该懂我」式的省略。这类 prompt 在 4.7 上不是性能打折，而是语义直接改变。换句话说，升级模型的成本不只是换一个 API endpoint，而是一次 prompt 资产的全面审计：找出所有依赖模型猜测意图的指令，改写成显式、精确的表达，再做一轮完整回归。这与 harness 工程的思路一致——把「模型懂你」的隐性契约，替换成「指令自足」的显式契约 [From Prompt To Harness Claude Official](https://github.com/QianJinGuo/wiki-public/blob/main/entities/from-prompt-to-harness-claude-official.md)。

换个角度看，指令遵循增强和视觉增强其实是一对组合拳：屏幕操作 Agent 的每一步都依赖对「点击哪里、输入什么」这类精确指令的忠实执行，模型不再脑补反而大幅降低了误操作率。这也解释了为什么官方把指令遵循变化放在升级提醒里优先讲——对把 4.7 用在自动化链路里的团队，这是一等公民级别的变更，切换前必须把「旧 prompt 回归测试」列为与性能评测同级的必做项。

### 隐形涨价：tokenizer 更换与单位任务成本的重估

最隐蔽的风险在成本侧：API 定价没变，还是 $5/$25，但 Anthropic 换了新 tokenizer，同一段代码、同一份文档、同一个 prompt，丢给 4.7 要多吃最多 35% 的 token。官方的解释是模型更准了、一次过的概率更高，省了来回修改的轮次，总成本可能反而更低。这个逻辑本身成立，但成立的前提是任务恰好落在 4.7 提升明显的场景；如果日常做的是知识管理、写方案、数据分析这类提升不大的场景，那就是纯纯多烧 token。这里真正的启示是把成本模型从「每 token 单价」改成「每任务成本」：名义价格不变不等于实际支出不变，tokenizer 层的变动可以悄无声息地改写应用的经济学。对成本敏感的产品，切换前必须在真实数据集上测量实际 token 消耗和任务完成率，按「单价 × 消耗量 × 一次通过率」重算，而不是只盯着价目表。还要注意 +35% 是「最多」的上界，实际增幅取决于内容类型——代码、结构化文档这些 tokenization 效率变化大的内容受影响最深，而上下文越长、prompt 越重的应用被放大的绝对成本越多。这意味着受冲击最大的恰恰是重度依赖长 system prompt 和大上下文的 Agent 应用，它们需要优先重测；轻量短交互场景的影响可能小到可以忽略，不必一刀切地恐慌。账单结构变化吞掉表面收益这类教训在 Agent 工程里反复出现 [Claude Code Token Cost Harness Comparison 30X Jiqizhixin 2026](https://github.com/QianJinGuo/wiki-public/blob/main/entities/claude-code-token-cost-harness-comparison-30x-jiqizhixin-2026.md)，值得引以为戒。

### 从追新到路由：场景化选型成为模型消费的新常态

原文最后给的选择矩阵非常直白：写代码、办公自动化、视觉理解、屏幕操作类 Agent 直接上 4.7；长文档精确检索、deep research 留在 4.6，别换；日常随便用用、考虑成本问题的，也还是 4.6。一句话总结：4.7 在编程和视觉上有肉眼可见的飞跃，但全面升级谈不上。这标志着 LLM 应用正式进入「场景化选型」时代：以前一个最新模型打天下，现在不同版本各自占据不同的能力生态位，「最新 = 最优」的默认假设失效了。对应用架构的直接推论是模型路由——按任务类型自动选择版本：编程与视觉流量走 4.7，长上下文检索和深度研究流量走 4.6，成本敏感的日常任务同样回退 4.6。这要求团队补上两个此前可有可无的能力：一是覆盖真实业务场景的模型评测体系，而不是只看官方 benchmark 数字；二是版本组合管理，把「我们用哪个模型」从一次性决策变成持续运营的 portfolio 决策。模型升级从无脑追新变成一道需要数据支撑的选型题——这正是 4.7 这次「不算全面升级」的升级，留给行业最重要的遗产。可以预期的是，这种分化会常态化：模型厂商在同一个家族里维护多个「各有所长」的版本，官方文档里「哪个场景用哪个模型」的指引会像 API 参数说明一样成为标配。对构建复杂 AI 系统的团队来说，真正的核心竞争力不再是「第一时间接入最新模型」，而是拥有可复测、可回滚、可路由的模型接入层——评测数据在谁手里，选型主动权就在谁手里。

## 实践启示

- **模型评测不能只看单项基准**：选择 Claude 版本前，在真实业务数据上做端到端评测，测量任务完成率、token 消耗和延迟，而非仅看官方 benchmark 数字。不同版本在不同任务上表现差异巨大。
- **长上下文场景坚守 4.6**：如果你的产品重度依赖整本书、整个代码仓库的检索和理解，不要被 4.7 的光环迷惑，4.6 是更稳妥的选择。MRCR v2 的数字说明问题。
- **Prompt 全面审查再切换**：从旧版模型切换到 4.7 前，务必 review 所有 prompt，移除模糊隐含的期望，用更显式精确的指令表达。切换后做一轮完整的回归测试。
- **成本测算要包含实际 token 增长**：预算规划时按 35% 的 token 增长预估，如果你的场景不在 4.7 优势区间，实际成本增加可能吃掉所有收益。
- **考虑模型路由架构**：在复杂 AI 产品中，根据任务类型动态路由到不同模型版本，而非一刀切用最新版，这是控制成本和保证效果的有效策略。

---
