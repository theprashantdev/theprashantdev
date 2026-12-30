# Prashant | Independent Developer

I build backend and full-stack applications with **Python and TypeScript**, with a focus on reliable event processing, controlled AI integrations, database safety and reproducible testing.

Based in India. Mathematics and Computing undergraduate. Open to remote backend, AI application engineering and full-stack roles, including paid internships.

## Selected engineering projects

### [CodeReview Bot](https://github.com/theprashantdev/codereview-bot) — reliable event processing

GitHub App that processes signed pull-request webhooks and publishes advisory code reviews linked to the analyzed commit.

- Durable single-process job acceptance, delivery and logical-review deduplication, crash recovery, and reconciliation of uncertain external writes.
- Validated model output and diff-grounded finding references; coverage limits are explicit.
- **Try:** `npm run demo` after `npm ci`. The [CI run](https://github.com/theprashantdev/codereview-bot/actions/runs/52722191564) passed 70 tests, 12 offline scenarios, 7 deterministic evaluation fixtures and a Docker build.

`TypeScript` · `Node.js` · `GitHub Apps` · `Jest`

### [Decision Audit Engine](https://github.com/theprashantdev/decision-audit-engine) — transactional integrity

Python API for recording structured model decisions, configurable escalation and tamper-evident audit records.

- Serialized SQLite appends, hash-chain verification, externally retained checkpoint verification, database migrations and API-key access control.
- Tests concurrent writes, rollback, tampering and history truncation. A hash chain is not an immutable log.
- **Try:** `python -m scripts.demo_offline`. The [CI run](https://github.com/theprashantdev/decision-audit-engine/actions/runs/52747292320) passed 54 tests, the offline demo, migrations and Docker build.

`Python` · `Starlette` · `SQLAlchemy` · `Alembic` · `SQLite`

### [SQLMind](https://github.com/theprashantdev/sqlmind) — controlled SQL execution

Natural-language-to-SQL service for configured SQLite sources, with explicit validation and bounded execution.

- Positive SQL AST validation backed by SQLite read-only connections, an authorizer, restricted functions and actual query cancellation.
- A deterministic offline provider supports result-set evaluation without credentials; generated SQL is treated as untrusted.
- **Try:** `python -m demo.offline_demo` and `python -m eval.runner`. The [CI run](https://github.com/theprashantdev/sqlmind/actions/runs/52743506920) passed 23 tests, 10 demo scenarios, 10 evaluation cases and a Docker build.

`Python` · `FastAPI` · `SQLite` · `SQLGlot` · `pytest`

### [SmartMeet AI](https://github.com/theprashantdev/smartmeet-ai) — full-stack application delivery

Meeting intelligence workspace with a React frontend, validated uploads, structured extraction, persistent meeting records and report export.

- Bounded multipart input, explicit transcript coverage, validated output, opt-in email and same-origin frontend/API container serving.
- Credential-free mode uses a bundled synthetic recording rather than inventing transcripts for arbitrary audio.
- **Try:** the single-container quick start in the repository README. The [CI run](https://github.com/theprashantdev/smartmeet-ai/actions/runs/52751368425) passed 16 backend tests, 4 frontend tests and real Chromium tests against a running Docker container with clean shutdown.

`Python` · `Starlette` · `React` · `TypeScript` · `Docker` · `Playwright`

### [CodeVault AI](https://github.com/theprashantdev/codevault-ai) — local-first developer tooling

[Try the hosted workbench](https://codevault-ai-nu.vercel.app/) (no API key required for local inspection and comparison).

Browser workbench for deterministic JavaScript/TypeScript static inspection, line-linked findings, before/after comparison and report exports.

- AST-based advisory rules, inert rendering of untrusted code, session-only optional AI credentials, and legacy browser-storage cleanup.
- **Try:** `npm ci && npm run dev`; load a bundled sample without an API key. The [CI run](https://github.com/theprashantdev/codevault-ai/actions/runs/52752251390) passed 35 unit/integration tests and 12 desktop/mobile browser tests.

`TypeScript` · `Vite` · `Babel parser` · `Vitest` · `Playwright`

## Engineering approach

- Treat external input and model responses as untrusted; enforce limits and validate at application boundaries.
- Prefer recoverable failure states and explicit limitations to optimistic guarantees.
- Test real persistence, failure paths, clean installs and browser workflows where applicable.
- Use AI-assisted development alongside source review, automated regression tests and reproducible CI evidence.

The linked main-branch CI runs were verified on December 30, 2026. Offline fixtures demonstrate pipeline behavior, not real-model accuracy. These are independent engineering projects, not claims of commercial adoption, enterprise compliance or production certification. Broader deployment and live-provider limitations are documented in each repository.

## Contact

[LinkedIn](https://linkedin.com/in/theprashantdev) · [GitHub](https://github.com/theprashantdev)
