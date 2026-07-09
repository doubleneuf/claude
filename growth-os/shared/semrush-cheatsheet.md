# Semrush cheatsheet

The Semrush MCP server exposes discovery tools plus a generic report runner.
**Always fetch real data — never answer SEO-data questions from model memory.**

## The core flow

Most tasks follow: **discovery tool → `get_report_schema` → `execute_report`.**

1. Call the discovery tool for the toolkit you need (e.g. `keyword_research`).
   It tells you which report types exist.
2. Call `get_report_schema` for the chosen report to learn its required and
   optional parameters.
3. Call `execute_report` with those parameters. For complex tasks, call it
   multiple times with different parameters, or combine reports from several
   toolkits.

Defaults: `database=us` when no market is given. Use `display_limit=30-50` for
exploratory queries; raise it when you need a complete set.

## Which tool answers which question

| I need to know… | Toolkit tool |
|-----------------|--------------|
| Search volume, difficulty, intent, related & question keywords | `keyword_research` |
| A domain's organic keywords, top pages, position changes | `organic_research` |
| Who competes with a domain organically (competitor list) | `organic_research` (competitors report) |
| A domain's backlink profile, referring domains, anchors | `backlink_research` |
| A quick traffic/authority snapshot for one or many domains | `overview_research` |
| Keyword/traffic breakdown for a subdomain | `subdomain_research` |
| Keyword/traffic breakdown for a URL path / section | `subfolder_research` |
| Metrics for one specific URL | `url_research` |
| Site Audit issues (crawlability, health score) | `siteaudit_research` |
| Position Tracking — ranked keywords over time for a project | `tracking_research` |
| Configured Semrush projects (needed for audit/tracking IDs) | `projects_research` |
| Trend / seasonality signal for topics | `trends_research` |

## Notes that save round-trips

- **Site Audit and Position Tracking are project-scoped.** Call
  `projects_research` first to get the `project_id`, then pass it to
  `siteaudit_research` / `tracking_research`.
- **Competitor discovery lives in `organic_research`**, not a separate tool —
  look for the competitors/organic-competitors report in its schema.
- **Backlink gap** (domains linking to competitors but not you) is assembled by
  running `backlink_research` for each domain and diffing referring domains.
- When a metric you need isn't in a discovery tool's obvious report, call
  `get_report_schema` broadly — the report catalog is larger than the headline
  reports.
