# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-21T15:36:37+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹88,111.28`
- **Realized P&L:** `₹-1,386.84`
- **Unrealized P&L:** `₹-5.28`
- **Total Brokerage Paid:** `₹420.00`
- **Total Equity:** `₹98,587.88`
- **Total Closed Trades:** `10`
- **Open Positions:** `1`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| HDFCBANK-EQ | BUY | 12 | 873.49 | 873.05 | 862.57 | 894.88 | -5.28 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1231.00 | 43.79 | 1230.77 | 1231.68 | 1234.21 | 1.76 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2505.00 | 50.86 | 2503.20 | 2503.96 | 2508.32 | 3.96 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 873.05 | 47.97 | 873.34 | 873.29 | 872.68 | 0.96 | BUY (MOMENTUM_BUY) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1114.40 | 56.04 | 1113.37 | 1113.11 | 1114.70 | 1.63 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1624.20 | 37.06 | 1624.63 | 1625.91 | 1628.25 | 1.79 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1081.00 | 37.32 | 1081.14 | 1083.56 | 1089.60 | 2.01 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
### Paper Orders Placed
- **FILLED** `HDFCBANK-EQ` BUY 12 @ ₹873.49 (SL ₹862.57 | TP ₹894.88 | Brokerage ₹20.00)

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1119 | 9 | 0.00% | -428.08 | 360.00 | -788.08 | 0.79% |
| TCS-EQ | 15 | 1121 | 11 | 18.18% | -138.52 | 440.00 | -578.52 | 0.73% |
| HDFCBANK-EQ | 15 | 1119 | 12 | 41.67% | 711.72 | 480.00 | 231.72 | 0.20% |
| INFY-EQ | 15 | 1119 | 13 | 38.46% | 102.92 | 520.00 | -417.08 | 0.81% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `10`
- **Updated At:** `2026-12-21T15:36:39+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-22`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-21.json`
- **Average Out-of-Sample Test Directional Accuracy:** `48.61%`
- **Average Out-of-Sample Test MAE:** `1.4905%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1231.00 | 1230.14 | -0.070% | **NEUTRAL** | 66.9% | `WAIT_FOR_VWAP_BREAKOUT` | 1279.10 | 1198.94 | `RidgeRegression(alpha=40.0)` | 1.276% [0.889, 1.883] | 52.08% |
| TCS-EQ | 2505.00 | 2502.82 | -0.087% | **NEUTRAL** | 68.3% | `WAIT_FOR_VWAP_BREAKOUT` | 2635.66 | 2417.89 | `GradientBoostedStumps(n=25, lr=0.07)` | 1.721% [1.299, 2.215] | 56.25% |
| HDFCBANK-EQ | 873.05 | 871.35 | -0.195% | **DOWN** | 65.9% | `AVOID_LONG_OR_SHORT_INTRADAY` | 839.23 | 898.41 | `GradientBoostedStumps(n=25, lr=0.07)` | 1.287% [0.981, 1.625] | 45.83% |
| INFY-EQ | 1114.40 | 1113.63 | -0.069% | **NEUTRAL** | 65.2% | `WAIT_FOR_VWAP_BREAKOUT` | 1175.08 | 1073.95 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.852% [1.508, 2.254] | 47.92% |
| ICICIBANK-EQ | 1624.20 | 1626.60 | +0.148% | **NEUTRAL** | 65.3% | `WAIT_FOR_VWAP_BREAKOUT` | 1681.66 | 1585.90 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.379% [1.006, 1.773] | 45.83% |
| SBIN-EQ | 1081.00 | 1082.39 | +0.129% | **NEUTRAL** | 64.4% | `WAIT_FOR_VWAP_BREAKOUT` | 1127.71 | 1049.86 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.429% [1.179, 1.697] | 43.75% |