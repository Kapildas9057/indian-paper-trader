# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-11-30T18:27:45+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹78,493.28`
- **Realized P&L:** `₹-395.81`
- **Unrealized P&L:** `₹-10.51`
- **Total Brokerage Paid:** `₹160.00`
- **Total Equity:** `₹99,553.68`
- **Total Closed Trades:** `3`
- **Open Positions:** `2`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| TCS-EQ | BUY | 4 | 2601.50 | 2600.20 | 2569.00 | 2665.20 | -5.20 |
| INFY-EQ | BUY | 9 | 1184.99 | 1184.40 | 1170.19 | 1214.01 | -5.31 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1383.40 | 43.59 | 1384.61 | 1384.91 | 1383.95 | 1.94 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2600.20 | 46.07 | 2607.81 | 2605.81 | 2593.04 | 6.54 | BUY (MOMENTUM_BUY) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 874.30 | 63.67 | 871.91 | 871.18 | 870.68 | 1.46 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1184.40 | 46.97 | 1188.61 | 1186.87 | 1181.91 | 2.78 | BUY (MOMENTUM_BUY) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1685.10 | 89.61 | 1643.71 | 1636.41 | 1655.16 | 5.84 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1164.50 | 87.46 | 1146.12 | 1142.50 | 1147.71 | 3.50 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
### Paper Orders Placed
- **FILLED** `TCS-EQ` BUY 4 @ ₹2601.50 (SL ₹2569.00 | TP ₹2665.20 | Brokerage ₹20.00)
- **FILLED** `INFY-EQ` BUY 9 @ ₹1184.99 (SL ₹1170.19 | TP ₹1214.01 | Brokerage ₹20.00)

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1108 | 10 | 60.00% | 819.62 | 400.00 | 419.62 | 0.19% |
| TCS-EQ | 15 | 1104 | 11 | 18.18% | -393.28 | 440.00 | -833.28 | 1.10% |
| HDFCBANK-EQ | 15 | 1109 | 10 | 50.00% | 305.54 | 400.00 | -94.46 | 0.36% |
| INFY-EQ | 15 | 1107 | 9 | 22.22% | -174.30 | 360.00 | -534.30 | 0.63% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `3`
- **Updated At:** `2026-11-30T18:27:47+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-01`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-11-30.json`
- **Average Out-of-Sample Test Directional Accuracy:** `43.75%`
- **Average Out-of-Sample Test MAE:** `1.4784%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1383.40 | 1381.01 | -0.173% | **DOWN** | 65.6% | `AVOID_LONG_OR_SHORT_INTRADAY` | 1323.64 | 1428.22 | `GradientBoostedStumps(n=40, lr=0.07)` | 1.333% [0.963, 1.881] | 45.83% |
| TCS-EQ | 2600.20 | 2599.06 | -0.044% | **NEUTRAL** | 65.8% | `WAIT_FOR_VWAP_BREAKOUT` | 2735.69 | 2509.88 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.557% [1.115, 1.958] | 50.00% |
| HDFCBANK-EQ | 874.30 | 875.50 | +0.137% | **NEUTRAL** | 63.7% | `WAIT_FOR_VWAP_BREAKOUT` | 910.59 | 850.11 | `GradientBoostedStumps(n=25, lr=0.07)` | 1.514% [1.222, 1.763] | 41.67% |
| INFY-EQ | 1184.40 | 1184.10 | -0.025% | **NEUTRAL** | 65.7% | `WAIT_FOR_VWAP_BREAKOUT` | 1250.30 | 1140.47 | `RidgeRegression(alpha=40.0)` | 1.835% [1.469, 2.183] | 50.00% |
| ICICIBANK-EQ | 1685.10 | 1689.19 | +0.243% | **UP** | 65.5% | `BUY_ON_OPEN_OR_HOLD` | 1764.76 | 1625.36 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.346% [0.997, 1.686] | 43.75% |
| SBIN-EQ | 1164.50 | 1167.14 | +0.227% | **UP** | 61.1% | `BUY_ON_OPEN_OR_HOLD` | 1217.90 | 1124.45 | `GradientBoostedStumps(n=40, lr=0.07)` | 1.285% [1.065, 1.543] | 31.25% |