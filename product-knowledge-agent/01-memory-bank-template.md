# Per-Repo Memory Bank — Standard Template

Place at `/memory-bank/` in every one of the 10 services + 2 web apps. Keep the existing files you already have (projectbrief.md, activeContext.md, etc.) — this adds two new files that make the repo legible to the cross-repo agent. Everything else about your current memory bank pattern stays the same.

## New file 1: `/memory-bank/capabilities.md`

This is the file the Hub repo's aggregator reads. Keep the YAML front matter strict — it's parsed by tooling, not just read by humans. Prose sections below it are for human + agent context.

```markdown
---
service_id: portfolio-rebalancing-svc
display_name: Portfolio Rebalancing Service
type: service            # service | web-app
owner_team: Investing Platform
repo_url: https://github.com/schwab/portfolio-rebalancing-svc
domain: portfolio-management
capabilities:
  - id: rebalance.calculate
    description: Calculates target trades to bring a portfolio back to model allocation
  - id: rebalance.tax-loss-harvest
    description: Identifies tax-loss harvesting opportunities during rebalance
consumes:               # capability IDs or events this repo depends on from others
  - portfolio.get-holdings        # from portfolio-data-svc
  - pricing.get-quote             # from market-data-svc
provides:                # capability IDs or events this repo exposes to others
  - rebalance.calculate
  - rebalance.tax-loss-harvest
events_published:
  - RebalanceCompleted
  - TaxLossHarvestIdentified
events_consumed:
  - HoldingsUpdated
  - MarketDataRefreshed
data_owned:               # entities this service is system-of-record for
  - RebalanceOrder
  - TaxLotAssignment
tech_stack: [Java, Spring Boot, Kafka, PostgreSQL]
last_manifest_update: 2026-07-01
---

## What this service does
2-4 sentences, plain English, for a human or agent skimming fast.

## Key integration points
Which repos call this one, which this one calls, and *how* (REST, event, shared DB — call out shared DB explicitly, it's the riskiest coupling).

## Known constraints / gotchas
Anything a requirements analyst needs to know before assuming a change here is "simple" (e.g. "rebalance calc is on a nightly batch, not real-time — any UI feature expecting live rebalance numbers needs a separate design conversation").
```

## New file 2: `/memory-bank/active-feature-impact-log.md`

Append-only log. One entry per feature the agent has previously analyzed as touching this repo. This is what stops the agent from re-deriving the same impact analysis from scratch every time, and gives future-you a changelog of *why* things changed.

```markdown
# Active Feature Impact Log

## FEAT-2026-014 — Direct Indexing Opt-In
- Date: 2026-07-10
- Impact summary: New capability `rebalance.direct-index` added; consumes `taxlot.get-detail` (new dependency on tax-lot-svc)
- Full requirement: /requirements/FEAT-2026-014/portfolio-rebalancing-svc.md (Hub repo)
- Status: In design

<!-- newest entries at top -->
```

## Rules for keeping this current
- `capabilities.md` front matter is updated as part of any PR that adds/removes a public capability, event, or dependency — treat it like an API contract, because it functions as one for the agent.
- `active-feature-impact-log.md` gets one entry appended by the agent itself at the end of every impact-analysis run that touches this repo (the Skill in file 03 does this automatically) — no manual step required from the repo team.
- Nothing else changes about how you currently run memory banks.
