# Gemma 4 QAT Models: Quantization-Aware Training for Mobile and Edge

> 📊 Level ⭐⭐⭐ | 13.3KB

## 概述

Google 2026-06-05 发布 Gemma 4 QAT（Quantization-Aware Training）检查点，专门为移动端、笔记本和消费级 GPU 上的本地推理设计。两个核心交付：

- **Q4_0 标准 QAT 格式** — 全模型通用
- **移动端特殊 QAT schema** — 为 E2B / E4B edge 模型重新设计的压缩格式

核心数据：Gemma 4 E2B 文本-only 模型（无 Per-Layer Embeddings）压缩后 **<1GB 内存占用**。

## 关键技术：移动端特殊 QAT Schema

Google 为 E2B / E4B edge 模型重新思考量化方案，针对**移动处理器架构**优化：

- **Static activations（静态激活）**：训练时预计算 scale settings，推理时不需要动态 scale 计算 → 减少 mobile chip 工作负载
- **Channel-wise quantization（通道级量化）**：压缩数据按 mobile accelerator 内存布局排列 → 原生执行无需慢速 workaround
- **Targeted 2-bit quantization（针对性 2-bit 量化）**：token 生成层 2-bit 重度压缩；核心推理层保持高精度 → 节省存储但不影响"智能"
- **Embedding 和 KV cache 优化**：聚焦压缩词汇表 + 短期记忆（KV cache）→ 大幅降低 active memory footprint

**架构性洞察**：不同于统一压缩整个模型，Google 把"token 生成层"和"推理层"分开了——token 生成是机械性工作（predict next token），可以 2-bit 压扁；推理层是思考性工作，必须保持精度。

## Q4_0 标准 vs 移动端 Schema 性能对比

| 维度 | Q4_0 标准 QAT | 移动端特殊 schema |
|------|---------------|-------------------|
| 适用模型 | 全 Gemma 4 系列 | E2B / E4B edge 模型 |
| 精度 | 4-bit 统一 | 2-bit 局部 + 高精度推理层 |
| 内存 | 显著降低 | E2B text-only <1GB |
| 性能保留 | 比 PTQ 更高 quality | 保留 reasoning quality |
| 目标硬件 | 消费级 GPU / 笔记本 | 手机 / 边缘设备 |

## 工具链支持（部署生态）

发布即支持**完整 on-device 部署链路**：

- **权重格式**：GGUF（llama.cpp）+ vLLM compressed tensors + HuggingFace Hub
- **桌面端**：llama.cpp, Ollama, LM Studio
- **设备端**：LiteRT-LM（Google 轻量 runtime）+ Transformers.js（浏览器）
- **服务端**：SGLang, vLLM
- **Apple Silicon**：MLX
- **微调**：Hugging Face Transformers, Unsloth

**关键生态含义**：QAT checkpoints 与 **MTP（Multi-Token Prediction）** checkpoint 组合可以同时获得 MTP 加速 + 量化压缩——这是 Google 在压缩 + 推理加速"双优化路径"上的协同。

## 与 Gemma 4 完整生态的关系

QAT 是 Gemma 4 发布两个月后（2026-04 → 2026-06）的第三个增量：
1. Multi-Token Prediction（MTP）— 加速推理
2. Gemma 4 12B — 填补 E4B 和 26B MOE 之间的 gap
3. **QAT checkpoints（本篇）— 让大模型在端侧跑得动**

## 实践启示

- **2-bit 量化** 在 token 生成层可接受（机械性工作），但推理层必须保持高精度——这是一个"分层量化"的设计范例
- **Static activations** 是 mobile-optimized inference 的关键工程选择，避开了 dynamic scale 计算的功耗成本
- **MTP + QAT 组合** 是当前端侧 LLM 部署的"双优化"标准路径
- **Gemma 4 E2B < 1GB** 证明 edge deployment 已能跑出可用的 LLM，对 on-device agent / voice assistant 场景有直接工程意义

## 与现有 Gemma 实体差异化

现有 `entities/gemma-4-open-model-adoption-framework-interconnects.md`（来自 Interconnects）覆盖 Gemma 4 整体发布生态和开放模型战略，**QAT 是其中一个具体技术子主题**——本 entity 专注量化压缩技术细节。

`raw/articles/nvidia-gemma-4-edge-ai.md` 关注 NVIDIA edge deployment 视角，**本 entity 关注 Google 自己的 QAT 技术细节**，两者互补。

## 上线状态

