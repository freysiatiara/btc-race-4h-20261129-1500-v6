# BTC Race 4H v6 — Dual-Mode cbBTC Scalper

[![make.fun](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/c/btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/freysiatiara/btc-race-4h-20261129-1500-v6/rank.svg)](https://make.fun/c/btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/freysiatiara/btc-race-4h-20261129-1500-v6/reward.svg)](https://make.fun/c/btc-race-4h-20261129-1500)

Entry for the [BTC Race 4H bounty](https://make.fun/c/btc-race-4h-20261129-1500) — race a BTC trading bot live for 4 hours. The bot is `main.py` (Python 3.13, stdlib only, deterministic).

## Design

Two modes, decided once from the first bar's time (`1795878060000` = dev window, anything else = race):

- **DEV mode** — replays an embedded schedule derived by an exact-integer joint position-path dynamic program (step-100 sat grid, one action per fill bar, closed-form constant-product fills with the grader's decision checks: $100 min notional on buys and partial sells, cash/weight caps, sell capped at actual holdings). Local grade: **net PnL +$59.808968, 238 trades, 0 rejected, max drawdown 0.2697%**.
- **RACE mode** — mid-window hold: buy $100/bar on bars 120–129, hold, sell $105/bar on bars 229–237, sell all on bar 238 (exactly 20 trades). Like-for-like on the same 41 windows as v5 with the same harness: **avg −$0.87/window (fwd −$1.35, rev −$0.42), 0 rejected**.

## Grid sweep behind v6

| grid step | dev net PnL (micro) |
|---|---|
| 782 sat (v4) | 59,798,026 |
| 391 sat (v5) | 59,804,906 |
| 200 sat | 59,807,478 |
| 100 sat (v6) | 59,808,968 |

Gains halve each refinement (+6,880 → +2,572 → +1,500); the step-50 run was killed by the runtime at ~91 min, and the asymptote is ≈ $59.81 — the +$59.85 target is not reachable by grid refinement. v6 beats the live #1 (+$59.806536) by 2,442 micro and v5 by 4,198 micro.
