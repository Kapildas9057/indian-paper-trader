# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-16T04:09:51+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹89,193.82`
- **Realized P&L:** `₹-639.04`
- **Unrealized P&L:** `₹-53.64`
- **Total Brokerage Paid:** `₹340.00`
- **Total Equity:** `₹99,287.32`
- **Total Closed Trades:** `8`
- **Open Positions:** `1`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| SBIN-EQ | BUY | 9 | 1127.46 | 1121.50 | 1113.38 | 1155.07 | -53.64 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1274.00 | 46.60 | 1273.60 | 1274.56 | 1276.29 | 2.48 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2640.60 | 40.87 | 2639.43 | 2644.98 | 2646.97 | 4.69 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 877.30 | 40.22 | 877.85 | 878.33 | 879.09 | 1.43 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1167.60 | 31.57 | 1168.76 | 1171.43 | 1174.06 | 1.94 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1674.00 | 59.49 | 1671.29 | 1671.01 | 1667.98 | 2.80 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1121.50 | 52.38 | 1120.04 | 1120.70 | 1122.09 | 1.44 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1115 | 8 | 12.50% | -62.30 | 320.00 | -382.30 | 0.61% |
| TCS-EQ | 15 | 1114 | 11 | 27.27% | 236.80 | 440.00 | -203.20 | 0.35% |
| HDFCBANK-EQ | 15 | 1115 | 11 | 36.36% | 374.28 | 440.00 | -65.72 | 0.41% |
| INFY-EQ | 15 | 1114 | 11 | 45.45% | 361.18 | 440.00 | -78.82 | 0.33% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `8`
- **Updated At:** `2026-12-16T04:09:53+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-17`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-16.json`
- **Average Out-of-Sample Test Directional Accuracy:** `45.14%`
- **Average Out-of-Sample Test MAE:** `1.4852%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1274.00 | 1273.96 | -0.003% | **NEUTRAL** | 66.3% | `WAIT_FOR_VWAP_BREAKOUT` | 1325.62 | 1239.58 | `RidgeRegression(alpha=40.0)` | 1.338% [0.946, 1.891] | 52.08% |
| TCS-EQ | 2640.60 | 2634.87 | -0.217% | **DOWN** | 67.1% | `AVOID_LONG_OR_SHORT_INTRADAY` | 2490.10 | 2753.47 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.646% [1.256, 2.132] | 50.00% |
| HDFCBANK-EQ | 877.30 | 877.55 | +0.028% | **NEUTRAL** | 63.6% | `WAIT_FOR_VWAP_BREAKOUT` | 910.20 | 855.36 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.401% [1.095, 1.703] | 43.75% |
| INFY-EQ | 1167.60 | 1167.53 | -0.006% | **NEUTRAL** | 64.8% | `WAIT_FOR_VWAP_BREAKOUT` | 1232.69 | 1124.21 | `RidgeRegression(alpha=40.0)` | 1.895% [1.523, 2.315] | 47.92% |
| ICICIBANK-EQ | 1674.00 | 1677.06 | +0.183% | **UP** | 66.4% | `BUY_ON_OPEN_OR_HOLD` | 1741.14 | 1623.64 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.331% [1.004, 1.673] | 47.92% |
| SBIN-EQ | 1121.50 | 1123.05 | +0.138% | **NEUTRAL** | 59.5% | `WAIT_FOR_VWAP_BREAKOUT` | 1164.12 | 1093.08 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.300% [1.077, 1.572] | 29.17% |