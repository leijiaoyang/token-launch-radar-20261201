# Token Radar — pre-token protocols ranked by implied value

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/leijiaoyang/token-launch-radar-20261201/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/leijiaoyang/token-launch-radar-20261201/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Entry for the make.fun bounty
[Build the best token launch radar](https://make.fun/bounty/token-radar-01)
($1,325, 10 places paid, entries close 14 December 2026 18:00 CST).

**Token Radar** reads a sealed snapshot of 758 DefiLlama protocols and ranks every
pre-token protocol — the 40 on the watchlist plus 158 other rankable ones below the
$50M floor, 198 rows in all — by the implied value of its token launch, each with a
seven-step farm plan. Protocols whose token already trades are set aside with their
market caps, never mixed into the ranking.

## The model (radar-2)

Every row is scored by one function of the snapshot's own figures; no protocol name
is special-cased:

```
implied = round( tvl_usd × 0.35 × growth × maturity )
growth   = 1 + clamp(change_7d, -50, +150) / 100 × 0.75
maturity = 0.65 + min(age_days, 1460) / 1460 × 0.35
```

TVL is the size of the business a token would capitalise. Seven-day growth is its
direction, clamped so one wild week cannot decide the board. Age with no token is
the runway: a protocol that has run for years without issuing a token has a longer
record to price. An unlisted age counts as 270 days.

## Farm plans

Each row carries seven concrete steps derived from its own record — category, chains,
TVL and age — with what each step costs and how long it takes: wallet setup, the
category's main action at a TVL-sized capital, a weekly qualifying action, a hold
period, a second feature to use, a points-page check, and a farm log with an exit plan.
Gas is priced per chain (Ethereum, Solana, L2s and the rest).

## Run it

Node 22 or later, standard library only, no network:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

This writes `out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/`
and `out/dossier.json`. Run it twice: both runs write identical bytes.

## Layout

- `main.ts` — the entrypoint: reads the snapshot, writes the board, data and dossier
- `lib/radar.ts` — the model, the farm plans and the snapshot parsing
- `dashboard/` — the static page (`index.html`, `radar.css`, `radar.js`), no network
- `screenshots/` — the board, a protocol detail view and a filtered view
- `vendor/makefun-board.ts` — make.fun's dossier library, byte for byte from the kit

Implied value is this entry's own estimate, not a price and not a promise. "No token
on record" means the snapshot records none; it is not proof a protocol has none.