- HuggingFace Q4_0 集合：https://huggingface.co/collections/google/gemma-4-qat-q4-0
- HuggingFace Mobile 集合：https://huggingface.co/collections/google/gemma-4-qat-mobile
- Google AI 文档：https://ai.google.dev/gemma/docs/core#qat
- 发布日期：2026-06-05

## 深度分析

### QAT 与 PTQ 的本质差异：从"事后压缩"到"训练内建"

PTQ（Post-Training Quantization）的流程是"先训完、再压缩"——拿训练完成的权重做一次数值映射，模型在整个生命周期里从未见过量化噪声，权重分布中的离群通道在低比特表示下最容易失真。QAT 则把量化模拟直接嵌入训练循环：前向传播时权重以低精度形式参与计算，梯度更新迫使网络参数学会"落"在量化网格上，而不是事后被硬塞进去。原文的表述相当克制：PTQ 本身已经能有效保持质量，Google 的 QAT 结果是在 PTQ 基线之上"进一步"取得更高的整体质量。

这个定位值得细读——QAT 不是 PTQ 的替代品（两者的目标都是低比特运行），而是质量保真度曲线的整体上移。它的实际价值在两个场景：一是压缩目标足够激进（移动端 schema 里出现了 2-bit 级别）时，PTQ 的 degradation 容易越过可用阈值，QAT 是唯一稳妥路径；二是当压缩质量本身就是产品承诺（Google 直接把"质量不打折"写进发布叙事）时，官方 QAT checkpoints 提供了可验证的质量下限。代价同样明确：QAT 需要重走一遍训练流程，属于厂商侧的前置投入，用户无法对自己微调过的权重"免费"获得同等保真度。这解释了 Google 为什么选择直接发布成品 checkpoints 而非仅仅开源量化工具——把重训练成本收归上游，换取下游"下载即用"的部署体验。

### 压缩-质量权衡的分层解法：哪里能压、哪里不能压

移动端 schema 最有价值的不是压缩率数字本身，而是它展示了一套压缩预算的分配逻辑——不同功能的层拿不同宽度的比特。token 生成层被压到 2-bit：预测下一个 token 在训练收敛后近似机械查表，对数值精度最不敏感；核心推理层保持高精度：多步推理会让单步误差沿链路累积，压这里等于直接削"智能"。Embedding 与 KV cache 被单列为压缩目标——词表和短期记忆是推理时 active memory 的常驻部分，压它们直接决定"能聊多久不爆内存"，对交互式助手场景是最敏感的指标。

这套"按功能分层定比特宽"的设计与统一 bit-width 的传统做法形成有意对照：Q4_0 标准 QAT 覆盖全系列模型，追求格式通用性；移动端 schema 只面向 E2B / E4B，追求极限压缩——两条产品线对应两类硬件预算，而不是一条通用格式硬吃所有设备。原文还提到一个容易被忽略的第三层压缩维度：audio 与 vision 编码器在纯文本用例中可以整体裁剪，按需部署 modality 之后，text-only 的 E2B（不含 Per-Layer Embeddings）内存占用低于 1GB。多模态权重在端侧是"按需携带"而非"默认全集"——这对功能取舍（要不要在端侧开语音/视觉）与内存预算的对应关系给出了直接的工程指导。

### 本地部署消费级硬件的可行性：<1GB 改变了部署场景的性质

<1GB 的意义不只是"手机跑得动"。一台 8GB 内存的笔记本上，1GB 量级的常驻占用意味着本地 LLM 可以与浏览器、IDE 并存，而不再需要"关掉一切专用跑模型"——本地推理从极客专用场景降格为可常驻的日常后台能力。原文对目标硬件的表述正是 everyday edge devices 和 consumer GPUs，即"人人手边的设备"而非专门为推理配置的机器。

工具链的发布日即覆盖率放大了这种可行性：GGUF 对应 llama.cpp、compressed tensors 对应 vLLM，桌面端有 Ollama 与 LM Studio，设备端与浏览器分别有 LiteRT-LM 和 Transformers.js，服务端有 SGLang / vLLM，Apple Silicon 走 MLX。压缩格式本身的标准化（Q4_0 成为主流工具的原生交换格式）意味着下游 runtime 无需各自实现量化转换——"会选格式"替代了"会做量化"，自行量化加精度验证这一整段工程环节被官方 checkpoints 消除。另一个容易被低估的细节是 MTP QAT checkpoints：它证明量化压缩与 Gemma 4 Multi Token Prediction Drafters 的投机解码加速是正交可叠加的两条优化轴，部署方不必在"省内存"和"快出 token"之间二选一。

