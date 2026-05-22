# U.S. equity market calendar — 2026

Cached locally so the scheduled agent doesn't need to scrape NYSE each morning.

**Source:** https://www.nyse.com/markets/hours-calendars (fetched 2026-05-22)
**Update cadence:** add the next year before Q4 of the current year.

## Full-day closures

The agent should **short-circuit** on these dates: write `reports/YYYY-MM-DD.md` with a single line (`Market closed today (<holiday>). No briefing.`) and exit.

| Date       | Holiday                              |
|------------|--------------------------------------|
| 2026-01-01 | New Year's Day                       |
| 2026-01-19 | Martin Luther King, Jr. Day          |
| 2026-02-16 | Washington's Birthday                |
| 2026-04-03 | Good Friday                          |
| 2026-05-25 | Memorial Day                         |
| 2026-06-19 | Juneteenth                           |
| 2026-09-07 | Labor Day                            |
| 2026-11-26 | Thanksgiving Day                     |
| 2026-12-25 | Christmas Day                        |

## Early closes (1:00 p.m. ET)

The agent should **run normally** on these dates. Pre-market hours (4:00–9:30am ET) are unaffected by an early regular-session close.

| Date       | Holiday                              |
|------------|--------------------------------------|
| 2026-07-03 | Independence Day (observed early close) |
| 2026-11-27 | Day after Thanksgiving               |
| 2026-12-24 | Christmas Eve                        |

## Weekends

Saturdays and Sundays are not in the table above but are still no-run days. The `/schedule` cron is configured Mon–Fri, so this is enforced by the schedule, not by the agent — but defensively the agent should also check `date +%u` and short-circuit on 6 or 7 just in case.
