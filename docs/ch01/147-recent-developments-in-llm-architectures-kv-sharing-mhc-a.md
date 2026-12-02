# Recent Developments in LLM Architectures: KV Sharing, mHC, and Compressed Attention

> 📊 Level ⭐⭐⭐ | 11.8KB

## 核心主题
2026年4-5月推出的主要开源权重模型（Gemma 4、Laguna XS.2、ZAYA1-8B、DeepSeek V4）共同指向一个核心趋势：**长上下文效率优化**。随着推理模型和 Agent 工作流需要保留更多 token，KV-cache 大小、内存带宽和注意力计算成本成为主要瓶颈，各大厂商纷纷引入架构层面的 trick 来降低这些成本。

## 主要模型架构分析
### Gemma 4：KV Sharing + PLE
Gemma 4 E2B/E4B 引入两项效率优化：
**Cross-Layer KV Sharing（跨层 KV 共享）**：后续层复用前面层的 key-value 状态，而非每层独立计算 K/V 投影。E2B 共35层，前15层独立计算 KV，后20层复用；E4B 共42层，前24层独立计算，后18层共享。该设计可将 128K 上下文下的 KV cache 内存减少约一半（E2B 节省 2.7GB，E4B 节省 6GB）。代价是模型容量略有降低，但对小模型影响较小。
**Per-Layer Embeddings（PLE，每层嵌入）**：Gemma 4 E2B 标称 2.3B 有效参数，实际含嵌入层共 5.1B；E4B 标称 4.5B，实际含嵌入层共 8B。PLE 在注意力/FFN 主路径之后增加一层专属的 token 向量，通过门控机制添加到残差路径中，以低成本增加表征容量，而不扩大整个 transformer 堆栈的参数量。

### Laguna XS.2：Layer-wise Attention Budgeting
Poolside 推出的 Laguna XS.2 共40层，其中30层为滑动窗口注意力（512 tokens window）、10层为全局注意力。核心创新在于**每层差异化 Query Head 数量**：滑动窗口层每 KV head 配 8 个 Q head，全局层每 KV head 配 6 个 Q head（KV head 固定为8个）。全局注意力成本更高（需看到完整上下文），因此分配更少的 Query Head 以节省计算。

### ZAYA1-8B：Compressed Convolutional Attention (CCA)
ZAYA1-8B 采用 CCA + 4:1 GQA 布局。与 MLA（压缩 K/V 表示但每 token 保留一条 latent entry）不同，CCA 直接在压缩后的 latent 空间执行注意力计算，同时在压缩后的 Q、K 上应用卷积混合（convolution mixing），为压缩后的向量注入局部上下文信息。优势在于不仅减少 KV cache，还减少 prefill 和训练阶段的注意力 FLOPs。实验表明 CCA 在相同压缩比下性能优于 MLA。

### DeepSeek V4：mHC + CSA/HCA
DeepSeek V4 引入两大架构变化：
**mHC（Manifold-Constrained Hyper-Connections）**：基于 Hyper-Connections（将单一残差流扩展为多条并行残差流 + 线性映射），mHC 对残差映射施加流行约束——投影到双随机矩阵空间（非负、行列和为1），使信息跨流重分布更加稳定。4路残差流（n=4）仅增加 6.7% 训练时间开销。mHC 改善了残差路径的信息流动效率，与注意力侧的 CSA/HCA 形成互补。
**CSA/HCA（Compressed Sparse Attention / Heavily Compressed Attention）**：与 MLA（压缩每 token 的 KV 表示但保留每 token 一条 entry）不同，CSA/HCA 在**序列维度**上压缩。CSA 以 m=4 的压缩率 + DSA 风格 top-k 选择；HCA 以 m'=128 的重度压缩，然后对高度压缩后的 entries 执行密集注意力。两者均保留最近128 tokens 的滑动窗口分支。DeepSeek V4-Flash 在 1M token 上下文下仅需 DeepSeek V3.2 的 10% FLOPs 和 7% KV cache。

## 深度分析

### KV 复用的两级递进：从 head 级共享到层间共享

GQA 在多个 query head 间共享 KV head（E2B 实为 MQA，单 KV head 的 GQA 特例），cross-layer attention 则推进到 layer 维度：后续层不自算 K/V，复用最近同类型（sliding-window 或 full-attention）非共享层的 KV 张量，但仍保留独立 query 投影。E2B 共 35 层仅前 15 层自算 KV，E4B 共 42 层仅前 24 层。 约一半层的 KV 被跨层共享，KV cache 近乎减半：E2B 在 128K 上下文下省 2.7GB，E4B 省约 6GB。 代价是模型容量的"近似"损失，但对小模型影响很小。 该思想并非 Gemma 4 首创（Brandon et al., NeurIPS 2024），Gemma 4 只是首个主流开源实现。

### 压缩的两个正交轴：表示宽度（MLA/CCA）与序列长度（CSA/HCA）

