---
name: technical-audit
description: Run a Semrush Site Audit for a project and triage the issues by traffic impact into a prioritized fix list saved to Google Drive. Use when the user asks for a technical SEO audit, site health check, crawl analysis, or wants to know what technical issues are hurting rankings or which to fix first. Reads live Site Audit data from Semrush (project-scoped) — never invents issues.
---

# Technical audit

Pull the current Site Audit and turn a flat issue list into a prioritized,
impact-ranked fix plan.

## Inputs to establish

- **The project**: Site Audit is project-scoped. Call `projects_research` to find
  the `project_id` for the domain. If no audit project exists, say so — this skill
  reads an existing audit; it can't crawl a site that isn't set up in Semrush.

## Steps

1. **Get the project.** `projects_research` → resolve `project_id` for the target
   domain.
2. **Pull the audit.** `siteaudit_research` for that project: overall health
   score, and the issue breakdown (errors / warnings / notices) with affected-URL
   counts.
3. **Triage by impact, not by Semrush's default severity.** For each issue class,
   weigh:
   - **Reach**: how many URLs are affected (and are they important, traffic-driving
     URLs? cross-reference `organic_research` top pages).
   - **Severity**: does it block indexing/crawling (critical), degrade ranking
     (high), or is it hygiene (low)?
   - **Effort**: template-level one-time fix vs. per-URL manual work.
   Bucket into **Critical / High / Medium / Low**. Indexation and crawlability
   blockers on traffic pages always rise to the top regardless of count.
4. **Write the triage doc** to `04 Technical/` in Google Drive: health score,
   trend if a prior audit exists, and a ranked fix table
   (`issue | affected URLs | why it matters | severity | effort | owner`).
   Provenance header included.

## Output to the user

The health score, the 3–5 fixes that matter most (and why), and anything actively
blocking indexation. Note if any issue sits on top-traffic pages.

## Guardrails

- Only report issues present in the actual Site Audit data.
- Rank by business impact, not by raw issue count — 2 crawl blockers on money
  pages beat 500 missing alt-text notices.
