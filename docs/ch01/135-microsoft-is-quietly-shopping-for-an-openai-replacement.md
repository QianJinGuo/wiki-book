# Microsoft is quietly shopping for an OpenAI replacement

> 📊 Level ⭐⭐⭐ | 12.3KB

## 核心要点
- 来源：https://thenextweb.com/news/microsoft-startup-deals-life-after-openai
- 关键事件：Microsoft 秘密接触 AI 初创公司，评估 OpenAI 替代方案
- 核心人物：Mustafa Suleyman（MAI Superintelligence 负责人）
- 涉及公司：Cursor、Inception、GitHub Copilot→ [原文存档](https://thenextweb.com/news/microsoft-startup-deals-life-after-openai)

## 事件背景
据 Reuters 于周三报道，引用五位知情人士的消息，Microsoft 一直在悄悄接触 AI 初创公司，寻求收购或战略合作，以建立不依赖 OpenAI 的选择权。这一动向发生在 Microsoft 重写那份将两者绑定近十年合同的三周之后——该选择权已不再是理论可能。
2026 年 4 月 27 日签署的修订协议产生了深远影响：结束了 Microsoft 对 OpenAI 模型的独家许可，允许 OpenAI 在 AWS 和任何其他云上销售，并取消了所谓的 AGI 条款——该条款原本会在 OpenAI 董事会宣布达到通用人工智能阈值时触发 Microsoft IP 权利的变更。
Microsoft 保留了到 2032 年的 IP 许可、约价值 1350 亿美元的 27% 股份，以及新 OpenAI 产品的 Azure 优先部署条款。但它放弃的，用通俗的话说，是 OpenAI 将是 Microsoft 唯一需要的 frontier lab 这一隐含假设。

## Cursor 收购尝试：最具体的退却
到目前为止最具体的尝试以撤退告终。今年春天，Microsoft 权衡收购 Cursor——这家年收入从零在三年内增长到 20 亿美元的代码生成初创公司——然后选择放弃。
内部结论是：同时拥有 GitHub Copilot 并收购 Cursor 会引发 Microsoft 不愿挑起的监管对抗。几天后，Elon Musk 新合并的 SpaceX-xAI 载体以 600 亿美元的价格收购了 Cursor 的股权，并附加了 100 亿美元的分手费。失标方（Microsoft）没有支付任何代价，保留了 Copilot，但失去了这个资产。
## Inception：正在进行的对话
目前活跃的对话对象是 Inception，这是一家从斯坦福大学剥离出来的 Palo Alto 初创公司，由 Stefano Ermon 教授创立。Inception 是极少数在主要实验室之外构建基于扩散的语言模型（diffusion-based language models）的团队之一，而非自回归模型（autoregressive models）——这种架构并行处理 token 而非逐个处理，Ermon 声称其运行速度超过每秒 1000 个 token。
Microsoft 的 M12 基金已经参与了该公司去年 11 月的 5000 万美元轮次。Reuters 报道称，母公司正在就更大规模的合作进行谈判。

## MAI：内部自研路径
这两项交易都属于同一个目标：在内部项目必须独自承担重担之前，储备人才和架构多样性。该项目有名称和负责人：
2025 年 11 月在 Mustafa Suleyman 手下成立的 **MAI Superintelligence 团队** 于今年 4 月发布了首批三个基础模型：MAI-Transcribe-1、MAI-Voice-1 和 MAI-Image-2。根据 Suleyman 自己在 3 月的备忘录，frontier 通用 LLM 是 2027 年的目标。

## 深层战略逻辑
这两项交易——Cursor 和 Inception——都指向同一个差距，不是 AGI 竞赛本身，而是其底层：代码生成、模型架构，以及谁拥有开发者入口谁就拥有未来十年的工作假设。
一个耐人寻味的事实是：一家在合作伙伴身上投入 130 亿美元的公司，立即启动了替代方案的影子采购流程。Microsoft 不会这样表达，Reuters 的消息来源也没有人使用"replacement"这个词。
Suleyman 尚未公开说明目前躺在 Microsoft 管道中的初创公司哪些会被收购，哪些会建立合作伙伴关系，哪些会等到别人先收购。SpaceX 已经使得成为同一资产的第二竞标者变得代价高昂。

## 深度分析

### 合同时点与"影子采购"：备选权从理论变为必选项
Reuters 引五名知情人士报道称，Microsoft 一直在悄悄接触 AI 初创公司，洽谈收购或战略合作，为的是获得不依赖 OpenAI 也能运转的选项；这一动作发生在重写那份绑定近十年合同的三周之后，选项已不再是理论假设。 触发器是 4 月 27 日签署的修订协议：独家许可终结，OpenAI 获准在 AWS 及任何其他云上销售，AGI 条款被移除；Microsoft 保留了到 2032 年的 IP 许可、约 1350 亿美元的 27% 股份与 Azure 优先部署条款，放弃的则是"OpenAI 将是唯一所需的 frontier 实验室"这一隐含假设。 合作关系的性质由此改变：排他绑定退化为普通商业往来，单一供应商的风险敞口随之显性化。一家已投入 130 亿美元的公司随即启动替代方案的影子采购，而消息源中无人使用"replacement"一词——行动与公开叙事之间维持着刻意的距离。 OpenAI 模型随后确实进入了 AWS 体系（Bedrock 正式可用：[OpenAI 模型与 Codex 登陆 Bedrock](https://github.com/QianJinGuo/wiki-public/blob/main/entities/openai-models-codex-amazon-bedrock-ga.md)），印证了放开条款的实际落点。

### Cursor 出局的博弈结构：监管约束为稀缺资产定价
最具体的尝试以撤退收场：Cursor 的年收入三年内从零增至 20 亿美元，Microsoft 权衡收购后选择放弃。 内部结论是结构判断而非价值判断：同时持有 GitHub Copilot 又拿下 Cursor，会在开发者入口形成双重占位，招致不愿挑起的监管对抗。 原始报道把这层赌注概括得相当直白：两笔交易瞄准的都不是 AGI 竞赛本身，而是其下层——代码生成与模型架构，谁拥有开发者界面，谁就拥有下一个十年的工作假设。 几天后，SpaceX-xAI 以 600 亿美元期权接手 Cursor 并附加 100 亿美元分手费；失标方分文未付、保留 Copilot，却永久失去该资产。 这组结构决定了后续约束：SpaceX 已把"同一资产的第二竞标者"这一位置变得代价高昂。 出价的不对称由此显形——受监管约束的在位者与无此包袱的新进入者竞购同一稀缺标的时，后者的出价上限天然更高。Cursor 的演进脉络可另见：[Cursor 的起源与 Agent 化](https://github.com/QianJinGuo/wiki-public/blob/main/entities/cursor-origin-agent-github-2026.md)。

### 扩散语言模型：架构多样性的技术对冲
当前活跃的对话对象 Inception 由斯坦福教授 Stefano Ermon 在 Palo Alto 创立，是主要实验室之外极少数构建扩散式语言模型的团队：并行处理 token 而非逐个生成，Ermon 声称运行速度超过每秒 1000 token。 这段关系早有前置：M12 基金已参与其去年 11 月的 5000 万美元轮次，母公司现在洽谈的是更大规模的合作。 把它放回两笔交易共同的任务书——在内部项目独自承担重担之前储备人才与架构多样性——中看， Microsoft 的对冲不止"多买几家模型公司"，而是对非自回归路线的显式押注：若扩散架构的速度主张成立，边缘推理的成本结构会被改写，自回归范式独大的技术前提也将松动。业内同方向的旁证还有 Google DiffusionGemma 的四倍提速文本生成：[DiffusionGemma 文本生成提速](https://github.com/QianJinGuo/wiki-public/blob/main/entities/diffusiongemma-4x-faster-text-generation-google-2026-06.md)。

### 双轨并进：MAI 自研时钟与外部储备的耦合
内部项目有名有姓：2025 年 11 月在 Mustafa Suleyman 手下组建的 MAI Superintelligence 团队，于今年 4 月交付首批三个基础模型（MAI-Transcribe-1、MAI-Voice-1、MAI-Image-2）；按 Suleyman 本人 3 月备忘录，frontier 通用 LLM 的目标定在 2027 年。 两轨关系是互补而非冗余：外部收购与合作购买的是时间与选项，MAI 承担终局能力；而 Suleyman 尚未公开 pipeline 中各标的的归宿——哪些被收购、哪些仅合作、哪些等别人先动手。 由此得到可检验的近期信号：pipeline 本身已是新闻，年底前是否出现一个具名收购，才是检验双轨策略是否收敛的下一个观测点。 MAI 轨道此后仍在推进（前置训练续作：[MAI-Base-2 前置训练](https://github.com/QianJinGuo/wiki-public/blob/main/entities/microsoft-mai-base-2-frontier-pretraining-2026-10.md)），说明该时钟并未停在本篇报道的时点。

## 实践启示
对于 AI 行业观察者而言，Microsoft 的这一系列动作可以作为判断 AI 行业整合趋势的重要指标。当头部玩家开始多元化其模型供应商时，意味着整个生态系统正在从"少数几个基础模型统治一切"向更分散的架构演进。
对于企业技术决策者，Microsoft 的策略提供了关于供应商风险管理的重要案例研究：即便是已经投入 130 亿美元的深度合作关系，也需要建立应急备份计划。企业不应将所有 AI 能力绑定在单一 API 提供商，即便是像 Microsoft 这样量级的合作伙伴。
对于开发者社区，Cursor 的案例和 GitHub Copilot 的存在共同塑造了 AI 编程助手的竞争格局。两者的竞争而非整合，可能最终有利于开发者——更多的选择和更快的创新迭代。对于投资者，Suleyman 尚未公开的 pipeline 名单代表了下一个值得关注的焦点。SpaceX 的介入已经证明优质 AI 资产的并购成本正在快速上升，早期识别这些潜在标的可能带来显著的投资回报。

## 相关实体
- [原文存档](https://thenextweb.com/news/microsoft-startup-deals-life-after-openai)
- [OpenAI携手五巨头开源革命性超算协议：一举解决超大集群LLM训练不稳定和网络性能难题](https://github.com/QianJinGuo/wiki-public/blob/main/entities/openai携手五巨头开源革命性超算协议一举解决超大集群llm训练不稳定和网络性能难题.md)- [anthropic](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropics-zero-trust-for-ai-agents-sets-the-right-test-the.md)- [inference cost at scale with napkin math](https://github.com/QianJinGuo/wiki-public/blob/main/entities/napkin-inference-cost-injuly-2026.md)- [olmo-eval: an evaluation workbench for the model development](https://github.com/QianJinGuo/wiki-public/blob/main/entities/olmo-eval.md)- [why use app-level auth when every database has auth? (splunk](https://github.com/QianJinGuo/wiki-public/blob/main/entities/why-use-app-level-auth-when-every-database-has-auth-splunk-e.md)

---
