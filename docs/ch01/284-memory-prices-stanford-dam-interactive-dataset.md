# Memory Prices - Stanford DAM Interactive Dataset

> 📊 Level ⭐⭐⭐ | 7.7KB

## 摘要

Stanford Digital Art Museum (DAM) 维护的交互式数据集，追踪 1957 年至今的内存与存储价格历史。基于 John C. McCallum 经典内存价格数据集，由 David Shim 编译维护。提供交互式可视化（hover 查看详情、点击图例切换系列、拖拽或滑块缩放、导出图像）和可下载 CSV 原始数据。

## 核心要点

### 数据覆盖范围

| 维度 | 详情 |
|------|------|
| 时间跨度 | 1957–2026，近 70 年 |
| 存储类型 | DRAM、NAND Flash、SRAM、HBM |
| 价格指标 | 最低 $/GB（对数刻度），每种存储类型一条曲线 |
| 更新频率 | DRAM 和 NAND 月更（来源：Keepa）；HBM 季更（Epoch AI） |
| 数据下载 | CSV 格式，每个数据点标注来源 |

### 四大可视化图表

1. **每 GB 价格随时间变化**：对数刻度下的历史最低 $/GB，DRAM、NAND Flash、HBM 三条主线
2. **按代际分类的 DRAM 价格**：从 Pre-DDR（SDRAM/core）到 DDR、DDR2、DDR3、DDR4、DDR5 的全历史分解
3. **加速器成本分解**：Epoch AI 建模估计，Nvidia/AMD/Google(TPU)/Amazon(Trainium) 四大厂商的季度加速器成本，按 HBM、逻辑芯片、封装/CoWoS、辅助部件分层堆叠
4. **按代际分类的 HBM 价格**：HBM2e → HBM3 → HBM3e → HBM4，包含 $/TBps（每带宽单位成本）

## 深度分析

### 数据层级与可靠性边界

数据由四层来源拼合，可靠性从"参考级"到"稀疏估计"递减，这决定了每条曲线能支撑什么样的结论：

- **DRAM $/GB**：1957–2024 主干来自 McCallum 数据集（经 Internet Archive，参考级）；2024 年中起为 Keepa 月度最便宜新消费 DIMM（实时）。整条曲线是**零售最低价**——非合同价、均价或通胀调整价。
- **NAND $/GB**：2016 起为 Keepa 消费级 NVMe SSD 月度最低价（排除 SATA 与企业级）；2010–2016 仅有四个近似锚点，该窗口内任何斜率拟合都是低置信度的。发布错误已过滤（某月标价低于自身典型价 60% 以上即剔除）。
- **HBM 支出与成本分解**：Epoch AI 建模估计（CC-BY），按产量加权横跨 Nvidia/AMD/Google/Amazon，仅聚合值、无单家拆分。
- **HBM $/GB 按代际**：TrendForce / SemiAnalysis 分析师估计。HBM 只按保密合同卖给加速器厂商，**没有公开现货市场**，不存在真实交易价可比对；HBM4 为预测值（2026 Q3 发布）。

### 长周期趋势与机制转换

对数刻度下 DRAM 与 NAND 的 $/GB 近似线性，即价格按指数速率下降——跨越近 70 年的"学习曲线"行为，也是数据集最核心的发现。但读这条曲线要注意三个结构性扭曲：其一，名义美元计价意味着**真实（购买力）下降速率比曲线显示的更陡**；其二，"最便宜零售价"往往追踪**停产清仓的上一代产品**而非前沿代际——按代际图表中 DDR4 清仓价长期低于 DDR5 即为直接证据，聚合曲线系统性低估前沿成本；其三，零售价滞后合同价，用于采购成本推断会引入滞后偏差。

