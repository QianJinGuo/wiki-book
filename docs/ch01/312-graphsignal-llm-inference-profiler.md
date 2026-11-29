# Graphsignal: LLM Inference Profiler

> 📊 Level ⭐⭐⭐ | 7.0KB

## 摘要

Graphsignal 是一个生产级推理性能分析平台，专注于 LLM 推理栈的可观测性。与通用 APM 工具（如 Datadog、New Relic）不同，Graphsignal 针对 AI 推理场景做了深度定制，覆盖从 GPU 利用率到 token 吞吐量的全链路指标。它支持主流推理框架（vLLM、TGI、TensorRT-LLM 等），通过连续高分辨率 profiling 暴露推理工作负载中的性能瓶颈。

## 核心要点

### 功能矩阵

| 能力维度 | 具体功能 | 价值 |
|---------|---------|------|
| **推理 tracing** | LLM 生成的逐步计时、token 吞吐量、延迟分解 | 定位 TTFT vs TPS 瓶颈 |
| **系统级指标** | CPU/GPU/加速器利用率、显存占用 | 发现硬件资源浪费 |
| **错误监控** | 设备级故障、推理引擎异常 | 快速定位 OOM、CUDA 错误 |
| **Agent 遥测** | AI agent 的推理瓶颈识别 | 优化多轮对话延迟 |
| **成本追踪** | 按模型/请求/用户维度追踪 API 成本 | 控制 LLM 运营开支 |

### 安装与集成

Graphsignal 支持两种安装模式：

1. **独立工具安装**：通过 `uv tool install` 安装，支持 CUDA 12.x/13.x 变体
2. **工作环境内安装**：直接 `pip install graphsignal` 到应用环境中，通过 Python API `graphsignal.watch()` 集成

集成方式轻量，对现有推理服务的侵入性低——这是生产环境 profiling 工具的关键要求。

## 深度分析

### Token 级延迟为何不同于经典 APM 模型

经典 APM 把一个请求的延迟当作单个分布来度量：wall time + 状态码 + 采样 trace。LLM 流式推理打破了这个模型——用户体验被拆成两个正交指标：

- **TTFT（time to first token）**：由 prefill 主导，compute-bound，延迟取决于输入长度与 batch 排队情况，决定"响应是否跟手"的体感。
- **Inter-token latency（ITL/TPOT）**：decode 阶段逐 token 产生，memory-bound，瓶颈在权重与 KV cache 带宽，决定"打字机流畅度"的体感。

两者的百分位数必须分开统计：P99 TTFT 与 P99 ITL 退化原因完全不同（前者多为调度/排队，后者多为显存压力或 batch 过大），合并成一个"平均延迟"指标会同时掩盖两类回归；而流式请求的总延迟还乘上输出长度，按请求聚合的数字不可比，按 token 计的吞吐与分位数才是可比口径。

### Profiling 在 serving 栈中暴露什么

从上到下，推理性能问题分布在四个层面，profiling 的价值在于把四者放进同一条时间线：

- **Batching 调度**：continuous batching 下，单个请求的 ITL 尖刺往往不是自身问题，而是新请求合入 batch、或长请求被抢占/换出的瞬间。只有 per-step 时间线能区分"我的 token 变慢"与"整个 batch 这一步都变慢"。
- **KV cache 行为**：显存水位、prefix cache 命中率、cache 不足导致的 retraction 事件直接决定高并发下的 P99——在 metric 曲线上只是脉冲，在时间线上能定位到具体请求。
- **GPU kernel 执行**：attention/GEMM/反量化 kernel 的耗时占比判断瓶颈在算子还是调度；换 kernel 或量化方案的效果只有在此粒度下才可量化。
- **框架开销**：tokenizer/detokenizer、Python 调度循环、CPU-GPU 同步间隙。"GPU 利用率不高但吞吐也上不去"的典型症状，就是步进时间里 kernel 之间的空隙，只有 profiling 时间线能直接看到。

### 可观测性、Profiling 与 Tracing 的三层分工

LLM 应用的诊断工具链实际分为三层，各有不可替代的问题域：

- **应用层 tracing**（LangSmith/LangFuse）：回答"哪个 prompt、哪次调用、花了多少钱"，能看到 agent 每步的工具调用与模型往返。
- **推理引擎 profiling**（Graphsignal 的定位）：回答"这一次生成在引擎内部慢在哪"，粒度是 step/kernel，把 token 吞吐与 GPU 操作直接关联，并覆盖引擎异常与设备级错误。
- **系统级 metrics**（DCGM/云监控）：回答"硬件是否健康"，无法归因到具体请求或算子。

三层不可互相替代：应用层 trace 看不到 batch 内邻居的影响，系统 metrics 看不到 per-step 退化，profiling 看不到业务语义。生产栈的正确做法是三者以 request id 贯通——Graphsignal 的 agent 遥测扩展，本质上就是把一次 agent run 与其触发的多次引擎 profile 关联起来。

### 落地建议

- **先建基线再动引擎**：升级 vLLM/切换量化方案/调整 `max-num-seqs` 前，用灰度流量捕获 P50/P95/P99 TTFT 与 ITL 双分布基线，升级后按同口径对比。调度层面权衡另见 Model Serving Routing。
- **盯两类高频退化**：并发爬升时 ITL 尾部拉长（通常是 KV cache 压力或 batch 过大）；部署变更后 TTFT 整体抬升（通常是 prefill 优先级或 prefix cache 失效）。
- **低侵入集成**：`graphsignal.watch()` 一行接入即可获得连续 profiling；自建引擎先确认生成 tracing 适配是否存在，避免只有系统指标没有 token 级分解。
- **agent 工作流单独评估**：多轮 agent 延迟由"模型往返 × 轮数 + 工具执行"构成，应按轮次拆分 profiling 数据定位慢调用。可结合 [Harness Engineering](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/harness-engineering-framework.md) 把 profiling 发现转化为回归门禁。

## 实践启示

### 适用场景

- **推理服务上线前的性能基线建立**：在灰度发布前建立 P50/P95/P99 延迟基线
- **GPU 资源 right-sizing**：通过实际利用率数据决定是否缩容/升级
- **多模型服务的公平调度**：在共享 GPU 集群上监控各模型的资源竞争
- **Agent 应用的延迟优化**：识别 agent 多轮推理中的瓶颈步骤

### 局限性

- 社区版功能有限，生产级功能可能需要商业许可
- 对自定义推理引擎的支持需要额外集成工作
- 与 [Harness Engineering](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/harness-engineering-framework.md) 的集成模式尚未标准化

## 相关实体

- LangFuse — 应用侧 LLM 可观测性
- [Graphsignal](https://github.com/QianJinGuo/wiki-public/blob/main/entities/graphsignal-inference-profiler.md) — 本文实体
- MLOps — 机器学习运维方法论
- Model Serving Routing — 推理服务的路由与调度

→ [原文存档](https://github.com/graphsignal/graphsignal-profiler)

---
