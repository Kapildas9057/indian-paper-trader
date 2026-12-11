# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-12T00:31:04+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹89,193.82`
- **Realized P&L:** `₹-639.04`
- **Unrealized P&L:** `₹103.86`
- **Total Brokerage Paid:** `₹340.00`
- **Total Equity:** `₹99,444.82`
- **Total Closed Trades:** `8`
- **Open Positions:** `1`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| SBIN-EQ | BUY | 9 | 1127.46 | 1139.00 | 1113.38 | 1155.07 | 103.86 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1284.70 | 47.72 | 1285.48 | 1285.62 | 1283.33 | 2.04 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2646.60 | 46.27 | 2646.51 | 2648.25 | 2649.98 | 4.16 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 871.35 | 66.92 | 870.66 | 869.40 | 862.18 | 1.39 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1208.00 | 43.26 | 1208.35 | 1209.15 | 1210.03 | 2.09 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1677.20 | 68.14 | 1673.84 | 1672.63 | 1663.25 | 2.03 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1139.00 | 62.42 | 1137.92 | 1136.76 | 1130.41 | 1.71 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1112 | 9 | 22.22% | 45.94 | 360.00 | -314.06 | 0.61% |
| TCS-EQ | 15 | 1112 | 11 | 27.27% | 229.44 | 440.00 | -210.56 | 0.36% |
| HDFCBANK-EQ | 15 | 1113 | 10 | 40.00% | 345.84 | 400.00 | -54.16 | 0.41% |
| INFY-EQ | 15 | 1112 | 9 | 55.56% | 486.82 | 360.00 | 126.82 | 0.19% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `8`
- **Updated At:** `2026-12-12T00:31:06+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-14`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-12.json`
- **Average Out-of-Sample Test Directional Accuracy:** `44.09%`
- **Average Out-of-Sample Test MAE:** `1.5153%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1284.70 | 1287.46 | +0.215% | **UP** | 68.1% | `BUY_ON_OPEN_OR_HOLD` | 1344.52 | 1239.84 | `RidgeRegression(alpha=40.0)` | 1.365% [0.966, 1.842] | 52.08% |
| TCS-EQ | 2646.60 | 2655.02 | +0.318% | **UP** | 66.3% | `BUY_ON_OPEN_OR_HOLD` | 2804.84 | 2527.92 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.704% [1.292, 2.120] | 45.83% |
| HDFCBANK-EQ | 871.35 | 872.37 | +0.117% | **NEUTRAL** | 64.3% | `WAIT_FOR_VWAP_BREAKOUT` | 903.98 | 849.59 | `GradientBoostedStumps(n=25, lr=0.07)` | 1.434% [1.111, 1.760] | 43.75% |
| INFY-EQ | 1208.00 | 1207.34 | -0.055% | **NEUTRAL** | 64.4% | `WAIT_FOR_VWAP_BREAKOUT` | 1276.00 | 1162.66 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.928% [1.556, 2.339] | 45.83% |
| ICICIBANK-EQ | 1677.20 | 1680.50 | +0.197% | **UP** | 65.7% | `BUY_ON_OPEN_OR_HOLD` | 1746.84 | 1624.97 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.389% [0.978, 1.800] | 45.83% |
| SBIN-EQ | 1139.00 | 1139.79 | +0.069% | **NEUTRAL** | 59.6% | `WAIT_FOR_VWAP_BREAKOUT` | 1181.59 | 1110.61 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.273% [1.035, 1.524] | 31.25% |