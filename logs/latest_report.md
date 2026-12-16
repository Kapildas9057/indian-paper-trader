# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-16T19:28:31+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹98,851.16`
- **Realized P&L:** `₹-1,148.84`
- **Unrealized P&L:** `₹0.00`
- **Total Brokerage Paid:** `₹360.00`
- **Total Equity:** `₹98,851.16`
- **Total Closed Trades:** `9`
- **Open Positions:** `0`

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1239.70 | 21.36 | 1243.01 | 1245.49 | 1252.35 | 1.66 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2567.30 | 41.34 | 2569.36 | 2570.56 | 2585.18 | 4.25 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 877.00 | 64.44 | 876.42 | 875.12 | 873.78 | 1.48 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1123.00 | 53.86 | 1122.70 | 1122.19 | 1125.67 | 1.62 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1635.00 | 27.27 | 1637.88 | 1639.94 | 1643.35 | 2.09 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1075.80 | 37.90 | 1077.05 | 1078.83 | 1087.68 | 2.08 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1116 | 9 | 11.11% | -193.42 | 360.00 | -553.42 | 0.78% |
| TCS-EQ | 15 | 1116 | 11 | 27.27% | 162.60 | 440.00 | -277.40 | 0.44% |
| HDFCBANK-EQ | 15 | 1116 | 12 | 33.33% | 402.72 | 480.00 | -77.28 | 0.41% |
| INFY-EQ | 15 | 1116 | 13 | 38.46% | 95.59 | 520.00 | -424.41 | 0.67% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `9`
- **Updated At:** `2026-12-16T19:28:33+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-17`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-16.json`
- **Average Out-of-Sample Test Directional Accuracy:** `45.92%`
- **Average Out-of-Sample Test MAE:** `1.4819%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1239.70 | 1241.05 | +0.109% | **NEUTRAL** | 67.5% | `WAIT_FOR_VWAP_BREAKOUT` | 1290.80 | 1205.63 | `RidgeRegression(alpha=40.0)` | 1.340% [0.920, 1.894] | 53.06% |
| TCS-EQ | 2567.30 | 2562.70 | -0.179% | **DOWN** | 67.1% | `AVOID_LONG_OR_SHORT_INTRADAY` | 2418.00 | 2679.28 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.670% [1.275, 2.167] | 51.02% |
| HDFCBANK-EQ | 877.00 | 878.03 | +0.118% | **NEUTRAL** | 64.1% | `WAIT_FOR_VWAP_BREAKOUT` | 908.39 | 856.07 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.347% [1.056, 1.619] | 42.86% |
| INFY-EQ | 1123.00 | 1121.93 | -0.095% | **NEUTRAL** | 65.8% | `WAIT_FOR_VWAP_BREAKOUT` | 1186.85 | 1080.44 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.852% [1.483, 2.214] | 48.98% |
| ICICIBANK-EQ | 1635.00 | 1637.53 | +0.155% | **UP** | 67.3% | `BUY_ON_OPEN_OR_HOLD` | 1701.48 | 1585.14 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.323% [0.991, 1.741] | 51.02% |
| SBIN-EQ | 1075.80 | 1077.06 | +0.117% | **NEUTRAL** | 59.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1120.15 | 1046.23 | `GradientBoostedStumps(n=25, lr=0.07)` | 1.360% [1.134, 1.621] | 28.57% |