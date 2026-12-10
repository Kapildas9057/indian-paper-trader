# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-10T23:14:13+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹89,193.82`
- **Realized P&L:** `₹-639.04`
- **Unrealized P&L:** `₹13.86`
- **Total Brokerage Paid:** `₹340.00`
- **Total Equity:** `₹99,354.82`
- **Total Closed Trades:** `8`
- **Open Positions:** `1`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| SBIN-EQ | BUY | 9 | 1127.46 | 1129.00 | 1113.38 | 1155.07 | 13.86 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1277.00 | 30.24 | 1279.00 | 1282.77 | 1292.47 | 3.41 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2674.80 | 44.41 | 2677.16 | 2677.41 | 2677.81 | 4.24 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 856.75 | 33.92 | 858.84 | 859.53 | 861.12 | 1.60 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1229.90 | 52.56 | 1229.14 | 1229.11 | 1229.64 | 1.74 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1660.00 | 48.76 | 1659.10 | 1660.00 | 1661.94 | 2.99 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1129.00 | 36.35 | 1130.30 | 1131.39 | 1134.47 | 1.77 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1111 | 9 | 33.33% | 145.22 | 360.00 | -214.78 | 0.58% |
| TCS-EQ | 15 | 1111 | 11 | 27.27% | 163.80 | 440.00 | -276.20 | 0.44% |
| HDFCBANK-EQ | 15 | 1111 | 10 | 40.00% | 285.05 | 400.00 | -114.95 | 0.43% |
| INFY-EQ | 15 | 1111 | 10 | 60.00% | 509.62 | 400.00 | 109.62 | 0.21% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `8`
- **Updated At:** `2026-12-10T23:14:14+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-11`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-10.json`
- **Average Out-of-Sample Test Directional Accuracy:** `46.94%`
- **Average Out-of-Sample Test MAE:** `1.5125%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1277.00 | 1280.23 | +0.253% | **UP** | 66.6% | `BUY_ON_OPEN_OR_HOLD` | 1336.82 | 1232.13 | `RidgeRegression(alpha=40.0)` | 1.389% [1.000, 1.890] | 46.94% |
| TCS-EQ | 2674.80 | 2673.06 | -0.065% | **NEUTRAL** | 64.9% | `WAIT_FOR_VWAP_BREAKOUT` | 2817.22 | 2579.86 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.670% [1.254, 2.155] | 46.94% |
| HDFCBANK-EQ | 856.75 | 859.29 | +0.296% | **UP** | 66.9% | `BUY_ON_OPEN_OR_HOLD` | 892.69 | 829.79 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.455% [1.206, 1.737] | 46.94% |
| INFY-EQ | 1229.90 | 1228.76 | -0.093% | **NEUTRAL** | 65.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1296.09 | 1185.78 | `RidgeRegression(alpha=15.0)` | 1.958% [1.586, 2.353] | 46.94% |
| ICICIBANK-EQ | 1660.00 | 1663.07 | +0.185% | **UP** | 65.3% | `BUY_ON_OPEN_OR_HOLD` | 1729.64 | 1607.77 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.365% [1.009, 1.760] | 44.90% |
| SBIN-EQ | 1129.00 | 1130.05 | +0.093% | **NEUTRAL** | 66.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1171.59 | 1100.61 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.239% [1.018, 1.488] | 48.98% |