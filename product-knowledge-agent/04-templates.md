# Templates

## 1. Capability Manifest (goes in each repo's `capabilities.md` — see file 01 for full context)
Already shown in full in `01-memory-bank-template.md`. Key discipline: `capabilities`, `consumes`, `provides`, `events_published`, `events_consumed` are the fields the agent actually reasons over — keep them accurate even if the prose sections lag.

---

## 2. Impact Matrix (agent output, Step 5)

```markdown
# Impact Analysis — FEAT-2026-014: Direct Indexing Opt-In

## Brief
[original feature brief, verbatim]

## Impact Matrix

| Repo | Impact Type | Reason | Confidence |
|---|---|---|---|
| portfolio-rebalancing-svc | Direct | Owns rebalance calc; needs new capability for security-level substitution | High |
| tax-lot-svc | Direct | Direct indexing requires lot-level tracking of individual securities, not just fund shares | High |
| advisor-console-webapp | Direct | Advisors need UI to opt clients into direct indexing | High |
| market-data-svc | Ripple | May need higher-frequency quotes for larger security baskets | Medium |
| notification-svc | Ripple | Existing "rebalance completed" event consumer — check if payload assumptions (fund-based) still hold | Medium |
| reporting-svc | Ripple | Performance reporting consumes RebalanceCompleted events — confirm no fund-only assumptions | Low |

## Needs human decision before proceeding
- [ ] Confirm reporting-svc's event schema assumption (Low confidence — could not verify from memory bank alone)
```

---

## 3. Requirement Doc (agent output, Step 6 — one per direct-impact repo)

```markdown
# Requirement — FEAT-2026-014: Direct Indexing Opt-In
## Repo: portfolio-rebalancing-svc
Status: DRAFT — needs repo-owner review
Impact type: Direct

## Context
[1-2 sentences: what the overall feature is, and why this repo specifically is in scope]

## Current behavior
[What this repo does today, relevant to this feature — pulled from capabilities.md]

## Required change
[Specific behavior change needed. Be concrete: new capability, new field, new event, changed contract.]

## New/changed interfaces
- New capability: `rebalance.direct-index` — [description]
- Changed dependency: now consumes `taxlot.get-detail` from tax-lot-svc (new dependency — not previously in `consumes`)
- New event published: `DirectIndexRebalanceCompleted`

## Open questions for repo owner
- [Anything the agent couldn't resolve from the memory bank alone]

## Related prior work
[Links to relevant entries from this repo's active-feature-impact-log.md, if any]
```

## Usage notes
- Keep requirement docs scoped to one repo each — resist the urge to write one giant cross-repo doc. The per-repo doc is what that repo's team will actually act on; the impact matrix is what ties them together.
- "Open questions" is a required section, not optional — a draft with no open questions listed is a signal the agent didn't dig deep enough, not that everything was clear.
- Feature-id convention: `FEAT-YYYY-NNN`, sequential per year, matches the folder name under `sip-product-knowledge/requirements/`.
