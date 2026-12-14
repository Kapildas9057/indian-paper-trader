# IndianPaperTrader — Autonomous Cycle & ML Prediction Dashboard
- **Run Timestamp (IST):** `2026-12-15T00:04:13+05:30`
- **NSE Live Market Hours:** `CLOSED (Off-Hours Fallback & 15-Day Replay Active)`

## 1. Portfolio Ledger
- **Virtual Cash:** `₹89,193.82`
- **Realized P&L:** `₹-639.04`
- **Unrealized P&L:** `₹-20.34`
- **Total Brokerage Paid:** `₹340.00`
- **Total Equity:** `₹99,320.62`
- **Total Closed Trades:** `8`
- **Open Positions:** `1`

| Symbol | Side | Qty | Entry (₹) | Current LTP (₹) | Stop-Loss (₹) | Take-Profit (₹) | Unrealized P&L (₹) |
|---|---|---:|---:|---:|---:|---:|---:|
| SBIN-EQ | BUY | 9 | 1127.46 | 1125.20 | 1113.38 | 1155.07 | -20.34 |

## 2. Watchlist Technical Matrix
| Symbol | Token | LTP (₹) | RSI_14 | EMA_9 | EMA_21 | VWAP (₹) | ATR_14 | Signal / Setup | Source |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| RELIANCE-EQ | 2885 | 1281.90 | 55.49 | 1280.78 | 1280.72 | 1282.93 | 1.49 | HOLD (NONE) | yfinance:RELIANCE.NS |
| TCS-EQ | 11536 | 2608.00 | 39.19 | 2612.68 | 2615.50 | 2620.03 | 5.20 | HOLD (NONE) | yfinance:TCS.NS |
| HDFCBANK-EQ | 1333 | 873.90 | 67.99 | 873.09 | 872.16 | 871.02 | 1.04 | HOLD (NONE) | yfinance:HDFCBANK.NS |
| INFY-EQ | 1594 | 1185.00 | 43.34 | 1185.00 | 1186.04 | 1192.49 | 1.76 | HOLD (NONE) | yfinance:INFY.NS |
| ICICIBANK-EQ | 4963 | 1676.10 | 64.69 | 1674.00 | 1672.64 | 1670.89 | 2.01 | HOLD (NONE) | yfinance:ICICIBANK.NS |
| SBIN-EQ | 3045 | 1125.20 | 66.32 | 1123.79 | 1122.56 | 1121.62 | 1.65 | HOLD (NONE) | yfinance:SBIN.NS |

## 3. Paper Order Execution & 15-Day Intraday Replay Metrics
- **Paper Orders Placed:** None (zero qualifying setups or already open).

### 15-Day Intraday Replay Benchmark
| Symbol | Days | Bars | Trades | Win Rate % | Gross P&L (₹) | Brokerage (₹) | Net P&L (₹) | Max Drawdown % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RELIANCE-EQ | 15 | 1114 | 8 | 12.50% | -62.30 | 320.00 | -382.30 | 0.61% |
| TCS-EQ | 15 | 1113 | 10 | 30.00% | 323.40 | 400.00 | -76.60 | 0.28% |
| HDFCBANK-EQ | 15 | 1114 | 11 | 36.36% | 374.28 | 440.00 | -65.72 | 0.41% |
| INFY-EQ | 15 | 1113 | 10 | 50.00% | 398.71 | 400.00 | -1.29 | 0.26% |

## 4. Self-Improvement Reflection & `strategy_config.json` Diff
- **Trailing Trades Reviewed:** `8`
- **Updated At:** `2026-12-15T00:04:15+05:30`
| Parameter | Previous | Updated |
|---|---:|---:|
| *(no parameter changes)* | - | - |

## 5. Today's ML Predictions for Next Session (`2026-12-16`)
- **Saved Snapshot:** `/home/runner/work/indian-paper-trader/indian-paper-trader/predictions/predictions_2026-12-15.json`
- **Average Out-of-Sample Test Directional Accuracy:** `42.52%`
- **Average Out-of-Sample Test MAE:** `1.5131%`

| Symbol | Today Close (₹) | Predicted Next Close (₹) | Pred Return % | Direction | Conf % | Action | Target (₹) | Stop-Loss (₹) | Winning Model | Test MAE % (95% CI) | Test Dir Acc % |
|---|---:|---:|---:|---|---:|---|---:|---:|---|---:|---:|
| RELIANCE-EQ | 1281.90 | 1281.63 | -0.021% | **NEUTRAL** | 65.3% | `WAIT_FOR_VWAP_BREAKOUT` | 1334.71 | 1246.69 | `RidgeRegression(alpha=40.0)` | 1.353% [0.990, 1.935] | 48.98% |
| TCS-EQ | 2608.00 | 2615.33 | +0.281% | **UP** | 66.4% | `BUY_ON_OPEN_OR_HOLD` | 2767.08 | 2488.69 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.681% [1.299, 2.100] | 46.94% |
| HDFCBANK-EQ | 873.90 | 874.83 | +0.106% | **NEUTRAL** | 63.9% | `WAIT_FOR_VWAP_BREAKOUT` | 907.27 | 851.65 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.446% [1.185, 1.769] | 42.86% |
| INFY-EQ | 1185.00 | 1185.19 | +0.016% | **NEUTRAL** | 66.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1251.98 | 1140.35 | `RidgeRegression(alpha=40.0)` | 1.978% [1.598, 2.371] | 51.02% |
| ICICIBANK-EQ | 1676.10 | 1679.22 | +0.186% | **UP** | 60.3% | `BUY_ON_OPEN_OR_HOLD` | 1745.44 | 1624.09 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.376% [1.019, 1.742] | 30.61% |
| SBIN-EQ | 1125.20 | 1126.25 | +0.093% | **NEUTRAL** | 61.0% | `WAIT_FOR_VWAP_BREAKOUT` | 1167.55 | 1096.96 | `GradientBoostedStumps(n=15, lr=0.07)` | 1.245% [0.984, 1.465] | 34.69% |