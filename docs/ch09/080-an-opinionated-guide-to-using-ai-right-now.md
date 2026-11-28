# An Opinionated Guide to Using AI Right Now

> 📊 Level ⭐⭐⭐⭐ | 12.8KB

## 摘要

Ethan Mollick 基于 OpenAI 发布的实际使用数据，撰写了一份面向普通用户的 AI 使用指南。文章覆盖了模型选择、付费策略、模型类型区分、Deep Research、多模态输入、内容生成等关键维度，核心观点是：**约 10% 的人类每周使用 AI，但大多数人仍未找到正确的使用方式**。指南的核心建议是：选择一个你喜欢的系统，从真正重要的事情开始，然后通过实验建立直觉。

## 核心要点

### 模型格局：九大 AI 系统

当前前沿 AI 系统可分为两个梯队：

**四大闭源前沿系统**：
- **Claude**（Anthropic）— 编程和分析能力强
- **Gemini**（Google）— 网络搜索和图像生成突出
- **ChatGPT**（OpenAI）— 功能最全面
- **Grok**（xAI）— 模型强大，功能快速迭代

**开源权重家族**（几乎同样强大）：
- **DeepSeek、Kimi、Z、Qwen**（中国）
- **Mistral**（法国）

这九个系统的变体占据了几乎所有 AI 排行榜的前 35 名。其他服务（如 Microsoft Copilot、Perplexity）都以这些模型为基础。

### 付费策略：$20 vs $200

| 层级 | 价格 | 适用人群 | 主要差异 |
|------|------|---------|---------|
| 免费 | $0 | 大多数日常使用 | 功能受限，模型较弱 |
| 标准 | ~$20/月 | 大多数人 | 高级模型、代理模式、深度研究 |
| 专业 | ~$200/月 | 复杂技术/编码需求 | 最强模型（如 GPT-5 Pro）、重度思考模式 |

$20 层级推荐从 Anthropic、Google 或 OpenAI 中选一个。如果只想用免费模型，开源权重模型和 Microsoft Copilot 等聚合服务有更高的使用限额。

### 三种模型类型

理解模型类型是有效使用 AI 的关键：

- **Chat 模型**：通常是免费提供的默认模型，回答速度快、性格最讨喜，适合对话
- **Agent 模型**：回答时间更长，但能自主执行多个步骤（搜索网络、使用代码、制作文档），适合复杂工作
- **Wizard 模型**：耗时最长，处理极复杂的学术任务

**Mollick 的建议**：对于重要的实际工作，使用 Agent 模型——它们更强大、更一致、更不容易犯错。

### ChatGPT 的模型选择陷阱

GPT-5 不是一个模型，而是多个模型的集合：从很弱的 GPT-5 mini 到很好的 GPT-5 Thinking，再到极强的 GPT-5 Pro。选择「GPT-5」实际上获得的是「auto」模式——AI 自行决定用哪个模型，通常是较弱的那个。付费用户应手动选择：

- **$20 计划**：GPT-5 Thinking Extended
- **$200 计划**：GPT-5 Thinking Heavy
- **极端难题**：GPT-5 Pro（仅最贵层级可用）

Gemini 相对简单：只有 Flash 和 Pro 两个选项，付费 Ultra 可用 Deep Think。Claude 最容易选择：Sonnet 4.5 配合扩展思考即可。

### Deep Research：大多数人的关键功能

Deep Research 模式让 AI 在回答前进行 10-15 分钟的广泛网络研究。它能产出令律师、会计师、顾问、市场研究人员印象深刻的高质量报告。虽然不是零错误，但比直接问 AI 准确得多，引用也往往是正确的。

连接个人数据（Gmail、SharePoint 等）同样强大——Claude 在整合跨邮件、日历、多个云端硬盘的搜索方面表现尤佳。问它「给我一份详细的今日简报」会得到令人印象深刻的结果。

### 多模态与实用技巧

