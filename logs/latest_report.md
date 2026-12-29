# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-29T15:56:47+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹81,414.15`
- **Realized P&L:** `₹-1,747.38`
- **Unrealized P&L:** `₹76.53`
- **Total Brokerage Paid:** `₹520.00`
- **Total Equity:** `₹98,289.15`
- **Total Closed Trades:** `12`
- **Open Positions:** `2`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| ICICIBANK-EQ | BUY | 5 | 1622.51 | 1640.60 | 1602.24 | 1662.24 | 90.45 |
| SBIN-EQ | BUY | 8 | 1085.74 | 1084.00 | 1072.18 | 1112.33 | -13.92 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1217.00 | 48.00 | 1217.26 | 1217.42 | 1218.81 | 1.86 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2460.00 | 52.31 | 2455.72 | 2457.40 | 2472.18 | 4.33 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 849.00 | 61.20 | 847.93 | 847.66 | 851.22 | 1.31 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1084.20 | 63.52 | 1082.12 | 1081.11 | 1081.89 | 1.84 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1640.60 | 44.70 | 1641.10 | 1641.83 | 1646.12 | 2.84 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1084.00 | 65.39 | 1081.50 | 1081.10 | 1083.96 | 1.40 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1125 | 10 | 0.00% | -362.08 | 400.00 | -762.08 | 0.77% |
| TCS-EQ | 15 | 1125 | 11 | 27.27% | -228.20 | 440.00 | -668.20 | 0.76% |
| HDFCBANK-EQ | 15 | 1125 | 11 | 36.36% | 501.36 | 440.00 | 61.36 | 0.22% |
| INFY-EQ | 15 | 1125 | 12 | 33.33% | -138.10 | 480.00 | -618.10 | 0.92% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `10`
- **Updated At:** `2026-12-29T15:56:48+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-30`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-29.json`
- **Average Out-of-Sample Test Directional Accuracy:** `50.34%`
- **Average Out-of-Sample Test MAE:** `1.3705%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1217.00 | 1215.83 | -0.096% | **NEUTRAL** | 69.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1259.07 | 1188.96 | `RidgeRegression(alpha=40.0)` | 1.198% [0.821, 1.784] | 57.14% |
| TCS-EQ | 2460.00 | 2455.47 | -0.184% | **DOWN** | 69.5% | `AVOID_LONG_OR_SHORT_INTRADAY` | 2326.30 | 2560.28 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.450% [1.109, 1.838] | 57.14% |
| HDFCBANK-EQ | 849.00 | 848.63 | -0.043% | **NEUTRAL** | 63.4% | `WAIT_FOR_VWAP_BREAKOUT` | 877.85 | 829.76 | `GradientBoostedStumps(n=60, lr=0.07)` | 1.269% [0.997, 1.599] | 42.86% |
| INFY-EQ | 1084.20 | 1082.92 | -0.118% | **NEUTRAL** | 66.7% | `WAIT_FOR_VWAP_BREAKOUT` | 1139.23 | 1047.52 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.719% [1.394, 2.086] | 51.02% |
| ICICIBANK-EQ | 1640.60 | 1641.81 | +0.074% | **NEUTRAL** | 65.2% | `WAIT_FOR_VWAP_BREAKOUT` | 1694.17 | 1604.89 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.212% [0.903, 1.611] | 46.94% |
| SBIN-EQ | 1084.00 | 1085.66 | +0.153% | **UP** | 65.8% | `BUY_ON_OPEN_OR_HOLD` | 1131.30 | 1048.53 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.375% [1.129, 1.650] | 46.94% |