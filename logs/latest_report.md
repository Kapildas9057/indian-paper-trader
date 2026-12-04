# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-04T09:24:52+05:30`
- **NSE Live Market Hours:** `OPEN`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹98,737.28`
- **Realized P&L:** `₹-1,262.72`
- **Unrealized P&L:** `₹0.00`
- **Total Brokerage Paid:** `₹240.00`
- **Total Equity:** `₹98,737.28`
- **Total Closed Trades:** `6`
- **Open Positions:** `0`

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1331.20 | 41.28 | 1333.64 | 1335.16 | 1329.09 | 3.05 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2544.60 | 77.97 | 2517.88 | 2510.30 | 2544.64 | 6.94 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 851.25 | 32.52 | 857.48 | 859.48 | 850.35 | 2.52 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1173.90 | 75.47 | 1160.70 | 1156.20 | 1174.34 | 3.66 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1636.10 | 38.41 | 1637.23 | 1638.67 | 1637.42 | 3.26 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1114.60 | 44.62 | 1114.88 | 1115.99 | 1113.04 | 2.33 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1035 | 9 | 44.44% | 556.26 | 360.00 | 196.26 | 0.33% |
| TCS-EQ | 15 | 1034 | 10 | 20.00% | -160.32 | 400.00 | -560.32 | 0.92% |
| HDFCBANK-EQ | 15 | 1036 | 10 | 40.00% | 71.68 | 400.00 | -328.32 | 0.44% |
| INFY-EQ | 15 | 1035 | 8 | 37.50% | -89.43 | 320.00 | -409.43 | 0.63% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `6`
- **Updated At:** `2026-12-04T09:24:55+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-07`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-04.json`
- **Average Out-of-Sample Test Directional Accuracy:** `47.62%`
- **Average Out-of-Sample Test MAE:** `1.4601%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1331.20 | 1326.69 | -0.339% | **DOWN** | 66.1% | `AVOID_LONG_OR_SHORT_INTRADAY` | 1275.08 | 1373.29 | `GradientBoostedStumps(n=40, lr=0.07)` | 1.298% [0.900, 1.883] | 42.86% |
| TCS-EQ | 2544.60 | 2548.29 | +0.145% | **NEUTRAL** | 69.8% | `WAIT_FOR_VWAP_BREAKOUT` | 2680.54 | 2453.98 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.565% [1.208, 1.972] | 59.18% |
| HDFCBANK-EQ | 851.25 | 851.27 | +0.002% | **NEUTRAL** | 64.4% | `WAIT_FOR_VWAP_BREAKOUT` | 885.54 | 828.39 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.441% [1.142, 1.753] | 46.94% |
| INFY-EQ | 1173.90 | 1170.74 | -0.269% | **DOWN** | 69.1% | `AVOID_LONG_OR_SHORT_INTRADAY` | 1104.72 | 1225.79 | `RidgeRegression(alpha=40.0)` | 1.812% [1.432, 2.207] | 55.10% |
| ICICIBANK-EQ | 1636.10 | 1639.72 | +0.221% | **UP** | 66.4% | `BUY_ON_OPEN_OR_HOLD` | 1709.40 | 1581.12 | `GradientBoostedStumps(n=40, lr=0.07)` | 1.368% [1.008, 1.742] | 46.94% |
| SBIN-EQ | 1114.60 | 1115.89 | +0.116% | **NEUTRAL** | 61.2% | `WAIT_FOR_VWAP_BREAKOUT` | 1159.22 | 1084.85 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.277% [1.064, 1.509] | 34.69% |