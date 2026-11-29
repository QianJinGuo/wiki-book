# 你写的 Skill，及格了吗？

> 📊 Level ⭐⭐⭐ | 12.0KB

## 核心概念
本文提出了一套 **8 维度 Skill 量化评估框架**，通过元数据质量、执行引导清晰度、领域知识密度等指标对 Skill 进行打分评级（S/A/B/C/D 五档），解决 Skill 质量难以客观衡量的问题。

## 8 个评估维度
分布在 Skill 从发现到执行的完整生命周期，分三个阶段：
**第一阶段：能不能被找到**

- D1. 元数据质量 — description 是否精准描述功能、包含触发关键词，甚至写明不应触发场景
**第二阶段：用起来顺不顺**

- D2. 执行引导清晰度 — Agent 能否顺畅执行任务
- D4. 工作流完整性 — 流程是否端到端、异常是否有处理
- D5. 输入输出清晰度 — 起点终点是否明确
- D6. 资源利用 — 脚本、参考文档是否按需加载（渐进式披露）
**第三阶段：值不值得存在**

- D3. 领域知识密度 — 是否内嵌难以获取的专业知识
- D7. 写作质量 — 技术文档结构是否清晰
- D8. 范围与聚焦 — 是否做好一件事而非包揽一切

## 多模型交叉验证机制
- **独立评估**：多模型各自按 8 维度独立打分
- **交叉互审**：分差 ≥2 分时需引用 Skill 具体内容作为证据，并可自我修正
- **仲裁综合**：主模型汇总所有结果做最终裁决
- **三级共识机制**：强共识/弱共识/仲裁，标注每个维度的共识度

## 四种执行策略自动路由
根据模型列表自动分类：

- 全是工具原生模型 → 策略 A
- 全是第三方 → 策略 B（依赖 Python 脚本调用千帆 API）
- 两者都有 → 策略 A+B
- 出问题自动降级 → 策略 C

## 关键价值
- **改进路线图**：帮助开发者识别短板
- **选型决策工具**：横向对比多个 Skill
> 注意：评估框架度量的是 Skill 的**文档工程质量**，而非运行时全部真相。

## 深度分析
### 坏 Skill 的三种典型死法：写的时候看不出来

文章开篇点出的失败模式可归为三类结构性缺陷。其一是**触发失败**：description 写得太宽泛，Agent 根本不会触发该 Skill——每次对话中 Agent 只读到 name 与 description 这几十个字，这一步失守，后面写得再好也毫无曝光机会。其二是**执行翻车**：工作流缺少分支逻辑，稍复杂的输入就让流程中断，步骤衔接不顺，异常场景（API 超时、文件下载失败）没有预案。其三是**资源错配**：该封装成脚本随用随调的逻辑被硬塞进 Markdown，每次执行都要重写一遍相同代码，既浪费上下文又引入不一致风险。三类问题有个共同特征：写的时候看不出来，只有真正使用才会暴露，甚至使用也不暴露——静态阅读无法替代运行检验。这正是"能跑"与"好用"之间隔着十万八千里的微观机理，也是必须先有一把量化尺子的根本理由。

### 8 维度不是平列清单，而是生命周期模型

把 D1–D8 按"发现 → 执行 → 存在价值"三阶段重排，框架的设计意图才真正浮现。第一阶段只有 D1 元数据质量一个维度，却是唯一决定 Skill 生死的门槛：其他维度影响"好不好用"，D1 决定"有没有机会被用到"，因此最好的 description 要同时给出触发关键词与反向排除条件，把误触发挡在门外。第二阶段四个维度构成一条递进的执行链：D2 管"每一步怎么走"——何时追问用户、何时直接执行、什么操作不该做；D4 管"整条路是否走得通"——端到端衔接与异常处理；D5 补齐起点与终点，很多 Skill 只写中间步骤，用户第一次看根本不知道流程从哪开始、到哪结束；D6 则以渐进式披露为原则，SKILL.md 保持精简，脚本与参考文档按需加载。第三阶段跳出执行细节追问存在理由：D3 领域知识密度是 Skill 的根本价值锚点，通用 Agent 不靠它也能做到的内容不构成封装理由，真正的护城河是私有 API 调用方式、内部系统数据模型、行业特定最佳实践这类难以获取的知识；D7 把 SKILL.md 当作写给另一个 AI 的技术文档来要求——结构清晰、无冗余、可快速扫读；D8 划定宽窄边界，过宽的 Skill 什么都做不好，过窄的又不值得封装。实测案例印证了门槛效应：功能完整的 ip-bill 因 description 过简且缺触发条件，D1 仅得 3/10，而写作质量 D7 因重复 SQL 示例被单独扣分——单点缺陷在加权体系中被精确定位，这正是"分数可诊断"的价值。

