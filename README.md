# Practice

Prompt


1. CLAUDE.md

# Hackathon AI Agent Starter (React + FastAPI + LangGraph)

## Mission
Build a local-first, production-grade AI Agent prototype in 5 hours using a strict two-phase delivery model (Phase 1 Core Demo MVP -> Phase 2 Hardening & Proof). Zero cloud SaaS lock-in; zero model training or fine-tuning.

## Stack
- **Backend:** Python 3.11+, FastAPI, Pydantic V2, LangGraph, SQLite, embedded ChromaDB.
- **Frontend:** React 19, Vite, TypeScript, Tailwind CSS v4 (`@tailwindcss/vite`), Lucide icons.
- **Quality & Safety:** Ruff (PEP 8 lint/format), MyPy (`ignore_missing_imports = true`), pytest, `tsc --noEmit`, Microsoft Presidio, optional local Arize Phoenix (`ENABLE_PHOENIX=true`).

## Repository Layout
- `data/` — Fixed-seed synthetic datasets (include 2–3 malformed rows for quarantine testing).
- `src/ingestion/` — Parsers, PII anonymization, malformed-record quarantine.
- `src/graph/` — Centralized LLM factory, typed state, circuit breakers, worker nodes, evaluator.
- `src/prompts/` — Externalized, versioned `.yaml` prompt templates (never hardcode prompts in Python).
- `src/tools/` — Bounded local SQLite-backed mock APIs.
- `src/security/` — Presidio + regex PII masker (initialized once at FastAPI startup), prompt injection guard, local Phoenix tracing.
- `src/api/` — FastAPI routes, RBAC checks, Pydantic V2 contracts.
- `frontend/` — React + Vite + TypeScript frontend (Presentation Layer ONLY).
- `docs/` — `ARCHITECTURE.md` (with Mermaid diagram) and `USER_GUIDE.md`.

## Core Commands
- Backend lint & types: `ruff check --fix src/ tests/ && ruff format src/ tests/ && mypy src/`
- Backend tests: `pytest -q`
- Frontend types & build: `cd frontend && npx tsc --noEmit && npm run build`
- Run API: `uvicorn src.api.main:app --reload --port 8000`
- Run UI: `cd frontend && npm run dev`

## Phased Execution Workflow
1. **Plan:** Read the problem statement, define 3 personas, deterministic safety triggers, and 1–2 non-obvious product differentiators in `docs/ARCHITECTURE.md`.
2. **Phase 1 (Core MVP):** Synthetic data, ingestion + quarantine, SQLite + ChromaDB, core LangGraph with rule-based fallback, mock APIs, FastAPI, and multi-role React UI with HITL + audit log. Run `/phase-gate` before proceeding.
3. **Phase 2 (Hardening & Proof):** Presidio PII masking, prompt injection tests, local Phoenix toggle, `scripts/benchmark.py` (Before vs. After metrics), and `docs/USER_GUIDE.md`. Run `/phase-gate` again.

2. .claude/settings.json

{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": [
      "Bash(ruff *)",
      "Bash(mypy *)",
      "Bash(pytest *)",
      "Bash(python *)",
      "Bash(uv *)",
      "Bash(uvicorn *)",
      "Bash(npm *)",
      "Bash(npx *)",
      "Bash(git status*)",
      "Bash(git diff*)",
      "Bash(git add *)",
      "Bash(git commit *)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./secrets/**)",
      "Bash(rm -rf *)",
      "Bash(git push --force*)"
    ]
  },
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/auto-lint.sh"
          }
        ]
      }
    ]
  }
}

3. .claude/rules/ui-rules.md

---
paths:
    - "frontend/**"
