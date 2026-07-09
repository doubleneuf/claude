---
name: rank-tracking
description: Read Semrush Position Tracking for a project and summarize ranking movement — winners, losers, and likely causes — into a snapshot saved to Google Drive. Use when the user asks how their rankings are doing, what moved, whether recent changes worked, position/visibility trends, or wants a rank-tracking update. Reads live Position Tracking data from Semrush (project-scoped).
---

# Rank tracking

Turn raw position data into a movement story: what went up, what went down, and
the most likely why.

## Inputs to establish

- **The project**: Position Tracking is project-scoped. Call `projects_research`
  to resolve the `project_id`. If no tracking campaign exists, say so — this reads
  an existing campaign.
- **Comparison window**: default week-over-week or since the last snapshot in
  `06 Reporting/`; ask only if the user needs a specific range.

## Steps

1. **Resolve the project** via `projects_research`.
2. **Pull tracking data** via `tracking_research`: current positions, visibility /
   estimated-traffic trend, and per-keyword position changes over the window.
3. **Segment the movement**:
   - **Winners**: keywords with the biggest positive rank change (and any new
     page-1 entries).
   - **Losers**: biggest drops, especially page-1 → page-2 falls on money terms.
   - **Steady**: stable high-value rankings worth defending.
4. **Attribute causes** where evidence exists: cross-reference with recent content
   published (`content-brief` artifacts), technical fixes (`technical-audit`), or
   new backlinks (`backlink-strategy`). If a cause can't be evidenced, say
   "cause unclear" rather than inventing a narrative.
5. **Write the snapshot** to `06 Reporting/` in Google Drive: visibility trend, a
   winners/losers table (`keyword | prev | current | Δ | likely cause`), and 2–3
   recommended responses (defend a slipping term, double down on a rising one).
   Provenance header included.

## Output to the user

The visibility trend direction, the top 3 wins and top 3 losses with causes, and
the single most urgent response. Feeds directly into `seo-reporting`.

## Guardrails

- Report positions from the actual tracking campaign; don't spot-check ranks from
  memory.
- Only claim causation when an artifact or timing supports it.
