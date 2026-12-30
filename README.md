# Prashant

Independent developer building reliable backend systems, controlled AI integrations, and developer tooling with **Python** and **TypeScript**.

Based in India · Mathematics and Computing undergraduate · Open to remote backend, AI application engineering, and full-stack roles (including paid internships).

[LinkedIn](https://linkedin.com/in/theprashantdev) · [GitHub](https://github.com/theprashantdev)

---

## Flagship Project

### [CodeVault AI](https://github.com/theprashantdev/codevault-ai) — Local-first JS & TS static inspection workbench

**[Try the live workbench](https://codevault-ai-nu.vercel.app/)** · No API key required · Runs entirely in the browser

<a href="https://codevault-ai-nu.vercel.app/">
  <img src="https://raw.githubusercontent.com/theprashantdev/codevault-ai/main/docs/media/demo-walkthrough.gif" alt="CodeVault AI live walkthrough showing local JavaScript inspection, line-linked AST findings, warning filtering, and before/after diff comparison" width="760" />
</a>

- Parses JavaScript (ES/JSX) and TypeScript (TS/TSX) locally with `@babel/parser`, linking findings to exact `line:column` positions alongside before/after finding deltas and JSON/Markdown exports.
- Treats submitted code and optional consent-gated OpenRouter responses as untrusted text (zero `innerHTML`, memory-only API key, zero persistent storage, explicit findings-truncation disclosure).
- **Stack:** `TypeScript` · `Vite` · `@babel/parser` · `Vitest` · `Playwright` · **Proof:** [source](https://github.com/theprashantdev/codevault-ai) · [main CI](https://github.com/theprashantdev/codevault-ai/actions/runs/52752251390)

---

## Engineering Projects

### [CodeReview Bot](https://github.com/theprashantdev/codereview-bot) — Reliable webhook event processing

GitHub App webhook receiver and background worker publishing advisory, commit-pinned `COMMENT` reviews grounded in visible diff hunks.

- Atomic single-node job storage (`FileJobStore`), HMAC-SHA256 ingress verification, delivery & logical-review deduplication, trusted `BOT_LOGIN` reconciliation, and `SIGKILL`-tested crash recovery.
- **Stack:** `TypeScript` · `Node.js` · `GitHub Apps` · `Zod` · `Jest` · `Docker`
- **Quick start:** `npm ci && npm run demo` · **Proof:** [main CI #52765794933](https://github.com/theprashantdev/codereview-bot/actions/runs/52765794933) (81 tests, 12 offline scenarios, 7 eval fixtures, Docker build)

### [SQLMind](https://github.com/theprashantdev/sqlmind) — Controlled read-only SQL execution

Natural-language-to-SQL service for allowlisted SQLite sources combining positive `sqlglot` AST validation with database-level read-only enforcement and real VM query cancellation.

- Rejects caller-supplied DB URLs, enforces default-deny SQLite `set_authorizer()`, cancels expensive queries via `set_progress_handler()`, caps `rows` response bytes from the first row, and ships a deterministic offline evaluation harness.
- **Stack:** `Python` · `FastAPI` · `SQLite` · `SQLGlot` · `pytest` · `Docker`
- **Quick start:** `python -m demo.offline_demo && python -m eval.runner` · **Proof:** [main CI #52765778672](https://github.com/theprashantdev/sqlmind/actions/runs/52765778672) (31 tests, 10 demo scenarios, 10 eval cases, `pip-audit`, Docker build on Python 3.14)

### [Decision Audit Engine](https://github.com/theprashantdev/decision-audit-engine) — Tamper-evident decision logging

Python API for structured decision recording, explicit escalation thresholds (honoring `0.0`), serialized SQLite SHA-256 hash chaining, and externally retained checkpoint verification.

- Constant-time API-key auth, strict JSON and provider schema validation, privacy-minimized prompt digests by default, and Alembic migrations tested against rollback and history truncation.
- **Stack:** `Python` · `Starlette` · `SQLAlchemy` · `Alembic` · `SQLite` · `Docker`
- **Quick start:** `python -m scripts.demo_offline` · **Proof:** [main CI #52747292320](https://github.com/theprashantdev/decision-audit-engine/actions/runs/52747292320) (54 tests, migration cycle, offline demo, `pip-audit`, Docker build)

### [SmartMeet AI](https://github.com/theprashantdev/smartmeet-ai) — Full-stack meeting intelligence workspace

React + Starlette single-container workspace with bounded audio uploads, SHA-256-matched offline sample playback, strict structured extraction, transcript coverage disclosure, and Markdown/JSON export.

- Deletes temp files in `finally`, keeps unknown owners/deadlines as *Not stated*, rejects arbitrary audio in offline mode instead of inventing transcripts, and disables email in unauthenticated demo mode.
- **Stack:** `Python` · `Starlette` · `React` · `TypeScript` · `Playwright` · `Docker`
- **Proof:** [main CI #52751368425](https://github.com/theprashantdev/smartmeet-ai/actions/runs/52751368425) (16 backend tests, 4 frontend tests, Chromium E2E against live container, clean `SIGTERM` exit `0`)

---

## How I Build

- Treat external inputs and LLM outputs as untrusted: enforce explicit bounds, strict schemas, and safe rendering at boundaries.
- Prefer recoverable failure states, real integration tests, and honest limitation notes over optimistic claims.
- Use AI-assisted development alongside direct source review, automated regression tests, and reproducible CI verification.

<sub>Main-branch CI runs above were verified on December 30, 2026. Offline modes test deterministic pipeline behavior, not real-model accuracy. Detailed limitations and live-provider boundaries are documented in each repository.</sub>

---

[LinkedIn](https://linkedin.com/in/theprashantdev) · [GitHub](https://github.com/theprashantdev)
