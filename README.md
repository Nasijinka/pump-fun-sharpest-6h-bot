# Pump.fun Sharpest 6h Bot — Dip-First Tiny Stakes

[![make.fun](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/Nasijinka/pump-fun-sharpest-6h-bot/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/Nasijinka/pump-fun-sharpest-6h-bot/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)

A paper-trading bot for the make.fun pump.fun replay sprint. It starts with
10 SOL of paper money and is ranked on net PnL after fees over a 6-hour replay
of pump.fun chain data.

## Strategy

- **Dip-first, tiny stakes.** It ignores brand-new mints, watches coins that
  have already traded enough to show liquidity (age, trade count, observed
  volume and real SOL reserve floors), and buys only when the price has fallen
  15–38% below its recent peak while buyers are still present and the fall is
  pausing. Stakes are 0.03 SOL.
- **Probes for the guardrail.** Small 0.011 SOL buys on liquid coins keep the
  distinct-coin round-trip count above the 20-coin minimum (target 24).
- **Quick exits.** Take-profit at +8% (probes +6%), a trailing exit after +12%,
  stop-loss at −8% (probes −6%), plus time stops. A coin is never bought twice.
- **Risk cap.** Total committed exposure stays near 0.2 SOL of the 10 SOL
  bankroll, so drawdown stays far below the 50% guardrail.
- **Deterministic.** Decisions use only the harness hello/batch/orders slot
  data — no network, no clock, no randomness — so repeated runs match exactly.

## Layout

- `main.ts` — the strategy (entrypoint, run as `node main.ts`).
- `vendor/makefun-bot.ts` — the house SDK shim, vendored byte-for-byte.
- `LICENSE` — MIT.
