# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-31T15:42:38+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹81,414.15`
- **Realized P&L:** `₹-1,747.38`
- **Unrealized P&L:** `₹-18.67`
- **Total Brokerage Paid:** `₹520.00`
- **Total Equity:** `₹98,193.95`
- **Total Closed Trades:** `12`
- **Open Positions:** `2`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| ICICIBANK-EQ | BUY | 5 | 1622.51 | 1627.00 | 1602.24 | 1662.24 | 22.45 |
| SBIN-EQ | BUY | 8 | 1085.74 | 1080.60 | 1072.18 | 1112.33 | -41.12 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1226.00 | 64.25 | 1224.21 | 1222.62 | 1221.54 | 2.13 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2514.70 | 70.81 | 2510.62 | 2508.14 | 2501.85 | 3.11 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 846.25 | 61.10 | 845.51 | 844.81 | 842.57 | 1.30 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1086.80 | 58.35 | 1086.02 | 1085.15 | 1086.12 | 1.68 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1627.00 | 56.52 | 1624.74 | 1623.80 | 1624.72 | 3.34 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1080.60 | 57.65 | 1080.24 | 1079.36 | 1076.36 | 1.90 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1125 | 10 | 10.00% | -183.28 | 400.00 | -583.28 | 0.65% |
| TCS-EQ | 15 | 1125 | 10 | 30.00% | -75.92 | 400.00 | -475.92 | 0.73% |
| HDFCBANK-EQ | 15 | 1125 | 11 | 36.36% | 513.76 | 440.00 | 73.76 | 0.22% |
| INFY-EQ | 15 | 1125 | 9 | 22.22% | -472.00 | 360.00 | -832.00 | 0.92% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `10`
- **Updated At:** `2026-12-31T15:42:39+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2027-01-01`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-31.json`
- **Average Out-of-Sample Test Directional Accuracy:** `51.70%`
- **Average Out-of-Sample Test MAE:** `1.3403%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1226.00 | 1222.15 | -0.314% | **DOWN** | 71.3% | `AVOID_LONG_OR_SHORT_INTRADAY` | 1179.06 | 1261.20 | `RidgeRegression(alpha=40.0)` | 1.131% [0.756, 1.623] | 57.14% |
| TCS-EQ | 2514.70 | 2508.79 | -0.235% | **DOWN** | 72.1% | `AVOID_LONG_OR_SHORT_INTRADAY` | 2376.36 | 2618.45 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.422% [1.127, 1.730] | 63.27% |
| HDFCBANK-EQ | 846.25 | 845.18 | -0.127% | **NEUTRAL** | 65.6% | `WAIT_FOR_VWAP_BREAKOUT` | 876.24 | 826.26 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.286% [0.998, 1.579] | 46.94% |
| INFY-EQ | 1086.80 | 1085.56 | -0.114% | **NEUTRAL** | 67.4% | `WAIT_FOR_VWAP_BREAKOUT` | 1138.96 | 1052.02 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.586% [1.266, 1.898] | 53.06% |
| ICICIBANK-EQ | 1627.00 | 1627.28 | +0.017% | **NEUTRAL** | 62.5% | `WAIT_FOR_VWAP_BREAKOUT` | 1682.53 | 1589.98 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.232% [0.906, 1.595] | 40.82% |
| SBIN-EQ | 1080.60 | 1079.35 | -0.116% | **NEUTRAL** | 66.1% | `WAIT_FOR_VWAP_BREAKOUT` | 1121.68 | 1053.22 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.385% [1.131, 1.655] | 48.98% |