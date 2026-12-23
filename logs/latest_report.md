# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-23T22:31:51+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹72,948.35`
- **Realized P&L:** `₹-1,563.88`
- **Unrealized P&L:** `₹67.43`
- **Total Brokerage Paid:** `₹500.00`
- **Total Equity:** `₹98,443.55`
- **Total Closed Trades:** `11`
- **Open Positions:** `3`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| ICICIBANK-EQ | BUY | 5 | 1622.51 | 1635.00 | 1602.24 | 1662.24 | 62.45 |
| SBIN-EQ | BUY | 8 | 1085.74 | 1086.90 | 1072.18 | 1112.33 | 9.28 |
| HDFCBANK-EQ | BUY | 10 | 862.93 | 862.50 | 852.15 | 884.06 | -4.30 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1230.00 | 58.99 | 1228.33 | 1227.86 | 1227.54 | 1.96 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2497.00 | 45.28 | 2496.33 | 2498.03 | 2506.36 | 3.45 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 862.50 | 50.13 | 863.00 | 862.73 | 859.69 | 1.53 | BUY (MOMENTUM_BUY) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1101.90 | 41.09 | 1102.51 | 1103.39 | 1105.30 | 1.67 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1635.00 | 61.88 | 1632.17 | 1631.21 | 1628.80 | 2.63 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1086.90 | 54.54 | 1085.99 | 1085.84 | 1084.55 | 1.97 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
### Paper Orders Placed
- **FILLED** `HDFCBANK-EQ` BUY 10 @ ₹862.93 (SL ₹852.15 | TP ₹884.06 | Brokerage ₹20.00)

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1123 | 10 | 0.00% | -387.20 | 400.00 | -787.20 | 0.79% |
| TCS-EQ | 15 | 1123 | 11 | 18.18% | -257.76 | 440.00 | -697.76 | 0.79% |
| HDFCBANK-EQ | 15 | 1121 | 12 | 41.67% | 696.72 | 480.00 | 216.72 | 0.18% |
| INFY-EQ | 15 | 1122 | 13 | 30.77% | -160.55 | 520.00 | -680.55 | 0.92% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `10`
- **Updated At:** `2026-12-23T22:31:53+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-24`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-23.json`
- **Average Out-of-Sample Test Directional Accuracy:** `47.28%`
- **Average Out-of-Sample Test MAE:** `1.4631%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1230.00 | 1227.12 | -0.234% | **DOWN** | 69.6% | `AVOID_LONG_OR_SHORT_INTRADAY` | 1179.72 | 1267.71 | `RidgeRegression(alpha=40.0)` | 1.231% [0.818, 1.766] | 55.10% |
| TCS-EQ | 2497.00 | 2493.48 | -0.141% | **NEUTRAL** | 67.6% | `WAIT_FOR_VWAP_BREAKOUT` | 2625.18 | 2411.55 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.687% [1.310, 2.148] | 53.06% |
| HDFCBANK-EQ | 862.50 | 861.33 | -0.136% | **NEUTRAL** | 65.0% | `WAIT_FOR_VWAP_BREAKOUT` | 892.60 | 842.44 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.320% [1.050, 1.638] | 44.90% |
| INFY-EQ | 1101.90 | 1100.89 | -0.092% | **NEUTRAL** | 65.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1161.39 | 1062.24 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.836% [1.475, 2.216] | 46.94% |
| ICICIBANK-EQ | 1635.00 | 1637.14 | +0.131% | **NEUTRAL** | 62.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1691.45 | 1597.37 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.351% [1.010, 1.731] | 36.73% |
| SBIN-EQ | 1086.90 | 1086.41 | -0.045% | **NEUTRAL** | 64.8% | `WAIT_FOR_VWAP_BREAKOUT` | 1131.86 | 1056.92 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.353% [1.096, 1.600] | 46.94% |