MLA 压缩每条 KV entry 的表示宽度，每 token 仍保留一条 latent entry，cache 变窄不变短；CSA/HCA 压缩的则是序列维度本身——把多 token 汇总为更少的压缩 entry，cache 变短。 CCA 与 MLA 同样引入压缩 latent，但 MLA 是压缩存储后投影回 head 空间再做注意力，CCA 则直接在压缩后的 latent 空间执行注意力再 up-project，因此不仅省 KV cache，还省 prefill 与训练阶段的注意力 FLOPs。 为弥补压缩的表达力损失，CCA 在压缩后的 Q、K 上做卷积混合注入局部上下文——只作用于 Q/K 而非 V，因为分数由 Q/K 决定，V 只是被加权平均的内容；论文实验显示相近压缩下 CCA 优于 MLA。

CSA/HCA 则是一对互补机制：CSA 以 m=4 轻压缩 + DSA 风格 top-k 稀疏选择保留更多细节；HCA 以 m'=128 重压缩换取全长覆盖，对压缩后 entries 做密集注意力；两者都保留最近 128 tokens 滑动窗口分支，DeepSeek V4 交替堆叠两者而非单用其一。 效果上，V4-Flash 在 1M token 上下文下仅需 V3.2 的 10% FLOPs 与 7% KV cache。 但论文没有 ablation，CSA/HCA 应视为激进的长上下文效率设计而非普遍优于 MLA——强基准属于含数据、Muon 优化、mHC 的完整 recipe。

### mHC：第三条优化路径——改造残差流而非注意力

架构改进通常集中在注意力、归一化或 MoE 路由，mHC 改造的是最"古老"的部件：残差连接。Hyper-Connections 把单一残差流替换为 n 条并行流加 Pre/Res/Post Mapping 线性映射；mHC 的关键约束是把 Res Mapping 投影到双随机矩阵流形（非负、行列和为 1），使跨流混合成为稳定的信息重分布，Pre/Post Mapping 同样非负有界以避免信号抵消。 成本结构特殊：映射只作用于小的 residual-stream 轴（n=4）而非隐藏维度，FLOPs 几乎不变（7B OLMo 实验 13.36G→13.38G per token）；27B 实验模型上经 fusion、重计算与流水线调度仅增 6.7% 训练时间。 真实开销更多来自 memory traffic 与实现复杂度而非算术。 mHC 与 CSA/HCA 正交互补。参见 Deepseek V4 与 [Xhc Expanded Hyper Connections](https://github.com/QianJinGuo/wiki-public/blob/main/entities/xhc-expanded-hyper-connections.md)。

### 复杂度预算：每个优化都在缴"实现复杂度"税

基础 transformer block 约 50-100 行 PyTorch，这些注意力变体可能放大 10 倍，组件交互也更难理解。 但方向是有意义的：所有 tweak 都在降低而非增加运行时成本；Transformer（仍是 GPT 式 decoder-only）未被替代，建模质量更多由数据与训练 recipe 驱动。 这解释了 2026 年的共同策略：不缩小总参数、只压缩长上下文成本——容量用 PLE 这类 lookup 式廉价参数补回，计算用共享与压缩消化。参见 [Context Window Management](https://github.com/QianJinGuo/wiki-public/blob/main/entities/context-window-management.md)。

## 实践启示
### 对模型选择的影响
当需要**超长上下文**（>128K）应用时，DeepSeek V4 的 CSA/HCA 架构提供了最激进的效率收益（1M token 下 FLOPs 降至10%）。但需要注意，这是以更复杂的实现和潜在的 token 级细节丢失为代价的。对于中等上下文长度（32K-128K），Gemma 4 的 KV 共享方案在实现复杂度与效率收益间有更好的平衡。

### 对 Agent 系统设计的启发
Agent 工作流通常需要长时间记忆和上下文窗口。架构层面的 KV cache 优化直接降低了长程推理的成本。这意味着：

- 未来 Agent 系统可以更激进地保留更多对话历史
- 滑动窗口 + 全局注意力分层设计（如 Laguna XS.2）适合"近期上下文高分辨率、远期上下文低分辨率"的 Agent 记忆模式

### 对自研模型的建议
1. **小模型（<10B）**：优先考虑 KV 共享和 PLE，可在小参数预算下获得更高有效容量
2. **长上下文场景**：关注 CSA/HCA 或类似序列压缩方案，但要预留足够测试验证压缩率对任务的影响
3. **资源受限部署**：ZAYA1-8B 的 CCA 方案值得关注，它同时压缩了计算和缓存

### 警惕点
这些架构优化大多有隐含代价：KV 共享降低模型容量、CSA/HCA 丢失 token 级精度、mHC 增加实现复杂度。在生产环境中引入前，建议：

- 评估压缩导致的精度损失是否在业务可接受范围
- 确认硬件和框架对这些注意力变体的支持程度
- 预留足够的基准测试和 A/B 对比实验
---

→ [原文存档](https://magazine.sebastianraschka.com/p/recent-developments-in-llm-architectures)
> [!note] 延伸阅读
> - MLA、DSA、GQA 等注意力变体的详细解释可参考各模型官方技术报告

## 相关实体

- [MOC](https://github.com/QianJinGuo/wiki-public/blob/main/moc/llm-research-frontiers.md)

---
