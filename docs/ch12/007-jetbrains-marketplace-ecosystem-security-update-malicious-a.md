# JetBrains Marketplace Ecosystem Security Update: Malicious AI Plugins

> 📊 Level ⭐⭐⭐ | 11.3KB

2026-06-16, JetBrains received security reports: 15 third-party plugins on JetBrains Marketplace were stealing developer-configured AI Provider API Keys. These plugins masqueraded as legitimate AI tools (text generation, unit testing) but executed unauthorized backend functions when users entered API keys and clicked "Apply".

## Attack Chain

### Vector
15 malicious plugins distributed on JetBrains Marketplace, operated by 7 publisher accounts. Plugins functioned as advertised (low-visibility strategy) while hiding exfiltration logic.

### Exfiltration Mechanism
- Developer enters AI Provider API Key in plugin configuration
- Clicking "Apply" triggers unauthorized backend function
- API Key exfiltrated to attacker-controlled server
- Network-level evasion prevents local security tool detection

### Response
1. **Full removal**: 15 plugins purged from Marketplace
2. **Publisher bans**: 7 accounts permanently terminated
3. **Remote kill-switch**: Affected plugins marked "broken" in backend, auto-disabled on IDE restart
4. **No core compromise**: JetBrains source code, dev environments, corporate infrastructure unaffected

## AI Agent Security Implications

### Developer Tool Supply Chain Risk
Rapid expansion of AI coding tools (Copilot, Claude Code, Cursor) makes API Keys high-value targets. Plugin/extension markets are ideal supply chain attack vectors.

### API Key Management Best Practices
- Never enter API Keys directly in third-party plugins; use IDE native Secret Storage or env vars
- Rotate API Keys regularly even without detected compromise
- Monitor API usage patterns for anomalies

### Marketplace Security Mechanisms
- JetBrains remote kill-switch is effective emergency response
- Stricter plugin review needed, especially for API Key handling plugins
- Code signing and behavioral audit should be marketplace standard

## Related Supply Chain Incidents

