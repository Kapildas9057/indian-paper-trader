# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-17T21:27:41+05:30`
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
| RELIANCE-EQ | 2885 | 1241.00 | 59.16 | 1238.76 | 1238.56 | 1237.48 | 2.85 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2494.00 | 39.71 | 2492.20 | 2497.60 | 2520.73 | 5.27 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 876.20 | 57.01 | 875.51 | 874.87 | 873.34 | 1.88 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1099.80 | 32.31 | 1100.14 | 1101.64 | 1107.88 | 1.53 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1660.00 | 66.11 | 1656.26 | 1655.06 | 1653.10 | 3.13 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1085.20 | 39.48 | 1085.77 | 1086.81 | 1086.36 | 1.61 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1117 | 9 | 0.00% | -398.70 | 360.00 | -758.70 | 0.76% |
| TCS-EQ | 15 | 1117 | 12 | 25.00% | 30.76 | 480.00 | -449.24 | 0.61% |
| HDFCBANK-EQ | 15 | 1117 | 12 | 41.67% | 599.28 | 480.00 | 119.28 | 0.23% |
| INFY-EQ | 15 | 1117 | 14 | 35.71% | 31.69 | 560.00 | -528.31 | 0.77% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `9`
- **Updated At:** `2026-12-17T21:27:44+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-18`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-17.json`
- **Average Out-of-Sample Test Directional Accuracy:** `44.90%`
- **Average Out-of-Sample Test MAE:** `1.4794%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1241.00 | 1242.04 | +0.084% | **NEUTRAL** | 66.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1291.02 | 1207.65 | `GradientBoostedStumps(n=25, lr=0.07)` | 1.196% [0.762, 1.736] | 48.98% |
| TCS-EQ | 2494.00 | 2501.38 | +0.296% | **UP** | 67.9% | `BUY_ON_OPEN_OR_HOLD` | 2644.08 | 2381.44 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.702% [1.294, 2.133] | 51.02% |
| HDFCBANK-EQ | 876.20 | 876.93 | +0.083% | **NEUTRAL** | 64.4% | `WAIT_FOR_VWAP_BREAKOUT` | 908.04 | 854.97 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.380% [1.108, 1.680] | 44.90% |
| INFY-EQ | 1099.80 | 1099.36 | -0.040% | **NEUTRAL** | 65.4% | `WAIT_FOR_VWAP_BREAKOUT` | 1163.52 | 1057.32 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.878% [1.516, 2.240] | 48.98% |
| ICICIBANK-EQ | 1660.00 | 1661.06 | +0.064% | **NEUTRAL** | 65.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1720.03 | 1619.98 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.352% [1.029, 1.754] | 46.94% |
| SBIN-EQ | 1085.20 | 1085.32 | +0.011% | **NEUTRAL** | 58.1% | `WAIT_FOR_VWAP_BREAKOUT` | 1129.23 | 1055.85 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.369% [1.132, 1.662] | 28.57% |