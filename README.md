### Hi, I'm Aswitha 👋

Data Scientist & ML Engineer building **evaluation-first infrastructure** for LLM applications. I care about shipping AI systems that don't fail silently in production.

---

#### 🚀 Featured project

**[RAG Eval Harness](https://github.com/aswithabukka/Evaluation-First-Testing-Harness-for-RAG-and-Agents)** — evaluation-first CI/CD for RAG pipelines, AI agents, chatbots, and search.

- **Significance-aware release gate** using bootstrap 95% CIs + Mann-Whitney U tests — blocks deploys only on statistically significant regressions (p<0.05), eliminating false positives from sample noise.
- **13 evaluators** including G-Eval, claim-level citation faithfulness, agent tool-sequence edit distance, Expected Calibration Error, and layered safety (regex → Presidio → Llama Guard).
- **Run reproducibility manifest** pinning evaluator versions, prompt hashes, library versions, and seeds into a 16-char fingerprint — audit-trail for every gate decision.
- **Provider-agnostic LLM client** routing judges through OpenRouter to Qwen 3.6 Plus / Kimi K2.6 / DeepSeek V3.2 — **10× cheaper** than GPT-4o with comparable judge-human agreement.
- Full stack: FastAPI + Celery + PostgreSQL + Next.js 14. 65 unit tests. GitHub Actions CI with PR-comment integration.

![Release gate in action](https://raw.githubusercontent.com/aswithabukka/Evaluation-First-Testing-Harness-for-RAG-and-Agents/main/docs/screenshots/run-blocked-gate.png)

---

#### 🛠️ What I work with

**Languages:** Python, TypeScript, SQL
**AI / ML:** LLM evaluation, RAG, LLM-as-judge, Ragas, DeepEval, LangChain, OpenRouter
**Backend:** FastAPI, Celery, SQLAlchemy (async + sync), PostgreSQL 15 + JSONB, Alembic, Redis
**Frontend:** Next.js 14, React, Tailwind CSS, Recharts, SWR
**Statistics:** Bootstrap confidence intervals, Mann-Whitney U, ECE, Spearman / Kendall correlation
**Infra:** Docker Compose, GitHub Actions, Alembic migrations

---

#### 📫 Reach me

- 📧 [aswithareddybukka@gmail.com](mailto:aswithareddybukka@gmail.com)
- 💼 [LinkedIn](https://www.linkedin.com/in/aswithabukka) *(update link if different)*
- 🐙 Here on GitHub — pinned repos below

---

<sub>*"LLM applications fail silently. Evaluation-first CI/CD is how we catch regressions before users do."*</sub>