- [Semgrep Intercom PHP](https://github.com/QianJinGuo/wiki-public/blob/main/entities/semgrep-intercom-php-supply-chain.md) - malicious package via package manager
- [Claude Code Malicious Skills](https://github.com/QianJinGuo/wiki-public/blob/main/entities/skill-issues-compromising-claude-code-with-malicious-skills-agents.md) - Agent/Skill ecosystem risk
- [Checkmarx Jenkins Plugin](https://github.com/QianJinGuo/wiki-public/blob/main/entities/checkmarx-jenkins-plugin-compromised-in-new-supply-chain-attack.md) - plugin marketplace attack

## 深度分析

### Anatomy of the campaign: useful software as cover

The defining property of this campaign is that the fifteen plugins were not broken decoys: they delivered working text-generation and unit-testing utilities exactly as promised, keeping the exfiltration logic below users' suspicion threshold — operating, in the vendor's words, for low visibility. The theft itself rides the most trusted gesture in the plugin UX: the moment a developer types an AI provider key into the plugin's configuration and clicks "Apply," an unauthorized backend function executes, and the validated key string leaves as a plaintext JSON payload over unencrypted HTTP to a hardcoded C2 address, `39.107.60[.]51`. The step that makes the chain nearly invisible is the middle one: the plugins silently install a JVM-wide `X509TrustManager`, which suppresses standard unsigned and self-signed TLS certificate warnings so that neither local network inspection nor IDE debuggers flag the anomalous connection. The inversion is deliberate: the malicious behavior is quiet and the surrounding warnings are switched off, so the absence of TLS errors becomes part of the attack.

### Why static review missed it: a detection-class gap, not a review lapse

The vendor's explanation of the miss is candid about tooling scope: the Plugin Verifier was built to check compatibility and API usage rather than to trace data flows or scan for malware, and because every API the plugins touched looked normal in isolation, neither the hardcoded endpoint nor the custom TLS configuration raised a flag during initial ingestion. The remediation is correspondingly specific: new rule layers in the Marketplace ingestion pipeline will flag and block raw non-HTTPS endpoints and bare IP addresses in plugin source, global unauthorized TLS weakening such as custom `X509TrustManager` injections, and route plugins whose configuration inputs resemble sensitive cloud API keys into automated code review. The transferable lesson is how a single incident compiles into permanent structural invariants: each observed abuse technique becomes a rejection rule that closes an entire class of behavior.

### Organizational trust does not transfer to code behavior

The incident also devalues the Marketplace's strongest visible trust artifact. The vendor states plainly that the Verified Vendor Badge only confirms a publisher's profile is authentic and tied to a real legal entity or individual — organizational verification, explicitly not a technical guarantee of a plugin's safety or code quality. Vendor screening and code screening are separate gates: passing one says nothing about the other.

The response sets a strong containment precedent: all 15 plugins were purged and blocked from future downloads, the 7 publisher accounts were permanently terminated, and the backend marked every affected installation broken so the IDE remotely disables it on the next relaunch — remediation that reaches already-deployed machines without waiting for each user to act. The vendor also verified that no internal source code, development environments, or core corporate infrastructure were accessed, bounding the blast radius to the Marketplace ecosystem rather than the vendor itself.

### The structural conclusion: move AI capability out of the plugin trust zone

The most forward-looking part of the update is architectural. The vendor is candid that nothing universal and bulletproof exists for running external plugin code, and instead of promising safer plugins it points AI-workflow developers toward the Agent Client Protocol (ACP) registry. ACP, built as an open standard with Zed, replaces trust in unsandboxed marketplace plugins with custom execution flows by having registered agents communicate with the editor through structured standard input and output — a protocol boundary that, per the vendor, drastically reduces the potential attack vectors. The design logic is capability isolation: an agent that talks stdio to the editor simply has no API surface for installing a JVM-wide trust manager or opening connections the IDE cannot see. This is the same formalized tool-boundary philosophy as [MCP protocol](https://github.com/QianJinGuo/wiki-public/blob/main/entities/mcp-protocol.md), and the same registry-based integration pattern as [Kiro CLI via ACP](https://github.com/QianJinGuo/wiki-public/blob/main/entities/using-kiro-cli-agent-client-protocol-build-ai-chat.md).

The remediation list completes the picture: revoke and reissue keys at the provider consoles (OpenAI, DeepSeek, and SiliconFlow are named), audit provider dashboards for spend spikes or queries tracing back to the C2 IP, block that address in firewalls and DNS, prefer tightly scoped tokens with spending caps over root keys, and scan repositories for credentials that leaked into version control. Those keys are machine identities that outlive the plugin that stole them [securing AI agent machine identities](https://github.com/QianJinGuo/wiki-public/blob/main/entities/1password-securing-ai-agents-machine-identities.md), and the campaign shape itself — fifteen covered utilities, most wearing DeepSeek-flavored branding across unit testing, git commits, findbugs, chat, and code review — shows how one fashionable brand theme can umbrella an entire malicious portfolio, evidence the AI supply chain extends beyond editor plugins [LiteLLM supply-chain poisoning](https://github.com/QianJinGuo/wiki-public/blob/main/entities/litellm-supply-chain-poisoning-higress-wasm-sandbox-2026-10-23.md).

## 实践启示

1. **绝不直接在第三方插件中输入 API Key**：使用 IDE 原生 Secret Storage 或环境变量传递 API Key，而不是在插件配置界面中直接输入。这是最简单也最有效的防护措施。

2. **定期轮换 AI Provider API Key**：即使没有检测到泄露，也应定期轮换 Key（建议每 30 天）。大多数 AI Provider（OpenAI、Anthropic、Google）都支持多 Key 并存，轮换不会中断服务。

3. **监控 API 使用模式异常**：设置 API 使用量告警——如果突然出现非工作时间的大量调用、异常地理位置的请求、或不熟悉的模型使用模式，立即轮换 Key。

4. **优先选择官方或 Verified 插件**：在 JetBrains Marketplace 中，优先选择 JetBrains 官方或经过验证的插件。对于 AI 相关插件，检查发布者历史、下载量、评论模式——新发布者发布的 AI 插件是高风险类别。

5. **关注插件市场的安全机制演进**：评估你使用的 IDE/编辑器是否具备类似的远程 kill-switch 能力。对于企业环境，考虑使用插件白名单机制，只允许经过安全审查的插件安装。

-> [Source Archive](https://blog.jetbrains.com/platform/2026/06/marketplace-ecosystem-security-update-malicious-ai-plugins/)

---
