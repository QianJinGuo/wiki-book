# AWS Bedrock Agentcore Quality Optimization Flywheel

> 📊 Level ⭐⭐⭐ | 11.9KB

## Introducing agent quality optimization in AgentCore, now in preview
_Generate recommendations from production traces, validate them with batch evaluation and A/B testing, and ship with confidence._
AI agents that perform well at launch don’t stay that way. As models evolve, user behavior shifts, and prompts get reused in new contexts they were never designed for. Agent quality quietly degrades. In most teams, the improvement process still looks the same: without automatic feedback loops, when a user complains, a developer reads through traces, forms a hypothesis, rewrites the prompt, tests a handful of cases, and ships the fix. Then the cycle repeats, often introducing a new issue for a different user. Up until today, Amazon Bedrock AgentCore provided the pieces for you to debug it manually or build custom implementations: check the evaluation scores to detect quality drop, deep dive into the traces to determine the root cause and update the agent with an improved configuration. The developer is the performance engine relying on intuition rather than on systematic data-backed evidence. Dedicated science teams and large centralized benchmarks help, but they are neither a practical nor timely solution for most product teams. Even when you have that machinery, it tends to move on weekly or monthly cycles, while agents drift in production every day.
AgentCore is the platform to build, connect, and optimize agents at scale, with security enforced at the infrastructure layer. Thousands of developers already use AgentCore to build agents that reason, plan, and act across complex workflows. Today we are announcing new capabilities in AgentCore that complete the observe, evaluate, improve loop for agent performance and quality: recommendations and two ways to validate them.
Recommendations analyze production traces and evaluation outputs to optimize your system prompt or tool descriptions for the evaluator you specify. Batch evaluation helps test the recommendation against a pre-defined test dataset and reports aggregate scores, catching regressions on cases you know matter. When hand-authored scenarios aren't enough, you can also simulate a dataset using an LLM-backed actor to play the role of an end user. A/B testing runs a controlled comparison between versions of an agent through AgentCore Gateway, splitting live production traffic at the percentage you configure and reporting results with confidence intervals and statistical significance. Recommendations propose changes, batch evaluation and A/B testing validate them, and together they replace the manual cycle of reading traces, guessing at fixes, and deploying blind.

## 深度分析

### Why the manual loop cannot scale: quality decay is environmental

The opening diagnosis goes beyond slow manual work: quality decays because the environment moves — models evolve underneath the agent, users shift behavior, prompts get reused in contexts they were never designed for — so degradation is quiet, not loud. The manual cycle (read traces, hypothesize, rewrite, spot-test, ship) is non-convergent — each fix can regress another cohort. Even science teams and centralized benchmarks are cadence-mismatched: weekly or monthly cycles versus daily drift. Optimization must match drift's tempo, and only automation affords it. The pieces existed (eval scores, trace dives, config updates); the developer ceased to be the connective "performance engine".

### The loop as a three-stage control system

Stage one — generation: the Recommendations API reads a trace Log group; the operator picks a reward signal (built-in or custom evaluator) and a target (system prompt or tool descriptions); the service reflects and proposes changes, sharpening descriptions without touching implementations. Stage two — offline validation: the change ships as a configuration bundle, an immutable versioned snapshot (model ID, prompt, tool descriptions) keyed by runtime ARN; the agent reads it via the SDK, so swaps are config changes, not code changes. Batch evaluation runs the bundle against a curated dataset, comparing aggregate scores to baseline; teams wire it into CI/CD so nothing ships without passing known-good cases. The trace substrate is OpenTelemetry-compatible capture of every model call, tool invocation, and reasoning step — the telemetry-first layering of [LLM observability models](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/llm-observability-4-layer-model.md); no traces, no raw material. Stage three — online validation: AgentCore Gateway splits live traffic between control and treatment (bundles on one runtime for config-only changes; separate targets for code changes), scoring each session with confidence intervals and p-values; promotion is explicit; rollback is cheap — pausing the test reverts the agent.

### Evidence, compounding, and boundary conditions

