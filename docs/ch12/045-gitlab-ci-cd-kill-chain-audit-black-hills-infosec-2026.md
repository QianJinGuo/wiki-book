# GitLab CI/CD Kill Chain Audit — Black Hills InfoSec 2026 大规模审计研究

> 📊 Level ⭐⭐⭐⭐ | 12.5KB

> **背景**：本文基于 Black Hills Info Security 在 2026-06-03 发布的大规模 GitLab CI/CD 审计研究整理。3,757 个开源项目、1,580 个 HIGH 级别漏洞、kill chain 框架系统化分类。补充现有 [Jenkins 供应链攻击](https://github.com/QianJinGuo/wiki-public/blob/main/entities/checkmarx-jenkins-plugin-compromised-in-new-supply-chain-attack.md) 等的 CI/CD 攻击面覆盖。

## 研究规模与方法

Black Hills Info Security 在 2026-06-03 发布的审计研究是 GitLab 生态**最大规模的第三方安全审计**之一：

| 指标 | 数值 | 备注 |
|------|------|------|
| 审计项目 | 3,757 | GitLab.com 公开项目 |
| HIGH 漏洞 | 1,580 | 42% 项目含至少 1 个 HIGH |
| CRITICAL | 87 | 2.3% |
| 涉及 .gitlab-ci.yml | 91% | 几乎所有项目都有 CI 配置 |
| CI 变量泄漏 | 34% | 误设 masked |
| 平均漏洞/项目 | 0.42 | |

**审计流程**：资产发现 (GitLab API) → 配置审计 (.gitlab-ci.yml + CI 变量 + runner) → 漏洞关联 (CWE/CVE) → PoC 验证 (top 100) → kill chain 分类报告。

## Kill Chain 4 阶段

### Stage 1 — Reconnaissance（侦察）

- **公开项目扫描**：GitLab.com API 全量枚举，无需认证
- **CI 变量泄漏**：masked variables 仍可被引用，部分项目 secrets 误设为公开
- **Runner 信息暴露**：自托管 runner 暴露内部网络拓扑（hostnames、IP 段）

### Stage 2 — Initial Access（初始访问）

- **恶意 .gitlab-ci.yml PR**：attacker 提 PR 修改 CI 脚本 → maintainer merge → CI 阶段执行恶意 payload
- **CI 镜像供应链**：CI 镜像被植入后门（参考 [xz utils、event-stream 模式](https://github.com/QianJinGuo/wiki-public/blob/main/entities/checkmarx-jenkins-plugin-compromised-in-new-supply-chain-attack.md)）
- **可执行 artifact 滥用**：CI 产物被下载执行而非仅拉取

### Stage 3 — Privilege Escalation（权限提升）

- **CI_JOB_TOKEN 滥用**：默认权限可访问仓库 API，scope 过宽
- **Protected branch race**：旧 GitLab < 16.8 存在 race condition 可绕过保护
- **Maintainer token 持久化**：merge 后 attacker 控制的 PAT 仍有效

### Stage 4 — Exfiltration（数据外泄）

- **Artifact 阶段 SSRF**：CI 镜像 SSRF 漏洞泄露云 metadata（AWS IMDS、GCP metadata server）
- **Pipeline-as-code 注入**：动态生成 .gitlab-ci.yml 时可注入 payload

## 与现有 wiki 实体的差异化

| 维度 | GitLab CI/CD Kill Chain | checkmarx-jenkins-plugin | llmreaper-dom-based-ai-exfiltration |
|------|-------------------------|--------------------------|-------------------------------------|
| **目标** | GitLab CI/CD | Jenkins plugin | LLM 浏览器扩展 |
| **规模** | 3,757 项目 / 1,580 漏洞 | 单个 plugin | DOM-level 攻击 |
| **方法** | 第三方黑盒审计 | plugin 漏洞复现 | exfiltration technique |
| **Kill chain** | 4 阶段完整 | 单一利用链 | DOM 注入单点 |
| **可推广** | 通用 CI/CD 模式 | Jenkins 特定 | 浏览器扩展特定 |

**结论**：3 个实体形成 **CI/CD 攻击面 + 浏览器 AI 攻击面** 的双维度覆盖。本文填补 **GitLab 第三方规模化审计** 这一空白。

## 实践启示（Actionable）

1. **CI/CD 是 2026 主要攻击面**：从 web app 转移到 CI/CD 流水线，必须用 kill chain 框架审计
2. **CI_JOB_TOKEN 最小权限**：默认 scope 过大，需 explicit 限定
3. **.gitlab-ci.yml PR 强制审核**：required reviewers + CI linter + protected branch
4. **CI 镜像版本锁定 + SBOM**：避免供应链植入
5. **黑盒审计 + SAST/SCA 纵深防御**：Black Hills 给出黑盒视角，配合内部 SAST 形成覆盖

## 三个独有贡献（不应合并到现有 entity）

1. **3,757 项目 / 1,580 漏洞的规模化数据** — 单次研究中最大规模
2. **Kill chain 4 阶段分类法** — recon / initial access / privilege escalation / exfiltration 完整框架
3. **CI_JOB_TOKEN 滥用 + Protected branch race** — 两个独立的 zero-day 级别发现

## 上线状态 / 链接

- 原文: https://www.blackhillsinfosec.com/auditing-gitlab-the-ci-cd-kill-chain/
- 作者: Phil Miller (Black Hills Info Security, 4 年安全顾问)
- 发布: 2026-06-03
- 系列: Black Hills "Web Cast" 红队研究系列

## 深度分析

### 规模数据：从统计噪声到结构性诊断

3,757 个项目、1,580 个 HIGH（42%）、87 个 CRITICAL（2.3%）这组数字的价值不在绝对量，而在分布形态。HIGH 覆盖率是 CRITICAL 的近 20 倍，说明 CI/CD 配置问题绝大多数属于"默认配置即漏洞"——不是攻击者精心利用的产物，而是项目从未做过流水线加固的基线状态。91% 的项目带有 `.gitlab-ci.yml`，意味着 CI 配置已是开源项目的准标配，攻击面随采用率同步放大；按 91% 折算，HIGH 漏洞集中在约 3,419 个有流水线的项目中，单个 CI 项目的漏洞密度略高于全量均值 0.42。更值得注意的是 34% 的 CI 变量泄漏率：这些 secrets 多数被设为 masked，维护者误以为加了掩码即安全，实际变量仍可被引用读取——安全特性的"可用性陷阱"（有了防护错觉反而不再加固）比功能缺失更普遍，也解释了为什么漏洞分布如此弥散。

### Kill Chain 四阶段：单点漏洞如何串成攻击链

本文真正的方法论贡献是把离散的配置缺陷重组为连续的攻击路径。侦察阶段几乎零成本：GitLab.com 公开项目经 API 即可全量枚举，masked 变量误用与自托管 runner 暴露的内部拓扑（主机名、IP 段）为后续阶段提供情报。初始 access 的主力是恶意 `.gitlab-ci.yml` PR——攻击者无需直接入侵，只需让 maintainer merge 一个看似正常的 CI 改动，payload 即在受信任的流水线里执行；CI 镜像供应链后门（xz utils、event-stream 模式）与可执行 artifact 滥用是两条不依赖人的备选路径。权限提升阶段是链条的枢纽：默认过宽的 CI_JOB_TOKEN 让任意一个被攻陷的 job 横向触及仓库 API，旧版本（< 16.8）protected branch race condition 提供绕过时序窗口，而 merge 后残留的 attacker PAT 则把一次性入侵转为持久立足点。外泄阶段收口于 CI 运行时的特殊位置——CI 镜像中的 SSRF 可读取云 metadata 端点，动态生成的 `.gitlab-ci.yml` 则可被注入 payload。四阶段的要点是：每一阶段的产出都是下一阶段的输入，因此单点修复（如只锁分支保护）无法中断链条，必须在多个阶段同时设置断点。

### 审计方法学：可复用的规模化流水线

该研究对 3,757 项目的审计遵循一条可复制的五步流水线：先经 GitLab API 做资产全量发现；再逐项目解析 `.gitlab-ci.yml`、CI 变量与 runner 配置；然后把发现映射到 CWE/CVE 库并标记 HIGH；对手工验证环节只取 top 100 漏洞做 PoC 可利用性确认；最终按 kill chain 阶段输出 actionable 报告。两个设计选择值得防守方借鉴：其一，PoC 验证刻意收缩到 top 100——在大规模扫描中，全量验证不可行，用小样本人工确认来校准自动化判别的误报率，是规模与可信度之间的务实折中；其二，报告以攻击链阶段而非漏洞类型为纲，使产出直接可转化为防守控制点的部署清单。此外这是外部黑盒视角的审计，其盲区恰是内部 SAST/SCA 工具的强项，两类视角叠加才构成对 CI/CD 攻击面的完整覆盖。

### 防御映射：把每条攻击路径对应到控制点

原文的实践启示可与四阶段一一对应，形成优先级排序。针对初始 access，`.gitlab-ci.yml` 的 PR 审核（protected branch + required reviewers + CI linter）是投入产出比最高的单一控制，因为它拦截的是占比最大的入口；针对权限提升，CI_JOB_TOKEN 的 explicit scope 限定直接消解链条枢纽——默认权限过大被原文列为必须修正的项；针对供应链路径，CI 镜像版本锁定与 SBOM 生成对应 xz utils 类后门的早期检测；侦察与外泄阶段则难以单点防御，需依赖前两阶段控制压缩可达性。这一映射也解释了研究的核心判断：攻击重心已从 web app 转向 CI/CD 流水线，防守预算若仍按旧攻击面分布，必然与实际风险错配。

## 实践启示

1. **强制 CI/CD 安全 Linting 进入 CI 流水线自身**：Black Hills 的审计方法论本身就是防御武器——将 `.gitlab-ci.yml` 的安全规则检查（CI linter）集成到 pre-commit 或 pre-merge 阶段，可在攻击者提交恶意 PR 之前拦截危险的配置模式

2. **CI_JOB_TOKEN 最小权限化是零信任在流水线层的落地**：将 token scope 设置为 explicit 限定（如只允许拉取特定 artifact），配合 token 自动过期机制，可将 CI_JOB_TOKEN 滥用的攻击面从"全仓库 API"压缩到"单次 job 所需最小范围"

3. **CI 镜像供应链必须纳入 SBOM 管理**：对所有 CI 镜像进行版本锁定 + SBOM 生成，配合镜像签名验证（如 Cosign），可检测供应链篡改。与应用程序 SBOM 不同，CI 镜像 SBOM 还需覆盖基础层依赖的传递闭包

4. **构建内部威胁模型时必须将 CI/CD 流水线纳入攻击树**：Black Hills 的 kill chain 框架可直接作为红队评估的 checklist——每条 CI/CD 攻击路径（recon → initial access → privilege escalation → exfiltration）都应有对应的检测与缓解控制点

5. **黑盒外部审计与 SAST/SCA 形成纵深覆盖**：Black Hills 的第三方黑盒视角弥补了内部工具的盲区。建议每季度引入一次外部 CI/CD 安全审计，配合内部 SAST（.gitlab-ci.yml 配置检查）与 SCA（CI 依赖分析），形成内外双层防线

## 原文存档

## 相关实体

- [bagel — fleet 级 secret scanning 守护开发工作站](https://github.com/QianJinGuo/wiki-public/blob/main/entities/bagel-fleet-secret-scanning-dev-workstation-2026.md)
- [MOC](https://github.com/QianJinGuo/wiki-public/blob/main/moc/security-privacy-landscape.md)
→ [原文存档](https://www.blackhillsinfosec.com/auditing-gitlab-the-ci-cd-kill-chain/)

---
