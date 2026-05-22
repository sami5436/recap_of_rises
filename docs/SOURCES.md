# SOURCES — scraping & validation targets

All sources here are free and don't require an API key. Listed in the order the agent should try them.

## Pre-market gainers (universe step)

1. **Yahoo Finance — Pre-Market Gainers**
   `https://finance.yahoo.com/markets/stocks/pre-market-gainers/`
   Primary source. Has ticker, % change, pre-market volume, market cap.

2. **MarketWatch — Pre-Market Movers**
   `https://www.marketwatch.com/tools/screener/premarket`
   Cross-check for Yahoo. Useful if Yahoo's layout breaks.

3. **Finviz — Top Gainers** (fallback, intraday only)
   `https://finviz.com/screener.ashx?v=111&s=ta_topgainers`
   Use if neither pre-market source is reachable. Note: not pre-market specific.

## Primary-source validation (per-ticker step)

Try in this order. Stop at the first hit.

1. **Company IR / newsroom**
   Search: `"<company name>" investor relations` and `"<company name>" newsroom`.
   Most companies host announcements at `ir.<domain>` or `investors.<domain>`.

2. **SEC EDGAR full-text search**
   `https://efts.sec.gov/LATEST/search-index?q=%22<ticker>%22&dateRange=custom&startdt=<YYYY-MM-DD>&enddt=<YYYY-MM-DD>&forms=8-K`
   Filings to weight heavily: 8-K (material events), S-1 (IPO/secondary), 13D/G (activist stake), 6-K (foreign).

3. **Press wires**
   - Business Wire: `https://www.businesswire.com/portal/site/home/?ndmViewId=news_view&searchType=all&searchTerm=<ticker>`
   - GlobeNewswire: `https://www.globenewswire.com/search/keyword/<ticker>`
   - PR Newswire: `https://www.prnewswire.com/search/news/?keyword=<ticker>`
   - ACCESSWIRE: `https://www.accesswire.com/newsroom/?search=<ticker>`

## Secondary sources (context only, never the verdict)

Mention these in the report when relevant, but they do **not** count toward VERIFIED:

- Reuters, Bloomberg, CNBC, WSJ headlines
- StockTwits / X chatter (note volume of mentions if extreme)
- Seeking Alpha summaries

## Market-status check

Before doing any work, the agent should verify markets open today:

- `https://www.nyse.com/markets/hours-calendars` — official holiday calendar.

If today is a U.S. market holiday, write a one-line `reports/YYYY-MM-DD.md` saying so and exit.
