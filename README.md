# Cost-Aware Code Review Bot

Portfolio project by **Enny Rodríguez**. A GitHub pull-request review bot that practices **latency and cost tracking**: log tokens and spend per review, route small vs. large diffs to different models, use prompt caching, and choose the cheapest setup that passes offline evals.

**Eval skill:** Latency & cost (p95 latency, cost per review, model routing, caching).

## Specification

The full software design document (SDD v1) is **[docs/SDD.md](docs/SDD.md)**. It covers architecture, components, datasets, eval gates, milestones, and cost controls—including mock/offline mode so tests run without API keys.

Implementation has not started; build from the SDD when ready.

## Stack (from project brief)

Python · Claude API (provider-agnostic interfaces) · Langfuse · Redis · Grafana

## Inspiration

Based on the “Latency & Cost Tracking” portfolio card: *Cost-Aware Code Review Bot* — review public PRs, instrument every call, route by diff size, chart p95 latency and cost, plot quality vs. cost, ship the cheapest passing configuration.