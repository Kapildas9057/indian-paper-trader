# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-03T07:09:08+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹91,099.90`
- **Realized P&L:** `₹-1,063.78`
- **Unrealized P&L:** `₹-92.97`
- **Total Brokerage Paid:** `₹220.00`
- **Total Equity:** `₹98,823.25`
- **Total Closed Trades:** `5`
- **Open Positions:** `1`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| HDFCBANK-EQ | BUY | 9 | 868.48 | 858.15 | 857.63 | 889.75 | -92.97 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1349.10 | 63.54 | 1344.44 | 1344.26 | 1346.06 | 2.74 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2522.30 | 39.93 | 2525.87 | 2527.10 | 2532.42 | 3.79 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 858.15 | 68.49 | 855.14 | 854.46 | 853.95 | 1.35 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1156.00 | 61.69 | 1154.79 | 1153.74 | 1153.75 | 1.64 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1650.00 | 61.12 | 1646.48 | 1646.28 | 1644.50 | 2.51 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1133.50 | 67.15 | 1129.89 | 1129.02 | 1127.56 | 1.72 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1106 | 9 | 44.44% | 556.26 | 360.00 | 196.26 | 0.33% |
| TCS-EQ | 15 | 1105 | 11 | 18.18% | -288.20 | 440.00 | -728.20 | 1.06% |
| HDFCBANK-EQ | 15 | 1109 | 10 | 30.00% | 46.82 | 400.00 | -353.18 | 0.44% |
| INFY-EQ | 15 | 1107 | 9 | 33.33% | -75.48 | 360.00 | -435.48 | 0.63% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `5`
- **Updated At:** `2026-12-03T07:09:10+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-04`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-03.json`
- **Average Out-of-Sample Test Directional Accuracy:** `46.18%`
- **Average Out-of-Sample Test MAE:** `1.5191%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1349.10 | 1351.96 | +0.212% | **UP** | 65.0% | `BUY_ON_OPEN_OR_HOLD` | 1410.16 | 1303.30 | `RidgeRegression(alpha=40.0)` | 1.483% [1.096, 2.023] | 43.75% |
| TCS-EQ | 2522.30 | 2529.54 | +0.287% | **UP** | 69.2% | `BUY_ON_OPEN_OR_HOLD` | 2677.04 | 2406.25 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.532% [1.094, 1.994] | 54.17% |
| HDFCBANK-EQ | 858.15 | 859.81 | +0.194% | **UP** | 65.6% | `BUY_ON_OPEN_OR_HOLD` | 898.01 | 828.25 | `GradientBoostedStumps(n=40, lr=0.07)` | 1.502% [1.198, 1.825] | 45.83% |
| INFY-EQ | 1156.00 | 1155.95 | -0.004% | **NEUTRAL** | 66.3% | `WAIT_FOR_VWAP_BREAKOUT` | 1220.91 | 1112.73 | `RidgeRegression(alpha=15.0)` | 1.870% [1.483, 2.259] | 52.08% |
| ICICIBANK-EQ | 1650.00 | 1651.91 | +0.116% | **NEUTRAL** | 66.5% | `WAIT_FOR_VWAP_BREAKOUT` | 1722.40 | 1601.74 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.375% [1.031, 1.827] | 50.00% |
| SBIN-EQ | 1133.50 | 1136.11 | +0.230% | **UP** | 61.0% | `BUY_ON_OPEN_OR_HOLD` | 1187.52 | 1092.98 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.352% [1.111, 1.642] | 31.25% |