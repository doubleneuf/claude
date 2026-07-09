---
name: content-brief
description: Turn a target keyword or cluster into a writer-ready SEO content brief — search intent, competing pages to beat, required subtopics, entities, suggested structure, and internal-link targets — saved to Google Drive. Use when the user wants a content brief, an outline for an article/page, guidance for a writer, an SEO-optimized structure for a topic, or "what should this page cover to rank". Pulls SERP/competitor and keyword data from Semrush.
---

# Content brief

Produce a brief a writer can execute without further research and that is built to
outrank the current SERP.

## Inputs to establish

- **Target keyword / cluster**: the primary term plus its cluster. Pull from a
  `keyword-research` or `opportunity-scoring` artifact in Google Drive if the user
  points to one.
- **The domain** publishing it (for internal-link and authority context).
- **Market**: Semrush `database` (default `us`).

## Steps

1. **Confirm intent.** Use `keyword_research` to read the primary keyword's intent,
   volume, KD, and related/question keywords. Decide the page type intent demands
   (guide, comparison, product, tool, etc.). If intent and the requested format
   conflict, flag it — that mismatch is the #1 cause of pages that never rank.
2. **Study what's winning.** Use `organic_research` (and `url_research` on the top
   results) to identify the pages currently ranking for the primary term and their
   traffic. Extract the subtopics they all cover (table-stakes) and gaps none of
   them cover (the differentiation angle).
3. **Assemble the brief** with these sections:
   - **Target & intent**: primary keyword, volume, KD, intent, page type.
   - **Secondary keywords / entities**: from the cluster + question keywords, to
     work in naturally.
   - **SERP to beat**: the current top pages, their angle, and their weakness.
   - **Recommended outline**: H1 + H2/H3 structure covering table-stakes subtopics
     plus the differentiation angle.
   - **Word-count & format guidance**: benchmarked against ranking pages, not a
     fixed number.
   - **Internal links**: relevant existing pages on the domain to link from/to.
   - **Meta**: suggested title tag (≤60 chars) and meta description (≤155).
4. **Write the artifact** to `03 Content/` in Google Drive as a document (see
   `shared/deliverables.md`), with provenance header.

## Output to the user

The primary keyword + intent, the one-line differentiation angle, and the outline
headline. Note if intent forced a different page type than requested.

## Guardrails

- The outline must be grounded in what actually ranks (Semrush data), not a
  generic template.
- Don't pad word count — recommend length only relative to the current SERP.
