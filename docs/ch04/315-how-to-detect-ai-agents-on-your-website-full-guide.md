# How to Detect AI Agents on Your Website | Full Guide

> 📊 Level ⭐⭐⭐⭐ | 10.5KB

## How to Detect AI Agents on Your Website

→ [原文存档](https://cside.com/blog/guide-to-detect-ai-agent-traffic-on-your-website)

## 摘要

随着 AI Agent 大规模渗透 Web 生态，网站面临前所未有的自动化流量挑战。传统 bot 检测手段已无法有效识别基于浏览器的智能 Agent，因为它们的行为模式越来越接近真实用户。本文系统梳理了四层检测体系（身份、网络、浏览器、行为），并指出从"是否为 bot"到"意图分类"的范式转变。cside 内部测试显示，81% 的 AI Agent 可绕过传统 bot 检测平台。

## 核心要点

### 四层检测信号体系

| 信号层 | 检测维度 | 典型手段 |
|--------|----------|----------|
| **身份层** | User-Agent 声明、bot 签名 | 已知爬虫签名库交叉比对 |
| **网络层** | IP 信誉、ASN 分析、TLS 指纹 | JA3/JA4 指纹、数据中心 vs 住宅 IP |
| **浏览器层** | 自动化框架痕迹、API 一致性 | CDP 追踪、WebGL/Canvas/Audio 指纹 |
| **行为层** | 打字速度、导航时序、鼠标轨迹 | 点击位置分析、表单填充模式 |

### 六类 AI Agent 流量分类

1. **AI 搜索爬虫**：Perplexity、Google AI Overviews 等，抓取内容用于 AI 生成搜索结果
2. **LLM 训练爬虫**：GPTBot、ClaudeBot、CCBot，用于模型训练数据采集
3. **外部抓取器**：竞品价格监控、聚合服务数据采集、盗版内容搬运
4. **用户操作 Agent（信息检索）**：消费者委托 ChatGPT 研究产品、Claude 比价
5. **用户操作 Agent（任务执行）**：Perplexity Comet 代购、浏览器自动化下载 PDF
6. **欺诈性 Agent**：批量信用卡测试、薅羊毛多账号注册、优惠码滥用

### 三种检测方法对比

| 方法 | 可检测范围 | 局限性 | 成本 |
|------|-----------|--------|------|
| **服务器日志分析** | 自声明爬虫（GPTBot 等） | 无法识别伪装 UA 的 Agent | 免费 |
| **传统 bot 检测**（Cloudflare/Akamai） | 已知恶意 IP、脚本 bot | 81% 绕过率，对隐身浏览器无效 | 免费-企业级 |
| **专用 AI Agent 检测**（cside） | 隐身浏览器、本地 Agent、欺诈自动化 | 非 100% 覆盖但当前最强 | 免费-企业级 |

## 深度分析

### 四层信号体系：单点皆可伪造，交叉验证才构成证据

身份层核对访客自报的身份：User-Agent 字符串、bot 签名与已知爬虫名单交叉比对——robots.txt 当年就是为此设计的，但身份信号天然易被伪造，只对自愿亮明身份的爬虫可靠。Ahrefs 的统计给了这条底线一个注脚：约 98% 的 AI 流量来自 OpenAI、Anthropic、Google、Meta 等大平台，通常能靠身份信号识别，剩下的长尾才是真正的难题。 网络层看请求从哪里来：数据中心 ASN（AWS、GCP、Azure）是自动化的强指标，住宅 IP 难以直接标记，需与已知代理网络交叉比对；TLS 指纹（JA3/JA4）则抓"言行不一"——自称 Chrome 但握手特征像 Python 脚本，即告穿帮；地理一致性再补一刀：IP 落在法兰克福而浏览器时区是 Asia/Shanghai、语言 zh-CN，明显矛盾。

浏览器/设备层验证环境是否真实：Playwright、Puppeteer 走 CDP 控制浏览器必留痕迹（如 window 对象中的 `cdc_` 前缀、被剥离的无障碍元素）；WebGL、Canvas、Audio 指纹要能讲出一个连贯的设备故事——GPU 报得很强而 Canvas 输出对不上、或 Audio 指纹整体缺失，即有篡改；硬件合理性检查声明参数是否自洽，375x812 的移动分辨率配桌面 NVIDIA GPU 加 Linux 不是真实设备画像。 行为层看访客如何互动：打字速度、页面间导航节奏、表单填充方式、滚动深度、鼠标轨迹。一个具体案例是对三款浏览器扩展工具的点击位置分析——一款永远点按钮正中心，一款固定偏右，第三款大多居中但偶尔在按钮内随机落点、刻意注入噪声。单看任何一层信号都不足以定论，跨层交叉后才能拼出难以伪造的完整画像。

### 指纹攻防：隐身浏览器、本地执行与推理式自动化

对抗正集中在指纹层。隐身工具专门压制 `navigator.webdriver` 标志、伪造 Canvas/WebGL 指纹、抹除 CDP 痕迹；这不是边缘现象——Playwright 的 npm 月下载量翻了三倍突破 3500 万，"stealth browser" 搜索量近两年连创历史新高。 更棘手的是本地化执行：传统 bot 跑在云端机房，新一代 Agent 跑在真实消费者硬件上——个人笔记本上的 Claude 浏览器扩展发出的请求来自合法住宅 IP、真实浏览器、真实设备指纹；攻击者用 Mac Mini 本地跑 Playwright 即可复刻这种"看似消费者"的形态。 自动化范式本身也变了：传统 bot 按脚本逐步执行，可预测所以可捕获；Agent 则对页面推理、临场决策、遇异常即调整。CAPTCHA 兜底同时失效——AI 视觉模型的解题速度与准确率已超过人类。

但浏览器层仍是关键检测窗口。"网站将全面 API/MCP 化、浏览器不再重要"的论断站不住脚：Google 的 agent-ready 指南明确包含视觉 UI 优化，因为 Agent 通过 DOM 解析与截图交互；Carnegie Mellon 的研究发现混合型 Agent（浏览+API）在 77.7% 的任务中显著优于纯 API 交互，即便有好 API 可用也会回落到浏览器。Agent 像人一样浏览是因为这样最有效，而浏览行为唯有在浏览器层可见——API 调用你无从观察，结账流程里一步步操作的 Agent 你看得一清二楚。

### 行为异常与低成本旁路侦测

行为信号需要持续进化：Agent 会修补昨天的检测点，防御方必须持续采集行为数据、用模型挖掘新行为模式。 专用工具之外，GA4/PostHog 这类分析工具虽不是检测器，自定义参数仍能兜住部分 Agent 流量：自动化框架默认 Chrome/Chromium，"Chrome" 流量异常抬升值得警惕；已 geo-block 的地区（Cloudflare 已封中国）仍在 GA4 出现流量尖峰；特定城市出现与业务无关的流量；同一分辨率（如 1270x980）同一地区出现海量会话，指向使用数千同型设备的 bot 农场；某随机国家从近零暴涨到单月 1 万+ 会话（cside 的挪威案例），则是 VPN/轮换代理规模化使用的信号。 分析盲区另有结构原因：AI 爬虫不执行 JavaScript，分析脚本根本不触发，这类访问在 GA4 里不存在；浏览器型 Agent 则相反——会话数据酷似真人，被直接计为真实用户。 cside 的研究还发现，绕过常规防御、却现身 Google Analytics 的 bot 流量相关讨论激增 275%。

### 意图分类：在拦截与降级之间权衡

消费者正把 Agent 派到你的站点：Perplexity Comet 代购、Amazon Buy for Me 查库存下单、Base44 订位——都是真实落地的产品而非原型；"user action" 型 AI bot 流量在 2025 年增长超 15 倍，一刀切拦截等于同时放弃可见性与营收。 新范式是意图分类：不问"是不是 bot"，而问"它想做什么"，答案决定放行、监控、质询还是拦截；信号汇入风险评分——3 分钟内测试 17 张信用卡是卡号枚举攻击，自动化信号叠加多账号创建则指向滥用免费试用与注册奖励的多账号操作。 落地响应上可降级而非阻断：保险公司发现 bot 在报价流程中爬价格后，把最终一步改为"联系我们"页面而非真实报价——价格数据不泄漏，误判时真人销售仍可继续；或给 Agent 一个定制视图（"已识别你为 AI Agent，这是优化版"），消费者 Agent 拿到所需信息，人类用户照常看到完整体验。
## 实践启示

1. **多层检测组合**：单一方法易被绕过，建议服务器日志（快速初筛）+ 专用检测工具（深度防护）的组合策略
2. **区分恶意与消费 Agent**：不要默认拦截所有自动化流量，消费者 Agent 代表新的营收渠道
3. **浏览器层是核心战场**：API-only 思维已过时，Agent 仍大量通过浏览器交互，浏览器层信号最丰富
4. **Analytics 工具的盲区**：GA4/PostHog 无法区分 Agent 会话与真实用户，需专门的检测工具
5. **关注流量异常指标**：特定屏幕分辨率聚集、被地理封锁区域的流量突增、Chrome 浏览器占比异常

## 相关实体

- [当 AI Agent 学会"忘记"：Amazon Bedrock AgentCore Memory 的记忆哲学](https://github.com/QianJinGuo/wiki-public/blob/main/entities/when-ai-agents-learn-to-forget-amazon-bedrock-agentcore-memory-philosophy.md)
- [Your AI Agents Are Already Inside the Perimeter](https://github.com/QianJinGuo/wiki-public/blob/main/entities/ai-agents-inside-perimeter-hackernews.md)
- [Chrome Enterprise Policies on Amazon Bedrock AgentCore](https://github.com/QianJinGuo/wiki-public/blob/main/entities/control-where-your-ai-agents-can-browse-with-chrome-enterprise-policies-on-amazo.md)
- [AI-powered honeypots](https://github.com/QianJinGuo/wiki-public/blob/main/entities/ai-powered-honeypots-turning-the-tables-on-malicious-ai-agents.md)
- [Securing AI agents: AWS and Cisco AI Defense](https://github.com/QianJinGuo/wiki-public/blob/main/entities/securing-ai-agents-how-aws-and-cisco-ai-defense-scale-mcp-and-a2a.md)

---
