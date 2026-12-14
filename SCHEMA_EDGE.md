# edge.json schema (NFL EDGE, schema "nfl-edge/1", rules_version "edge-1")

URL: https://raw.githubusercontent.com/exclusivejuan-boop/bagman-board/main/edge.json (add ?t=<timestamp> to skip the ~2-5 min CDN cache).
Updated by the box publisher (weekday and game-day runs). All times are Pacific (ISO 8601 with offset). Missing values are null.

## Top level
| field | type | meaning |
|---|---|---|
| schema | string | "nfl-edge/1" |
| rules_version | string | "edge-1" |
| title | string | "NFL EDGE" |
| generated_at | string | when this feed was built (PT, e.g. "2026-12-14T15:45:10-08:00") |
| timezone | string | "America/Los_Angeles" |
| week | object | { season, week, label ("2026 Week 15"), rolled_forward } |
| lock_of_week | Pick or null | the top green pick (same object as in picks[]); null when no pick is green |
| picks | Pick[] | the promoted picks, already ranked (rank 1 first): green first, then yellow, then red |
| also_qualified | object[] | qualified but outside the top list: { matchup, market, pick, tier, gap, n_conditions } (not shown as picks) |
| games | Game[] | every game of the week, sorted by kickoff |
| tier_records | object | the real tested record behind each tier (below) |
| rules | object | { min_conditions, side, markets[], conditions[{id,label}], condition_details{}, ranking, blending, locks } (plain text) |
| sources | Source[] | the seven data sites plus support feeds, with status |
| data_gaps | string[] | missing rows (informational) |
| disclaimers | string[2] | "Don't believe a single word I say, research for yourself." and "For entertainment only, not betting advice. Gambling problem? Call 1-800-GAMBLER." |

## Pick
| field | type | meaning |
|---|---|---|
| rank | int | 1, 2, 3... display order |
| tier | "green" / "yellow" / "red" | green = the bets; yellow and red = watch only |
| is_bet | bool | true only for green |
| label | string | "BEST BET" (green) or "WATCH ONLY" |
| game_id | string | joins to games[].id, e.g. "PIT@JAX" |
| matchup | string | "PIT @ JAX" |
| away, home | string | team abbreviations |
| kickoff_pt, kickoff_text | string | ISO kickoff and "Mon 12/14 5:15 PM PT" |
| market | "spread" / "total" / "moneyline" | |
| market_label | string | "Spread", "Total", "Moneyline" |
| pick | string | display text: "PIT +5.5", "Under 37.5", "PIT ML +216" |
| pick_side | "home" / "away" / "over" / "under" | |
| pick_team | string | team abbreviation, or "Over"/"Under" |
| line | number or null | spread for the picked side (5.5 means +5.5) or the total; null for moneyline |
| odds | int or null | American price of the pick (-110, 216) |
| odds_text | string or null | "+216" |
| conditions_met | {id, label, text}[] | which of the 5 conditions hit, with plain-English detail |
| n_conditions | int | 2-5 |
| gap | number or null | public tickets % minus public money % (points) |
| public | object | { side, team, tickets_pct, money_pct, text } for the public side being faded |
| breakeven_pct | number or null | win % needed to break even at this price (52.38 at -110; implied % for moneyline) |
| confidence_pct | number | the tier's real tested win % for this market group (spread+total, or moneyline) |
| confidence_sample | int | graded picks behind confidence_pct |
| confidence_record | string | e.g. "76-58-1" |
| confidence_units | number | units won/lost by that tier in the test (1u flat) |
| confidence_basis | string | one-line explanation of the number |
| thin | bool | early-week or thin data (can never be green) |
| thin_reason | string or null | why |
| downgraded_from_green | bool | would be green except for thin data |
| locked | bool | game has kicked off; pick and numbers frozen at the last pre-kickoff update |
| pick_as_of | string | when the pick's numbers were taken |
| ticket_sites, money_sites | string[] | sites averaged for tickets % and money % |

## Game
| field | type | meaning |
|---|---|---|
| id | string | "PIT@JAX" |
| away, home, away_name, home_name | string | abbreviations and full names |
| kickoff_pt, kickoff_text, tv, venue | string | |
| status | string | ESPN status, e.g. "STATUS_SCHEDULED", "STATUS_FINAL" |
| started, final, locked | bool | locked = card frozen at kickoff |
| primetime, divisional | bool | |
| favorite | string or null | spread favorite |
| lines.spread | object | { home, away, home_price, away_price, open_home, open_away } (consensus median across books) |
| lines.total | object | { line, over_price, under_price, open } |
| lines.moneyline | object | { home, away, open_home, open_away } |
| splits.spread, splits.moneyline | object or null | { sides: { home: {tickets_pct, money_pct}, away: {...} }, ticket_sites[], money_sites[], site_values{site: {tickets, money}} } |
| splits.total | object or null | same, with sides over / under |

## tier_records
{ tiers: [ { tier, label, definition, is_bet, spread_total: { w, l, p, pct, units, sample, record, beats_breakeven }, moneyline: { w, l, p, pct, units, sample, record, units_positive } } ], basis, breakeven_pct: 52.38, note }

## Source
{ id, name, url, role, status: "ok" / "skipped" / "error", note, fetched_at, primary }. primary = true for the user's seven sites
(Sportsbook Review, Action Network, Sports Insights, Sports Betting Dime, Covers, Oddsportal, VegasInsider). Sports Insights shows "skipped" (needs a login).

## Rules in one paragraph
A market qualifies when at least 2 of 5 hold: 70%+ tickets on one side; tickets % minus money % >= 10 on that side; reverse line move against that side;
that side is a 6.5+ point favorite with 75%+ tickets; primetime or divisional game. The pick fades the public side. Tiers: green = 3+ conditions and a
15+ point money gap on solid data; yellow = 3+ conditions or a 15+ gap; red = exactly 2 conditions and a gap under 15. Thin = kickoff more than 96 hours away
or fewer than 2 sites with money %. Ranking: tier, then gap, then conditions. Top 6 shown (every green always shows). Picks lock at kickoff.
