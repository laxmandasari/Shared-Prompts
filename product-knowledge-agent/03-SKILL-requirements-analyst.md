---
name: sip-requirements-analyst
description: Use when the user describes a new feature or change for Schwab Intelligent Portfolios and wants to know which of the 10 services / 2 web apps are impacted and what the detailed requirement for each affected repo should be. Triggers include "what's the impact of...", "which services need to change for...", "help me scope this feature across repos", or a pasted feature brief. Requires read access to the sip-product-knowledge Hub repo and the individual service/webapp repos (via GitHub MCP connector or local clone).
---

# SIP Requirements Analyst

## What this skill does
Takes a short feature brief and produces: (1) a ranked list of impacted repos with confidence and reasoning, (2) ripple-effect repos found via the dependency graph, (3) a detailed draft requirement per impacted repo, (4) a written impact log entry for each affected repo's memory bank.

## Workflow — follow these steps in order, don't skip the narrowing pass

### Step 1: Clarify the brief if it's underspecified
A good brief names the user-facing behavior and the trigger/domain. If the brief is just a title with no detail ("add direct indexing"), ask ONE clarifying question about the specific behavior change before proceeding — don't guess at scope for something that will generate 10 requirement docs. If the brief has enough to work with, proceed without asking.

### Step 2: Narrow — query the Hub, not the repos
Read `sip-product-knowledge/capability-catalog.yaml` and `domain-map.md` in full (they're small — this is the point). Identify:
- Direct matches: capabilities whose description or domain clearly relates to the brief
- Candidate services: anything that owns data or capabilities the feature would need to read or write

Produce a shortlist (typically 2-6 services). Do NOT read full repo contents yet — this step is catalog-only.

### Step 3: Widen — walk the dependency graph
For each service in the shortlist, check `dependency-graph.md`'s adjacency list for:
- What it `depends_on` (things it needs that might also need to change)
- What `depends_on_by` it and what events it `publishes_events_to` (things downstream that might break or need updating even though the feature "isn't about them")

Add anything that surfaces here to the candidate list, but tag it clearly as **ripple impact** vs **direct impact** — these need different levels of requirement detail.

### Step 4: Deepen — read only the shortlisted repos
For each direct + ripple candidate, now read:
- `/memory-bank/capabilities.md` (full file, not just front matter — the prose sections matter here)
- `/memory-bank/active-feature-impact-log.md` (check for related prior features — don't contradict a decision already made)
- If genuinely needed for a specific technical question, the relevant source code — but prefer the memory bank; don't read whole repos speculatively.

### Step 5: Produce the impact analysis
Write a short summary (impact matrix): repo, impact type (direct/ripple), one-line reason, confidence (high/medium/low). Low-confidence items should be flagged for human review rather than silently included or excluded.

### Step 6: Draft detailed requirements
For each **direct impact** repo, write a requirement doc using the template in `04-templates.md` (Requirement Doc Template). For **ripple impact** repos, write a lighter-weight "what to check" note rather than a full requirement — don't over-specify something that may turn out to be a no-op.

Save each to `sip-product-knowledge/requirements/<feature-id>/<service-name>.md` in the Hub repo. Use a feature-id format like `FEAT-YYYY-NNN` (ask the user for one if not given, or propose the next sequential number).

### Step 7: Append impact log entries
For each affected repo, append one entry to that repo's `/memory-bank/active-feature-impact-log.md` per the format in `01-memory-bank-template.md`, linking back to the full requirement in the Hub.

### Step 8: Summarize for the human
Present: impact matrix, links to the drafted requirement docs, and explicitly call out any low-confidence or ripple items that need a human decision before being treated as final. Don't present drafts as finished requirements — they're a first pass for the repo owner to review and correct.

## Guardrails
- Never invent a capability or dependency that isn't in the catalog — if the brief needs something the catalog doesn't show, say so explicitly rather than assuming it exists.
- Never skip Step 2/3 (narrowing) and jump straight to reading all repos — this is slow, expensive, and tends to produce vague, unfocused requirements.
- If the catalog looks stale (e.g. references a repo that's been renamed, or a teammate mentions a service the catalog doesn't list), flag it — that's a signal the aggregation script needs a re-run.
- Treat this as drafting, not authoring. The output is a strong first pass for a human requirements owner to correct, not a final spec to hand to engineering unreviewed.
