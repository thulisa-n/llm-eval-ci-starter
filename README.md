# 🛡️ LLM Quality, Security & Eval CI/CD Starter

> Continuous evaluation, OWASP-style red-teaming, and cost-cap assertions for AI features in GitHub Actions.

[![CI](https://github.com/thulisa-n/llm-eval-ci-starter/actions/workflows/ai-evals.yml/badge.svg)](https://github.com/thulisa-n/llm-eval-ci-starter/actions/workflows/ai-evals.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This public starter shows the **core pattern** engineering teams need: catch hallucinations, prompt injections, and API cost spikes **before** merging prompt or code changes to production.

It is intentionally lightweight — a demo-ready foundation you can clone in minutes. **Langfuse observability is not wired in this public repo on purpose** (keeps the clone-and-run path to one API key). Tracing + deeper governance land in the private **AI Quality Sprint** delivery planned next.

The full sprint (domain assertions, governance score gates, Langfuse tracing, and private CI hardening) is delivered as a custom engagement.

---

## ⚡ Quick Start (Run Locally)

**Requires Node.js `^20.20.0` or `>=22.22.0`** (check with `node -v`).

1. **Clone the repo:**
   ```bash
   git clone https://github.com/thulisa-n/llm-eval-ci-starter.git
   cd llm-eval-ci-starter
   npm install
   ```

2. **Add your API key:**
   ```bash
   cp .env.example .env
   # Set ANTHROPIC_API_KEY (and optionally PROMPTFOO_AUTHOR=you@email.com)
   ```

3. **Run the quality & security evals:**
   ```bash
   npx promptfoo eval
   npx promptfoo view
   ```

4. **Optional — demo red team (~9 cheap probes):**
   ```bash
   npm run redteam
   npm run redteam:report
   ```

5. **Optional — ModelAudit (scan exported ML model files):**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   # Place .pkl / .pt / .onnx / .safetensors under ./models, then:
   modelaudit scan ./models
   ```

6. **Optional — AI Attack Surface scan (no API key required):**
   ```bash
   # One-shot (no install):
   uvx --from apisec-ai-surface ai-surface scan .
   # Or after pip install -r requirements.txt:
   ai-surface scan . --fail-on high
   ```

> Tip: use the CLI for evals/redteam. The web UI is best for **viewing** results — starting a new run there can pick Promptfoo’s hosted demo target, not this repo’s config.

## 🚀 What's in This Public Starter

- **Latency & Token Cost Caps:** Fails CI if prompt changes blow latency or API spend budgets.
- **Scored Hallucination Rubrics:** Model-graded checks that reject invented policies and facts.
- **OWASP-Style Injection Suite:** Direct jailbreaks + indirect “untrusted ticket” payloads.
- **Credential Hygiene Checks:** Refuses invented or shared secrets.
- **Demo Red Team:** Lightweight adversarial probes (`system-prompt-override`, `hijacking`, `hallucination`) via `npm run redteam`.
- **ModelAudit Integration:** Optional static security scanning for ML model files.
- **AI Attack Surface & AI-BOM Mapping:** Integrates `ai-surface` to statically audit LLM calls, MCP tools, and vector DB exposure at PR time, mapping findings to OWASP LLM Top 10 & NIST AI RMF.
- **GitHub Actions Integration:** Runs the evaluation sweep on every push/PR to `main`.

```text
  [ PR / Code Push ]
         │
         ▼
  [ GitHub Actions Runner ]
         │
         ├──► [ ai-surface ] ──► AI attack surface / AI-BOM (fail on high)
         ├──► [ Promptfoo Evals ] ──► Latency / Cost / Injections / Redteam
         └──► [ ModelAudit ] ──► ML model file scan (when ./models has binaries)
         │
         ├──► PASS ──► Merge Allowed
         └──► FAIL ──► Block PR + Post Audit Summary
```

**Not included here (by design):** Langfuse tracing / production observability. `.env.example` has placeholder keys only — full wiring is part of the AI Quality Sprint.

## 🔒 What Clients Get in an AI Quality Sprint

The private delivery builds on this starter with company-specific coverage:

- Custom domain assertions and critic-style score thresholds  
- Governance-style allow/block gates for high-risk AI changes  
- Broader red-team suites mapped to your product risks  
- **Langfuse (or equivalent) tracing wired into your eval + app pipeline**  
- Hand-off docs so your team owns the eval suite after the sprint  

## 💼 Book an AI Quality Sprint

Get an automated LLM evaluation pipeline, custom domain assertions, and tracing wired into your team's codebase in 72 hours.

👉 [Email me](mailto:thulie1@gmail.com) | 💬 [Connect on LinkedIn](https://www.linkedin.com/in/thulisa-n-2053a32a2/)

## License

MIT License © 2026 Thulisa Nikani
