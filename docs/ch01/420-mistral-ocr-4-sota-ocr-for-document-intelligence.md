# Mistral OCR 4: SOTA OCR for Document Intelligence

> 📊 Level ⭐⭐⭐⭐ | 10.1KB

## 摘要

Mistral 于 2026 年 6 月发布 OCR 4 模型，在文档智能领域达到 SOTA 水平。该模型不仅提取文字，还返回 bounding boxes、block classification（标题/表格/公式/签名等）和逐词置信度分数。支持 170 种语言，可在单个容器中自托管部署。在 OlmOCRBench 上得分 85.20（第一），OmniDocBench 得分 93.07，独立标注者在 600+ 文档的人工偏好评估中普遍选择 OCR 4 而非竞品。

## 核心要点

### 结构化文档理解，而非简单文字提取

OCR 4 的根本性突破在于输出的是 **结构化文档表示**，而非纯文本：

- **Bounding boxes**：每个文本块的精确位置，支持 in-context highlighting 和数据管道定位
- **Block classification**：标题、表格、公式、签名、页眉页脚等类型标注
- **逐词置信度分数**：per-page 和 per-word 的 confidence scores，驱动 human-in-the-loop 验证
- **语义分块**：classified blocks 直接作为 RAG 的更优检索单元

这意味着下游系统不仅知道文档说了什么，还知道每个元素在哪里、扮演什么角色、模型对其有多大信心。

### Benchmark 表现与局限性

| Benchmark | 得分 | 说明 |
|-----------|------|------|
| OlmOCRBench | 85.20 | 第一名，超越所有 AI-native 和企业方案 |
| OmniDocBench | 93.07 | 第一名，但存在已知评分缺陷 |
| 人工偏好 | ~72% win rate | 600+ 文档，12+ 语言，第三方标注 |

Mistral 坦诚地指出了 benchmark 的已知局限：

- **Ground-truth 错误**：参考标注本身有错（缺字、多字、拼写错误），模型输出正确但仍被判错
- **等价数学符号**：不同 LaTeX 渲染相同但字符串不同，被计为 mismatch
- **公式分段**：同一表达式是否拆分影响匹配
- **多栏阅读顺序**：跨栏断词和栏顺序假设导致误判
- **Block-type 归属**：benchmark 不期望页眉页脚输出，但有时页眉恰好是标题

### 部署与定价

**API 定价**：

- 标准 API：$4 / 1,000 pages
- Batch API：$2 / 1,000 pages（50% 折扣）
- Document AI（no-code）：$5 / 1,000 pages

**自托管部署**：

- 单容器即可运行，保持数据在自有基础设施内
- 满足数据驻留、主权和合规要求
- 适合成本敏感和高吞吐场景
- 仅对企业客户开放

### 与 Search Toolkit 集成

OCR 4 是 Mistral Search Toolkit（公开预览版）的 ingestion 组件：

- 结构化输出为 toolkit 的 ingestion、retrieval、evaluation 工作流提供 citation-ready 输入
- 支持 RAG 和企业搜索的端到端 pipeline
- Search Toolkit 本身是开源的、可组合的搜索框架

### 多语言覆盖

支持 170 种语言，覆盖 10 个语言组。在 specialized 和 low-resource 语言上表现尤为突出，这些语言是许多竞品退化严重的区域。

## 深度分析

### OCR 范式转变：从"提取"到"理解"

前代 OCR 输出干净文本与表格；OCR 4 返回结构化文档表示：每块带 bounding box 与类型标注，置信度分 per-page 与 per-word 两级，文档由"字符串"升级为可定位、可审计的结构。

### 竞品格局

对比对象覆盖四类：领先的 AI-native OCR、frontier 通用模型、企业级文档服务、自家 Mistral OCR 3。成绩单：OlmOCRBench 85.20 为所测模型最高总分，内部 Crawl Multilingual 评测 .98 同样领先；OmniDocBench 93.07 居首但官方附带评分缺陷声明。比分数更难复制的是部署形态：单容器自托管、数据主权、高吞吐批处理。

### 对 RAG 系统的影响

**分块**：clean、带类型的 classified blocks 是更好的检索单元，语义分块取代按字符数的 naive splitting；**检索呈现**：bounding boxes 让命中片段 in-context highlight 回指原文；**摄取索引**：一致的 typed output 免去逐格式定制解析。Agent 侧从读文档进到操作文档：表单填写、发票处理、合规检查。

