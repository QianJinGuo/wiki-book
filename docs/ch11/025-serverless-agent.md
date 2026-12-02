# 异步调用模式：Serverless 流水线中调用 Agent（避免空闲计算成本）

> 📊 Level ⭐⭐⭐ | 13.6KB

> **Background**：本文基于 AWS ML Blog 对 Amazon Bedrock AgentCore 异步调用模式的系统分析建立。核心问题是通用且可迁移的——Agent 在回答前会"思考"一段时间，而阻塞式调用会让调用方在等待期间持续付费。文章给出三种异步模式（task-token 回调 / 直接服务集成 / durable function）及其与阻塞反模式的成本对比。

## 核心问题：Agent 的"思考时间"让阻塞调用浪费计算

Agent 与普通流水线步骤不同：它在回答前会思考一段时间（取决于 prompt、模型、文档），延迟很少是即时的。最常见的实现是一个计算服务（如 Lambda）调用 Agent 并等待响应——但函数在等待时什么都没做，却仍在运行并被按秒计费。

关键洞察在于成本落在调用方而非 Agent 侧：Agent 运行时（AgentCore runtime）按消耗计费，Agent 空闲时（等待 LLM 生成、等待 tool/MCP 调用返回）只收内存费不收 CPU 费；而发出同步调用的 Lambda/容器/EC2 实例则全程阻塞，持有并支付完整计算配额直到 Agent 响应。因此浪费不在 Agent 侧，而在"开着连接空等的调用方"。

一个 Agent 可以通过 return-of-control action 选择如何返回：收到 Step Functions task token 就唤醒该执行；收到 durable-function callback ID 就唤醒 durable function；两者都没有就同步内联返回。这意味着**换编排模式无需改 Agent**。

## 三种异步模式 vs 阻塞反模式

| | 阻塞（反模式） | Pattern 1: Task-token | Pattern 2: 直接集成 | Pattern 3: Durable function |
|---|---|---|---|---|
| 编排器 | Step Functions | Step Functions | Step Functions | Lambda（代码） |
| 路径中 Lambda | 有，全程存活计费 | 有，但提前返回 | 无 | durable function（挂起） |
| 等待期空闲 Lambda 计算 | 付全部等待 | 无 | 无 | 无 |
| 调用点自定义代码 | 有 | 有 | 有限（状态转换） | 有 |
| 调用方与 Agent 解耦 | 否 | 是 | 否 | 是 |
| 相对复杂度 | 最低 | 较高（token 与回调 IAM） | 最低 | 中等（checkpoint/replay） |

### Pattern 1: Task-token 回调（带 dispatcher 函数）
Step Functions 用 `waitForTaskToken` 集成调用 Lambda，传入 task token 后暂停执行。函数用 token 启动 Agent 后几秒内返回；执行保持暂停（不计费），直到 Agent 调 `SendTaskSuccess` 用该 token 唤醒。需设 `TimeoutSeconds` + `HeartbeatSeconds` 作为安全网，静默 Agent 会以 `States.Timeout` 干净失败而非永久暂停。

### Pattern 2: 直接服务集成
不需要调用点自定义代码时，可完全移除 Lambda。Step Functions 通过 AWS SDK 服务集成直接调 AgentCore，Agent 响应直接流入下一状态，Validate 分支变成单个 Task state。无 Lambda 在路径中，也就没有空闲 Lambda 计算可付；Standard workflow 按状态转换计费而非按等待时长。

### Pattern 3: Lambda durable function
想用代码而非状态机表达编排时，durable function 提供相同成本行为：流水线阶段变成 `context.step`，并行变成 `context.parallel`，等待 Agent 变成 `context.waitForCallback`。等待期间函数挂起不计费，Agent 用 `SendDurableExecutionCallbackSuccess` 唤醒。单函数持有整条流水线，但只按挂起之间的短执行突发计费。

## 成本测量：state 活跃 vs 函数计费

