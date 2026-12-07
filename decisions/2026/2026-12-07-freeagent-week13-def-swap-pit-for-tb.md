---
date: '2026-12-07'
kind: freeagent
season: '2026'
week: 13
status: recommended
players_involved: ['PIT', 'TB']
related_wiki: []
---

## Summary

Recommend swapping DEF: drop Tampa Bay Buccaneers, add Pittsburgh Steelers, as a plain free-agent
add (no FAAB claim needed). Not executed here — this session has no Sleeper write access; flagging
for the commissioner to make the swap manually. DEF is a streaming position on this roster (see
`decisions/2026/2026-10-28-freeagent-week8-def-swap-nyj-for-tb.md`), revisited weekly.

## Reasoning

`freeagent recommend --me --season 2026` shows Pittsburgh at vorp=24.0 vs. Tampa Bay's 7.0 (+17.0),
the largest DEF gap on the board and bigger than the +11.0 gap that justified the Week 8 NYJ→TB
swap. Checked `data/sleeper/transactions/2026.parquet` for Pittsburgh's transaction history: it was
claimed via waiver in Week 1, dropped/re-added through Week 3, then dropped again via a Week 8
waiver-cycle transaction (roster 1) and has had no transaction since — well past this league's
`waiver_clear_days` (2), so it's a free instant add, not a claim. No one currently rosters it
(checked all 12 rosters' DEF slots in `data/sleeper/rosters/2026.parquet`).

Verified it isn't a trap pickup: Pittsburgh has no bye in weeks 14-17 (confirmed via web search of
the 2026 schedule), so it's playable through the full fantasy-playoff stretch this league cares
about (`playoff_week_start: 14`). No keeper-eligible player is at risk — DEF isn't a meaningful
keeper-cost position and Tampa Bay isn't on this roster's keeper-eligible list anyway.

## Data

`freeagent recommend --season 2026 --roster-id 5`: Pittsburgh Steelers DEF vorp=24.0 (+17.0 over
Tampa Bay Buccaneers). `value roster --season 2026 --roster-id 5`: current DEF total_vorp=7.0 (n=1,
Tampa Bay). Pittsburgh's last transaction: Week 8, dropped by roster 1 via waiver-cycle processing;
no transaction since (through Week 13 data) — cleared.

## Outcome

Recommended to the commissioner for manual execution in Sleeper (free-agent add, no FAAB bid
required); not placed by this session.
