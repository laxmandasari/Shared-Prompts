# Product Knowledge Hub — Repo Structure

Create one new repo: `sip-product-knowledge`. This is the thing your agent actually queries first on every request. It should be small, fast to read in full, and boring — all the interesting content lives in the source repos' memory banks; this just indexes it.

```
sip-product-knowledge/
├── capability-catalog.yaml       # aggregated from all 12 capabilities.md files
├── dependency-graph.md           # generated visual + adjacency list
├── domain-map.md                 # capabilities grouped by business domain
├── requirements/
│   └── <feature-id>/
│       ├── _brief.md              # the original feature brief + impact summary
│       ├── <service-a>.md         # detailed requirement for service A
│       ├── <service-b>.md
│       └── ...
├── scripts/
│   └── aggregate-manifests.py     # pulls capabilities.md from all 12 repos, builds catalog.yaml
└── README.md
```

## `capability-catalog.yaml` (generated, don't hand-edit)
Concatenation of every repo's `capabilities.md` front matter, keyed by `service_id`. This is the single file the agent loads to answer "which services are even candidates for this feature" — small enough to fit fully in context, structured enough to reason over reliably.

## `dependency-graph.md` (generated)
Two views, both derived from the same `consumes`/`provides`/`events_published`/`events_consumed` data in the catalog:
1. **Adjacency list** — for each service, who it calls and who calls it. This is what the agent uses to find *ripple effects*: "this feature touches service A directly, but A publishes an event that B and C consume, so check those too."
2. **Mermaid diagram** — for humans skimming the graph visually.

```markdown
## Adjacency (generated)
portfolio-rebalancing-svc:
  depends_on: [portfolio-data-svc, market-data-svc]
  depended_on_by: [advisor-console-webapp, client-portal-webapp]
  publishes_events_to: [notification-svc, reporting-svc]
```

## `domain-map.md` (generated)
Same data, grouped by `domain` field instead of by dependency — useful when the feature brief is domain-shaped ("we're changing how tax-loss harvesting works") rather than service-shaped.

## `scripts/aggregate-manifests.py`
A ~50-line script: clone/pull each of the 12 repos (shallow, sparse-checkout just `/memory-bank/capabilities.md`), parse YAML front matter, concatenate into `capability-catalog.yaml`, regenerate the two derived files. Run it:
- On a schedule (weekly cron / GitHub Action) as the baseline
- On-demand before a big analysis session if you want guaranteed freshness
- Triggered by a repo dispatch webhook when any repo merges a change to `capabilities.md` (best option if you want this to feel real-time — a few hours of GitHub Actions setup)

## Why generate rather than hand-maintain
The moment a human is responsible for manually keeping the Hub's catalog in sync with 12 repos, it goes stale within a month. The aggregation script is the actual mechanism that makes "single source of truth" true rather than aspirational — invest the setup time here, not in the agent prompt.
