# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-02T01:57:57+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹70,656.96`
- **Realized P&L:** `₹-395.81`
- **Unrealized P&L:** `₹15.92`
- **Total Brokerage Paid:** `₹180.00`
- **Total Equity:** `₹99,560.11`
- **Total Closed Trades:** `3`
- **Open Positions:** `3`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| TCS-EQ | BUY | 4 | 2601.50 | 2625.10 | 2569.00 | 2665.20 | 94.40 |
| INFY-EQ | BUY | 9 | 1184.99 | 1176.70 | 1170.19 | 1214.01 | -74.61 |
| HDFCBANK-EQ | BUY | 9 | 868.48 | 868.05 | 857.63 | 889.75 | -3.87 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1369.10 | 40.44 | 1371.23 | 1371.54 | 1373.49 | 2.15 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2625.10 | 76.95 | 2619.32 | 2608.64 | 2599.16 | 4.91 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 868.05 | 42.31 | 871.30 | 870.61 | 867.88 | 1.99 | BUY (MOMENTUM_BUY) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1176.70 | 52.96 | 1180.37 | 1177.07 | 1170.15 | 2.32 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1646.00 | 42.83 | 1650.44 | 1649.68 | 1650.33 | 3.41 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1135.70 | 38.54 | 1137.07 | 1137.65 | 1139.84 | 1.46 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
### Paper Orders Placed
- **FILLED** `HDFCBANK-EQ` BUY 9 @ ₹868.48 (SL ₹857.63 | TP ₹889.75 | Brokerage ₹20.00)

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1107 | 9 | 55.56% | 682.90 | 360.00 | 322.90 | 0.19% |
| TCS-EQ | 15 | 1105 | 12 | 25.00% | -223.28 | 480.00 | -703.28 | 1.10% |
| HDFCBANK-EQ | 15 | 1109 | 10 | 40.00% | 85.94 | 400.00 | -314.06 | 0.36% |
| INFY-EQ | 15 | 1108 | 10 | 30.00% | -47.13 | 400.00 | -447.13 | 0.63% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `3`
- **Updated At:** `2026-12-02T01:57:58+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-03`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-02.json`
- **Average Out-of-Sample Test Directional Accuracy:** `44.10%`
- **Average Out-of-Sample Test MAE:** `1.4592%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1369.10 | 1366.57 | -0.185% | **DOWN** | 66.4% | `AVOID_LONG_OR_SHORT_INTRADAY` | 1308.68 | 1414.41 | `GradientBoostedStumps(n=40, lr=0.07)` | 1.331% [0.960, 1.878] | 47.92% |
| TCS-EQ | 2625.10 | 2621.92 | -0.121% | **NEUTRAL** | 66.4% | `WAIT_FOR_VWAP_BREAKOUT` | 2760.59 | 2534.78 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.577% [1.143, 1.987] | 50.00% |
| HDFCBANK-EQ | 868.05 | 869.07 | +0.118% | **NEUTRAL** | 63.5% | `WAIT_FOR_VWAP_BREAKOUT` | 904.34 | 843.86 | `GradientBoostedStumps(n=25, lr=0.07)` | 1.499% [1.222, 1.752] | 41.67% |
| INFY-EQ | 1176.70 | 1176.92 | +0.019% | **NEUTRAL** | 65.6% | `WAIT_FOR_VWAP_BREAKOUT` | 1242.60 | 1132.77 | `RidgeRegression(alpha=40.0)` | 1.821% [1.452, 2.173] | 50.00% |
| ICICIBANK-EQ | 1646.00 | 1649.97 | +0.241% | **UP** | 65.5% | `BUY_ON_OPEN_OR_HOLD` | 1725.66 | 1586.26 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.295% [0.963, 1.605] | 43.75% |
| SBIN-EQ | 1135.70 | 1135.20 | -0.044% | **NEUTRAL** | 59.4% | `WAIT_FOR_VWAP_BREAKOUT` | 1183.76 | 1103.66 | `GradientBoostedStumps(n=40, lr=0.07)` | 1.231% [1.004, 1.473] | 31.25% |