The performance claims are testimonial, not benchmarked: NTT DATA — weeks of manual prompt tuning became rapid repeatable cycles; NRI — each winning configuration becomes the next cycle's baseline, so improvement "compounds". Compounding is the thesis: each validated promotion enriches the trace corpus and baseline that feeds the next recommendation. Boundary conditions: preview scope is system prompts and tool descriptions only, on AgentCore Runtime with Observability and Evaluations, in Evaluations-available regions. The preview is developer-triggered (when to generate, which evaluator, whether to promote) — a powered crank, not yet a self-spinning wheel. Core risk: recommendations optimize exactly the named evaluator, so a mis-specified signal gets efficiently optimized against (Goodhart); the roadmap answers with multi-evaluator weighting. The Market Trends Agent makes failure modes concrete: advice ignoring a broker's stated strategy, wrong tool selection across sectors — defects manual review catches only at high human cost.

### Trajectory: from powered crank to autonomous flywheel

The roadmap adds four autonomy increments: multi-evaluator recommendations with surfaced trade-offs; the optimization surface extending to skills, proposed or refined from production usage; trace clustering of failures into patterns addressed before they multiply; alarms launching recommendation-plus-validation when an evaluator drops below threshold, into a review queue. The division of labor is constant — the system does detection, proposal, statistical validation; the human retains ship authority. The offline gate productionizes [evaluation harness design](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/evaluation-harness-design.md) — curated cases, aggregate scoring, pass/fail before release — in a change-agnostic envelope: the model-upgrade example was chosen because the pattern is identical for prompt refactors, tool-set updates, and framework upgrades.

## 实践启示

**建立系统化的评估体系**：在引入 AgentCore 之前，团队应首先明确自己的 reward signal——即衡量 agent 质量的核心指标。AgentCore 支持内置 evaluator（目标成功率、工具选择准确性、有用性、安全性）和自定义 LLM-as-judge 评分体系。建议从一开始就定义好评估维度并建立 ground-truth 对比基准，这将直接影响后续 Recommendations 的优化方向。没有清晰的评估标准，数据驱动的优化无从谈起。

**从小处着手，逐步扩大闭环**：初次使用 AgentCore 时，建议选择特定的、高价值的场景作为切入点。例如选择"模型升级"场景作为第一个完整的优化循环——因为这类变更相对清晰且影响可量化。通过 Market Trends Agent 示例验证完整流程：生成推荐发现 agent 在个性化建议或跨部门工具选择上的不足，将变更打包为配置 bundle，通过 Batch Evaluation 验证修复效果，最终通过 A/B Testing 在真实 broker 会话中确认统计显著的改进后再推广到全量生产流量。

**将质量验证嵌入 CI/CD 流程**：Batch Evaluation 的关键价值在于回归测试——确保每次配置变更不会破坏已有的已知良好用例。建议将 Batch Evaluation 集成到 CI/CD 流水线中，任何配置 bundle 在到达生产环境前都必须通过预设测试集的质量门槛。这种"门禁"机制可以有效防止负向优化累积，让团队在保持迭代速度的同时不牺牲质量稳定性。

**设计有效的 A/B 测试策略**：在线上进行 A/B 测试时，需要合理配置流量分割比例以在统计显著性和业务风险之间取得平衡。NTT DATA 和 Nomura Research Institute 的实践表明，通过从生产 trace 数据中导出改进建议，再用 A/B 测试验证其实际影响，可以在保证准确性和有效性的前提下实现规模化的高效改进。建议在测试初期采用较小流量比例（如 5-10%），待积累足够数据后再做出统计显著的判断。

## 相关实体
- [Sap Intelligent Procurement Assistant Solution](https://github.com/QianJinGuo/wiki-public/blob/main/entities/sap-intelligent-procurement-assistant-solution.md)
- [Using Amazon Bedrock Agentcore Openclaw Multi 5](https://github.com/QianJinGuo/wiki-public/blob/main/entities/using-amazon-bedrock-agentcore-openclaw-multi-5.md)
- [Introducing Os Level Actions In Amazon Bedrock Agentcore Browser](https://github.com/QianJinGuo/wiki-public/blob/main/entities/introducing-os-level-actions-in-amazon-bedrock-agentcore-browser.md)
- [Harness Engineering Framework](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/harness-engineering-framework.md)
- [Agent Harness 12 Components 7 Decisions](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-harness-12-components-7-decisions.md)
- [MOC](https://github.com/QianJinGuo/wiki-public/blob/main/moc/prompt-engineering-guide.md)

→ [原文存档](https://aws.amazon.com/blogs/machine-learning/introducing-agent-quality-optimization-in-agentcore-now-in-preview/)

---