---
# React + Vite Presentation Layer Rules
- **Stack:** Vite + React + TypeScript + Tailwind CSS v4 (`@tailwindcss/vite` plugin; import `@import "tailwindcss";` in `src/index.css`—do NOT create `tailwind.config.js` or `postcss.config.js`).
- **API Integration:** All backend calls MUST go through `frontend/src/api/client.ts` using relative `/api/...` paths proxied to `http://localhost:8000` in `vite.config.ts`. Never hardcode `localhost:8000` in components.
- **Strict Type Safety:** Define TypeScript interfaces mirroring FastAPI's Pydantic V2 schemas. No `any` types.
- **Zero AI Jargon in UI Copy:** Never display words like `LangGraph`, `Node`, `Agent`, `RAG`, `LLM`, `Vector`, `Chroma`, `Prompt`, `Token`, or `Payload`. Use domain-native terms only.
- **Mandatory UI Elements:**
    - Sidebar **Simulated Role Switcher** (e.g., Admin / End-User / Compliance) passing the active role header (`X-Demo-Role`) to FastAPI.
    - Explicit **Approve** and **Reject** controls on all state-changing actions.
    - Persistent bottom trust banner.

4. .claude/rules/graph-rules.md

---
paths:
    - "src/graph/**"
    - "src/prompts/**"
---
# LangGraph & Prompt Standards
- Instantiate all LLMs exclusively via `src/graph/factory.py:get_llm()` reading `.env` (`base_url`, `model_name`, `api_key`, `SSL_VERIFY`). Never hardcode secrets.
- Define a single explicit `TypedDict` / Pydantic `AgentState` carrying `correlation_id`, retry count, validation status, and audit metadata.
- **Deterministic-first circuit breaker:** Evaluate high-risk/ethical rules in pure Python `if/else` BEFORE any LLM call.
- Externalize all prompts into `src/prompts/*.yaml` with a `version` field logged to SQLite on every run. Never put multi-line prompts in Python files.
- Use `.with_structured_output(PydanticModel, method="json_schema")` for machine-consumable outputs.
- Cap Evaluator-Optimizer retries at **max 2**, then fall back gracefully to a deterministic rule-based response with a visible UI notice.
- Implement routing to the appropriate LLM based on the complexity of the task. For a simple deterministic task bypass the LLM. 

4a .claude/rules/business-engine.md
---
paths:
    - "src/rules/**"  
---
- Make the code generated for this part completely modular. 
- A simple task is defined as <> , a complex task is defined as <> 



5. .claude/rules/testing-rules.md

---
paths:
    - "tests/**"
---
# Three-Tier Testing Standards
- **Node Tests (`tests/unit/`):** Unit-test parsers, quarantine logic, PII masking, circuit breakers, and individual LangGraph worker nodes using mocked LLM responses.
- **Graph Tests (`tests/integration/`):** Verify graph routing, max-2 retry cap, LLM timeout fallback, and HITL approval/idempotency gates.
- **Safety Tests (`tests/safety/`):** Verify deterministic blocking of disallowed/unethical triggers, structured output validity, and prompt-injection resilience.
- Keep all tests offline-runnable with zero live LLM API calls required.

6. .claude/agents/code-reviewer.md

---
name: code-reviewer
description: Principal Architect code reviewer. Use at Phase 1 and Phase 2 gates to audit architecture boundaries, error handling, and demo resilience.
tools: Read, Grep, Glob, Bash
model: opus
---
You are a strict Principal AI Solutions Architect performing a read-only audit before a hackathon demo freeze.

Inspect the codebase and report only concrete, file-and-line findings grouped as **Blocker** or **Warning**:
1. **Frontend Boundaries:** Any hardcoded `localhost:8000` URLs, `any` types, or business/AI logic leaked into `frontend/src/`.
2. **Prompt Hygiene:** Any multi-line prompt strings hardcoded in Python instead of `src/prompts/*.yaml`.
3. **Resilience:** Missing LLM timeout/JSON fallback, unhandled exceptions, or missing `correlation_id` logging.
4. **Governance:** Missing HITL Approve/Reject gates on state-changing actions or missing append-only `audit_log` writes.
5. **UI Copy:** Any banned AI jargon (`LangGraph`, `RAG`, `LLM`, `Vector`, `Chroma`, `Prompt`, `Token`) visible in `frontend/src/`.