### 基准失配审计：评分方法本身是被测对象

Mistral 没有只报喜：他们把 OlmOCRBench 与 OmniDocBench 上的失配样本逐条审计了一遍，结论相当反直觉——大多数失配并非模型错误，而是基准评分方式自身的 artifacts。五类系统性问题里最刺眼的是 ground-truth 的缺陷：参考标注缺字多字、含拼写错误、甚至误转写了脱敏区域，此时模型读对了原文反而被判错。其余失配源自评分粒度：渲染结果完全等价的 LaTeX 表达式因字符串不同而记 mismatch、同一公式拆成行内片段导致对齐失败、跨栏断词触发阅读顺序误判、以及页眉页脚剥离规则误伤恰好与标题同名的字符串。

这组发现有两层方法论含义：

1. **总分是有损压缩**：失配集中在数学、科学与多栏文档，是结构性偏差而非均匀噪声——单一 aggregate 分数既可能低估也可能高估真实能力
2. **基准需要被审计而非被信仰**：公开评分缺陷、并据此把人工评估纳入评测组合，本身就是对"benchmark 分数即真相"评测文化的一次修正

### 人工盲评：对自动化评分噪声的对冲

为绕开自动基准的标注与格式噪声，Mistral 设计了 head-to-head 盲评：600+ 份文档全部来自第三方供应商、覆盖 12+ 语言、模拟真实行业使用场景，由独立标注者在不知输出来源的情况下逐份排名。OCR 4 在所有受测系统上均取得过半胜率，平均胜率约 72%。

这类评估测的是"人类在真实文档上更偏好谁的输出"，与实际使用感受直接对应；代价是昂贵且难以作为高频回归工具。给使用者的推论：看到 SOTA 分数时应追问三件事——评测样本从哪来、评分是否盲评、失配样本是否被人工审计过。

### 小型专用模型路线的单位经济性

Mistral 明确将 OCR 4 定位为 small, focused model：不做通用 frontier 模型，而是紧凑到单容器即可部署，兼顾数据驻留、主权、合规与高吞吐批处理。客户数据佐证了这条路线的性价比：Rogo 在图表密集的金融 QA 数据集上测得与 agentic document parser 同等精度、约 1/8 成本与 1/17 延迟；Anaqua 测得每页速度约为原供应商的 4 倍，直接改善高吞吐 docketing 工作流。

定价结构与之配套：API $4/千页、Batch API 半价 $2/千页、no-code 的 Document AI $5/千页。组合起来的含义是：**专用小模型 + 自托管 + 批处理折扣**三层叠加，把批量文档处理的单位成本压到通用大模型路线难以企及的水平，与"用一个多模态大模型包打一切"的路线形成清晰分野。

### 标注与脱敏：置信度驱动的人工环节

官方给块类型与置信度列出三类用途：source-grounded citations、redactions、human-in-the-loop verification。对标注作业即现成的预标注流水线：typed blocks 产出段落级候选标签，word 级置信度把人工注意力引向低置信片段而非整页通读，标注员从"从头标注"转为"校对模型输出"。

### 文档智能市场：从单点 OCR 到三层套件

**引擎层**：OCR 4 是开源搜索框架 Search Toolkit 的 ingestion 组件，为 ingestion→retrieval→evaluation 提供 citation-ready 输入。**应用层**：Mistral Studio 的 Document AI 是同一引擎的 no-code 入口。**输入面**：PDF、DOC、PPT、OpenDocument 与 170 种语言，在竞品退化严重的 low-resource 语言上优势可测量。单点 OCR 卖调用次数，Mistral 用同一引擎卡住三层，以多语言长尾与自托管主权作切口。

## 实践启示

- **文档处理 pipeline**：将 OCR 4 作为文档预处理的标准组件，特别是在多语言场景
- **RAG 系统**：用 OCR 4 的 structured output 替代 naive chunking，提升 retrieval 质量
- **自托管部署**：对数据敏感场景，单容器自托管是重要优势
- **成本优化**：Batch API 的 50% 折扣适合非实时场景
- **Benchmark 解读**：不要过度依赖单一 benchmark 数字，理解评分缺陷

## 相关实体

- Document Intelligence — 文档智能领域的更广泛概念
- Self-hosted LLM — OCR 4 的单容器自托管能力

→ [原文存档](https://mistral.ai/news/ocr-4/)

---
## 关联
- 相关概念: [Harness Engineering](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/harness-engineering-framework.md)
- 相关: Agent 架构

---

