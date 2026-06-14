# Prashant Raj — AI Systems Engineer

**Building AI systems that can justify their decisions under audit scrutiny.**

I work at the intersection of AI capabilities and enterprise accountability — systems that don't just produce output, but prove *why* they produced it.

---

## What I Build

- **Decision Audit Engines** — Every LLM call logged with reasoning chains, confidence scores, SHA-256 hash-chained records, and auto-escalation for low-confidence decisions
- **Natural Language → SQL** — Schema introspection, SQL generation, read-only safety validation, live query execution
- **Code Review Automation** — GitHub App that reviews every PR: bugs, security issues, performance problems
- **Meeting Intelligence** — Audio → transcript → action items with owners → decisions → email summary
- **Code Evaluation** — Multi-model AI scoring across correctness, performance, and edge case handling

---

## Featured Projects

### [decision-audit-engine](https://github.com/theprashantdev/decision-audit-engine)
[![CI](https://github.com/theprashantdev/decision-audit-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/theprashantdev/decision-audit-engine/actions/workflows/ci.yml)

Production-grade AI decision logging system. Every LLM call produces a traceable audit record: structured decision, confidence score, reasoning trace, SHA-256 hash chained to the previous entry, and automatic escalation when confidence falls below threshold.

`Python` `FastAPI` `SQLAlchemy` `OpenRouter` `PostgreSQL/SQLite`

---

### [smartmeet-ai](https://github.com/theprashantdev/smartmeet-ai)
[![CI](https://github.com/theprashantdev/smartmeet-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/theprashantdev/smartmeet-ai/actions/workflows/ci.yml)

AI meeting assistant. Upload any audio file → Whisper transcribes it → LLM extracts structured action items with owners, key decisions, and open questions → optional email summary to attendees.

`Python` `FastAPI` `OpenAI Whisper` `React` `OpenRouter`

---

### [codereview-bot](https://github.com/theprashantdev/codereview-bot)
[![CI](https://github.com/theprashantdev/codereview-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/theprashantdev/codereview-bot/actions/workflows/ci.yml)

GitHub App that automatically reviews every pull request. Uses GitHub App installation token auth, HMAC-verified webhooks, and an LLM to detect security vulnerabilities, bugs, performance issues, and style problems. Posts reviews with a quality score.

`TypeScript` `Node.js` `Express` `Octokit` `OpenRouter`

---

### [sqlmind](https://github.com/theprashantdev/sqlmind)
[![CI](https://github.com/theprashantdev/sqlmind/actions/workflows/ci.yml/badge.svg)](https://github.com/theprashantdev/sqlmind/actions/workflows/ci.yml)

Natural language → optimized SQL. Connects to any database, reads the schema, generates a correct SELECT query, validates it is read-only, executes it, and returns results. Write operations are blocked at the safety layer before reaching the database.

`Python` `FastAPI` `SQLAlchemy` `OpenRouter` `PostgreSQL/SQLite`

---

### [codevault-ai](https://github.com/theprashantdev/codevault-ai) · [Live Demo ↗](https://codevault-ai-nu.vercel.app/)

AI code evaluator. Paste any code snippet, get scored 0–100 on correctness, performance, and edge case handling with visual score bars and an AI feedback summary.

`HTML` `Vanilla JS` `OpenRouter`

---

## Tech Stack

| Layer | Tools |
|---|---|
| Languages | Python 3.11 · TypeScript · JavaScript · SQL |
| AI/ML | OpenRouter API · OpenAI Whisper · GPT-4o |
| Backend | FastAPI · Node.js · Express |
| Frontend | React · Vanilla JS |
| Databases | PostgreSQL · SQLite · MySQL |
| DevOps | GitHub Actions · Docker · Vercel |
| Testing | pytest · pytest-asyncio · Jest · ts-jest |

---

## How I Work

- **Tests run in CI** — every project has a CI pipeline and a test suite that runs without external services
- **Async-safe** — no blocking calls inside async handlers; Whisper runs in an executor, SQL runs via asyncpg
- **Fail-fast on misconfiguration** — missing env vars crash at startup with a clear message, not silently at runtime
- **Safety layers** — SQLMind blocks all write operations; codereview-bot verifies every webhook signature with HMAC
- **Dockerized** — every backend ships with a Dockerfile

---

## Connect

**GitHub:** [@theprashantdev](https://github.com/theprashantdev)  
**LinkedIn:** [linkedin.com/in/theprashantdev](https://linkedin.com/in/theprashantdev)  
**Location:** Patna, Bihar, India

---

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=theprashantdev&color=00e5ff&style=flat-square&label=Profile+Views" />
</div>
