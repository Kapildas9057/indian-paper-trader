# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-24T15:22:32+05:30`
- **NSE Live Market Hours:** `OPEN`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹72,948.35`
- **Realized P&L:** `₹-1,563.88`
- **Unrealized P&L:** `₹79.63`
- **Total Brokerage Paid:** `₹500.00`
- **Total Equity:** `₹98,455.75`
- **Total Closed Trades:** `11`
- **Open Positions:** `3`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| ICICIBANK-EQ | BUY | 5 | 1622.51 | 1631.10 | 1602.24 | 1662.24 | 42.95 |
| SBIN-EQ | BUY | 8 | 1085.74 | 1093.30 | 1072.18 | 1112.33 | 60.48 |
| HDFCBANK-EQ | BUY | 10 | 862.93 | 860.55 | 852.15 | 884.06 | -23.80 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1227.10 | 53.12 | 1227.30 | 1226.76 | 1227.72 | 1.34 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2470.40 | 47.32 | 2471.85 | 2471.60 | 2477.48 | 4.88 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 860.55 | 51.28 | 860.40 | 860.42 | 859.43 | 0.93 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1081.90 | 36.17 | 1083.14 | 1083.90 | 1089.48 | 1.64 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1631.10 | 43.80 | 1631.92 | 1632.84 | 1630.59 | 2.12 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1093.30 | 54.41 | 1093.11 | 1092.74 | 1091.25 | 1.45 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1123 | 10 | 0.00% | -387.20 | 400.00 | -787.20 | 0.79% |
| TCS-EQ | 15 | 1123 | 11 | 18.18% | -257.76 | 440.00 | -697.76 | 0.79% |
| HDFCBANK-EQ | 15 | 1122 | 13 | 38.46% | 706.20 | 520.00 | 186.20 | 0.18% |
| INFY-EQ | 15 | 1122 | 13 | 30.77% | -160.55 | 520.00 | -680.55 | 0.92% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `10`
- **Updated At:** `2026-12-24T15:22:33+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-25`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-24.json`
- **Average Out-of-Sample Test Directional Accuracy:** `47.96%`
- **Average Out-of-Sample Test MAE:** `1.4078%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1227.10 | 1224.25 | -0.232% | **DOWN** | 66.7% | `AVOID_LONG_OR_SHORT_INTRADAY` | 1178.62 | 1263.46 | `RidgeRegression(alpha=40.0)` | 1.234% [0.862, 1.860] | 46.94% |
| TCS-EQ | 2470.40 | 2466.25 | -0.168% | **DOWN** | 68.6% | `AVOID_LONG_OR_SHORT_INTRADAY` | 2330.64 | 2575.22 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.516% [1.174, 1.855] | 55.10% |
| HDFCBANK-EQ | 860.55 | 857.63 | -0.339% | **DOWN** | 66.9% | `AVOID_LONG_OR_SHORT_INTRADAY` | 827.93 | 885.01 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.276% [1.024, 1.651] | 44.90% |
| INFY-EQ | 1081.90 | 1081.41 | -0.045% | **NEUTRAL** | 65.4% | `WAIT_FOR_VWAP_BREAKOUT` | 1141.07 | 1042.46 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.778% [1.471, 2.128] | 48.98% |
| ICICIBANK-EQ | 1631.10 | 1633.47 | +0.145% | **NEUTRAL** | 65.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1685.68 | 1594.72 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.315% [1.007, 1.777] | 44.90% |
| SBIN-EQ | 1093.30 | 1093.00 | -0.027% | **NEUTRAL** | 64.7% | `WAIT_FOR_VWAP_BREAKOUT` | 1136.43 | 1064.55 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.328% [1.056, 1.634] | 46.94% |