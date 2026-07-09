---
name: backlink-strategy
description: Analyze a domain's backlink profile, find link gaps versus competitors, and build a prioritized outreach prospect list saved to Google Drive. Use when the user asks about backlinks, link building, referring domains, authority/DR, a backlink gap analysis, who links to competitors, or where to earn links. Pulls live backlink data from Semrush for each domain and diffs them.
---

# Backlink strategy

Assess link authority, find domains linking to competitors but not the subject,
and turn that into an actionable prospect list.

## Inputs to establish

- **Your domain**.
- **Competitors** to benchmark against — reuse the set from
  `competitor-intelligence` if available, else pull organic competitors via
  `organic_research`.
- **Market**: Semrush `database` (default `us`).

## Steps

1. **Profile the subject's links.** `backlink_research` for your domain: authority
   score, total referring domains, dofollow ratio, top anchors, and recent
   gained/lost links. Flag anything toxic-looking (spammy anchors, sudden spikes).
2. **Profile competitors' links.** Run `backlink_research` for each competitor to
   get their referring domains.
3. **Compute the gap.** Diff referring domains: domains linking to ≥2 competitors
   but **not** to you are the highest-value prospects (they already link to your
   space, so relevance is proven). Domains linking to all competitors are
   near-mandatory targets.
4. **Prioritize prospects** by: number of competitors linked (relevance signal),
   the prospect's own authority, and link type feasibility (resource page /
   directory / editorial / guest — some are far cheaper to earn than others).
5. **Write the prospect list** to `05 Links/` in Google Drive: sortable table
   (`prospect domain | authority | # competitors linked | likely link type |
   priority | notes`), plus a short summary of the subject's authority gap vs.
   competitors. Provenance header included.

## Output to the user

Where the domain stands on authority vs. competitors, the size of the link gap,
and the top 10 prospects with why each is reachable. Note any toxic-link risk
worth disavowing.

## Guardrails

- Prioritize relevance (already links to competitors) over raw authority.
- All backlink metrics come from Semrush calls; don't estimate authority.
- Never recommend paid/manipulative link schemes — focus on earned, editorial,
  and legitimate placement opportunities.
