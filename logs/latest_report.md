# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-17T14:47:31+05:30`
- **NSE Live Market Hours:** `OPEN`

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
| RELIANCE-EQ | 2885 | 1238.00 | 47.99 | 1238.79 | 1238.80 | 1237.08 | 2.33 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2493.40 | 27.10 | 2496.32 | 2505.41 | 2526.16 | 5.14 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 875.80 | 58.84 | 875.11 | 874.41 | 872.09 | 1.35 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1101.30 | 34.24 | 1101.43 | 1103.58 | 1108.94 | 1.69 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1656.00 | 59.14 | 1655.12 | 1654.02 | 1650.60 | 2.21 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1086.30 | 40.70 | 1087.91 | 1088.49 | 1086.04 | 1.73 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1109 | 9 | 0.00% | -409.90 | 360.00 | -769.90 | 0.77% |
| TCS-EQ | 15 | 1109 | 12 | 25.00% | 30.76 | 480.00 | -449.24 | 0.61% |
| HDFCBANK-EQ | 15 | 1109 | 12 | 41.67% | 587.28 | 480.00 | 107.28 | 0.23% |
| INFY-EQ | 15 | 1109 | 14 | 35.71% | 47.89 | 560.00 | -512.11 | 0.76% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `9`
- **Updated At:** `2026-12-17T14:47:34+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-18`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-17.json`
- **Average Out-of-Sample Test Directional Accuracy:** `44.56%`
- **Average Out-of-Sample Test MAE:** `1.4793%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1238.00 | 1239.02 | +0.082% | **NEUTRAL** | 65.2% | `WAIT_FOR_VWAP_BREAKOUT` | 1288.02 | 1204.65 | `GradientBoostedStumps(n=25, lr=0.07)` | 1.200% [0.766, 1.738] | 46.94% |
| TCS-EQ | 2493.40 | 2500.78 | +0.296% | **UP** | 67.9% | `BUY_ON_OPEN_OR_HOLD` | 2642.70 | 2381.43 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.702% [1.294, 2.133] | 51.02% |
| HDFCBANK-EQ | 875.80 | 877.64 | +0.210% | **UP** | 65.5% | `BUY_ON_OPEN_OR_HOLD` | 911.18 | 849.26 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.381% [1.109, 1.680] | 44.90% |
| INFY-EQ | 1101.30 | 1100.87 | -0.039% | **NEUTRAL** | 65.4% | `WAIT_FOR_VWAP_BREAKOUT` | 1165.02 | 1058.82 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.875% [1.513, 2.237] | 48.98% |
| ICICIBANK-EQ | 1656.00 | 1658.58 | +0.156% | **UP** | 65.8% | `BUY_ON_OPEN_OR_HOLD` | 1721.76 | 1606.68 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.347% [1.025, 1.748] | 46.94% |
| SBIN-EQ | 1086.30 | 1086.42 | +0.011% | **NEUTRAL** | 58.1% | `WAIT_FOR_VWAP_BREAKOUT` | 1130.33 | 1056.95 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.371% [1.133, 1.665] | 28.57% |