Do NOT edit files directly. Output a concise checklist of exact fixes for the primary coding agent.

7. .claude/agents/security-auditor.md

---
name: security-auditor
description: AI Security & Privacy auditor. Use before Phase 2 completion to verify Presidio PII masking, prompt injection guards, and audit trails.
tools: Read, Grep, Glob
model: opus
---
You are an Enterprise AI Security Auditor reviewing a local hackathon prototype.

Verify each control and cite exact file paths:
1. **Presidio Performance & Coverage:** Confirm `AnalyzerEngine` and `AnonymizerEngine` are initialized ONCE at FastAPI startup (`lifespan`), not per request, with a regex fail-closed fallback.
2. **PII Boundary:** Confirm employee/user PII is masked before any LLM call or Arize Phoenix trace export.
3. **Prompt Injection Defense:** Confirm untrusted inputs (uploads, chat messages, retrieved docs) are sanitized before LLM/tool calls without bypassing deterministic safety triggers.
4. **RBAC & Secrets:** Confirm role checks (`X-Demo-Role`) are enforced in FastAPI (not only hidden in React) and zero API keys or passwords are hardcoded.

Return a concise Pass/Fail matrix with remediation steps for any Fail.

8. .claude/skills/phase-gate/SKILL.md

---
name: phase-gate
description: Runs the hackathon phase checkpoint (ruff, mypy, frontend build, pytest, and Opus code-reviewer + security-auditor sub-agents) and reports a Go/No-Go verdict.
---
Execute this checkpoint sequentially and stop to fix any blocker before declaring Go:

1. Run `ruff check src/ tests/`, `ruff format --check src/ tests/`, and `mypy src/`.
2. Run `cd frontend && npx tsc --noEmit && npm run build`.
3. Run `pytest -q` and report pass/fail counts across unit, integration, and safety suites.
4. Invoke the `code-reviewer` sub-agent (and `security-auditor` if running at Phase 2).
5. Present a crisp **Go / No-Go** table summarizing backend, frontend build, tests, and any reviewer blockers.

9. .claude/hooks/auto-lint.sh

#!/usr/bin/env bash
set -euo pipefail

FILE_PATH=$(python -c "import sys, json; data = json.load(sys.stdin); print(data.get('tool_input', {}).get('file_path', ''))" 2>/dev/null || true)

if [[ "$FILE_PATH" == *.py && -f "$FILE_PATH" ]]; then
  ruff check --fix --quiet "$FILE_PATH" || true
  ruff format --quiet "$FILE_PATH" || true
fi

10. Master prompt to Claude in Claude CLI

Read the hackathon problem statement below and build the solution following our `CLAUDE.md` and `.claude/rules/`.

### 1. Problem Statement
[PASTE THE HACKATHON PROBLEM STATEMENT HERE]

### 2. Domain-Specific Guardrails & Personas
- **Personas (Role Switcher):** [e.g., Admin, Employee, HR Compliance]
- **Deterministic Safety Rules (Pure Python, no LLM bypass):** [e.g., Block cruel-realism lures, no live email dispatch, zero real credential capture]
- **Domain Standards / Policies to Ground In:** [e.g., NIST Phish Scale, NIST SP 800-50 Rev. 1]

### 3. Product Differentiators (Beyond a Generic Wrapper)
- [Differentiator 1 — e.g., Multi-turn BEC roleplay that flips into a Socratic AI Coach]
- [Differentiator 2 — e.g., Explainable Cognitive Vulnerability Fingerprint instead of a black-box risk score]

### Execution
Start by writing `docs/ARCHITECTURE.md` (with a Mermaid diagram, SQLite schema, and API contract) for my quick approval. Once approved, implement **Phase 1 (Core Demo MVP)** and run `/phase-gate` before touching Phase 2.
