# SPEC — recap_of_rises

Captured from the initial brainstorm. Treat this as the source of truth for what the daily agent should do.

## Trigger

- **Schedule:** Monday–Friday, ~8:00am ET (pre-market).
- **Mechanism:** Claude Code `/schedule` remote agent.
- **Skipped:** U.S. market full-day closures, per `docs/holidays-2026.md`. The agent looks up today's date there before doing any other work; if it matches a full closure, it writes a one-line stub report and exits. Early-close days (e.g. Black Friday, Christmas Eve) do **not** skip — pre-market is unaffected.

## Universe

Two buckets, ranked by % gain on pre-market volume:

| Bucket    | Filter                | Count |
|-----------|-----------------------|-------|
| Large-cap | Market cap ≥ $2B      | 5     |
| Small-cap | Market cap < $2B      | 5     |

Exclude: tickers with <$100k pre-market dollar volume (too thin to be meaningful).

## Per-ticker workflow

For each of the 10 tickers, the agent:

1. Records ticker, company name, % move, last price, pre-market $ volume.
2. Searches for a **primary-source catalyst**, in this order:
   1. Company IR / newsroom page
   2. SEC EDGAR (8-K, S-1, 13D/G, 6-K for ADRs)
   3. Official press wire (Business Wire, GlobeNewswire, PR Newswire, ACCESSWIRE)
3. If a primary source is found within a reasonable search budget → **VERIFIED**, with the source URL and a one-line summary of the catalyst.
4. If no primary source is found → **UNVERIFIED — speculative**. List whatever secondary chatter exists (news headline, social mention) but do not promote it to a catalyst.

## Verdict bar

**VERIFIED requires a primary source with an audit trail.** Specifically: an IR/newsroom page, a SEC filing on EDGAR, or a press wire (Business Wire, GlobeNewswire, PR Newswire, ACCESSWIRE).

What is **not** enough:
- Reuters / Bloomberg / CNBC alone — they often report on rumors.
- Company social media (X, blog posts) alone — posts can be deleted or edited, no audit trail. If a social post is the only "primary" source, mark UNVERIFIED and mention the post in the catalyst description.

## Output

- File: `reports/YYYY-MM-DD.md` (ET date).
- Committed to `main` by the scheduled agent.
- One section per ticker, large-cap bucket first.
- Top of file: a one-line summary count (e.g., "7 VERIFIED, 3 UNVERIFIED").

## Non-goals (for now)

- No trade recommendations.
- No price targets.
- No backtesting of yesterday's calls (issue tracked separately).
- No options flow or technicals.
