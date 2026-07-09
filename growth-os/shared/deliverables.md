# Deliverables & Google Drive conventions

Every skill ends by persisting an artifact to Google Drive so work compounds.
This file defines where things go, how they're named, and what format they take.

## Folder structure

```
Growth OS/
├── 01 Research/          keyword universes, competitor maps
├── 02 Priorities/        opportunity-scoring outputs, the roadmap
├── 03 Content/           content briefs, editorial calendar
├── 04 Technical/         site audit triage docs
├── 05 Links/             backlink prospect lists
└── 06 Reporting/         rank-tracking snapshots, monthly reports
```

Before writing, locate the target folder with `search_files` (query by folder
name). If it doesn't exist, create the artifact at the Drive root and note in the
chat that the folder wasn't found — don't silently bury it.

## Naming

`[YYYY-MM-DD] <Client or Domain> — <Artifact> (<scope>)`

Examples:
- `[2026-07-09] acme.com — Keyword Universe (checkout)`
- `[2026-07-09] acme.com — Monthly SEO Report (June)`
- `[2026-07-09] acme.com — Content Brief (best running shoes)`

Dates use the current date. Keep the domain in the name so artifacts sort and
search cleanly across clients.

## Formats

- **Tables of data** (keyword universes, prospect lists, scoring): write a
  Google Sheet / CSV-style tabular file so it stays sortable and filterable.
- **Narrative deliverables** (briefs, audit triage, monthly report): write a
  Google Doc-style document with clear headings.
- Always include a short **provenance header**: what was pulled, from which
  Semrush database, on what date, with what parameters. This makes every
  artifact reproducible and auditable.

## Reading prior work

Skills should check for existing artifacts before regenerating. Use
`list_recent_files` or `search_files` to find the latest version, `read_file_content`
to load it, and build on it rather than starting from zero.
