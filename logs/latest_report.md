# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-08T19:27:05+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹79,182.86`
- **Realized P&L:** `₹-865.12`
- **Unrealized P&L:** `₹123.48`
- **Total Brokerage Paid:** `₹320.00`
- **Total Equity:** `₹99,218.36`
- **Total Closed Trades:** `7`
- **Open Positions:** `2`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| SBIN-EQ | BUY | 9 | 1127.46 | 1127.50 | 1113.38 | 1155.07 | 0.36 |
| INFY-EQ | BUY | 8 | 1220.61 | 1236.00 | 1205.36 | 1250.50 | 123.12 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1323.00 | 26.72 | 1324.51 | 1327.00 | 1330.37 | 2.02 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2673.00 | 46.22 | 2674.15 | 2675.14 | 2672.66 | 4.46 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 871.00 | 39.69 | 871.85 | 872.43 | 873.18 | 1.31 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1236.00 | 31.41 | 1238.17 | 1241.72 | 1242.98 | 2.72 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1665.20 | 53.40 | 1664.34 | 1664.25 | 1666.87 | 2.77 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1127.50 | 42.06 | 1128.74 | 1128.87 | 1131.69 | 1.62 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1109 | 10 | 40.00% | 527.14 | 400.00 | 127.14 | 0.42% |
| TCS-EQ | 15 | 1108 | 11 | 18.18% | -68.08 | 440.00 | -508.08 | 0.71% |
| HDFCBANK-EQ | 15 | 1109 | 10 | 40.00% | 219.06 | 400.00 | -180.94 | 0.43% |
| INFY-EQ | 15 | 1109 | 10 | 40.00% | 51.12 | 400.00 | -348.88 | 0.54% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `7`
- **Updated At:** `2026-12-08T19:27:07+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-09`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-08.json`
- **Average Out-of-Sample Test Directional Accuracy:** `47.28%`
- **Average Out-of-Sample Test MAE:** `1.5135%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1323.00 | 1324.03 | +0.078% | **NEUTRAL** | 63.7% | `WAIT_FOR_VWAP_BREAKOUT` | 1373.98 | 1289.02 | `RidgeRegression(alpha=40.0)` | 1.390% [0.999, 1.964] | 42.86% |
| TCS-EQ | 2673.00 | 2687.35 | +0.537% | **UP** | 71.2% | `BUY_ON_OPEN_OR_HOLD` | 2833.06 | 2552.95 | `GradientBoostedStumps(n=40, lr=0.07)` | 1.647% [1.261, 2.119] | 55.10% |
| HDFCBANK-EQ | 871.00 | 872.42 | +0.163% | **UP** | 64.3% | `BUY_ON_OPEN_OR_HOLD` | 908.16 | 843.13 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.476% [1.184, 1.803] | 42.86% |
| INFY-EQ | 1236.00 | 1236.68 | +0.055% | **NEUTRAL** | 64.8% | `WAIT_FOR_VWAP_BREAKOUT` | 1303.72 | 1190.86 | `RidgeRegression(alpha=40.0)` | 1.910% [1.569, 2.280] | 46.94% |
| ICICIBANK-EQ | 1665.20 | 1666.80 | +0.096% | **NEUTRAL** | 65.3% | `WAIT_FOR_VWAP_BREAKOUT` | 1730.86 | 1621.42 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.398% [1.091, 1.732] | 46.94% |
| SBIN-EQ | 1127.50 | 1128.58 | +0.096% | **NEUTRAL** | 66.1% | `WAIT_FOR_VWAP_BREAKOUT` | 1172.34 | 1097.61 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.259% [1.040, 1.492] | 48.98% |