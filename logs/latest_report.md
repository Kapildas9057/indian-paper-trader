# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-22T15:21:17+05:30`
- **NSE Live Market Hours:** `OPEN`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹79,978.73`
- **Realized P&L:** `₹-1,386.84`
- **Unrealized P&L:** `₹-98.73`
- **Total Brokerage Paid:** `₹440.00`
- **Total Equity:** `₹98,474.43`
- **Total Closed Trades:** `10`
- **Open Positions:** `2`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| HDFCBANK-EQ | BUY | 12 | 873.49 | 865.60 | 862.57 | 894.88 | -94.68 |
| ICICIBANK-EQ | BUY | 5 | 1622.51 | 1621.70 | 1602.24 | 1662.24 | -4.05 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1228.50 | 64.27 | 1227.07 | 1225.78 | 1226.18 | 1.87 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2525.90 | 75.00 | 2519.50 | 2514.12 | 2509.06 | 4.28 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 865.60 | 57.74 | 865.42 | 864.68 | 863.83 | 1.32 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1113.40 | 63.21 | 1111.13 | 1109.80 | 1110.54 | 2.08 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1621.70 | 47.08 | 1622.97 | 1622.86 | 1621.14 | 2.29 | BUY (MOMENTUM_BUY) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1083.90 | 70.22 | 1082.69 | 1079.52 | 1074.63 | 1.95 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
### Paper Orders Placed
- **FILLED** `ICICIBANK-EQ` BUY 5 @ ₹1622.51 (SL ₹1602.24 | TP ₹1662.24 | Brokerage ₹20.00)

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1120 | 10 | 0.00% | -445.84 | 400.00 | -845.84 | 0.88% |
| TCS-EQ | 15 | 1121 | 10 | 10.00% | -308.52 | 400.00 | -708.52 | 0.71% |
| HDFCBANK-EQ | 15 | 1119 | 12 | 41.67% | 678.12 | 480.00 | 198.12 | 0.18% |
| INFY-EQ | 15 | 1119 | 12 | 33.33% | -30.32 | 480.00 | -510.32 | 0.81% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `10`
- **Updated At:** `2026-12-22T15:21:19+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-23`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-22.json`
- **Average Out-of-Sample Test Directional Accuracy:** `49.32%`
- **Average Out-of-Sample Test MAE:** `1.4633%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1228.50 | 1226.35 | -0.175% | **DOWN** | 68.2% | `AVOID_LONG_OR_SHORT_INTRADAY` | 1176.26 | 1267.68 | `RidgeRegression(alpha=40.0)` | 1.251% [0.842, 1.801] | 53.06% |
| TCS-EQ | 2525.90 | 2520.32 | -0.221% | **DOWN** | 68.9% | `AVOID_LONG_OR_SHORT_INTRADAY` | 2382.06 | 2633.78 | `GradientBoostedStumps(n=25, lr=0.07)` | 1.690% [1.312, 2.171] | 55.10% |
| HDFCBANK-EQ | 865.60 | 864.45 | -0.133% | **NEUTRAL** | 65.7% | `WAIT_FOR_VWAP_BREAKOUT` | 896.00 | 845.33 | `GradientBoostedStumps(n=25, lr=0.07)` | 1.272% [0.993, 1.621] | 46.94% |
| INFY-EQ | 1113.40 | 1112.68 | -0.065% | **NEUTRAL** | 65.6% | `WAIT_FOR_VWAP_BREAKOUT` | 1174.04 | 1072.97 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.817% [1.500, 2.243] | 48.98% |
| ICICIBANK-EQ | 1621.70 | 1624.07 | +0.146% | **NEUTRAL** | 65.7% | `WAIT_FOR_VWAP_BREAKOUT` | 1678.02 | 1584.15 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.352% [1.014, 1.761] | 46.94% |
| SBIN-EQ | 1083.90 | 1084.24 | +0.031% | **NEUTRAL** | 64.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1130.25 | 1053.00 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.397% [1.135, 1.634] | 44.90% |