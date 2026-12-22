# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-22T22:54:03+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹79,978.73`
- **Realized P&L:** `₹-1,386.84`
- **Unrealized P&L:** `₹-111.53`
- **Total Brokerage Paid:** `₹440.00`
- **Total Equity:** `₹98,461.63`
- **Total Closed Trades:** `10`
- **Open Positions:** `2`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| HDFCBANK-EQ | BUY | 12 | 873.49 | 865.20 | 862.57 | 894.88 | -99.48 |
| ICICIBANK-EQ | BUY | 5 | 1622.51 | 1620.10 | 1602.24 | 1662.24 | -12.05 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1233.90 | 75.83 | 1228.35 | 1226.48 | 1226.37 | 2.29 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2526.00 | 71.91 | 2520.40 | 2515.00 | 2508.90 | 4.44 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 865.20 | 54.89 | 865.36 | 864.71 | 863.70 | 1.38 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1113.80 | 64.28 | 1111.60 | 1110.13 | 1109.94 | 2.08 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1620.10 | 42.44 | 1622.12 | 1622.47 | 1620.90 | 2.31 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1083.90 | 70.22 | 1082.93 | 1079.92 | 1074.76 | 1.92 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1121 | 10 | 0.00% | -449.84 | 400.00 | -849.84 | 0.88% |
| TCS-EQ | 15 | 1122 | 11 | 18.18% | -257.76 | 440.00 | -697.76 | 0.79% |
| HDFCBANK-EQ | 15 | 1120 | 12 | 41.67% | 676.92 | 480.00 | 196.92 | 0.18% |
| INFY-EQ | 15 | 1120 | 13 | 30.77% | -160.55 | 520.00 | -680.55 | 0.92% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `10`
- **Updated At:** `2026-12-22T22:54:05+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-23`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-22.json`
- **Average Out-of-Sample Test Directional Accuracy:** `49.32%`
- **Average Out-of-Sample Test MAE:** `1.4620%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1233.90 | 1231.48 | -0.196% | **DOWN** | 68.5% | `AVOID_LONG_OR_SHORT_INTRADAY` | 1181.66 | 1273.08 | `RidgeRegression(alpha=40.0)` | 1.243% [0.828, 1.797] | 53.06% |
| TCS-EQ | 2526.00 | 2520.42 | -0.221% | **DOWN** | 68.9% | `AVOID_LONG_OR_SHORT_INTRADAY` | 2382.16 | 2633.88 | `GradientBoostedStumps(n=25, lr=0.07)` | 1.690% [1.312, 2.171] | 55.10% |
| HDFCBANK-EQ | 865.20 | 863.72 | -0.171% | **DOWN** | 66.0% | `AVOID_LONG_OR_SHORT_INTRADAY` | 831.42 | 890.54 | `GradientBoostedStumps(n=25, lr=0.07)` | 1.272% [0.993, 1.621] | 46.94% |
| INFY-EQ | 1113.80 | 1113.08 | -0.065% | **NEUTRAL** | 65.6% | `WAIT_FOR_VWAP_BREAKOUT` | 1174.44 | 1073.37 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.816% [1.498, 2.243] | 48.98% |
| ICICIBANK-EQ | 1620.10 | 1619.91 | -0.012% | **NEUTRAL** | 64.5% | `WAIT_FOR_VWAP_BREAKOUT` | 1676.42 | 1582.55 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.354% [1.016, 1.761] | 46.94% |
| SBIN-EQ | 1083.90 | 1084.24 | +0.031% | **NEUTRAL** | 64.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1130.41 | 1052.89 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.397% [1.135, 1.634] | 44.90% |