# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-04T19:21:25+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹78,361.06`
- **Realized P&L:** `₹-1,262.72`
- **Unrealized P&L:** `₹-10.12`
- **Total Brokerage Paid:** `₹280.00`
- **Total Equity:** `₹98,687.16`
- **Total Closed Trades:** `6`
- **Open Positions:** `2`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| TCS-EQ | BUY | 4 | 2547.27 | 2546.00 | 2515.45 | 2609.65 | -5.08 |
| SBIN-EQ | BUY | 9 | 1127.46 | 1126.90 | 1113.38 | 1155.07 | -5.04 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1341.60 | 68.62 | 1337.65 | 1337.11 | 1336.01 | 2.09 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2546.00 | 47.42 | 2550.27 | 2548.51 | 2544.16 | 4.30 | BUY (MOMENTUM_BUY) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 862.10 | 32.08 | 865.30 | 865.94 | 863.06 | 1.57 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1171.30 | 72.58 | 1167.72 | 1165.93 | 1167.35 | 2.09 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1663.00 | 60.12 | 1661.21 | 1660.68 | 1656.16 | 2.03 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1126.90 | 48.29 | 1128.27 | 1127.60 | 1124.61 | 2.01 | BUY (MOMENTUM_BUY) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
### Paper Orders Placed
- **FILLED** `TCS-EQ` BUY 4 @ ₹2547.27 (SL ₹2515.45 | TP ₹2609.65 | Brokerage ₹20.00)
- **FILLED** `SBIN-EQ` BUY 9 @ ₹1127.46 (SL ₹1113.38 | TP ₹1155.07 | Brokerage ₹20.00)

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1107 | 10 | 40.00% | 570.34 | 400.00 | 170.34 | 0.36% |
| TCS-EQ | 15 | 1106 | 10 | 20.00% | -160.32 | 400.00 | -560.32 | 0.92% |
| HDFCBANK-EQ | 15 | 1107 | 11 | 36.36% | 231.52 | 440.00 | -208.48 | 0.44% |
| INFY-EQ | 15 | 1106 | 8 | 37.50% | -89.43 | 320.00 | -409.43 | 0.63% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `6`
- **Updated At:** `2026-12-04T19:21:28+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-07`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-04.json`
- **Average Out-of-Sample Test Directional Accuracy:** `47.62%`
- **Average Out-of-Sample Test MAE:** `1.4596%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1341.60 | 1339.84 | -0.131% | **NEUTRAL** | 64.9% | `WAIT_FOR_VWAP_BREAKOUT` | 1393.58 | 1306.94 | `GradientBoostedStumps(n=40, lr=0.07)` | 1.286% [0.884, 1.880] | 44.90% |
| TCS-EQ | 2546.00 | 2549.72 | +0.146% | **NEUTRAL** | 69.8% | `WAIT_FOR_VWAP_BREAKOUT` | 2682.60 | 2454.93 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.566% [1.210, 1.972] | 59.18% |
| HDFCBANK-EQ | 862.10 | 863.12 | +0.118% | **NEUTRAL** | 64.7% | `WAIT_FOR_VWAP_BREAKOUT` | 897.72 | 838.35 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.423% [1.112, 1.736] | 44.90% |
| INFY-EQ | 1171.30 | 1169.93 | -0.117% | **NEUTRAL** | 68.1% | `WAIT_FOR_VWAP_BREAKOUT` | 1233.56 | 1129.79 | `RidgeRegression(alpha=40.0)` | 1.808% [1.430, 2.200] | 55.10% |
| ICICIBANK-EQ | 1663.00 | 1667.09 | +0.246% | **UP** | 67.3% | `BUY_ON_OPEN_OR_HOLD` | 1739.22 | 1605.84 | `GradientBoostedStumps(n=40, lr=0.07)` | 1.380% [1.022, 1.749] | 48.98% |
| SBIN-EQ | 1126.90 | 1127.14 | +0.021% | **NEUTRAL** | 59.6% | `WAIT_FOR_VWAP_BREAKOUT` | 1173.84 | 1095.60 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.295% [1.079, 1.528] | 32.65% |