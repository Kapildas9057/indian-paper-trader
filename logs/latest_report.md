# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-30T15:50:11+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹81,414.15`
- **Realized P&L:** `₹-1,747.38`
- **Unrealized P&L:** `₹-10.17`
- **Total Brokerage Paid:** `₹520.00`
- **Total Equity:** `₹98,202.45`
- **Total Closed Trades:** `12`
- **Open Positions:** `2`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| ICICIBANK-EQ | BUY | 5 | 1622.51 | 1635.90 | 1602.24 | 1662.24 | 66.95 |
| SBIN-EQ | BUY | 8 | 1085.74 | 1076.10 | 1072.18 | 1112.33 | -77.12 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1224.90 | 72.55 | 1214.29 | 1211.91 | 1218.45 | 3.75 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2509.10 | 67.24 | 2504.59 | 2501.99 | 2497.26 | 3.52 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 835.75 | 53.81 | 833.96 | 834.58 | 840.06 | 1.25 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1088.00 | 58.44 | 1086.07 | 1086.05 | 1088.33 | 1.59 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1635.90 | 57.51 | 1633.22 | 1633.22 | 1640.12 | 2.44 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1076.10 | 46.98 | 1075.91 | 1076.35 | 1079.63 | 1.61 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1125 | 10 | 0.00% | -362.08 | 400.00 | -762.08 | 0.77% |
| TCS-EQ | 15 | 1125 | 10 | 30.00% | -179.12 | 400.00 | -579.12 | 0.73% |
| HDFCBANK-EQ | 15 | 1125 | 11 | 36.36% | 501.36 | 440.00 | 61.36 | 0.22% |
| INFY-EQ | 15 | 1125 | 10 | 30.00% | -275.52 | 400.00 | -675.52 | 0.92% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `10`
- **Updated At:** `2026-12-30T15:50:12+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-31`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-30.json`
- **Average Out-of-Sample Test Directional Accuracy:** `51.70%`
- **Average Out-of-Sample Test MAE:** `1.3227%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1224.90 | 1228.49 | +0.293% | **UP** | 69.9% | `BUY_ON_OPEN_OR_HOLD` | 1272.72 | 1189.04 | `GradientBoostedStumps(n=40, lr=0.07)` | 1.063% [0.667, 1.606] | 53.06% |
| TCS-EQ | 2509.10 | 2503.66 | -0.217% | **DOWN** | 71.3% | `AVOID_LONG_OR_SHORT_INTRADAY` | 2373.58 | 2610.74 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.366% [1.100, 1.730] | 61.22% |
| HDFCBANK-EQ | 835.75 | 836.25 | +0.060% | **NEUTRAL** | 63.6% | `WAIT_FOR_VWAP_BREAKOUT` | 865.70 | 815.78 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.286% [1.015, 1.594] | 42.86% |
| INFY-EQ | 1088.00 | 1087.52 | -0.044% | **NEUTRAL** | 66.9% | `WAIT_FOR_VWAP_BREAKOUT` | 1141.86 | 1052.10 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.629% [1.306, 1.968] | 53.06% |
| ICICIBANK-EQ | 1635.90 | 1638.45 | +0.156% | **UP** | 68.1% | `BUY_ON_OPEN_OR_HOLD` | 1697.88 | 1589.42 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.208% [0.841, 1.609] | 53.06% |
| SBIN-EQ | 1076.10 | 1077.33 | +0.114% | **NEUTRAL** | 65.4% | `WAIT_FOR_VWAP_BREAKOUT` | 1118.33 | 1047.95 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.383% [1.135, 1.662] | 46.94% |