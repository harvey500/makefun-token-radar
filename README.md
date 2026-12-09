[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) [![rank](https://make.fun/badge/token-radar-01/harvey500/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) [![reward](https://make.fun/badge/token-radar-01/harvey500/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

# Token Radar — Build the best token launch radar

Entry for make.fun `token-radar-01` ($1,325, 10 paid places; deadline
2026-12-14 10:00 UTC / 18:00 CST). Free entry, no entry fee.

## What it is

A web dashboard that ranks the pre-token protocols in DefiLlama's sealed
snapshot by what their token launch would be worth, and shows how to farm
each one. 200 rows: the full 40-protocol watchlist plus the 160 strongest
pre-token protocols below the $50M floor. Live-token protocols are set aside
in their own view with their market caps.

## The model (radar-2)

A comparables valuation, built only from the snapshot's own figures — no
protocol name is special-cased:

```
multiple   = median(market-cap / TVL of live-token protocols in the same category)
             (global median 0.169 when a category has < 3 live comparables),
             clamped to 0.01–1.50
growth     = clamp(7-day TVL change, -60%, +120%), weight 0.5
maturity   = 0.6 + min(age with no token, 1095d) / 1095 × 0.4  (unknown age: 365d)
chains     = 1 + 0.02 × min(chains − 1, 5)
implied    = round(TVL × multiple × growth × maturity × chains)
```

Early rows use the same exclusions the watchlist uses: no exchanges, no
bridge / liquid-staking / restaking products, no wrapped or staked names, no
versioned pools. Farm plans (6 steps, cost + time each) are derived from the
protocol's category, chains, TVL and age.

## Run it

Node 22.18+ (tested on Node 24). Standard library only, no install.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

Writes `out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/`
and `out/dossier.json`. Run it twice and diff the outputs: both runs must
write identical bytes.

## Check it locally

```sh
node <kit>/cli/makefun.mjs check --dir out
```

## Files

- `main.ts` — entrypoint: reads the snapshot, writes the board + dashboard + dossier.
- `lib/model.ts` — the radar-2 model, farm plans, board gate, data.js writer.
- `vendor/makefun-board.ts` — make.fun's dossier library, verbatim from the kit.
- `dashboard/` — the static page (index.html, app.css, app.js). No network.
- `screenshots/` — 1-board, 2-detail, 3-filtered (1440×900).

## Submit (Harvey does this, in his own browser)

1. Create a **new public** GitHub repo (created after 2026-11-14) and push this
   directory's contents. Add the MIT `LICENSE` (already in the repo).
2. In the client, restate the submission instruction yourself, then bundle the
   build sessions with the kit CLI (`node cli/makefun.mjs bundle`).
3. Submit the repo URL + commit SHA on make.fun, sign the entry message with
   your OKX wallet when asked. At most 5 submissions a day, 10 in total; the
   last submission before the deadline is the final entry.
