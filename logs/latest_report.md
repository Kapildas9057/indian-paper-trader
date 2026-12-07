# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-07T18:12:45+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹79,182.86`
- **Realized P&L:** `₹-865.12`
- **Unrealized P&L:** `₹-9.92`
- **Total Brokerage Paid:** `₹320.00`
- **Total Equity:** `₹99,084.96`
- **Total Closed Trades:** `7`
- **Open Positions:** `2`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| SBIN-EQ | BUY | 9 | 1127.46 | 1126.90 | 1113.38 | 1155.07 | -5.04 |
| INFY-EQ | BUY | 8 | 1220.61 | 1220.00 | 1205.36 | 1250.50 | -4.88 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1333.30 | 56.98 | 1332.48 | 1331.70 | 1333.01 | 1.85 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2658.00 | 54.37 | 2658.13 | 2656.49 | 2640.70 | 5.32 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 867.20 | 65.23 | 865.94 | 864.72 | 863.30 | 1.32 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1220.00 | 51.36 | 1220.33 | 1220.22 | 1214.56 | 1.78 | BUY (MOMENTUM_BUY) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1657.00 | 58.18 | 1656.42 | 1655.37 | 1653.37 | 2.01 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1126.90 | 70.05 | 1124.42 | 1123.46 | 1123.86 | 1.32 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
### Paper Orders Placed
- **FILLED** `INFY-EQ` BUY 8 @ ₹1220.61 (SL ₹1205.36 | TP ₹1250.50 | Brokerage ₹20.00)

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1108 | 10 | 40.00% | 527.14 | 400.00 | 127.14 | 0.42% |
| TCS-EQ | 15 | 1107 | 10 | 20.00% | -19.00 | 400.00 | -419.00 | 0.71% |
| HDFCBANK-EQ | 15 | 1108 | 11 | 36.36% | 237.65 | 440.00 | -202.35 | 0.43% |
| INFY-EQ | 15 | 1107 | 8 | 37.50% | -80.23 | 320.00 | -400.23 | 0.54% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `7`
- **Updated At:** `2026-12-07T18:12:47+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-08`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-07.json`
- **Average Out-of-Sample Test Directional Accuracy:** `48.27%`
- **Average Out-of-Sample Test MAE:** `1.5237%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1333.30 | 1333.09 | -0.016% | **NEUTRAL** | 62.7% | `WAIT_FOR_VWAP_BREAKOUT` | 1385.36 | 1298.60 | `RidgeRegression(alpha=40.0)` | 1.399% [1.028, 2.098] | 41.67% |
| TCS-EQ | 2658.00 | 2666.85 | +0.333% | **UP** | 70.1% | `BUY_ON_OPEN_OR_HOLD` | 2815.94 | 2539.55 | `GradientBoostedStumps(n=40, lr=0.07)` | 1.662% [1.268, 2.135] | 56.25% |
| HDFCBANK-EQ | 867.20 | 867.55 | +0.040% | **NEUTRAL** | 63.6% | `WAIT_FOR_VWAP_BREAKOUT` | 901.71 | 844.20 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.489% [1.206, 1.803] | 43.75% |
| INFY-EQ | 1220.00 | 1219.34 | -0.054% | **NEUTRAL** | 65.1% | `WAIT_FOR_VWAP_BREAKOUT` | 1284.46 | 1177.03 | `RidgeRegression(alpha=40.0)` | 1.918% [1.531, 2.341] | 47.92% |
| ICICIBANK-EQ | 1657.00 | 1660.00 | +0.181% | **UP** | 66.3% | `BUY_ON_OPEN_OR_HOLD` | 1731.06 | 1601.45 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.404% [1.037, 1.840] | 47.92% |
| SBIN-EQ | 1126.90 | 1127.82 | +0.082% | **NEUTRAL** | 67.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1172.19 | 1096.71 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.272% [1.014, 1.506] | 52.08% |