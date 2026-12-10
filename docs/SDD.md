# Software Design Document (SDD) v1

**Project:** Cost-Aware Code Review Bot  
**Owner:** Enny Rodríguez  
**Eval skill:** Latency and cost tracking  
**Status:** Spec only — implementation not started  
**Last updated:** 2025-12-10

---

## 1. Problem and goal

### Problem

LLM-powered code review is useful but expensive and unpredictable. Without instrumentation, teams cannot answer:

- How much does each review cost in tokens and dollars?
- What is tail latency (p95) under real PR sizes?
- Does a smaller model suffice for small diffs, or does quality drop?
- Does prompt caching materially reduce cost without hurting review quality?

### Goal

Build a **portfolio-grade** GitHub PR review bot that:

1. Posts structured reviews on pull requests in a **public** repository.
2. Records **tokens, latency, and estimated cost** for every review in an observability backend (Langfuse-compatible).
3. **Routes** reviews by diff size: small diffs → economical model; large diffs → capable model.
4. Uses **prompt caching** where the provider supports it and measures the savings.
5. Exposes **p95 latency and cost per review** in dashboards (Grafana-compatible).
6. Runs an **offline eval** that plots **quality vs. cost** and selects the **cheapest configuration that passes** defined thresholds.

Success is measured by reproducible evals, clear metrics, and documented trade-offs—not by production scale or private data.

---

## 2. Scope and non-goals

### In scope

| Area | Description |
|------|-------------|
| GitHub integration | Webhook or GitHub App–style handler for `pull_request` events on one public repo (or fork used for demos). |
| Review generation | Diff-aware prompt, structured review output (summary, findings, severity). |
| Observability | Per-review spans: model id, input/output tokens, latency ms, USD estimate, routing tier, cache hit/miss. |
| Model routing | Configurable thresholds on diff stats (lines/chars/files) mapping to model profiles. |
| Caching | System prompt (+ stable instructions) cached per provider capabilities; log cache-related token fields when available. |
| Dashboards | Grafana (or docker-compose stack) for p95 latency and mean/median cost per review over time. |
| Offline / mock mode | No API keys required for unit tests, integration smoke tests, and eval replay from fixtures. |
| Public/synthetic data only | Golden eval set built from open-source PRs or synthetic diffs; no employer/client data. |

### Non-goals

- Multi-tenant SaaS, billing, or user accounts.
- Blocking merges or acting as a required CI gate (that is a separate “CI gates” project).
- Support for GitLab, Bitbucket, or private enterprise GitHub (may be future work).
- Human-in-the-loop labeling platform; eval labels are curated once in-repo.
- Guaranteeing security findings equivalent to static analysis tools.
- Real-time streaming reviews or inline review on every commit (initially: review on PR open/sync).
- Vendor-lock to Anthropic only: abstractions should allow other chat-completions providers.

---

## 3. Architecture

```mermaid
flowchart TB
    subgraph GitHub["Public GitHub"]
        PR[Pull Request events]
    end

    subgraph Runtime["Review service (Python)"]
        WH[Webhook / poller]
        ORCH[Review orchestrator]
        ROUTER[Diff router]
        LLM[LLM client abstraction]
        CACHE[Prompt cache layer]
        REV[Review formatter]
    end

    subgraph DataPlane["State & observability"]
        REDIS[(Redis)]
        LF[Langfuse / OTel sink]
    end

    subgraph Analytics["Analytics"]
        GF[Grafana dashboards]
        EVAL[Offline eval runner]
    end

    PR --> WH
    WH --> ORCH
    ORCH --> ROUTER
    ROUTER --> LLM
    LLM --> CACHE
    ORCH --> REV
    REV -->|PR comment| PR
    ORCH --> REDIS
    ORCH --> LF
    LF --> GF
    EVAL --> LLM
    EVAL --> LF
```

### Request lifecycle (happy path)

1. GitHub delivers `pull_request` (`opened`, `synchronize`) to the webhook.
2. Orchestrator fetches PR metadata and unified diff via GitHub API (respect rate limits; cache etag in Redis optional).
3. Router computes diff features → selects `tier` (`small` | `large`) and model profile.
4. LLM client builds messages (cached system block + diff user block), calls provider (or mock).
5. Langfuse trace records: `review_id`, `pr_number`, `tier`, token usage, `latency_ms`, `cost_usd`, cache flags.
6. Formatter converts model JSON into markdown comment; posts via GitHub API (skipped in dry-run/mock).
7. Aggregates update rolling stats in Redis for fast dashboard hints (optional; Grafana primarily queries Langfuse DB/export).