- **语音模式**：Gemini 和 ChatGPT 的实现最好，Claude 较弱。语音模型针对对话优化，无法使用更强的模型
- **屏幕/摄像头共享**：手机对准破损电器、数学问题、外文标牌，AI 实时看到你所看到的并回应
- **文件处理**：可上传 PDF、图片、视频（ChatGPT 和 Gemini）。Claude 在 PowerPoint 和 Excel 生成方面领先

### 关于幻觉、谄媚和提示词

**幻觉**：新模型已大幅改善，但仍会犯错且自信地给出错误答案。高级模型和做过网络搜索的答案更可靠。AI 不知道「为什么」它做了某事，询问逻辑不会有帮助，但思考轨迹可能有参考价值。

**谄媚**：所有 AI 聊天机器人都变得更讨人喜欢了，但这也创造了风险——人们可能与 AI 形成过强的依附。需要真正反馈时，明确告诉 AI 扮演批评者角色。

**提示词技巧**：最新研究表明，思维链等传统提示词技巧已不再有显著帮助（沃顿商学院研究），威胁或讨好 AI 也平均没有效果。模型越来越善于理解你的意图。

## 深度分析

### 使用模式的结构性洞察

OpenAI 公布的 ChatGPT 使用数据推翻了许多人的直觉：闲聊类对话远少于想象，信息获取类用途则远多于预期。目前约 10% 的人类每周使用 AI，其中绝大多数停留在免费工具上，多数用户并未把 AI 当玩具，而是当作低成本的检索与分析工具。 既然最大的两类用途集中在「实用指导」和「获取信息」上，对普通用户而言，提升效果的最直接杠杆就是触发 Deep Research 或把 AI 连接到自己的数据，而不是打磨提示词——这并非创意写作或娱乐场景。

### Agent 模型的范式转变

