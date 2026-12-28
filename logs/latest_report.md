# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-28T16:22:20+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹72,948.35`
- **Realized P&L:** `₹-1,563.88`
- **Unrealized P&L:** `₹206.43`
- **Total Brokerage Paid:** `₹500.00`
- **Total Equity:** `₹98,582.55`
- **Total Closed Trades:** `11`
- **Open Positions:** `3`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| ICICIBANK-EQ | BUY | 5 | 1622.51 | 1649.50 | 1602.24 | 1662.24 | 134.95 |
| SBIN-EQ | BUY | 8 | 1085.74 | 1099.90 | 1072.18 | 1112.33 | 113.28 |
| HDFCBANK-EQ | BUY | 10 | 862.93 | 858.75 | 852.15 | 884.06 | -41.80 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1228.20 | 46.08 | 1229.05 | 1228.80 | 1230.97 | 1.26 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2480.50 | 66.44 | 2477.97 | 2475.65 | 2468.61 | 3.56 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 858.75 | 58.20 | 858.35 | 857.81 | 857.05 | 1.28 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1088.70 | 54.99 | 1088.76 | 1087.94 | 1086.97 | 1.66 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1649.50 | 58.37 | 1649.87 | 1648.20 | 1644.34 | 2.18 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1099.90 | 67.25 | 1098.86 | 1097.90 | 1094.66 | 1.17 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1125 | 10 | 0.00% | -392.64 | 400.00 | -792.64 | 0.79% |
| TCS-EQ | 15 | 1125 | 12 | 25.00% | -213.24 | 480.00 | -693.24 | 0.79% |
| HDFCBANK-EQ | 15 | 1125 | 12 | 41.67% | 551.04 | 480.00 | 71.04 | 0.22% |
| INFY-EQ | 15 | 1125 | 13 | 30.77% | -160.55 | 520.00 | -680.55 | 0.92% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `10`
- **Updated At:** `2026-12-28T16:22:21+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-29`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-28.json`
- **Average Out-of-Sample Test Directional Accuracy:** `50.70%`
- **Average Out-of-Sample Test MAE:** `1.3745%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1228.20 | 1225.20 | -0.244% | **DOWN** | 70.9% | `AVOID_LONG_OR_SHORT_INTRADAY` | 1180.66 | 1263.86 | `RidgeRegression(alpha=40.0)` | 1.201% [0.827, 1.756] | 58.33% |
| TCS-EQ | 2480.50 | 2476.48 | -0.162% | **DOWN** | 69.0% | `AVOID_LONG_OR_SHORT_INTRADAY` | 2344.38 | 2582.59 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.446% [1.083, 1.794] | 56.25% |
| HDFCBANK-EQ | 858.75 | 857.88 | -0.101% | **NEUTRAL** | 64.3% | `WAIT_FOR_VWAP_BREAKOUT` | 887.39 | 839.66 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.271% [1.000, 1.638] | 43.75% |
| INFY-EQ | 1088.70 | 1087.62 | -0.099% | **NEUTRAL** | 66.2% | `WAIT_FOR_VWAP_BREAKOUT` | 1145.72 | 1050.68 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.730% [1.367, 2.081] | 50.00% |
| ICICIBANK-EQ | 1649.50 | 1651.83 | +0.141% | **NEUTRAL** | 66.1% | `WAIT_FOR_VWAP_BREAKOUT` | 1704.20 | 1613.03 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.234% [0.907, 1.672] | 47.92% |
| SBIN-EQ | 1099.90 | 1100.66 | +0.069% | **NEUTRAL** | 65.4% | `WAIT_FOR_VWAP_BREAKOUT` | 1142.36 | 1071.59 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.364% [1.157, 1.662] | 47.92% |