### 多模型交叉验证：把"打分"重构为"举证—质证—裁决"

单模型评分的结构性缺陷类似一场考试只有一个阅卷老师，偏严偏松无从判断。实测数据很有说服力：同一个 Skill 用 GLM-5.1 评出 7.8/A，换成 Claude Opus 4.6 只得 6.5/B，差了一个等级，但两个模型指出的核心问题趋同。这说明分数的绝对值因模型而异不可信，模型间共识才是稳定信号。交叉验证流程分三阶段：各模型独立按 8 维度打分；随后交叉互审，对分差 ≥2 分的维度必须引用 Skill 原文作为证据提出质疑（典型论证形如"领域知识只覆盖 API 调用方式、缺数据模型与决策逻辑，7 分以上要求专家知识，6 分更合理"），审完对方还要自我修正，迫使模型认真对待质疑而非固执己见；最后由主模型仲裁综合出最终结论。配套的三级共识机制（强共识/弱共识/仲裁）给每个维度标注确定度，被标"仲裁"的维度即质量处于模糊地带，值得作者优先关注。这个设计的深意在于：评估从"给一个数"变成"附带证据链的结论"，分数之外的论证过程本身成为可复用的改进素材。

### 四种执行策略：兼容性、成本与兜底的三角权衡

评估工具若只能在特定平台上运行，适用范围就极窄，因此四种策略本质是在"工具能力差异"上做路由：模型列表全是工具原生模型走策略 A；全是第三方走策略 B，依赖一个只用 Python 标准库的脚本调用千帆 API（支持多模型并行调用与自动重试，免除依赖管理负担）；混合列表走 A+B；运行中出问题自动降级到策略 C。用户视角被压缩为只提供主模型（仲裁者）与交叉评审模型列表，路由细节完全内化。这里隐含一组诚实的取舍：多模型换结论可信度，代价是 Token 消耗与运行时间显著增加，作者因此把单/多模型的选择权留给使用者；对不支持多模型调用的环境则设计了单模型多视角兜底——同一模型扮演严格派/务实派/温和派三个评审角色，通过角色分化强制引入多样性，其分歧本身就有分析价值（严格派 D4 给 5 分、务实派给 8 分，恰好暴露该维度的模糊性）。降级路径的存在说明作者把"评估失败"也当作一等公民处理，这与被评对象 D4 要求的异常处理形成了自我指涉的一致性。

### 尺子的边界：量的是文档工程，不是运行时真相