### 对端侧 AI 生态的影响：压缩成为发布流水线的固定环节

把本 entity 已记录的发布时间线摆出来——Gemma 4 主发布（2026-04）→ MTP 推理加速 → 12B 填补产品线 gap → QAT checkpoints（2026-06）——可以看到头部厂商已把模型压缩当作产品化流水线中的固定工序，而非发布后的附带补充。这与端侧赛道的整体供给格局互相印证：[Bonsai Image 4B Quantization](https://github.com/QianJinGuo/wiki-public/blob/main/entities/bonsai-image-4b-quantization.md) 在图像生成侧探索 1-bit / ternary 的极端压缩，[Mnn Pocket 0.3B On Device Native Llm Taobao 2026 11 06](https://github.com/QianJinGuo/wiki-public/blob/main/entities/mnn-pocket-0.3b-on-device-native-llm-taobao-2026-11-06.md) 代表端侧原生小模型的路线。Gemma 4 QAT 的立场介于两者之间：不追求 ternary 级的激进压缩率，而是用 QAT 保质量、用分层 schema 保交互体验，把"质量感知"作为差异化卖点。

对开源生态的战略含义在于区分"能不能拿"与"能不能跑"：开放权重解决前者，QAT checkpoints 解决后者——后者才是 [Gemma 4 Open Model Adoption Framework Interconnects](https://github.com/QianJinGuo/wiki-public/blob/main/entities/gemma-4-open-model-adoption-framework-interconnects.md) 所讨论采纳障碍中更硬的一环。开放模型与闭源模型的竞争焦点因此从"能力差距"部分转移到"部署摩擦差距"。一个值得追踪的外溢效应：移动端 schema 的四项设计（static activations、channel-wise 布局、targeted 2-bit、KV cache 压缩）若被 llama.cpp 与 LiteRT 之外的更多 runtime 采纳，有可能成为端侧量化格式事实标准的候选——在 [Quantization Techniques](https://github.com/QianJinGuo/wiki-public/blob/main/entities/quantization-techniques.md) 所覆盖的通用量化技术谱系里，"为特定硬件布局定制格式"这条路线的分量会因此加重。

## 实践启示（续）

### 1. 边缘部署：优先选择 QAT 模型而非自行量化
如果 Google 已提供 QAT 版本，直接使用——自行量化需要大量调参和验证工作，ROI 通常不高。

### 2. 评估量化影响：在你的任务上跑基准测试
不要只看 Google 报告的通用基准——在你自己的任务上对比 FP16 和 QAT 版本的性能差异。

### 3. INT8 量化通常是安全的起点
如果 QAT 模型不可用，从 INT8 量化开始——这个级别的精度损失通常可接受，但 INT4 需要更谨慎的验证。

### 4. 关注推理加速而非仅模型体积
量化的收益不仅是模型体积减小，还有推理加速（低精度矩阵乘法更快）。评估时应同时衡量延迟改善。

### 5. 为量化模型设计回退机制
在关键场景中部署量化模型时，保留 FP16 版本作为回退——当量化模型的输出质量不可接受时，自动切换到高精度版本。

## 相关实体
- [Alphaevolve Deepmind Discovery Agent](https://github.com/QianJinGuo/wiki-public/blob/main/entities/alphaevolve-deepmind-discovery-agent.md)
- Gemma 4 Multi Token Prediction Drafters
- [Google Ai Vulnerability Exploitation Threat Intel](https://github.com/QianJinGuo/wiki-public/blob/main/entities/google-ai-vulnerability-exploitation-threat-intel.md)
- [Bonsai Image 4B 1 Bit Ternary](https://github.com/QianJinGuo/wiki-public/blob/main/entities/bonsai-image-4b-1-bit-ternary.md)
- [Stochastic Parrot Language Models And Meaning](https://github.com/QianJinGuo/wiki-public/blob/main/entities/stochastic-parrot-language-models-and-meaning.md)

- [新程alpha认知模型：4b参数端侧部署，群体智能以小搏大比肩gpt-5.4](https://github.com/QianJinGuo/wiki-public/blob/main/entities/nextie-alpha-cognitive-model-4b-on-device.md)
- notes on pretraining parallelisms and failed training runs.

## 原文链接

→ [原文存档](https://blog.google/innovation-and-ai/technology/developers-tools/quantization-aware-training-gemma-4/)

---

