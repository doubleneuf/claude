---
name: competitor-intelligence
description: Map a domain's organic search competitors and find their winning pages and keyword gaps using live Semrush data, then save a competitor map to Google Drive. Use when the user asks who their SEO/organic competitors are, wants a competitive analysis, wants to know what pages or keywords rivals rank for that they don't, asks about share of voice, or wants to reverse-engineer a competitor's SEO. Pulls real organic and traffic data from Semrush.
---

# Competitor intelligence

Identify who actually competes for a domain's organic traffic, then extract what's
working for them and where the gaps are.

## Inputs to establish

- **Your domain** (the subject).
- **Market**: Semrush `database` (default `us`).
- **Known competitors** (optional): if the user names some, include them
  alongside the ones Semrush surfaces.

## Steps

1. **Snapshot the subject.** Use `overview_research` for a quick authority/traffic
   read on the domain, then `organic_research` for its keyword and top-page
   profile.
2. **Discover competitors.** From the `organic_research` toolkit, run the
   organic-competitors report to get the ranked competitor set (competition level,
   common keywords, estimated traffic). Merge in any user-named competitors.
3. **Profile each competitor** (top 3–5): pull their top organic pages and their
   highest-value ranking keywords via `organic_research`. Note which keywords they
   rank for that the subject does **not** — that's the gap list.
4. **Assemble the map**:
   - a competitor table (`domain | authority | common kw | est. traffic |
     overlap`),
   - a **keyword-gap** table (keywords rivals rank for, subject doesn't, with
     volume + KD + which rival owns it),
   - a **top-content** table (rivals' best pages by traffic, so we can see the
     content formats winning the space).
5. **Write the artifact** to `01 Research/` in Google Drive (sortable table, see
   `shared/deliverables.md`) with a provenance header.

## Output to the user

Name the real competitors (which may differ from the business's assumed rivals),
the size of the keyword gap, and the 2–3 content patterns rivals use to win. Hand
the gap list to `opportunity-scoring`.

## Guardrails

- Distinguish **organic** competitors from brand/market competitors — surface the
  difference if they diverge; it's usually the most useful insight.
- All traffic/keyword figures come from Semrush calls.
