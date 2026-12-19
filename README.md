### Intius

Independent ML researcher — testing frontier AI models and building zero-bloat security and developer tooling for coding agents.

---

### Projects

* **[preagent-gate](https://github.com/intius/preagent-gate)** — Zero-dependency, fail-closed pre-agent security gate for CI coding agents ([GitHub Marketplace](https://github.com/intius/preagent-gate/releases/tag/v0.1.0), Node 24 Action + CLI).
  * Blocks workspace/PR config poisoning (CVE-2026-12537 class), symlink escapes, workflow script injection, and malicious MCP/hook/lifecycle changes with base-ref-pinned policy checks.
  * Strips invisible Unicode smuggling, bidi overrides, hidden HTML/CSS/Markdown, and role-delimiter escapes; wraps untrusted inputs in a CSPRNG nonce quarantine boundary; emits SARIF 2.1.0.
* **[Intius-AI-Research](https://github.com/intius/Intius-AI-Research)** — 20 evidence-backed research notes on small models, LoRA training, sparse likelihoods, memory, and modular reasoning, with controls and failure boundaries.

### Open Source

* **[pingdotgg/t3code#60261](https://github.com/pingdotgg/t3code/pull/60261)** (merged as `1731a16`) — Replaced `SELECT d.*` in `ScheduledTaskService.listWebhookDeliveries` with an explicit summary-column projection. Verified end-to-end across real T3 servers: **5.494 ms → 2.074 ms** RPC median (**−3.420 ms**) and **−99.27%** SQLite reader worker JSON bytes (`7.27 MB → 53.3 KB`).

---

[X (@kdnbmb)](https://x.com/kdnbmb)
