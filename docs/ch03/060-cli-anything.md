# CLI-Anything

> 📊 Level ⭐⭐⭐⭐⭐ | 10.9KB

## Overview
CLI-Anything 是由 HKUDS 实验室（香港大学数据科学实验室）开源的 Agent 工具扩展框架，Stars 32.4k（GitHub），核心目标是将**任意软件**转化为 AI Agent 可调用的标准化 CLI 工具。
> "Today's Software Serves Humans👨‍💻. Tomorrow's Users will be Agents🤖."

## Key Facts
| Fact | Detail |
|------|--------|
| GitHub | https://github.com/HKUDS/CLI-Anything |
| Stars | 32.4k |
| Fork | 3.1k |
| 官网 | https://clianything.cc/ |
| 技术栈 | Python ≥3.10, click ≥8.0 |
| 测试 | 2,269 个测试用例，100% 通过 |

## Core Components
### CLI-Hub
`pip install cli-anything-hub` → `cli-hub install <name>` — 社区 CLI 工具的包管理 + 安装。

### SKILL 格式
统一的 `SKILL.md` 格式，通过 `npx skills add HKUDS/CLI-Anything --skill <name> -g -y` 安装。

### Agent Harness
为每个软件生成的标准化 CLI 封装。目前已支持：

- **QGIS** / agent-harness — GIS 制图
- **Blender** / agent-harness — 3D 建模
- **Audacity** / agent-harness — 音频编辑
- **ComfyUI** / agent-harness — AI 图像生成
- AdGuard Home、ChromaDB、Draw.io、CloudAnalyzer、CloudCompare

