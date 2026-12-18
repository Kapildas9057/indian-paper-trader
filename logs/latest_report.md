# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-18T21:24:16+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹88,790.12`
- **Realized P&L:** `₹-1,148.84`
- **Unrealized P&L:** `₹6.96`
- **Total Brokerage Paid:** `₹380.00`
- **Total Equity:** `₹98,838.12`
- **Total Closed Trades:** `9`
- **Open Positions:** `1`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | BUY | 8 | 1255.13 | 1256.00 | 1239.45 | 1285.86 | 6.96 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1256.00 | 54.56 | 1255.94 | 1255.43 | 1253.71 | 1.39 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2511.00 | 54.61 | 2509.09 | 2508.07 | 2506.33 | 5.14 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 881.50 | 55.08 | 881.61 | 881.15 | 878.45 | 1.16 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1106.90 | 63.86 | 1103.90 | 1103.14 | 1103.64 | 1.96 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1642.50 | 30.84 | 1644.85 | 1646.51 | 1647.87 | 2.02 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1107.40 | 70.58 | 1103.68 | 1100.85 | 1095.52 | 2.39 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1118 | 9 | 0.00% | -337.72 | 360.00 | -697.72 | 0.74% |
| TCS-EQ | 15 | 1119 | 12 | 25.00% | 139.92 | 480.00 | -340.08 | 0.64% |
| HDFCBANK-EQ | 15 | 1118 | 12 | 50.00% | 766.44 | 480.00 | 286.44 | 0.20% |
| INFY-EQ | 15 | 1118 | 14 | 42.86% | 167.90 | 560.00 | -392.10 | 0.81% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `9`
- **Updated At:** `2026-12-18T21:24:17+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-21`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-18.json`
- **Average Out-of-Sample Test Directional Accuracy:** `48.64%`
- **Average Out-of-Sample Test MAE:** `1.5036%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1256.00 | 1257.92 | +0.153% | **UP** | 69.4% | `BUY_ON_OPEN_OR_HOLD` | 1310.72 | 1214.96 | `RidgeRegression(alpha=40.0)` | 1.323% [0.948, 1.934] | 57.14% |
| TCS-EQ | 2511.00 | 2518.03 | +0.280% | **UP** | 70.0% | `BUY_ON_OPEN_OR_HOLD` | 2660.60 | 2398.80 | `GradientBoostedStumps(n=40, lr=0.07)` | 1.691% [1.262, 2.127] | 57.14% |
| HDFCBANK-EQ | 881.50 | 882.35 | +0.096% | **NEUTRAL** | 63.8% | `WAIT_FOR_VWAP_BREAKOUT` | 913.11 | 860.43 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.376% [1.110, 1.680] | 42.86% |
| INFY-EQ | 1106.90 | 1105.72 | -0.107% | **NEUTRAL** | 65.1% | `WAIT_FOR_VWAP_BREAKOUT` | 1168.78 | 1065.64 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.871% [1.470, 2.284] | 46.94% |
| ICICIBANK-EQ | 1642.50 | 1643.04 | +0.033% | **NEUTRAL** | 63.3% | `WAIT_FOR_VWAP_BREAKOUT` | 1701.23 | 1603.34 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.360% [1.033, 1.697] | 42.86% |
| SBIN-EQ | 1107.40 | 1107.93 | +0.048% | **NEUTRAL** | 64.1% | `WAIT_FOR_VWAP_BREAKOUT` | 1152.98 | 1077.02 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.400% [1.140, 1.631] | 44.90% |