文章强调重点不是具体数字，而是两个值的**关系**：task-token 模式下 Validate state 活跃时长 vs dispatcher 函数实际计费时长。单次运行示例：state 活跃 19.6s，但函数只计费 4.8s——中间 ~14.8s 是等待时间，期间没有 Lambda 函数在运行。总流水线时长不是有用的对比指标（被 Agent 自身推理时间主导，每次运行都不同），有意义的差异是"等待期间你为多少计算付费"。

## 最佳实践

- **防范永不回答的 Agent**：给每个 `waitForTaskToken` state 设 `TimeoutSeconds`，避免执行无限挂起；Agent 发心跳时也设 `HeartbeatSeconds` 加速死 Agent 检测，错误路由到失败或人工审查路径。
- **重试用稳定 session ID**：把 `sessionId` 设为从执行上下文派生的值（如 Step Functions 执行名），让重试恢复同一 Agent 会话而非从头开始。
- **开启 X-Ray**：精确显示 Agent 思考用了多久 vs 调用方等待了多久，确认模式确实在间隙释放了计算。
- **dispatcher 函数按速度配，不按 Agent 负载配**：只序列化请求并调用端点，256MB 内存 + 30s 超时通常足够，重活都在 Agent 侧。

## 选择模式

- **阻塞反模式**：适合原型、短 Agent（调用方成本 = 完整 Agent 处理时间）。
- **Pattern 1 task-token**：需要自定义 pre/post 处理逻辑时（调用方成本 = 仅几秒 dispatch）。
- **Pattern 2 直接集成**：纯编排、无自定义代码（调用方成本 = 零，无 Lambda）。
- **Pattern 3 durable function**：希望在一个函数里表达复杂异步工作流时。

核心结论：把 Agent 放进流水线是简单部分，**经济地调用它才是原型与生产设计的区别**。一个阻塞在 Agent 上的 Lambda 实现简单但悄悄昂贵——大部分计费时间都在空等。

## 深度分析

### 等待的持有者决定成本：三种异步模式共享同一经济内核

