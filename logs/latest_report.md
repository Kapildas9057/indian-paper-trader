# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-23T15:05:32+05:30`
- **NSE Live Market Hours:** `OPEN`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹71,272.81`
- **Realized P&L:** `₹-1,386.84`
- **Unrealized P&L:** `₹-97.75`
- **Total Brokerage Paid:** `₹460.00`
- **Total Equity:** `₹98,455.41`
- **Total Closed Trades:** `10`
- **Open Positions:** `3`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| HDFCBANK-EQ | BUY | 12 | 873.49 | 863.00 | 862.57 | 894.88 | -125.88 |
| ICICIBANK-EQ | BUY | 5 | 1622.51 | 1629.00 | 1602.24 | 1662.24 | 32.45 |
| SBIN-EQ | BUY | 8 | 1085.74 | 1085.20 | 1072.18 | 1112.33 | -4.32 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1226.30 | 45.99 | 1226.65 | 1227.10 | 1227.42 | 1.51 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2497.50 | 42.16 | 2498.28 | 2499.50 | 2508.47 | 3.17 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 863.00 | 53.54 | 863.33 | 862.74 | 859.36 | 1.48 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1102.70 | 41.27 | 1103.61 | 1104.13 | 1106.28 | 1.45 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1629.00 | 47.56 | 1630.63 | 1630.35 | 1628.18 | 2.62 | BUY (MOMENTUM_BUY) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1085.20 | 48.22 | 1086.09 | 1085.91 | 1084.46 | 1.70 | BUY (MOMENTUM_BUY) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
### Paper Orders Placed
- **FILLED** `SBIN-EQ` BUY 8 @ ₹1085.74 (SL ₹1072.18 | TP ₹1112.33 | Brokerage ₹20.00)

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1119 | 10 | 0.00% | -412.80 | 400.00 | -812.80 | 0.81% |
| TCS-EQ | 15 | 1119 | 11 | 18.18% | -257.76 | 440.00 | -697.76 | 0.79% |
| HDFCBANK-EQ | 15 | 1117 | 12 | 41.67% | 688.92 | 480.00 | 208.92 | 0.18% |
| INFY-EQ | 15 | 1118 | 13 | 30.77% | -160.55 | 520.00 | -680.55 | 0.92% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `10`
- **Updated At:** `2026-12-23T15:05:34+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-24`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-23.json`
- **Average Out-of-Sample Test Directional Accuracy:** `46.94%`
- **Average Out-of-Sample Test MAE:** `1.4628%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1226.30 | 1223.23 | -0.250% | **DOWN** | 69.7% | `AVOID_LONG_OR_SHORT_INTRADAY` | 1176.02 | 1264.01 | `RidgeRegression(alpha=40.0)` | 1.237% [0.824, 1.772] | 55.10% |
| TCS-EQ | 2497.50 | 2493.98 | -0.141% | **NEUTRAL** | 67.6% | `WAIT_FOR_VWAP_BREAKOUT` | 2625.32 | 2412.29 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.686% [1.309, 2.147] | 53.06% |
| HDFCBANK-EQ | 863.00 | 861.97 | -0.119% | **NEUTRAL** | 64.8% | `WAIT_FOR_VWAP_BREAKOUT` | 893.10 | 842.94 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.319% [1.048, 1.637] | 44.90% |
| INFY-EQ | 1102.70 | 1101.69 | -0.092% | **NEUTRAL** | 65.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1162.08 | 1063.11 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.835% [1.474, 2.216] | 46.94% |
| ICICIBANK-EQ | 1629.00 | 1630.69 | +0.104% | **NEUTRAL** | 61.8% | `WAIT_FOR_VWAP_BREAKOUT` | 1685.45 | 1591.37 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.343% [0.998, 1.724] | 36.73% |
| SBIN-EQ | 1085.20 | 1084.70 | -0.046% | **NEUTRAL** | 64.1% | `WAIT_FOR_VWAP_BREAKOUT` | 1130.06 | 1055.30 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.356% [1.100, 1.607] | 44.90% |