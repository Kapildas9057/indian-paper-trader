# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-25T22:34:50+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹72,948.35`
- **Realized P&L:** `₹-1,563.88`
- **Unrealized P&L:** `₹30.63`
- **Total Brokerage Paid:** `₹500.00`
- **Total Equity:** `₹98,406.75`
- **Total Closed Trades:** `11`
- **Open Positions:** `3`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| ICICIBANK-EQ | BUY | 5 | 1622.51 | 1630.00 | 1602.24 | 1662.24 | 37.45 |
| SBIN-EQ | BUY | 8 | 1085.74 | 1091.80 | 1072.18 | 1112.33 | 48.48 |
| HDFCBANK-EQ | BUY | 10 | 862.93 | 857.40 | 852.15 | 884.06 | -55.30 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1227.90 | 58.37 | 1227.49 | 1226.89 | 1227.66 | 1.40 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2468.20 | 43.78 | 2471.18 | 2471.32 | 2476.33 | 5.05 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 857.40 | 32.61 | 859.74 | 860.12 | 859.40 | 1.07 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1080.00 | 29.94 | 1082.32 | 1083.44 | 1088.54 | 1.74 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1630.00 | 42.12 | 1631.20 | 1632.41 | 1630.60 | 2.18 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1091.80 | 46.65 | 1092.80 | 1092.63 | 1091.32 | 1.49 | BUY (MOMENTUM_BUY) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1124 | 10 | 0.00% | -387.20 | 400.00 | -787.20 | 0.79% |
| TCS-EQ | 15 | 1124 | 11 | 18.18% | -257.76 | 440.00 | -697.76 | 0.79% |
| HDFCBANK-EQ | 15 | 1123 | 13 | 38.46% | 703.80 | 520.00 | 183.80 | 0.18% |
| INFY-EQ | 15 | 1123 | 13 | 30.77% | -160.55 | 520.00 | -680.55 | 0.92% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `10`
- **Updated At:** `2026-12-25T22:34:52+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-28`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-25.json`
- **Average Out-of-Sample Test Directional Accuracy:** `47.62%`
- **Average Out-of-Sample Test MAE:** `1.4102%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1227.90 | 1225.17 | -0.222% | **DOWN** | 66.6% | `AVOID_LONG_OR_SHORT_INTRADAY` | 1179.42 | 1264.26 | `RidgeRegression(alpha=40.0)` | 1.233% [0.860, 1.858] | 46.94% |
| TCS-EQ | 2468.20 | 2464.05 | -0.168% | **DOWN** | 68.6% | `AVOID_LONG_OR_SHORT_INTRADAY` | 2328.44 | 2573.02 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.518% [1.175, 1.858] | 55.10% |
| HDFCBANK-EQ | 857.40 | 856.69 | -0.083% | **NEUTRAL** | 64.5% | `WAIT_FOR_VWAP_BREAKOUT` | 886.76 | 837.83 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.283% [1.035, 1.651] | 44.90% |
| INFY-EQ | 1080.00 | 1079.50 | -0.046% | **NEUTRAL** | 65.5% | `WAIT_FOR_VWAP_BREAKOUT` | 1139.17 | 1040.56 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.782% [1.476, 2.135] | 48.98% |
| ICICIBANK-EQ | 1630.00 | 1632.36 | +0.145% | **NEUTRAL** | 65.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1684.58 | 1593.62 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.316% [1.009, 1.777] | 44.90% |
| SBIN-EQ | 1091.80 | 1091.48 | -0.029% | **NEUTRAL** | 64.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1134.93 | 1063.05 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.329% [1.059, 1.636] | 44.90% |