等待本身无法消除——Agent 思考多久，流水线就得等多久。三种模式真正做的是同一件事：**把等待从计费的 Lambda 计算里挪到一个不按等待时长计费的持有者身上**。阻塞反模式中持有者是存活的 Lambda，其计费时长约等于 Agent 的全部处理时间；Pattern 1/3 把持有权交给暂停的 Step Functions 执行或挂起的 durable function，只为几秒钟的 dispatch 突发计费，Agent 之后工作多久都不再产生调用方计算成本；Pattern 2 更彻底，Step Functions 以按状态转换计费（而非按等待时长计费）的 Standard workflow 持有等待，路径中根本没有 Lambda，也就没有空闲计算可言。这与 SQS+Lambda 的异步推理是同族思路：让队列/状态机替代长连接，成为等待的持有者。[Bedrock Serverless Async Inference](https://github.com/QianJinGuo/wiki-public/blob/main/entities/aws-bedrock-serverless-async-inference-sqs-lambda.md)

### 入口信号协议：一个 Agent 服务四种调用模式

三种模式能共享同一个 Agent，靠的不是巧合，而是一层显式的入口信号协议。Agent 检查每次调用并选择响应方式：带 task token 就唤醒该 Step Functions 执行，带 callback ID 就唤醒 durable function，两者皆无则同步内联返回；entrypoint 代码同样以 `taskToken`/`callbackId` 的有无来分支出异步路径（后台启动任务后立即返回 accepted）与同步路径。这把"怎么被调用"从部署时绑定变成运行时探测——迁移编排模式不需要改 Agent、不需要重新部署，原型可以先用阻塞模式起步，再演进到 task-token 或直接集成。return-of-control action 则在推理完成后负责把结果连同 token 回投给正确的编排器。这层契约正是 [AgentCore Runtime](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agentcore-harness.md) 平台化能力的价值所在。

### 异步化的隐性代价：可靠性职责从"等待"转移到"护栏"

调用方不再空等，也就不再第一时间看到失败——原来由那个"一直活着的等待者"隐式承担的可靠性，必须显式重建为护栏。Agent 静默时，暂停的执行靠 `TimeoutSeconds`/`HeartbeatSeconds` 以 `States.Timeout` 干净失败并路由到失败或人工审查路径，而非无限挂起；重试语义则靠把 `sessionId` 派生自执行上下文（如 Step Functions 执行名）来保住——重试恢复同一 Agent 会话而非从头推理。换句话说，异步模式没有消灭复杂度，而是把它从"长时间持有计算"换成了"配置超时、心跳、IAM 回调与幂等 session"——这正是模式对比表里 Pattern 1 集成成本标注为中高的来源。

### 验收与选型：billed duration 比值与业务逻辑所在层

测量方法本身就是这套设计的一部分：事件历史里 `TaskSubmitted`（函数返回并关机）与 `TaskSucceeded`（Agent 唤醒执行）的时间差，就是被释放掉的等待期；文章实测单次运行为 state 活跃 19.6s、dispatcher 计费 4.8s，中间 ~14.8s 没有任何 Lambda 在运行。文章同时明确警告：总流水线时长不是有用的比较指标——它被 Agent 自身推理时间主导、逐次运行都不同，dispatcher 计费时长在 Agent runtime 增长时保持平坦才是真正的信号，且这些数字只是关系示意而非基准，须在自己的工作负载上复测。选型判据同样不是"谁更省"（三个都省），而是业务逻辑住在哪一层：Pattern 2 把逻辑压进 Amazon States Language 的 intrinsic functions，Pattern 1/3 保留 Lambda 自定义代码，Pattern 3 则用单个函数里的顺序代码表达复杂异步工作流。

## 实践启示

1. **改造前先算一笔"空等账"**：用 X-Ray 或 CloudWatch REPORT 读出阻塞 Lambda 的 billed duration，对照 Agent 实际处理时长——差值就是切换异步模式能省下的部分，也是证明改造值得做的最直接证据。
2. **把 `sessionId` 派生自执行上下文**（如 Step Functions 执行名）而非随机生成：重试时恢复同一 Agent 会话，避免重复付费重新推理。
3. **每个 `waitForTaskToken` state 必须配 `TimeoutSeconds`**（Agent 发心跳则加 `HeartbeatSeconds`）：静默 Agent 应以 `States.Timeout` 干净失败并路由到失败/人工审查路径，而非永久挂起。
4. **dispatcher 按速度配，不按 Agent 负载配**：它只序列化并发起调用，256MB + 30s 超时通常足够——过度配置是把阻塞模式的容量思维带进了异步模式。
5. **优先考虑 Pattern 2 直接集成**：只要不需要调用点自定义代码，删掉 dispatcher 让 Step Functions 直接调 AgentCore，维护面最小、调用方成本恰好为零；确有 pre/post 逻辑才引入 Lambda。
6. **总时长不是验收指标**：用"state 活跃时长 vs 函数计费时长"的比值验收；文章的 19.6s/4.8s 只是单次运行的关系示例，须在自己的工作负载上复测。

## 相关实体

- [AgentCore Managed Harness](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agentcore-harness.md) — AgentCore 平台（Harness Engineering）本身
- AgentCore Web Search — AgentCore 的 Web 搜索 grounding 能力
- [Serverless A2A Gateway](https://github.com/QianJinGuo/wiki-public/blob/main/entities/building-serverless-a2a-gateway-agent-discovery-routing-access-control.md) — Agent 间通信网关
- [Bedrock Serverless Async Inference](https://github.com/QianJinGuo/wiki-public/blob/main/entities/aws-bedrock-serverless-async-inference-sqs-lambda.md) — 同族的异步推理模式（SQS+Lambda）

→ [原文存档](https://aws.amazon.com/blogs/machine-learning/asynchronous-patterns-for-calling-amazon-bedrock-agentcore-agents-in-serverless-pipelines)

---