曲线上可辨识出多次**机制转换**而非平滑延续：存储技术世代更替（磁芯/SDRAM → DDR 各代 → NAND → HBM）表现为曲线系列本身的更换；2017–2018 DRAM 供应短缺造成明确的价格飙升，说明存储价格在短周期上是**周期性的**（景气/短缺交替），指数下降只在足够长的时间窗内成立。此外 DRAM 曲线在 2024 年中拼接两个来源（McCallum → Keepa），拼接点预期存在小幅跳变——Amazon 清仓价可能低于 McCallum 的代表性低点，跨 2024 拟合趋势模型应把该点视为断点而非信号。

### HBM 的特殊市场结构：合同定价与 $/TBps

HBM 与 commodity DRAM 的定价机制根本不同：无现货市场、无公开报价，价格只存在于加速器厂商与供应商的保密合同中。方法论后果有二：公开的 HBM "价格"本质是分析师对合同价的估计（稀疏、误差区间宽）；HBM 供给与加速器需求（而非消费电子）联动，其价格周期可能与 DRAM 周期**脱钩**。数据集提供的 **$/TBps（每 TB/s 带宽成本）** 是比 $/GB 更贴切的指标：随每栈带宽代际跃升（HBM2e → HBM3 → HBM3e → HBM4），$/TBps 下降快于 $/GB——而 LLM 解码阶段的瓶颈资源正是带宽，$/TBps 才是与推理吞吐直接挂钩的经济量。

### 对 LLM 推理经济学与 KV-cache 规划的推论

- **推理边际成本的主导变量**：HBM 约占加速器 BOM 成本 40%（Epoch AI 分解），HBM 合同价趋势直接决定推理边际成本曲线。用零售 $/GB 做 HBM 成本建模是错误的——应使用分析师估计并保留较宽误差带。
- **KV-cache 容量规划应按前沿成本计价**：KV-cache 占用随上下文长度 × 并发数线性增长。规划长上下文内存预算时，最便宜零售价会误导——清仓的上一代不构成未来产能，应按当期前沿代际（DDR5/HBM3e/HBM4）价格水平加安全边际估算。
- **周期性意味着情景区间而非单一趋势线**：2017–2018 式供应短缺会重演（AI 需求集中爆发正是典型的短缺催化剂），内存成本模型应输出乐观/基准/短缺三档情景。
- **长上下文的成本约束持续放松**：$/GB 与 $/TBps 的长期指数下降不断降低长上下文与超大 KV-cache 的经济门槛，也让 KV 分层卸载（HBM → DRAM → NAND）的每层价格梯度越来越值得利用——详见 [上下文窗口经济学](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/context-window-economics.md) 与 [推理优化](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/inference-optimization.md)。

## 实践启示

### 对 AI 基础设施经济学的影响

内存价格直接决定 AI 基础设施的经济可行性：

- **推理成本**：GPU HBM 价格决定 LLM 推理的边际成本（H100/H200 的 HBM 约占 BOM 成本 40%）——与推理优化直接相关
- **训练基础设施**：大规模训练集群的硬件采购成本与 DRAM/NAND 价格强相关
- **边缘部署**：移动/边缘设备内存成本影响端侧模型（Gemma、Phi）的可行性
- **长上下文窗口**：KV-cache 内存占用直接关联 DRAM 价格——更便宜的内存使长上下文窗口经济可行
- **推理芯片竞争**：Groq LPU、Cerebras WSE 等的成本优势部分来自 SRAM 价格趋势

### 数据维护节奏

DRAM 和 NAND $/GB 从 Keepa **月度刷新**；HBM 季度更新（Epoch AI）。McCallum 主干数据和 HBM 估计为固定值。可下载 [CSV](https://dam.stanford.edu/assets/memory-prices/memory-prices.csv) 列出每个数据点及其来源。

### 与类似数据资源的比较

该数据集延续了 John C. McCallum 的经典工作（jcmit.net，经 Internet Archive 存档），是目前公开可获取的最长时间跨度内存价格追踪项目。与 Epoch AI 的加速器成本数据互补——前者关注存储组件价格趋势，后者关注整体芯片成本结构。

→ [原文存档](https://dam.stanford.edu/memory-prices.html)

---
## 关联
- 相关概念: [Harness Engineering](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/harness-engineering-framework.md)

---
