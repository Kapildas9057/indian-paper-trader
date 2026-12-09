# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-09T21:28:14+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹89,193.82`
- **Realized P&L:** `₹-639.04`
- **Unrealized P&L:** `₹0.36`
- **Total Brokerage Paid:** `₹340.00`
- **Total Equity:** `₹99,341.32`
- **Total Closed Trades:** `8`
- **Open Positions:** `1`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| SBIN-EQ | BUY | 9 | 1127.46 | 1127.50 | 1113.38 | 1155.07 | 0.36 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1320.40 | 72.76 | 1316.49 | 1312.89 | 1310.56 | 2.59 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2699.70 | 25.69 | 2710.93 | 2718.01 | 2712.02 | 5.65 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 865.75 | 53.80 | 866.30 | 865.33 | 864.23 | 1.25 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1254.50 | 54.38 | 1253.37 | 1253.23 | 1247.68 | 2.73 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1659.80 | 44.96 | 1659.65 | 1660.54 | 1665.18 | 2.00 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1127.50 | 42.55 | 1128.05 | 1128.80 | 1130.78 | 1.60 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1110 | 10 | 30.00% | 132.74 | 400.00 | -267.26 | 0.58% |
| TCS-EQ | 15 | 1109 | 11 | 18.18% | -19.92 | 440.00 | -459.92 | 0.56% |
| HDFCBANK-EQ | 15 | 1110 | 10 | 40.00% | 285.05 | 400.00 | -114.95 | 0.43% |
| INFY-EQ | 15 | 1110 | 10 | 50.00% | 331.57 | 400.00 | -68.43 | 0.38% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `8`
- **Updated At:** `2026-12-09T21:28:17+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-10`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-09.json`
- **Average Out-of-Sample Test Directional Accuracy:** `44.90%`
- **Average Out-of-Sample Test MAE:** `1.5058%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1320.40 | 1321.09 | +0.052% | **NEUTRAL** | 62.7% | `WAIT_FOR_VWAP_BREAKOUT` | 1371.47 | 1286.36 | `RidgeRegression(alpha=40.0)` | 1.387% [0.967, 2.011] | 40.82% |
| TCS-EQ | 2699.70 | 2698.11 | -0.059% | **NEUTRAL** | 65.6% | `WAIT_FOR_VWAP_BREAKOUT` | 2843.21 | 2604.02 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.683% [1.273, 2.088] | 48.98% |
| HDFCBANK-EQ | 865.75 | 866.65 | +0.104% | **NEUTRAL** | 63.2% | `WAIT_FOR_VWAP_BREAKOUT` | 898.49 | 843.92 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.431% [1.153, 1.748] | 40.82% |
| INFY-EQ | 1254.50 | 1255.50 | +0.080% | **NEUTRAL** | 63.5% | `WAIT_FOR_VWAP_BREAKOUT` | 1321.53 | 1209.81 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.864% [1.512, 2.264] | 42.86% |
| ICICIBANK-EQ | 1659.80 | 1662.47 | +0.161% | **UP** | 65.8% | `BUY_ON_OPEN_OR_HOLD` | 1731.28 | 1606.19 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.400% [1.067, 1.826] | 46.94% |
| SBIN-EQ | 1127.50 | 1127.77 | +0.024% | **NEUTRAL** | 65.4% | `WAIT_FOR_VWAP_BREAKOUT` | 1171.17 | 1098.39 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.270% [1.024, 1.509] | 48.98% |