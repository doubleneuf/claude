---
name: keyword-research
description: Build and cluster a keyword universe for a topic, page, or domain using live Semrush data, then save it as a sortable artifact in Google Drive. Use when the user asks to find keywords, size demand for a topic, do keyword research, build a keyword list/map/universe, find keyword opportunities, or understand what a term's search landscape looks like. Pulls volume, difficulty, intent, and related/question keywords from Semrush — never estimates from memory.
---

# Keyword research

Turn a seed (topic, page, or domain) into a clustered keyword universe with real
volume, difficulty, and intent, saved to Google Drive.

## Inputs to establish

- **Seed**: a topic phrase, a target URL, or a domain. Ask only if none is
  inferable from the request.
- **Market**: which Semrush `database` (default `us`).
- **Domain in play** (optional): if the user has a site, capture it so difficulty
  can be read relative to their authority.

## Steps

1. **Expand the seed.** Use the `keyword_research` toolkit
   (discovery → `get_report_schema` → `execute_report`). Pull, at minimum:
   - broad match / related keywords for the seed,
   - question keywords,
   - and the phrase-match variants.
   Use `display_limit` 50+ so the universe is real, not a teaser. If the seed is a
   domain, cross-reference with `organic_research` to capture keywords it already
   ranks for.
2. **Capture the metrics that matter** for each keyword: volume, keyword
   difficulty (KD), CPC (as a commercial-value proxy), and search intent.
3. **Cluster** the raw list into topical groups by shared head term / intent.
   Label each cluster with its total volume and the dominant intent
   (informational / commercial / transactional / navigational). Clusters — not
   individual keywords — are what the content phase consumes.
4. **Flag the shape of each cluster**: is it one page's worth of intent, or a hub
   that needs a pillar + supporting pages?
5. **Write the artifact** to `01 Research/` in Google Drive as a sortable table
   (see `shared/deliverables.md`): one row per keyword with `cluster | keyword |
   volume | KD | intent | CPC`, plus a cluster-summary sheet. Include the
   provenance header (seed, database, date, limits).

## Output to the user

A short readout: total universe size (keywords + summed volume), the 3–5 biggest
clusters by volume, and which clusters look like the best near-term
opportunities. Hand off to `opportunity-scoring` to prioritize, or `content-brief`
to act on a specific cluster.

## Guardrails

- Every number comes from a Semrush call. If a metric is missing, say so — don't
  fill it in.
- Deduplicate aggressively; near-identical variants belong in the same cluster.
