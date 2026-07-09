---
name: opportunity-scoring
description: Rank keyword or page opportunities by a transparent priority score so the team knows what to work on next and why. Use when the user has a keyword list, gap analysis, or content ideas and asks what to prioritize, what to do first, how to build a roadmap, or how to decide between opportunities. Reads research artifacts from Google Drive, applies an auditable ICE-style formula, and writes a ranked roadmap back to Drive.
---

# Opportunity scoring

Convert a raw list of keyword/page opportunities into a defensible, ranked
roadmap. The score is a visible formula, never a gut call.

## Inputs to establish

- **The candidate list**: keywords or pages to score. Pull the latest
  `keyword-research` or `competitor-intelligence` artifact from `01 Research/`
  in Google Drive (`search_files` → `read_file_content`) if the user doesn't
  paste one.
- **The subject domain's strength**, to calibrate winnability (from a Semrush
  `overview_research` / `organic_research` call if not already known).

## The score

For each opportunity compute three components on a 1–10 scale, then combine:

- **Impact** — expected value if we win: driven by search volume × commercial
  intent (CPC as proxy). Higher volume + higher intent → higher impact.
- **Confidence (winnability)** — how likely we rank: inverse of keyword
  difficulty *relative to our domain authority*, boosted if we already rank
  page 2–3 or have supporting content.
- **Ease** — how cheap the effort: new page from scratch scores low; updating an
  existing near-miss page scores high.

```
Priority = (Impact × Confidence × Ease) ^ (1/3)     # geometric mean, 1–10
```

Geometric mean (not sum) so a zero on any axis kills the score — a high-volume
term we can't rank for, or can't resource, shouldn't float to the top.

## Steps

1. Load or accept the candidate list; ensure each row has volume, KD, intent, and
   current-rank data (pull from Semrush if missing).
2. Score each row's Impact / Confidence / Ease with a one-line justification per
   component — the justification is mandatory; that's what makes it auditable.
3. Sort by Priority. Bucket into **Now / Next / Later**.
4. **Write the roadmap** to `02 Priorities/` in Google Drive: a sortable table
   (`opportunity | I | C | E | Priority | bucket | rationale`) plus a short
   "Now" summary at the top. Provenance header included.

## Output to the user

The top 5–10 "Now" opportunities with their scores and one-line rationales, and a
note on anything surprising (e.g. a low-volume term scoring high because it's
cheap and winnable). Hand "Now" items to `content-brief`.

## Guardrails

- Show the component scores, never just the final number.
- Recompute Confidence against the actual domain — the same keyword is a
  different bet for a DR-20 site than a DR-70 one.
