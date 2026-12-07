---
date: '2026-12-07'
kind: freeagent
season: '2026'
week: 13
status: recommended
players_involved: ['Pat Freiermuth', 'Juwan Johnson']
related_wiki: ['players/7600-pat-freiermuth.md', 'players/7002-juwan-johnson.md']
---

## Summary

Recommend dropping Juwan Johnson (bench TE2) for Pat Freiermuth as a plain free-agent add, no FAAB
needed. Not executed here — no Sleeper write access from this session; flagging for the
commissioner to action manually.

## Reasoning

`freeagent recommend --me --season 2026` shows Freiermuth at vorp=3.7 vs. Johnson's -12.2 (+15.9),
the largest non-QB/DEF gap on the board. Both are listed `injury_status: None` in the synced
player data, but Freiermuth has a multi-season injury history (hamstring/calf/IR in prior years),
so per `.claude/skills/free-agents.md` ("check wiki stale / do a quick news-research pass before
committing the swap") this was verified with a live search rather than taken on the stale VORP
number alone: Freiermuth played and produced as recently as Week 11 vs. Philadelphia (5 rec, 39
yds, 1 TD per his team game log), confirming he's currently healthy and the Steelers' lead
pass-catching TE, not just a name with residual season-long value.

Checked waiver clearance: his last transaction in `data/sleeper/transactions/2026.parquet` was a
Week 10 free-agent transaction, no claim since — cleared, instant add. Checked keeper exposure:
ran `draft keepers --season 2026 --roster-id 5` — Juwan Johnson doesn't appear on the
keeper-eligible list at all (he was added via free agency, not drafted/kept by this roster), so
dropping him costs nothing on the 2-year outlook. No downside found to this swap.

## Data

`freeagent recommend --season 2026 --roster-id 5`: Pat Freiermuth TE vorp=3.7 (+15.9 over Juwan
Johnson). Freiermuth last transaction: Week 10, free-agent (cleared). `draft keepers
--season 2026 --roster-id 5`: Juwan Johnson not listed (not keeper-eligible).

## Outcome

Recommended to the commissioner for manual execution in Sleeper (free-agent add, no FAAB bid
required); not placed by this session.
