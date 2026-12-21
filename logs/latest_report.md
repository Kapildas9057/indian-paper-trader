# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-22T01:23:45+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹88,111.28`
- **Realized P&L:** `₹-1,386.84`
- **Unrealized P&L:** `₹-16.08`
- **Total Brokerage Paid:** `₹420.00`
- **Total Equity:** `₹98,577.08`
- **Total Closed Trades:** `10`
- **Open Positions:** `1`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| HDFCBANK-EQ | BUY | 12 | 873.49 | 872.15 | 862.57 | 894.88 | -16.08 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1231.00 | 43.79 | 1230.77 | 1231.68 | 1234.21 | 1.76 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2505.00 | 50.86 | 2503.20 | 2503.96 | 2508.32 | 3.96 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 872.15 | 41.35 | 873.16 | 873.21 | 872.67 | 1.03 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1114.80 | 57.51 | 1113.45 | 1113.15 | 1114.70 | 1.63 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1623.10 | 30.79 | 1624.41 | 1625.81 | 1628.24 | 1.81 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1081.00 | 37.32 | 1081.14 | 1083.56 | 1089.60 | 2.01 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1119 | 9 | 0.00% | -428.08 | 360.00 | -788.08 | 0.79% |
| TCS-EQ | 15 | 1121 | 11 | 18.18% | -138.52 | 440.00 | -578.52 | 0.73% |
| HDFCBANK-EQ | 15 | 1119 | 12 | 41.67% | 711.72 | 480.00 | 231.72 | 0.20% |
| INFY-EQ | 15 | 1119 | 13 | 38.46% | 102.92 | 520.00 | -417.08 | 0.81% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `10`
- **Updated At:** `2026-12-22T01:23:47+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-23`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-22.json`
- **Average Out-of-Sample Test Directional Accuracy:** `47.96%`
- **Average Out-of-Sample Test MAE:** `1.4905%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1231.00 | 1234.25 | +0.264% | **UP** | 68.3% | `BUY_ON_OPEN_OR_HOLD` | 1286.88 | 1189.09 | `RidgeRegression(alpha=40.0)` | 1.308% [0.932, 1.933] | 51.02% |
| TCS-EQ | 2505.00 | 2513.49 | +0.339% | **UP** | 70.4% | `BUY_ON_OPEN_OR_HOLD` | 2654.60 | 2392.80 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.684% [1.271, 2.129] | 57.14% |
| HDFCBANK-EQ | 872.15 | 870.99 | -0.133% | **NEUTRAL** | 64.2% | `WAIT_FOR_VWAP_BREAKOUT` | 903.76 | 851.08 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.327% [1.048, 1.608] | 42.86% |
| INFY-EQ | 1114.80 | 1112.43 | -0.213% | **DOWN** | 65.8% | `AVOID_LONG_OR_SHORT_INTRADAY` | 1045.20 | 1167.00 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.895% [1.484, 2.293] | 46.94% |
| ICICIBANK-EQ | 1623.10 | 1625.75 | +0.163% | **UP** | 64.4% | `BUY_ON_OPEN_OR_HOLD` | 1690.24 | 1572.74 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.375% [1.034, 1.730] | 42.86% |
| SBIN-EQ | 1081.00 | 1081.31 | +0.029% | **NEUTRAL** | 64.7% | `WAIT_FOR_VWAP_BREAKOUT` | 1126.58 | 1050.62 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.354% [1.095, 1.558] | 46.94% |