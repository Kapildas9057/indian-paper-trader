# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-18T14:41:13+05:30`
- **NSE Live Market Hours:** `OPEN`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹88,790.12`
- **Realized P&L:** `₹-1,148.84`
- **Unrealized P&L:** `₹-5.04`
- **Total Brokerage Paid:** `₹380.00`
- **Total Equity:** `₹98,826.12`
- **Total Closed Trades:** `9`
- **Open Positions:** `1`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | BUY | 8 | 1255.13 | 1254.50 | 1239.45 | 1285.86 | -5.04 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1254.50 | 49.44 | 1254.75 | 1254.69 | 1252.81 | 1.33 | BUY (MOMENTUM_BUY) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2503.70 | 45.17 | 2505.46 | 2505.81 | 2503.41 | 3.56 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 882.05 | 66.64 | 881.25 | 880.42 | 877.06 | 1.17 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1101.60 | 43.92 | 1102.27 | 1102.69 | 1103.11 | 1.64 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1650.40 | 53.58 | 1649.65 | 1649.60 | 1650.03 | 1.67 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1098.60 | 54.64 | 1097.79 | 1097.15 | 1093.29 | 2.42 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
### Paper Orders Placed
- **FILLED** `RELIANCE-EQ` BUY 8 @ ₹1255.13 (SL ₹1239.45 | TP ₹1285.86 | Brokerage ₹20.00)

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1109 | 9 | 0.00% | -359.32 | 360.00 | -719.32 | 0.75% |
| TCS-EQ | 15 | 1110 | 12 | 25.00% | 125.12 | 480.00 | -354.88 | 0.64% |
| HDFCBANK-EQ | 15 | 1109 | 12 | 50.00% | 771.24 | 480.00 | 291.24 | 0.20% |
| INFY-EQ | 15 | 1109 | 14 | 35.71% | 134.60 | 560.00 | -425.40 | 0.81% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `9`
- **Updated At:** `2026-12-18T14:41:14+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-21`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-18.json`
- **Average Out-of-Sample Test Directional Accuracy:** `48.64%`
- **Average Out-of-Sample Test MAE:** `1.4963%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1254.50 | 1253.73 | -0.061% | **NEUTRAL** | 68.6% | `WAIT_FOR_VWAP_BREAKOUT` | 1303.75 | 1221.67 | `RidgeRegression(alpha=40.0)` | 1.320% [0.943, 1.930] | 57.14% |
| TCS-EQ | 2503.70 | 2504.25 | +0.022% | **NEUTRAL** | 68.2% | `WAIT_FOR_VWAP_BREAKOUT` | 2636.59 | 2415.10 | `GradientBoostedStumps(n=40, lr=0.07)` | 1.685% [1.262, 2.125] | 57.14% |
| HDFCBANK-EQ | 882.05 | 882.94 | +0.101% | **NEUTRAL** | 63.9% | `WAIT_FOR_VWAP_BREAKOUT` | 913.62 | 861.00 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.377% [1.111, 1.680] | 42.86% |
| INFY-EQ | 1101.60 | 1101.05 | -0.050% | **NEUTRAL** | 64.8% | `WAIT_FOR_VWAP_BREAKOUT` | 1163.48 | 1060.34 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.862% [1.464, 2.283] | 46.94% |
| ICICIBANK-EQ | 1650.40 | 1653.01 | +0.158% | **UP** | 64.4% | `BUY_ON_OPEN_OR_HOLD` | 1714.54 | 1602.30 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.351% [1.012, 1.669] | 42.86% |
| SBIN-EQ | 1098.60 | 1099.07 | +0.043% | **NEUTRAL** | 64.1% | `WAIT_FOR_VWAP_BREAKOUT` | 1143.37 | 1068.76 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.384% [1.130, 1.602] | 44.90% |