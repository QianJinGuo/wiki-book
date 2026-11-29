# Notes on pretraining parallelisms and failed training runs.

> 📊 Level ⭐⭐⭐ | 8.4KB

## 核心要点
- 来源：dwarkesh
## 相关实体
- [Building Blocks For Foundation Model Training And Inference On Aws](https://github.com/QianJinGuo/wiki-public/blob/main/entities/building-blocks-for-foundation-model-training-and-inference-on-aws.md)
- [Gemma 4 Qat Models Optimizing Compression](https://github.com/QianJinGuo/wiki-public/blob/main/entities/gemma-4-qat-models-optimizing-compression.md)
- [How Harnesses And Post Training Close The Open Weight Bug Finding Gap 20260606](https://github.com/QianJinGuo/wiki-public/blob/main/entities/how-harnesses-and-post-training-close-the-open-weight-bug-finding-gap-20260606.md)

→ [原文存档](https://www.dwarkesh.com/p/notes-on-pretraining-parallelisms)

## 深度分析
### 因果性破坏：MoE 路由的系统性风险
Token Routing 为每个 token 分配 top-k 专家，问题可能是专家间负载严重失衡；Expert Choice 只在训练阶段可用，从专家视角划分 token、保证负载均衡，但代价是破坏因果性——token n 分到哪个专家，取决于 token n+k 会被路由到哪里。训练时据此更新的信息在部署推理时根本看不到，训练与推理的数据分布系统性错位。
有传言称这正是 Llama 4 表现不及预期的原因。Token Dropping 是另一条破坏因果性的路径：专家为不超出 padding 预算而忽略排名不强的 token，后续更匹配的 token 可能反过来挤掉更早的 token，Gemini 2 Pro 据称踩过这个坑。

### FP16 累加器 Bug：偏差如何伪装成正常
FP16 的精度按对数密度分布：1024 以上时相邻可表示数的间隔扩大到多个整数值。把 1 累加 10000 次的集合通信会因此出错——过 1024 后每次加 1 都被舍回 1024，最终计算值与真实值可差 10 倍。GPT-4 训练初期正因在 all-reduce 上用 FP16 而受此拖累；bug 极难定位，因为累加值在 1024 以下时一切表现完全正常。偏差比方差更危险：方差会均值化消除，偏差单向叠加，对累加大量小梯度的场景是致命的。

### 通信量算术：FSDP 为什么是默认首选
起点是 pretraining flops = 6ND（backward 是 forward 的 2 倍）。单卡放不下后最直接的方案是数据并行——每卡复制权重、各处理一部分 batch；但 HBM 容量（B300 也只有 288GB）撑不住越来越大的权重和激活。
FSDP 让每卡只存每层 1/N 参数，处理前 all-gather、用完即弃。它是默认首选：通信的只有权重、不依赖上一层结果，下一层的 all-gather 可与当前层计算完全 overlap；tensor/expert parallelism 则必须先共享激活。
FSDP 的通信量并不像表面昂贵：vanilla DP 本就要在 backward 每层后 all-reduce 梯度（params × 2）；FSDP 增加 forward/backward 各一次 all-gather，而 all-gather 只有 all-reduce 一半的通信量，naive FSDP 总量 params × 4；换成 reduce-scatter 可降到 params × 3——只比 vanilla DP 多 50%。

### 交叉点方程与层级化集合通信
compute time = (6 × token 数 × active params) / (单卡算力 × GPU 数)，随 GPU 数增加而下降；comms time = (总参数量 × 3) / (NVLink domain 规模 × InfiniBand 带宽)，不随域数增加而下降。GPU 数持续增加时 compute time 跌得更快，MFU 崩塌，须引入流水线并行。
增加 NVLink domain 数不会让跨域 all-reduce 变慢：ring 算法把消息按参与者切片，域越多每跳的块越小；块小到 per-hop 延迟占主导时才退化、需切 tree 算法。跨域的正解是层级化集合通信：域内 reduce-scatter、跨域 all-reduce、最后域内 all-gather——每张 GPU 都有独享的 InfiniBand 带宽，尽量在 scale-up 域内消化通信，把 comms time 线下移、crossover 右移。

### Batch Size 下限与流水线气泡
FSDP 是数据并行，每卡至少处理一条完整序列，attention 在序列内部计算、难以跨卡切分：若关键 batch size 是 10M token、序列长度 10K，整个 batch 只有 1K 条序列——即使通信带宽富余，纯 FSDP 也无法扩展到 1K 卡以上。
流水线的气泡是：批次开始时后段层的 GPU 空闲、结束前前段层的 GPU 空闲；不能靠批次间 overlap 消除，因为必须先聚合梯度、更新权重才能处理下一批。Kimi 的 attention-to-residuals 在 residual 分布于不同流水线阶段时很难实现，交错 sliding-window 与 global attention 也可能负载不均——这些约束拖慢研究迭代，这是最大的代价。

### 失败模式的开放集合与自动化边界
训练失败是像"人类死于衰老的 5 种方式"一样的有限集合——搞定 numerics 后一帆风顺，还是每个规模层级都会涌现新的定制化问题？对方认为是后者：仅 numerics 内出错方式就已足够多，新的还会随规模持续出现——过程纪律必须长期化。
对 AI 自动化写内核持看空态度："哪个 kernel 让 attention/MLP 跑得最快"是超可验证域、看似适合 RL 训到超人类水平，但拥有最好内核工程师的 Nvidia 也花了很久才为 Blackwell 优化完毕，说明该问题接近 AGI-complete。

## 实践启示
1. **建立严格的数值精度审计流程**：在所有 All-Reduce 和 All-Gather 关键路径上增加精度校验节点，特别是当梯度累加值跨越 1024 等 2 的幂次边界时。
2. **MoE 训练优先选择 Token Routing 而非 Expert Choice**：虽然 Expert Choice 能保证专家间负载均衡，但因果破坏的代价远超预期。如需负载均衡，考虑在训练后期切换策略。
3. **并行策略的切换阈值应公式化**：利用 MFU 公式计算 comms/compute crossover，批量大小和模型稀疏度都会影响切换点位置。盲目增加 GPU 而不调整并行策略会导致算力利用率断崖式下降。
4. **内核工程不可完全依赖自动化**：即使是最好的 AI 辅助工具，在新硬件架构（如 Blackwell）上的内核优化仍需要顶级工程师的领域知识积累。RL 自动化方法可能在已有成熟架构上有效，但无法完全替代硬件特定优化。
5. **多计算因子叠加时必须逐项校验**：累积多个 compute multiplier 时，每一步都需要独立验证偏差引入风险。系统性的 Process Discipline 是防止 subtle bias 累积的唯一防线。
6. **RL 推理系统需独立于用户推理系统构建**：两者对数值漂移的敏感度完全不同，不应共用基础设施。
7. **扩展纯 FSDP 前先算清序列数预算**：关键 batch size（token 数）除以序列长度即序列数，也就是纯 FSDP 的 GPU 数上限——attention 难以跨卡切分，超过该上限就必须提前引入流水线并行，而不是等 MFU 崩塌后再被动补救。规划集群规模时应把这个下限当作硬约束核算，并随 batch size 与稀疏度的调整重新核算 crossover 位置。
8. **集合通信按"先域内、后跨域"分层调度**：每张 GPU 都有自己独享的 InfiniBand 带宽，应先用 reduce-scatter 在 scale-up 域内归约、再跨域 all-reduce 对应分片、最后域内 all-gather，把 comms time 线整体下移以右移 crossover；同时监控 ring 算法的分块退化——当块小到 per-hop 延迟占主导时应切换 tree 算法，避免跨域 all-reduce 反而变慢。

---
