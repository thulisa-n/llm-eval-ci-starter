# 🛡️ LLM Quality, Security & Eval CI/CD Starter

> Continuous evaluation, OWASP red-teaming, and cost-cap assertions for AI features in GitHub Actions.

This public starter shows the **core pattern** engineering teams need: catch hallucinations, prompt injections, and API cost spikes **before** merging prompt or code changes to production.

It is intentionally lightweight — a demo-ready foundation you can clone in minutes. The full **AI Quality Sprint** (domain assertions, governance score gates, Langfuse tracing, and private CI hardening) is delivered as a custom engagement.

---

## ⚡ Quick Start (Run Locally)

**Requires Node.js `^20.20.0` or `>=22.22.0`** (check with `node -v`).

1. **Clone the repo:**
   ```bash
   git clone https://github.com/thulisa-n/llm-eval-ci-starter.git
   cd llm-eval-ci-starter
   npm install
   ```

2. **Add your API Key:**
   ```bash
   cp .env.example .env
   # Add your ANTHROPIC_API_KEY in .env
   ```

3. **Install ModelAudit (ML model file scanner):**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

4. **Execute the Evals:**
   ```bash
   npx promptfoo eval
   npx promptfoo view
   ```

   Optional — scan exported model files for security issues:
   ```bash
   # Place .pkl / .pt / .onnx / .safetensors under ./models first
   npx promptfoo scan-model ./models
   ```

## 🚀 What's in This Public Starter

- **Latency & Token Cost Caps:** Fails CI if prompt changes blow latency or API spend budgets.
- **Scored Hallucination Rubrics:** Model-graded checks that reject invented policies and facts.
- **OWASP-Style Injection Suite:** Direct jailbreaks + indirect “untrusted ticket” payloads.
- **Credential Hygiene Checks:** Refuses invented or shared secrets.
- **ModelAudit Integration:** Static security scanning for ML model files via Promptfoo (`pip install modelaudit`).
- **GitHub Actions Integration:** Runs the evaluation sweep on every push/PR to `main`.

## 🔒 What Clients Get in an AI Quality Sprint

The private delivery builds on this starter with company-specific coverage:

- Custom domain assertions and critic-style score thresholds  
- Governance-style allow/block gates for high-risk AI changes  
- Broader red-team suites mapped to your product risks  
- Observability (e.g. Langfuse) wired into your pipeline  
- Hand-off docs so your team owns the eval suite after the sprint  

## 💼 Book an AI Quality Sprint

Get an automated LLM evaluation pipeline, custom domain assertions, and tracing wired into your team's codebase in 72 hours.

👉 [Email me](mailto:thulie1@gmail.com) | 💬 [Connect on LinkedIn](https://www.linkedin.com/in/thulisa-n-2053a32a2/)

## License

MIT License © 2026 Thulisa Nikani
