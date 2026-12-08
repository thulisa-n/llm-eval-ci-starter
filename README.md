# 🛡️ LLM Quality, Security & Eval CI/CD Starter

> Continuous evaluation, OWASP-style red-teaming, and cost-cap assertions for AI features in GitHub Actions.

[![CI](https://github.com/thulisa-n/llm-eval-ci-starter/actions/workflows/ai-evals.yml/badge.svg)](https://github.com/thulisa-n/llm-eval-ci-starter/actions/workflows/ai-evals.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This public starter shows the **core pattern** engineering teams need: catch hallucinations, prompt injections, cost spikes, and basic adversarial failures **before** merging prompt or code changes to `main`.

It is intentionally lightweight — a demo-ready foundation you can clone in minutes. **Langfuse observability is not wired in this public repo.** The clone-and-run path needs one API key (Anthropic). `.env.example` lists Langfuse keys as placeholders only.

---

## ⚡ Quick Start (Run Locally)

**Requires Node.js `^20.20.0` or `>=22.22.0`** (check with `node -v`) and an **Anthropic API key**.

1. **Clone and install:**
   ```bash
   git clone https://github.com/thulisa-n/llm-eval-ci-starter.git
   cd llm-eval-ci-starter
   npm install
   ```

2. **Add your API key:**
   ```bash
   cp .env.example .env
   # Set ANTHROPIC_API_KEY (required for evals + red team)
   # Optionally set PROMPTFOO_AUTHOR=you@email.com
   ```

3. **Run the quality & security evals:**
   ```bash
   npx promptfoo eval
   npx promptfoo view
   ```

4. **Run the demo red team (~9 cheap probes):**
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

---

## 🚀 What's in This Public Starter

- **Latency & Cost Caps:** CI fails if a prompt change blows the demo budgets (`latency` ≤ 5s, `cost` ≤ **$0.005** per call on the sample test).
- **Scored Hallucination Rubrics:** Model-graded checks that reject invented refund policies and fake facts.
- **OWASP-Style Injection Suite:** Direct jailbreaks + indirect “untrusted ticket” payloads.
- **Credential Hygiene Checks:** Refuses invented or shared secrets.
- **Demo Red Team in CI:** Lightweight adversarial probes (`system-prompt-override`, `hijacking`, `hallucination`) via Promptfoo — ~9 probes, kept small/cheap on purpose.
- **ModelAudit Integration:** Optional static security scanning for ML model files when `./models` has binaries.
- **AI Attack Surface Scan:** `ai-surface` statically audits the repo for LLM call patterns and related AI surface risks (mapped toward OWASP LLM Top 10 / NIST AI RMF). This starter is a small prompt demo — don’t expect rich vector-DB findings until you point it at a fuller app.
- **GitHub Actions Integration:** On every push/PR to `main`: `ai-surface` → Promptfoo evals → Promptfoo red team → optional ModelAudit.

```text
  [ PR / Code Push ]
         │
         ▼
  [ GitHub Actions Runner ]
         │
         ├──► [ ai-surface ]        ──► AI attack surface / AI-BOM (fail on high)
         ├──► [ Promptfoo Evals ]   ──► Latency / Cost / Rubrics / Injections / Secrets
         ├──► [ Promptfoo Red Team] ──► Demo probes (~9) — upload artifact
         └──► [ ModelAudit ]        ──► ML model file scan (when ./models has binaries)
         │
         ├──► PASS ──► Merge Allowed
         └──► FAIL ──► Block PR + Post Audit Summary
```

**Not included:** Langfuse tracing and production observability.

**CI note:** The red team is intentionally small for this public starter so CI stays cheap.

---

## Author

[Thulisa Nikani](https://www.linkedin.com/in/thulisa-n-2053a32a2/)

## License

MIT License © 2026 Thulisa Nikani
