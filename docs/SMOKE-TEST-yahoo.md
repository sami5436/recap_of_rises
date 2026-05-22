# Smoke test — pre-market gainer sources

**Date run:** 2026-05-22 (after-hours, U.S. markets closed)
**Issue:** [#2](https://github.com/sami5436/recap_of_rises/issues/2)
**Method:** Claude Code `WebFetch` tool, no auth.

## TL;DR

| Source                              | Status            | Verdict                         |
|-------------------------------------|-------------------|---------------------------------|
| Yahoo `/pre-market-gainers/`        | ✅ Loads          | Primary (with caveat)           |
| MarketWatch `/tools/screener/premarket` | ❌ Blocked    | **Removed** from SOURCES.md     |
| Finviz `screener.ashx?...ta_topgainers` | ✅ Loads      | Promoted to official fallback   |

## Findings

### Yahoo

URL is reachable without authentication. All needed columns are present (Symbol, Name, Price, % Change, Volume, Market Cap).

**Caveat discovered:** when markets are closed, the URL silently serves the "Most Active Today" table instead of an empty / "no pre-market data" state. Same layout, completely different data — easy to misread as valid pre-market output. The agent MUST verify the table header literally reads "Pre-Market Gainers" before using the rows.

There is also a transient `"Oops, something went wrong"` banner above the table; the table renders correctly despite it. Don't treat the banner as a fatal error.

### MarketWatch

`Claude Code is unable to fetch from www.marketwatch.com` — hard-blocked at the WebFetch layer. No workaround from this tool, so removed from SOURCES.md entirely.

### Finviz

Top Gainers screener loads without auth. Real data observed (sample: AKTX +255%, PCLA +194%, etc.). Quotes carry a "15 minutes delayed" disclaimer, which is fine for ranking. Caveat: this is **intraday** top gainers, not pre-market — when used as a fallback, the report should label rows as "intraday %" and explain that Yahoo was unavailable.

## Things still untested

- Whether Yahoo's `/pre-market-gainers/` actually serves real pre-market data during pre-market hours (4:00–9:30am ET). This smoke test ran after close. **The first scheduled run will be the real test** — track in the morning report.
- Whether the EDGAR full-text-search URL and the press-wire search URLs in SOURCES.md actually return results via WebFetch. Separate from this issue; track in a follow-up.