作者对框架局限的自觉是全文最值得注意的部分：它度量的是 Skill 的**文档工程质量**，而非运行时的全部真相。8 维度加权再精确，也只是在描述"设计得像不像一个好 Skill"，无法回答"跑起来到底稳不稳"——后者需要执行数据。作者给出的演进方向恰好构成互补谱系：自动化静态检查工具补覆盖广度，基于实际执行数据的动态评分补运行时证据，社区驱动的评级体系补生态校准。这与本 wiki 中 [Skill Engineering Principles](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/skill-engineering-principles.md) 与 [Thin Harness Fat Skills](https://github.com/QianJinGuo/wiki-public/blob/main/entities/thin-harness-fat-skills.md) 反复出现的工程主线一致：文档设计是 Skill 质量的第一道闸门，但最终裁决权在执行侧。对使用者的实操含义是：评估分数适合作为改进路线图与选型的第一轮过滤，而不应替代真实工作流中的验收测试；"知道它能量什么、不能量什么"本身就是用好这把尺子的前提。

## 实践启示
1. **从 D1 description 开始优先改进**。扩展 description 包含触发关键词、功能概述和明确的不触发场景——这是投入产出比最高的改进动作，能直接提升 Skill 被正确触发的概率
2. **设计端到端工作流并预设异常处理方案**。D4 要求流程端到端、步骤衔接顺畅，且必须覆盖 API 超时、文件下载失败等异常场景。可以在 Skill 中内置重试逻辑和降级策略
3. **单模型多视角评估可作为多模型验证的降级方案**。让同一模型扮演严格派/务实派/温和派三个评审角色，强制引入多样性视角。角色分化后的分歧（如 D4 一个给 5 分一个给 8 分）本身就有分析价值
4. **采用场景路由表设计提升输入输出清晰度**。subordinate-weekly-report 的场景路由表设计可借鉴——每个 action 配置完整的输入输出示例，让 Agent 能快速匹配用户意图，降低理解成本
5. **Skill 完成后用多模型横向对比选型**。对同类 Skill 分别独立评估，对比 D1-D8 各维度得分和共识度，识别各自优势领域（workos-weekly 领域知识密度更高，subordinate-weekly-report 元数据质量更优），选择时各取所长
→ [原文存档](https://mp.weixin.qq.com/s/kPW5lgHmhn4vUihRcNo7uQ)

## 相关实体
- [Skill.md 简历生成器 Resume Forge](https://github.com/QianJinGuo/wiki-public/blob/main/entities/我用-skillmd-做了一个简历生成器.md)
- [从 0 到 1 教你写 Agent Skill，让 AI 懂你的"潜规则"](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-skill-writing-guide.md)
- Hermes Agent
- [Qoder Skills 完全指南](https://github.com/QianJinGuo/wiki-public/blob/main/entities/qoder-skills-complete-guide.md)
- [Hermes Agent Skill](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/hermes-agent-skill.md)
- [9个Agent技能模块化SageMaker微调生命周期](https://github.com/QianJinGuo/wiki-public/blob/main/entities/aws-sagemaker-ai-agent-guided-workflows-finetuning.md)
- [Perplexity 内部 Skill 设计指南：四维体系与维护方法论](https://github.com/QianJinGuo/wiki-public/blob/main/entities/perplexity-internal-skill-design-guide.md)
- [SkillClaw](https://github.com/QianJinGuo/wiki-public/blob/main/entities/skillclaw.md)
- [Skill 系统：Agent 如何把经验沉淀成可复用能力](https://github.com/QianJinGuo/wiki-public/blob/main/entities/hermes-skill-system-winty.md)
- [重新定义Skill开发：保姆级教程&一站式开发助手发布](https://github.com/QianJinGuo/wiki-public/blob/main/entities/skill-development-guide-aliyun-2026.md)
- [SkillX — 层次化技能知识库](https://github.com/QianJinGuo/wiki-public/blob/main/entities/skillx-hierarchical-skill-library.md)
- [Anthropic 14 个 Agent Skills 设计模式](https://github.com/QianJinGuo/wiki-public/blob/main/entities/anthropic-agent-skills-design-patterns-14.md)
- [Trace2Skill: 轨迹经验蒸馏为可迁移 Agent Skills](https://github.com/QianJinGuo/wiki-public/blob/main/entities/trace2skill-trajectory-distillation-agent-skills.md)
- [Qoder Skills 完全指南：从零开始，让 AI 按你的标准执行](https://github.com/QianJinGuo/wiki-public/blob/main/entities/qoder-skills-完全指南从零开始让-ai-按你的标准执行-v2.md)
- [Thin Harness Fat Skills](https://github.com/QianJinGuo/wiki-public/blob/main/entities/thin-harness-fat-skills.md)
- 从Vibe Coding到Agentic Engineering：重构后台开发全流程 — 腾讯技术工程

---
