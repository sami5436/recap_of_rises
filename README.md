# recap_of_rises

A scheduled, agent-driven morning briefing on the U.S. stock market's top pre-market gainers — and whether each move is backed by a real, primary-source catalyst (8-K, earnings release, official PR) or just speculation.

## What it does

Every weekday at ~8:00am ET, a scheduled Claude agent:

1. Pulls the top 5 **large-cap** (>$2B) and top 5 **small-cap** pre-market gainers.
2. For each ticker, hunts down the primary-source catalyst (company IR → SEC EDGAR → newswires).
3. Verdicts each move as **VERIFIED** (primary source found) or **UNVERIFIED — speculative**.
4. Commits a dated markdown report to `reports/YYYY-MM-DD.md`.

## Why

So I can scan a single page before the open and know which gainers have substance vs. which are pumps, hype, or rumor-driven.

## Repo layout

```
PROMPT.md              # the prompt /schedule actually runs each morning
reports/               # daily markdown briefings, one per trading day
docs/SPEC.md           # scope, rules, validation logic
docs/SOURCES.md        # scraping targets & fallback order
docs/holidays-2026.md  # cached NYSE calendar (full closures + early closes)
```

## Activating the schedule

The prompt the morning agent runs lives in `PROMPT.md`. Paste the block between its BEGIN/END markers into `/schedule create` with a Mon–Fri 8:00am America/New_York cron. (See `PROMPT.md` for the exact procedure and the rationale for every step.)

## Stack

- **Claude Code `/schedule`** — remote agent on a weekday cron
- **WebSearch + WebFetch** — free public data, no paid APIs
- **GitHub** — commit-based delivery & archive