## Agent 兼容性
支持 OpenClaw, [OpenCLI](https://github.com/QianJinGuo/wiki-public/blob/main/entities/opencli.md), Nanobot, Claude Code, Codex, Antigravity 等主流 Agent。
安装命令：
```bash
npx skills add HKUDS/CLI-Anything --skill cli-hub-meta-skill -g -y
```   ## 真实 Demo（WeChat 实测补充）

WeChat 作者实测验证了 CLI-Anything 的工程可行性，以下 Demo 均通过实际操作产出：

### Blender：3D 无人机建模
Agent 使用 `cli-anything-blender` 逐步构建轨道中继无人机 3D 模型，每步生成实时预览，`trajectory.json` 记录完整命令-状态序列，可回放。

### FreeCAD：好奇号月球车
使用 `cli-anything-freecad` 构建好奇号风格月球车模型，FreeCAD 本身是硬核 CAD 工具，能跑通说明 CLI 覆盖的功能深度不低。

### Draw.io：完整 HTTPS 握手流程图
Agent 从零绘制 TCP 三次握手、TLS 协商、加密数据交换、四次挥手的完整时序图，产出 `.drawio` 和 `.png` 两个文件。

### 平台支持一览

| 平台 | 接入方式 | 状态 |
|------|---------|------|
| Claude Code | `/plugin marketplace add HKUDS/CLI-Anything` | **官方支持** |
| Pi Coding Agent | bash 脚本安装扩展 | 官方支持 |
| OpenCode | 复制命令文件到配置目录 | 官方支持 |
| OpenClaw | 复制 SKILL.md 到技能目录 | 社区支持 |
| Codex | bash 安装脚本 | 社区支持（实验性） |
| GitHub Copilot CLI | `copilot plugin install` | 社区支持 || Qodercli | 注册脚本 | 社区支持 |

Claude Code 接入三步：添加插件市场 → 安装插件 → 生成 CLI。

### SKILL.md 格式详解

每个生成的 CLI 附带 `SKILL.md`，格式专为 Agent 设计：

- YAML 头部：名称 + 描述
- 正文：命令组 + 子命令 + 用法示例 + JSON 输出说明

Agent 读完 SKILL.md 即知道工具能力、调用方式、返回格式。结合 CLI-Hub 元技能，Agent 可自主完成"查找 → 安装 → 读文档 → 干活"全流程，无需人工介入。

### CLI-Hub 元技能

CLI-Hub 的"元技能"允许 Agent 直接读 Hub 目录，自主选择安装哪个 CLI。安装命令：
```bash
pip install cli-anything-hub
cli-hub install <name>
```
覆盖范围：Blender/GIMP/Krita/FreeCAD/QGIS/OBS Studio/Shotcut/UniMol Tools/Zotero/Obsidian/Stable Diffusion WebUI/ComfyUI/Ollama 等。

## 深度分析
### 问题根源：面向人类的 GUI 对 Agent 不构成可用接口

这篇文章的出发点是一次真实的工作受阻：作者在 Claude Code 里做自动化项目，中途需要调用 Blender 批量渲染 3D 图，却发现 Agent 无法驱动它——Blender 自带 Python API 与图形界面，但让 Agent 沿这套界面发号施令，效果如同对空气喊话。 作者强调这不是 Blender 一家的缺陷：凡是有点分量的专业软件几乎都如此，它们为人而设计，交互建立在鼠标、键盘加视觉反馈之上，Agent 一进来便失去着力点。 业界已有的两条绕行路线各有硬伤：手写 wrapper 侵入越深、工作量越大；截图驱动的自动化则极其脆弱，换个系统主题就可能失效。 CLI-Anything 的解法是釜底抽薪：为任意软件自动生成一套结构化命令行接口，Agent 以纯文本命令交互、以 JSON 拿回结果，全程不依赖截图与点击。 这条路线成立的前提是一个朴素观察——CLI 本就是人与程序之间的接口，格式清晰、可组合，天然适合 LLM 读写。

### 七阶段流水线：一条命令从源码到可安装的 CLI 包

生成过程被收敛为一条命令：把软件路径（或 GitHub 仓库地址）交给 `/cli-anything`，即触发全自动的 7 阶段流水线。 各阶段分工明确：Analyze 扫描源码并把 GUI 操作映射到底层 API；Design 规划命令分组、状态模型与输出格式；Implement 基于 Click 框架实现 CLI，附带 REPL 模式、JSON 输出与 undo/redo；Plan Tests 生成 TEST.md 规划单元与端到端测试；Write Tests 实际执行并覆盖真实软件调用；Document 更新测试结果文档；Publish 生成 setup.py 并装入 PATH。 产出物遵循统一命名：包名固定为 `cli-anything-<软件名>`（如 cli-anything-gimp），全部落在 `cli_anything.*` 命名空间下，避免互相冲突。 REPL 设计对 Agent 尤其有意义：会话状态可跨调用保持，配合 undo/redo，长流程任务无需每次重新初始化软件上下文。

### 验证闭环：测试内建于流水线，Demo 产出真实工件

与"生成完就算"的工具不同，测试被编织进流水线本身：先由 Plan Tests 产出 TEST.md 规划单元与端到端测试，再由 Write Tests 阶段实际运行、覆盖对真实软件的调用。 项目附带的三个 Demo 提供了产出物级别的证据：Blender 场景中，Agent 用 cli-anything-blender 分步搭出轨道中继无人机 3D 模型，每步有实时预览，命令与视觉状态全量记录进 trajectory.json、可回放； FreeCAD 场景搭出好奇号风格月球车，作者据此判断这套 CLI 覆盖的功能深度不低——FreeCAD 属于硬核 CAD 工具； Draw.io 场景则从零画出 TCP 三次握手、TLS 协商、加密数据交换到四次挥手的完整 HTTPS 生命周期图，最终同时产出 .drawio 与 .png 两个文件。 作者的总体评价是这些演示并非玩具级别——月球车、无人机、完整流程图都是真实交付物。

### 风险边界：生成质量受制于源码，Hub 生态依赖维护力度

文章并未一味唱多，而是点出两处风险。其一是生成质量的上限取决于源码分析的深度：若目标软件的 Python API 本身封装混乱，生成的 CLI 覆盖率可能不理想； 其二是社区贡献的 CLI 良莠不齐，Hub 目前只靠 CI 做基础验证，能否挡住劣质贡献取决于后续维护力度。 与风险相对照的是社区活跃度：注册表实时更新，PR 合并即刻生效，作者行文期间几乎每天都有新 CLI 并入，Rekordbox、Calibre、MiniMax 均为一两天内新合并的工具。 作者由此给出适用性判断：对用 Claude Code 或 Codex 做自动化、工作流中存在"带图形界面却未提供开放 API"工具的人，值得一试。
## 实践启示
### 1. 工具封装的标准化的价值
CLI-Anything 证明了一个核心观点：**工具封装的价值不在于"能用"，而在于"被可靠调用"**。2,269 个测试用例 + 100% 通过率的工程质量要求，使得 Agent 调用这些 CLI 工具时的失败率大幅降低。这是 Harness Engineering 的最佳实践样本。

### 2. Skill 市场是 Agent 生态的 App Store
CLI-Hub + SKILL.md 的组合本质上是一个轻量级的 Skill Market。类比移动互联网时代应用商店的垄断利润，Agent 时代的 Skill Market 将成为兵家必争之地。开发者和研究机构应当关注这个赛道的建设机会。

### 3. 学术实验室的开源战略值得借鉴
HKUDS 通过 CLI-Anything 建立了在 Agent Tools 领域的技术影响力，Stars 32.4k 的数据表明学术驱动型开源如果找准工程化落地点，同样可以形成广泛社区认可。这对于 AI 研究机构的开源战略有参考价值。

### 4. 多 Agent 协作中的工具标准化
在  和 CLI-Anything 的生态中，多个 Agent 协同时面临的挑战是工具的一致性问题。标准化是解决协作复杂度的关键——当所有 Agent 都通过统一的 SKILL 接口调用工具时，工具的提供方无需感知调用者是哪个 Agent。

## 与 Hermes-Agent 的关系
 支持通过 Skill 机制调用外部 CLI 工具，CLI-Anything 正是此类工具的重要来源之一。

## Related
- [AutoCLI](https://github.com/QianJinGuo/wiki-public/blob/main/entities/autocli.md) — 极速网页信息获取 CLI
- [AgentBrowser](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-browser.md) — AI 专用浏览器

## 相关实体

→ [原文存档](https://mp.weixin.qq.com/s/2xFei8dMx99lc-iyrZZrww)

- [GBrain](https://github.com/QianJinGuo/wiki-public/blob/main/entities/gbrain.md)

---
