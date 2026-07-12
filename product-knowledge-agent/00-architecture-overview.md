# SIP Requirements Analyst — Architecture Overview

## The problem in one sentence
You need an agent that, given a one-paragraph feature brief, can tell you: "these 4 of your 12 repos are affected, here's why, and here's a draft requirement for each."

That requires three things existing *before* the agent can be smart:
1. A **standardized, machine-readable description of what each repo does** (capability manifest)
2. A **central map of how repos relate to each other** (dependency graph)
3. A **consistent place to read and write requirements** that both humans and the agent trust

The agent itself is the easy part once those three exist. Most failed attempts at this skip straight to "build the agent" and end up with something that hallucinates impact because it has no real cross-repo knowledge to ground on.

---

## Two-layer knowledge model

**Layer 1 — Per-repo memory bank (you already have this, we extend it)**
Stays inside each of the 10 services + 2 web apps. Answers "what does *this* repo do, own, and depend on." Owned by the team working in that repo, updated as part of normal PR hygiene.

**Layer 2 — Central Product Knowledge Hub (new, single repo)**
A 13th repo (`sip-product-knowledge` or similar) that aggregates a structured summary from every memory bank into one place: a capability catalog + a dependency/interface graph. This is what makes cross-repo reasoning possible — without it, the agent would have to read 12 full repos on every query, which is slow, expensive, and error-prone.

Think of it like this: memory banks are the source data, the Hub is the index. The agent queries the Hub first to narrow down candidates, then goes deep into only the 2-5 relevant memory banks.

```
                    ┌─────────────────────────────┐
                    │   Product Knowledge Hub      │
                    │   (capability catalog +      │
                    │    dependency graph)         │
                    └───────────────┬──────────────┘
                                    │ indexes / links to
        ┌───────────────┬──────────┼──────────┬───────────────┐
        ▼               ▼          ▼          ▼               ▼
   Service 1 repo   Service 2   ...      Web App 1        Web App 2
   /memory-bank/     /memory-bank/        /memory-bank/    /memory-bank/
```

---

## Where requirements live (the hybrid answer)

Don't pick "repo vs Confluence" — use both, with a clear division of labor:

| Artifact | Lives in | Why |
|---|---|---|
| Business narrative, stakeholder sign-off, screenshots, discussion threads | **Confluence** | Non-engineers need to read/comment; approval workflows live there |
| Structured, per-service requirement docs (the agent's actual output) | **Central Hub repo**, `/requirements/<feature-id>/<service-name>.md` | Version-controlled, diffable, directly readable by the agent via file access — no API round-trip, no auth flakiness |
| Pointer + one-line impact summary | **Each repo's memory bank**, in an "Active Feature Impact Log" section | Keeps the repo's own context current without duplicating full requirement text everywhere |

**Rule of thumb:** requirement *text* has exactly one source of truth (the Hub repo). Confluence gets a synced/exported copy for stakeholders (a Confluence page per feature that links back, or an automated export — a simple script or n8n/Confluence API job works fine). Memory banks get a *pointer*, never a copy. This is the difference between "single source of truth with satellites" and "ten places that will silently drift out of sync in 3 months."

## Can requirements be part of the memory bank? 
Partially, and deliberately scoped:
- ✅ A short **"Active Feature Impact Log"** section (what changed recently, why, link to the full requirement doc) — yes, put this in the memory bank.
- ❌ Full PRDs, acceptance criteria, detailed API contracts for a feature — no, these belong in the Hub repo's `/requirements/` folder. Putting full requirement docs into 12 separate memory banks guarantees drift the moment one gets edited and the others don't.

---

## The agent itself

Built as a **Claude Code / Claude Desktop project** (works from Cowork too) with:
- One **Skill** (`sip-requirements-analyst`) — see file 03 — that encodes the workflow, not just "be helpful." This is what makes the agent repeatable instead of ad hoc.
- **MCP connectors**: GitHub (read all 12 repos + the Hub repo), Confluence (read/write for the stakeholder-facing export), optionally Jira (to file the resulting tickets).
- A **two-pass workflow**: (1) narrow — query the Hub's capability catalog to shortlist candidate repos, (2) deepen — read only those repos' memory banks + relevant code to produce the actual requirement drafts. Never dump all 12 repos into context on every request; it's slow and dilutes relevance.

See files 01–04 for the concrete templates and the Skill definition itself.

## Setup order (do this sequence, not in parallel)
1. Agree the memory bank template (file 01) with all repo owners — 30 min per team, one-time.
2. Backfill each repo's memory bank with a Capability Manifest (structured section, file 04 template). This is the highest-leverage, one-time investment — budget a day per repo.
3. Stand up the Hub repo (file 02) and write a script that aggregates the 12 manifests into `capability-catalog.yaml` + `dependency-graph.md`. Re-run this on a schedule (weekly) or on merge to each repo's memory bank.
4. Install the Skill (file 03) into your Claude Code / Cowork setup, point it at the Hub repo.
5. Run a test feature brief through it, sanity-check the impact list against what you know is true, iterate on the manifest schema if it's missing signal.
