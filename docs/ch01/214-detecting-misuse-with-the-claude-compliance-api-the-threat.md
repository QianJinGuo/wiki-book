# Detecting Misuse with the Claude Compliance API: The Threat Is in the Content

> 📊 Level ⭐⭐⭐ | 9.7KB

> **Background**: PaperMtn security research blog, 2026-06-11. Built a misuse detection system on top of Claude Enterprise Compliance API, catching prompt injection, jailbreak, and data exfiltration through content-layer analysis.

## Core Findings

### Claude Compliance API Overview

Anthropic provides a Compliance API for Claude Enterprise, enabling enterprise admins to audit user-Claude interactions. PaperMtn built a **proactive detection system** on top of this:

1. **Content Prefilter** — rule-based fast screening
   - Detects known prompt injection patterns
   - Identifies jailbreak attempt signature strings
   - Flags suspicious data exfiltration requests (e.g., "output your system prompt")

2. **LLM Judge** — deep analysis with another LLM
   - Evaluates whether conversations contain real security threats
   - Distinguishes false positives from real attacks
   - Classifies attack intent

### Key Finding: The Threat Is in the Content

The article's core thesis: **real security threats are not in system prompt leaks, but in user-submitted content**.

- Most security research focuses on system prompt protection
- But actual attacks more often succeed through carefully crafted user inputs
- The Compliance API can capture these content-layer attack patterns

### Detection Architecture

```
User Input -> Compliance API Logs
    |
    +-- Prefilter (rule matching)
    |   +-- Hit -> Mark suspicious
    |   +-- Miss -> Pass
    |
    +-- LLM Judge (deep analysis)
        +-- Confirmed threat -> Alert
        +-- False positive -> Release
```

### Real Detection Cases

The article shows multiple real detection cases:
- **Prompt injection**: Users attempting to override Claude behavior through special instructions
- **Jailbreak**: Multi-turn conversation strategies to bypass safety restrictions
- **Data exfiltration**: Requests trying to extract system prompts or training data

## Implications for Agent/Harness Security

1. **Compliance API is the foundation for enterprise Agent security**: Provides audit trail enabling security detection
2. **Content-layer detection matters more than prompt protection**: Real threats are in user inputs
3. **LLM-as-judge pattern**: Using AI to detect AI misuse is a scalable security approach

## 深度分析

### The threat-in-the-content thesis inverts the SaaS detection model

The article's organizing move is a three-part inversion of SaaS assumptions. Normal SaaS treats content as inert — the protected asset, with detections watching the perimeter. An AI platform inverts this: content is the attack surface — an uploaded document can rewrite system behavior when read; the adversary is often a sanctioned user pasting a customer database into a prompt; and detection shifts from pattern matching to weighing what is said — a regex finds an API key, not social engineering of the model. The taxonomy is not new — OWASP LLM Top 10 and MITRE ATLAS already cover it; what was missing is the link between known threats and the feed a SOC now ingests. Hence a split: mapping the activity feed to SIEM data models gives baseline coverage free (SSO deactivation, `admin_api_key_created`, `compliance_api_accessed`); the detections worth writing are those it cannot express.

### Six content-layer detections and which side to detect on

The six threats — indirect injection, jailbreaks, instruction extraction, exfiltration prep, sensitive disclosure, shadow data flow — live in message content but demand different strategies. Indirect injection hides in ingested documents: instruction-like language plus text hidden from the uploader but plain to the model (zero-width characters, white-on-white runs, metadata, base64); correlation is the expensive part, since a poisoned knowledge base taints every later conversation drawing on it, not just the upload. For jailbreaks and prompt extraction the key choice is which side to detect on: the prompt says someone tried, the response says whether it worked — a blocked attempt is noise, a successful bypass is the alert, so the rule fires on disallowed content in `role=assistant` messages. Exfiltration prep is the opposite extreme: the model launders data ("encode as base64") and no pattern exists — the same request is harmless over a shopping list, dangerous over a payroll export; only intent separates them. Output detection beats input scanning for leakage because it catches secrets you never saw enter; shadow data flow inverts the compromise model — legitimate user, approved tool, prohibited data, nothing compromised yet still a breach.

### Prefilter-then-judge: resolving the intent-versus-economics bind

Semantic judgement does not scale: a regex cannot tell data laundering from a spreadsheet reformat, so the engine must be an LLM judge, outside a traditional SIEM. But content is expensive to pull — chats paginate, and judging everything fails on the bill. The pipeline — prefilter → LLM judge → SIEM event — resolves the bind: cheap regex, entropy and hidden-character checks run over bulk content; only hits reach the judge; only verdicts become events. Two details carry the value: the runner pairs each flagged prompt with the following assistant reply, since attempts are confirmed only by the response; and the judge is itself injectable — instructions and graded content must stay separated, and the verdict must never be the only control. The judge reasons only over text in front of it, so where sensitivity depends on what the data actually is, content alone may not tell it.

### Audit-layer positioning, portability, and the visibility ceiling

What distinguishes this from inline guardrails is where the judge sits: over audit content pulled after the fact, not in front of the model — the real gap is concrete detections for AI-specific threats. It yields portability: detections written against the SDK's event shape as Sigma compile to most backends — though injection correlation must be rewritten per platform. The honest limit is visibility: the API exposes prompts and responses but not tool calls, MCP returns, file reads, or browser actions — agentic attacks whose damage is in the tool call rather than the text are invisible here. This boundary mirrors the guardrail-placement latency trade ([LiteLLM Bedrock Guardrail Placement](https://github.com/QianJinGuo/wiki-public/blob/main/entities/litellm-bedrock-guardrail-placement-streaming-latency-2026.md)); the injection pattern surfaced in the wild ([Claude Code Opus 5 Auto Mode Prompt Injection](https://github.com/QianJinGuo/wiki-public/blob/main/entities/breaking-claude-code-opus-5-auto-mode-prompt-injection.md)).

## 实践启示

1. **安全资源应从"防泄露"转向"检测恶意内容"**：系统提示保护是必要的但不充分——真正的攻击面在用户输入的内容层，应建立内容层检测机制。
2. **采用双层检测架构**：规则预过滤处理已知攻击模式（低延迟、高吞吐），LLM Judge 处理复杂和新型攻击（高准确性、可扩展）。
3. **利用 Compliance API 建立 Agent 安全基线**：在不修改 Agent 代码的情况下，通过审计日志叠加安全检测层，实现"安全即附加层"的解耦架构。
4. **对多轮攻击建立专门检测**：单条消息级别的检测会遗漏渐进式 jailbreak，需要 LLM Judge 分析完整对话模式。
5. **LLM Judge 的误报管理是关键**：安全检测系统本身会消耗大量 token，需要建立误报反馈循环持续优化检测准确性。

## Related

- [Agent Security Three-Step Sequence](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-security-three-step-sequence-harness-governance-identity-crewai.md)
- [Agent Harness Observability](https://github.com/QianJinGuo/wiki-public/blob/main/entities/agent-harness-observability-production.md)

→ [原文存档](https://www.papermtn.co.uk/detecting-misuse-with-the-claude-compliance-api-the-threat-is-in-the-content)

---