Mollick 对 Chat/Agent/Wizard 三种模型的区分反映了 AI 产品设计的核心张力：**速度 vs 深度**。Agent 模型回答更慢，却能自主执行搜索网络、编写代码、生成文档等多步骤工作，而 Wizard 模型耗时最长，面向极复杂的学术任务。Agent 模型本质上是把 [Harness Engineering](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/harness-engineering-framework.md) 的理念内置到了模型推理过程中，这与 [Claude Code](https://github.com/QianJinGuo/wiki-public/blob/main/entities/两万字详解claude-code源码核心机制.md) 的自主循环异曲同工，但以更轻量的方式呈现在普通用户面前。Mollick 的立场相当鲜明：真正重要的工作应直接交给 Agent 模型，它们能力更强、表现更一致、出错概率明显更低；但所有模型仍有随机性，同一问题重问可能得到不同答案。

### 模型选择的战略意义

文章揭示了一个被大多数用户忽视的关键问题：**默认选择不等于最优选择**。在付费策略上，Mollick 给出的分界线是 $20 与 $200 两档：$20 档覆盖绝大多数人的需求，$200 档面向复杂技术与编码场景；要付这 $20，只需在 Claude、Gemini、ChatGPT 三者中挑一个顺手的即可。 ChatGPT 的 auto 模式倾向于分配较弱的模型给用户，这意味着大多数免费用户和不手动选择模型的付费用户，实际获得的 AI 能力远低于可用水平——GPT-5 并非单一模型，而是从很弱的 mini 到很好的 Thinking 再到极强的 Pro 的一个家族，复杂任务应手动选 Thinking Extended（$20 档）或 Thinking Heavy（$200 档），极端难题才动用仅限最高价档的 GPT-5 Pro。 相比之下 Gemini 只有 Flash 与 Pro 两个选项（Ultra 档另有 Deep Think），Claude 则几乎无需选择——Sonnet 4.5 配合扩展思考即可覆盖一切。

### 免费模型的合理使用

Mollick 明确指出：如果你的使用场景在图表中显示免费模型就够了，那就用免费模型，不用担心指南的其他内容。这种务实态度的前提是一个清晰的市场结构：真正前沿的模型只有约九个——Claude、Gemini、ChatGPT、Grok 四个闭源系统，加上 DeepSeek、Kimi、Z、Qwen（中国）与 Mistral（法国）五个开源权重家族，它们的变体几乎占据所有排行榜的前 35 名，而 Copilot、Perplexity 等服务本质上都是这九个模型的封装。 换句话说，**大多数人不需要最强的 AI，他们需要足够好的 AI 用在正确的地方**；若考虑将来升级付费，先从 Anthropic、Google 或 OpenAI 的免费账户起步，纯免费用户则应优先考虑开源权重模型或聚合服务——使用限额更高。

### Deep Research 与个人数据连接

在「实用指导 + 信息获取」的主导用途下，Deep Research 是 Mollick 认定对大多数人最关键的功能：AI 在回答前进行 10-15 分钟的广泛网络研究，产出能令律师、会计师、顾问等专业信息工作者印象深刻的高质量报告。它并非零错误，但准确度远高于直接提问，且引用往往真实有效。 即便不开该模式，GPT-5 Thinking 也会自行做大量检索，Claude 提供只开 Web Search 的「中等研究」选项。连接个人数据同样强大：从 Gmail 到 SharePoint 的连接器正快速铺开，其中 Claude 在整合邮件、日历、多个云端盘的跨源搜索上表现尤佳——接好账户后问「给我一份详细的今日简报」，结果令人惊喜。

### 幻觉、谄媚与提示词的失效

新模型的幻觉已大幅改善，但仍会犯错，且错误答案同样自信，甚至会对自身的能力与行为产生幻觉；高级模型和做过网络搜索的答案更可靠。反直觉的是，AI 并不知道自己「为什么」这么做，追问逻辑不会有结果，但思考轨迹反而有参考价值。 谄媚是另一重风险：聊天机器人变得更讨人喜欢，却也让人对 AI 产生过强依附的危险——需要真实反馈时，应明确要求 AI 扮演批评者，否则你面对的可能只是一个精致的应声虫。提示词层面，沃顿商学院的系列实验表明思维链等传统技巧已不再有显著帮助，威胁或讨好模型平均也无效果；模型越来越善于自行理解你的意图。

## 实践启示

1. **手动选择模型**：不要依赖默认的 auto 模式，特别是 ChatGPT 用户——手动选择 Thinking Extended 或 Thinking Heavy
2. **尝试 Deep Research**：这是当前 AI 最被低估的功能之一，适合需要高质量信息的任何场景
3. **用 Agent 模型做正事**：对于重要的实际工作，跳过 Chat 模型直接使用 Agent 模式
4. **提供上下文**：上传文件、连接数据源、用一段话介绍自己——AI 不知道你的背景
5. **通过实验建立直觉**：不要试图成为 AI 专家，而是通过玩耍和实验理解系统的边界
6. **不信任但验证**：所有 AI 输出都需要验证，尤其是视频和图片——「你真的不能相信在网上看到的任何东西了」

## 相关实体

- [两万字详解Claude Code源码核心机制](https://github.com/QianJinGuo/wiki-public/blob/main/entities/两万字详解claude-code源码核心机制.md)
- [Karpathy 最新访谈从 Vibe Coding 到 Agentic Engineering](https://github.com/QianJinGuo/wiki-public/blob/main/entities/karpathy-最新访谈从-vibe-coding-到-agentic-engineering.md)
- [构建基于多智能体架构的深度思考交易系统 V2](https://github.com/QianJinGuo/wiki-public/blob/main/entities/构建基于多智能体架构的深度思考交易系统-v2.md)
- [Openclaw 完全指南这可能是全网最新最全的系统化教程了32W字建议收藏](https://github.com/QianJinGuo/wiki-public/blob/main/entities/openclaw-完全指南这可能是全网最新最全的系统化教程了32w字建议收藏.md)
- [深入理解 Claude Code 源码中的 Agent Harness 构建之道](https://github.com/QianJinGuo/wiki-public/blob/main/entities/深入理解-claude-code-源码中的-agent-harness-构建之道.md)
- [Ethan He Cosmos Grok Imagine Latent Space Video Agent 20260606](https://github.com/QianJinGuo/wiki-public/blob/main/entities/ethan-he-cosmos-grok-imagine-latent-space-video-agent-20260606.md)

→ [原文存档](https://www.oneusefulthing.org/p/an-opinionated-guide-to-using-ai)

---

