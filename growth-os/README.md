# Growth OS

An operating system for SEO-driven growth, delivered as a set of composable
Claude Code skills. Each skill is a self-contained playbook that Claude loads on
demand and runs against live data — pulling from **Semrush** for competitive and
keyword intelligence, and reading/writing deliverables in **Google Drive**.

The point isn't a pile of prompts. It's a repeatable operating loop: the same
five phases run every cycle, each phase owns a small number of skills, and every
skill produces an artifact the next phase consumes.

## The loop

```
   ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
   │  1. DISCOVER │ ──▶ │ 2. PRIORITIZE│ ──▶ │  3. PRODUCE  │
   └──────────────┘     └──────────────┘     └──────────────┘
          ▲                                          │
          │                                          ▼
   ┌──────────────┐                          ┌──────────────┐
   │  5. MEASURE  │ ◀──────────────────────  │  4. AMPLIFY  │
   └──────────────┘                          └──────────────┘
```

| Phase | Question it answers | Skills |
|-------|---------------------|--------|
| **1. Discover** | Where is the demand and who's winning it? | `keyword-research`, `competitor-intelligence` |
| **2. Prioritize** | What do we work on next, and why? | `opportunity-scoring` |
| **3. Produce** | What exactly do we ship, and is the site ready to rank it? | `content-brief`, `technical-audit` |
| **4. Amplify** | How do we earn authority for it? | `backlink-strategy` |
| **5. Measure** | Did it work, and what did we learn? | `rank-tracking`, `seo-reporting` |

## Skills

| Skill | Does | Reads | Writes |
|-------|------|-------|--------|
| [`keyword-research`](skills/keyword-research/SKILL.md) | Builds and clusters a keyword universe for a topic or domain | Semrush | Google Drive |
| [`competitor-intelligence`](skills/competitor-intelligence/SKILL.md) | Maps organic competitors and finds their winning pages/gaps | Semrush | Google Drive |
| [`opportunity-scoring`](skills/opportunity-scoring/SKILL.md) | Ranks keywords/pages by a transparent ICE-style priority score | Google Drive | Google Drive |
| [`content-brief`](skills/content-brief/SKILL.md) | Turns a target keyword cluster into a writer-ready SEO brief | Semrush | Google Drive |
| [`technical-audit`](skills/technical-audit/SKILL.md) | Runs a Site Audit and triages issues by traffic impact | Semrush | Google Drive |
| [`backlink-strategy`](skills/backlink-strategy/SKILL.md) | Finds link gaps vs. competitors and builds a prospect list | Semrush | Google Drive |
| [`rank-tracking`](skills/rank-tracking/SKILL.md) | Reads position tracking and summarizes movement + causes | Semrush | Google Drive |
| [`seo-reporting`](skills/seo-reporting/SKILL.md) | Assembles a stakeholder-ready monthly performance report | Semrush + Drive | Google Drive |

## Shared references

- [`shared/semrush-cheatsheet.md`](shared/semrush-cheatsheet.md) — which Semrush
  tool answers which question, and how the discover → schema → execute flow works.
- [`shared/deliverables.md`](shared/deliverables.md) — Google Drive folder
  conventions, naming, and the standard deliverable formats every skill emits.

## Installing

Copy the `skills/` subdirectories into your Claude Code skills directory
(`~/.claude/skills/` for user scope, or `.claude/skills/` in a project), or point
your skills path at this repo. Each skill is triggered automatically by its
`description`, or you can invoke one by name.

## Operating principles

1. **Pull, don't guess.** Every claim about volume, difficulty, rankings, or
   backlinks comes from a Semrush call — never from model memory.
2. **One artifact per skill.** Each run ends by writing a named file to Google
   Drive so work compounds instead of evaporating in chat.
3. **Show the math.** Prioritization and scoring are transparent formulas, not
   vibes. A stakeholder can audit why something ranked where it did.
4. **Default `database=us`** unless a market is specified.
