# AlgoTrader Pro — RETIRED

This repository held the **v9.x multi-strategy intraday engine**. It is
**retired and no longer trades**. Do not re-enable anything here.

- Final code state: tag **`v9.1-final-sunset`** (commit `09d9a99`, 27 Jul 2026).
- All trading workflows and engine scripts have been removed from `main`.
- Live account records have been withdrawn from the published data feeds.

## Why it was retired

A review found insufficient evidence of an edge after costs and several execution defects. Financial records are private.

## What replaced it

The live system is now **`algotrader-pro-v2`** (private) running
**v3.0-ensemble**: a three-sleeve, monthly-rebalanced ETF portfolio
(momentum rotation / trend-gated QQQ / static 60-40), ~12 trades a year.

## Security note

This repository's Actions secrets previously held **live** Alpaca trading
credentials. Those keys must be rotated in the Alpaca dashboard; the current
system uses separately-issued keys stored only in `algotrader-pro-v2`.

## Front-end removed (2 Aug 2026)

The v9 dashboard front-end (`src/`, `functions/getLivePortfolio.ts`, `base44/`)
has also been removed. It read `logs/` from this retired engine and called an
Alpaca sync targeting the dead system, so every number it displayed was stale
or wrong. The live dashboard is the Base44 app reading the **V3** entities fed
by `algotrader-pro-v2`.

Everything here remains recoverable from tag `v9.1-final-sunset`.
