# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2027-01-01T16:13:01+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹89,945.91`
- **Realized P&L:** `₹-1,921.54`
- **Unrealized P&L:** `₹33.45`
- **Total Brokerage Paid:** `₹540.00`
- **Total Equity:** `₹98,091.91`
- **Total Closed Trades:** `13`
- **Open Positions:** `1`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| ICICIBANK-EQ | BUY | 5 | 1622.51 | 1629.20 | 1602.24 | 1662.24 | 33.45 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1227.40 | 69.38 | 1225.66 | 1223.63 | 1223.55 | 1.69 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2504.60 | 63.14 | 2502.58 | 2500.57 | 2503.26 | 3.34 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 842.55 | 41.82 | 843.23 | 843.46 | 843.12 | 1.08 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1076.80 | 50.92 | 1076.16 | 1076.33 | 1079.75 | 1.24 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1629.20 | 41.62 | 1630.08 | 1630.82 | 1634.25 | 2.22 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1069.50 | 48.20 | 1069.85 | 1069.77 | 1070.72 | 1.35 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1125 | 10 | 10.00% | -183.28 | 400.00 | -583.28 | 0.65% |
| TCS-EQ | 15 | 1125 | 10 | 20.00% | -225.32 | 400.00 | -625.32 | 0.74% |
| HDFCBANK-EQ | 15 | 1125 | 12 | 33.33% | 506.74 | 480.00 | 26.74 | 0.25% |
| INFY-EQ | 15 | 1125 | 8 | 12.50% | -520.56 | 320.00 | -840.56 | 0.92% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `10`
- **Updated At:** `2027-01-01T16:13:03+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2027-01-04`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2027-01-01.json`
- **Average Out-of-Sample Test Directional Accuracy:** `55.10%`
- **Average Out-of-Sample Test MAE:** `1.3246%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1227.40 | 1223.12 | -0.349% | **DOWN** | 73.1% | `AVOID_LONG_OR_SHORT_INTRADAY` | 1181.82 | 1261.59 | `RidgeRegression(alpha=40.0)` | 1.130% [0.725, 1.722] | 61.22% |
| TCS-EQ | 2504.60 | 2499.52 | -0.203% | **DOWN** | 71.9% | `AVOID_LONG_OR_SHORT_INTRADAY` | 2371.56 | 2604.38 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.377% [1.040, 1.717] | 63.27% |
| HDFCBANK-EQ | 842.55 | 839.92 | -0.312% | **DOWN** | 67.3% | `AVOID_LONG_OR_SHORT_INTRADAY` | 810.17 | 866.83 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.304% [1.040, 1.630] | 46.94% |
| INFY-EQ | 1076.80 | 1075.59 | -0.112% | **NEUTRAL** | 68.9% | `WAIT_FOR_VWAP_BREAKOUT` | 1128.17 | 1042.55 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.518% [1.231, 1.814] | 57.14% |
| ICICIBANK-EQ | 1629.20 | 1631.50 | +0.141% | **NEUTRAL** | 68.7% | `WAIT_FOR_VWAP_BREAKOUT` | 1683.49 | 1593.01 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.222% [0.913, 1.584] | 55.10% |
| SBIN-EQ | 1069.50 | 1069.16 | -0.032% | **NEUTRAL** | 64.7% | `WAIT_FOR_VWAP_BREAKOUT` | 1109.78 | 1042.64 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.395% [1.142, 1.683] | 46.94% |