---

## 4. Components and interfaces

### 4.1 `github_adapter`

**Responsibility:** Verify webhook signatures, parse events, fetch diff/text, post review comments.

| Interface | Notes |
|-----------|--------|
| `verify_signature(body, headers, secret) -> bool` | HMAC SHA-256 per GitHub docs. |
| `fetch_pr_diff(repo, pr_number) -> PrDiff` | Unified diff + file list + stats. |
| `post_review_comment(repo, pr_number, body) -> CommentId` | Idempotent optional: hash diff + model version. |

**Config:** `GITHUB_WEBHOOK_SECRET`, `GITHUB_TOKEN` (fine-grained, contents + pull requests read/write on demo repo only).

### 4.2 `diff_router`

**Responsibility:** Map `PrDiff` → routing decision.

```python
@dataclass
class RoutingDecision:
    tier: Literal["small", "large"]
    model_id: str
    reason: str  # e.g. "lines_changed=42 <= threshold 100"
    features: dict  # lines_added, lines_deleted, files_changed, chars
```

**Default thresholds (tunable via env):**

| Tier | Condition (default) | Default model profile |
|------|---------------------|------------------------|
| `small` | `lines_changed <= 100` and `files_changed <= 5` | `economy` |
| `large` | otherwise | `capable` |

Model IDs live in config YAML, not hard-coded vendor strings in business logic.

### 4.3 `llm_client` (provider-agnostic)

**Responsibility:** Chat completion with structured output schema; emit usage metadata.

| Interface | Notes |
|-----------|--------|
| `complete(messages, model_id, response_schema) -> LlmResult` | `LlmResult`: text/json, `input_tokens`, `output_tokens`, `latency_ms`, `cache_read_tokens?`, `cache_creation_tokens?`. |
| `estimate_cost(model_id, usage) -> Decimal` | Price table in `config/pricing.yaml` (user-maintained, versioned). |

**Implementations:**

- `AnthropicClient` (reference)
- `MockLlmClient` (deterministic outputs from fixture hash)
- `ReplayLlmClient` (loads recorded responses for eval)

### 4.4 `prompt_cache`

**Responsibility:** Assemble stable vs. variable message parts; set provider-specific cache breakpoints.

- **Stable block:** system instructions, review rubric, output JSON schema description.
- **Variable block:** PR title, description snippet, unified diff (truncated with explicit “truncated” flag).

Document max diff tokens; truncation must be logged and reflected in eval cases.

### 4.5 `review_orchestrator`

**Responsibility:** End-to-end single review transaction; correlation id = `review_id` (UUID).

Emits structured log fields and Langfuse trace:

| Span attribute | Type | Description |
|----------------|------|-------------|
| `review_id` | string | UUID |
| `repo` | string | `owner/name` |
| `pr_number` | int | |
| `tier` | string | `small` / `large` |
| `model_id` | string | |
| `input_tokens` | int | |
| `output_tokens` | int | |
| `latency_ms` | float | wall clock for LLM call |
| `cost_usd` | float | from pricing table |
| `cache_hit` | bool | best-effort |
| `mock` | bool | true in offline mode |

### 4.6 `langfuse_tracer`

**Responsibility:** Wrap orchestrator/LLM calls; optional no-op when `LANGFUSE_ENABLED=false`.

Use OpenTelemetry exporter as a future alternative interface (`TracerProtocol`).

### 4.7 `metrics_store` (Redis)

**Responsibility:** Short-TTL counters/sorted sets for dev dashboards:

- `reviews:count:{tier}`
- `latency:p95:rolling` (optional local approximation; Grafana uses Langfuse as source of truth)

### 4.8 `eval_runner`

**Responsibility:** Batch-run golden cases across **config matrix** (routing thresholds, caching on/off, model pairs); output `eval/report.json` and plots.

See §6.

### 4.9 `grafana_dashboards`

**Responsibility:** JSON dashboards importing from Langfuse PostgreSQL or Prometheus remote write (document supported path in README).

Minimum panels:

- p95 `latency_ms` by `tier` and `model_id`
- Mean `cost_usd` per review by day
- Reviews count / error rate
- Cache hit rate (if available)

---

## 5. Data and datasets

**Policy:** Public or fully synthetic data only. No employer, client, or private repository content.

### 5.1 Live demo repository

- **Source:** Dedicated public repo under owner’s GitHub (e.g. `ennydev-2026/cost-aware-code-review-bot-demo`) with intentionally simple PRs, **or** reviews triggered only on a labeled public OSS repo with maintainer permission.
- **Content:** Toy Python/README changes, not proprietary logic.

### 5.2 Golden eval set (`data/eval/`)

| Dataset | Source | Purpose |
|---------|--------|---------|
| `synthetic_diffs.jsonl` | Generated in-repo | Controlled sizes: tiny (5 lines), medium (80 lines), huge (500+ lines), multi-file. |
| `oss_snapshots.jsonl` | Public PR metadata | Snapshot **diffs** from permissive OSS (MIT/Apache) via GitHub API; store only diffs + anonymous metadata (repo name, PR #, merge commit SHA). Example pools: small utilities, docs-only PRs from `python/cpython` docs, `fastapi/fastapi` doc fixes—**curated manually**, ~30–50 cases. |
| `expected_rubric.json` | Authored | Per case: minimum findings, must-mention concepts, must-not hallucinate files. |

**Snapshot curation steps (manual, documented in `data/eval/README.md`):**

1. Select merged PRs with clear intent (bugfix, typo, small feature).
2. Copy unified diff into fixture; record `source_url` and license.
3. Write rubric fields: `severity_required`, `topics[]`, `forbidden_hallucinations[]`.

### 5.3 Pricing table (`config/pricing.yaml`)

Public list prices (document date + URL); used for **estimates**, not invoicing. Update without code changes.

### 5.4 Langfuse / Grafana dev data

- Local docker-compose volumes only; no production PII.
- Seed script optional for demo traces (`scripts/seed_mock_traces.py`).

---

## 6. Eval design and metrics

### 6.1 Objectives

1. Prove **quality** does not fall below thresholds when using routing + caching.
2. Identify **cheapest** config (expected cost per review on golden set) that passes all gates.
3. Track **p95 latency** per tier under mock “network-realistic” delays and live optional subset.

### 6.2 Config matrix (examples)

Each config = `(small_model, large_model, route thresholds, cache_enabled)`.

Run full matrix in CI weekly or on demand; run **mock subset** on every PR.

### 6.3 Metrics

| Metric | Definition | Aggregation |
|--------|------------|-------------|
| **Rubric pass rate** | Fraction of cases meeting all rubric checks | Per config |
| **Hallucination rate** | Cases with forbidden file/symbol mentions | Per config; must be 0% on synthetic “no such file” traps |
| **Judge score** (optional v2) | LLM-as-judge 1–5 on structured output quality | Mean per config |
| **Cost per review (µ)** | Mean `estimate_cost` over golden set | Per config |
| **p95 latency** | 95th percentile LLM `latency_ms` | Per tier per config |
| **Cache savings** | `1 - (cost_with_cache / cost_without_cache)` | On cases with repeated system prompt |

**Primary pass gates (v1):**

| Gate | Threshold |
|------|-----------|
| Rubric pass rate | **≥ 85%** on full golden set |
| Hallucination rate | **0%** on labeled trap cases |
| p95 latency (`small` tier, mock +0ms) | **≤ 8 s** (adjust after baseline; document actual) |
| p95 latency (`large` tier) | **≤ 25 s** |
| Cost reduction vs. all-large baseline | Routing config must beat baseline by **≥ 30%** mean cost at equal or better pass rate |

**Shipping rule (card step 05):** Among configs passing all gates, select **minimum mean cost per review**; tie-break by lower p95 latency on `large` tier.

### 6.4 Eval outputs

- `eval/report.json` — metrics table per config
- `eval/plots/quality_vs_cost.png` — scatter or Pareto front (pass rate vs. cost)
- `eval/plots/latency_p95_by_tier.png`
- CI artifact uploaded on `main` weekly job

### 6.5 Mock vs. live eval modes

| Mode | API keys | Purpose |
|------|----------|---------|
| `mock` | None | Deterministic rubric checks, router logic, cost math |
| `replay` | None | Uses recorded LLM responses |
| `live` | Required | Subsample (e.g. 5 cases) for smoke; full matrix manual/weekly |

---

## 7. Repository layout

```
cost-aware-code-review-bot/
├── README.md
├── docs/
│   └── SDD.md
├── pyproject.toml              # or requirements.txt + tooling
├── config/
│   ├── settings.example.yaml
│   ├── models.yaml             # economy / capable profiles
│   └── pricing.yaml
├── data/
│   └── eval/
│       ├── README.md
│       ├── synthetic_diffs.jsonl
│       ├── oss_snapshots.jsonl
│       └── expected_rubric.json
├── src/
│   └── review_bot/
│       ├── __init__.py
│       ├── main.py             # ASGI/HTTP entry (webhook)
│       ├── github_adapter.py
│       ├── diff_router.py
│       ├── llm_client/
│       │   ├── base.py
│       │   ├── anthropic.py
│       │   └── mock.py
│       ├── prompt_cache.py
│       ├── orchestrator.py
│       ├── langfuse_tracer.py
│       ├── metrics_redis.py
│       └── schemas.py          # Pydantic review output
├── eval/
│   ├── run_eval.py
│   ├── rubric.py
│   └── plots.py
├── grafana/
│   └── dashboards/
│       └── review_cost_latency.json
├── docker-compose.yml          # redis, langfuse, grafana (dev)
├── scripts/
│   ├── seed_mock_traces.py
│   └── fetch_oss_diff_sample.py  # optional helper; respects licenses
└── tests/
    ├── test_router.py
    ├── test_orchestrator_mock.py
    ├── test_cost_estimate.py
    └── test_eval_rubric.py
```

---

## 8. Milestones and tasks

Milestones map to the five build steps from the project card. Each task is small, with acceptance criteria (AC).

### M1 — PR review bot skeleton (card step 01)

| ID | Task | AC |
|----|------|-----|
| M1.1 | Python package + HTTP server with health endpoint | `GET /health` → 200 |
| M1.2 | GitHub webhook verification + parse `pull_request` | Invalid signature → 401; valid fixture event → parsed payload |
| M1.3 | Fetch diff via GitHub API | Integration test with recorded VCR/fixture |
| M1.4 | Mock review comment (no LLM) | On fixture PR, posts templated comment when `DRY_RUN=true` |
| M1.5 | Pydantic schema for review JSON | Schema validates example outputs in tests |

### M2 — Langfuse logging (card step 02)

| ID | Task | AC |
|----|------|-----|
| M2.1 | `TracerProtocol` + Langfuse implementation | Trace visible in local Langfuse for one manual run |
| M2.2 | Token + latency + cost fields on every review | All required span attributes present in export |
| M2.3 | `LANGFUSE_ENABLED=false` no-op | No network calls; tests pass |
| M2.4 | docker-compose for Langfuse + dependencies | `docker compose up` documented in README |

### M3 — Model routing (card step 03)

| ID | Task | AC |
|----|------|-----|
| M3.1 | Diff feature extraction | Lines/files/chars match pytest fixtures |
| M3.2 | Configurable thresholds → `RoutingDecision` | Table-driven tests |
| M3.3 | Wire router to orchestrator | Logs show correct `tier` for synthetic diffs |
| M3.4 | `models.yaml` economy vs. capable | Changing YAML switches model id in traces |

### M4 — Prompt caching + dashboards (card step 04)

| ID | Task | AC |
|----|------|-----|
| M4.1 | Stable/variable prompt split | Unit test asserts stable prefix length > 0 |
| M4.2 | Provider cache markers (Anthropic reference) | Document behavior when unsupported |
| M4.3 | Redis optional metrics | Works with `REDIS_ENABLED=false` |
| M4.4 | Grafana dashboard JSON | Panels show p95 latency and cost from seeded data |
| M4.5 | `scripts/seed_mock_traces.py` | Imports ≥ 20 mock traces into Langfuse |

### M5 — Quality vs. cost eval (card step 05)

| ID | Task | AC |
|----|------|-----|
| M5.1 | Golden data + rubric loader | ≥ 20 synthetic + ≥ 10 OSS snapshot cases |
| M5.2 | `eval/run_eval.py` mock mode | Produces `report.json` with no API keys |
| M5.3 | Plots: quality vs. cost, p95 by tier | PNG artifacts in `eval/plots/` |
| M5.4 | Config matrix runner | Reports pass/fail per gate |
| M5.5 | Document “shipped config” in `docs/CONFIG.md` | Cheapest passing config recorded after first live run |

### M6 — Hardening (post-card, recommended)

| ID | Task | AC |
|----|------|-----|
| M6.1 | GitHub Action: test + mock eval on PR | CI green without secrets |
| M6.2 | Rate limit + max diff size guard | Oversized diff → skip comment with reason |
| M6.3 | SECURITY.md + secret scanning hygiene | No keys in repo; example env only |

---

## 9. Risks and mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| GitHub API rate limits | Missed reviews | Cache diffs in Redis; exponential backoff; single demo repo |
| LLM cost overruns during dev | Bill shock | Default `MOCK_LLM=true`; live runs require explicit flag; budget cap env var |
| OSS license contamination | Legal | Only store diffs; attribute `source_url`; prefer MIT/Apache; `data/eval/README.md` documents provenance |
| Rubric fragility | False failures | Version rubric; separate flake-tolerant checks from strict traps |
| Provider API changes (caching fields) | Broken metrics | Abstract token usage; treat cache metrics as optional |
| Langfuse/Grafana ops burden | Scope creep | docker-compose for local only; documented single-command demo |
| Review quality variance | Wrong routing decision | Eval gates compare against all-large baseline; periodic live subsample |
| Webhook exposure | Abuse | Signature verification; optional IP allowlist; no secrets in logs |

---

## 10. Cost controls

### 10.1 Principles

- **Offline-first development:** All unit tests and default CI use `MockLlmClient` / replay fixtures.
- **Explicit live mode:** `LIVE_LLM=1` required for real API calls; documented in README.
- **Subsampled live eval:** Full matrix on weekly schedule; PR CI runs mock only.

### 10.2 Environment flags

| Variable | Default | Purpose |
|----------|---------|---------|
| `MOCK_LLM` | `true` | No paid API calls |
| `LANGFUSE_ENABLED` | `false` in tests | Skip observability export |
| `DRY_RUN` | `false` | Skip posting GitHub comments |
| `MAX_DIFF_LINES` | `500` | Refuse oversized PRs with comment explaining limit |
| `MONTHLY_BUDGET_USD` | unset | Soft stop: log error and refuse live LLM when estimate exceeded |

### 10.3 Mock/replay behavior

- **Mock:** Hash(diff + model_id) → pick canned `ReviewOutput` JSON from `tests/fixtures/responses/`.
- **Replay:** Store anonymized real responses in `data/eval/replays/` for regression (optional; no secrets in files).
- **Cost estimation:** Always runs using `pricing.yaml` even in mock mode to validate accounting.

### 10.4 Infrastructure spend

- Local docker-compose only; no managed cloud required for portfolio demo.
- If deploying demo webhook, use free-tier friendly host (Fly.io/Railway/Render) with scale-to-zero; document tear-down.

---

## 11. Security and secrets

- Secrets via environment only: `GITHUB_TOKEN`, `GITHUB_WEBHOOK_SECRET`, `ANTHROPIC_API_KEY` (or equivalent), `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`.
- Ship `config/settings.example.yaml` and `.env.example`; never commit `.env`.
- Fine-grained PAT limited to demo repository.
- Webhook secret rotated if exposed.

---

## 12. Open decisions (owner)

| # | Decision | Options |
|---|----------|---------|
| OD1 | Demo repo strategy | Dedicated demo repo vs. approved public OSS |
| OD2 | Hosting | Local-only vs. small public webhook |
| OD3 | Judge metric in v1 | Rubric-only vs. add LLM-as-judge |
| OD4 | Primary provider | Anthropic first; add OpenAI-compatible driver later |

---

## 13. References

- Project inspiration: Latency & Cost Tracking card — *Cost-Aware Code Review Bot* (Bashiri Smith, @bashi_fuirkashi reel transcript, card 5).
- [GitHub webhook events](https://docs.github.com/en/webhooks/webhook-events-and-payloads#pull_request)
- [Langfuse tracing docs](https://langfuse.com/docs/tracing)
- [Anthropic prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) (reference implementation)

---

## Document history

| Version | Date | Author | Notes |
|---------|------|--------|-------|
| 1.0 | 2025-12-10 | Enny Rodríguez (spec by agent) | Initial SDD |