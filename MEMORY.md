# Autonomous Quantitative Strategy Memory

## Post-Trade Reflections & Parameter Updates

### [2026-11-18T21:23:09+05:30] Quantitative Post-Mortem
- **Lesson:** Defensive tightening triggered (win_rate=38.46%, agg_net_pnl=₹-1352.76, max_dd=0.89%, stop_loss_hit=False). Lowered RSI buy floor to 32, tightened RSI momentum cap to 66, and reduced per-trade risk allocation to 7.5% to filter choppy reversals and fee drag.
- **Trailing Ledger:** 0 closed trades reviewed (Win Rate: 0.0%)
- **Parameter Diff:** rsi_buy_threshold: 35 -> 32, rsi_sell_threshold: 68 -> 66, risk_per_trade_pct: 10.0 -> 7.5

### [2026-11-18T21:35:08+05:30] Quantitative Post-Mortem
- **Lesson:** Defensive tightening triggered (win_rate=28.85%, agg_net_pnl=₹-1811.60, max_dd=0.93%, stop_loss_hit=False). Lowered RSI buy floor to 29, tightened RSI momentum cap to 64, and reduced per-trade risk allocation to 5.0% to filter choppy reversals and fee drag.
- **Trailing Ledger:** 0 closed trades reviewed (Win Rate: 0.0%)
- **Parameter Diff:** rsi_buy_threshold: 32 -> 29, rsi_sell_threshold: 66 -> 64, risk_per_trade_pct: 7.5 -> 5.0

### [2026-11-18T21:37:44+05:30] Quantitative Post-Mortem
- **Lesson:** At 5.0% risk allocation, RELIANCE-EQ hit 100.0% win rate (+₹160.92 net P&L, 0.02% max DD), but small 2-share TCS-EQ winners (+₹14.28 and +₹32.46 gross) turned negative after ₹40.00 flat round-trip brokerage. Tightening entry selectivity (rsi_buy_threshold 29 -> 28, rsi_sell_threshold 64 -> 62) while restoring position sizing to 11.0% so winning moves clear fixed ₹40.00 fee drag.
- **Trailing Ledger:** 0 closed trades reviewed (Win Rate: 0.0%)
- **Parameter Diff:** rsi_buy_threshold: 29 -> 28, rsi_sell_threshold: 64 -> 62, risk_per_trade_pct: 5.0 -> 11.0

### [2026-11-20T17:25:18+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=35.56%, agg_net_pnl=₹-1300.25, max_dd=1.15%, stop_loss_hit=False). Tuned RSI buy floor to 27, RSI momentum cap to 61, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 0 closed trades reviewed (Win Rate: 0.0%)
- **Parameter Diff:** rsi_buy_threshold: 28 -> 27, rsi_sell_threshold: 62 -> 61

### [2026-11-20T17:59:13+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=38.46%, agg_net_pnl=₹-900.52, max_dd=0.97%, stop_loss_hit=False). Tuned RSI buy floor to 26, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 0 closed trades reviewed (Win Rate: 0.0%)
- **Parameter Diff:** rsi_buy_threshold: 27 -> 26, rsi_sell_threshold: 61 -> 60

### [2026-11-23T17:20:12+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=37.14%, agg_net_pnl=₹-786.24, max_dd=0.96%, stop_loss_hit=True). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 3 closed trades reviewed (Win Rate: 33.33%)
- **Parameter Diff:** rsi_buy_threshold: 26 -> 25

### [2026-11-24T18:48:07+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=40.0%, agg_net_pnl=₹-786.76, max_dd=0.95%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 3 closed trades reviewed (Win Rate: 33.33%)
- **Parameter Diff:** no threshold changes

### [2026-11-25T17:39:01+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=37.14%, agg_net_pnl=₹-1177.08, max_dd=1.0%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 3 closed trades reviewed (Win Rate: 33.33%)
- **Parameter Diff:** no threshold changes

### [2026-11-26T17:25:26+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=37.14%, agg_net_pnl=₹-1002.22, max_dd=1.0%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 3 closed trades reviewed (Win Rate: 33.33%)
- **Parameter Diff:** no threshold changes

### [2026-11-27T17:16:52+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=34.21%, agg_net_pnl=₹-1274.70, max_dd=1.05%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 3 closed trades reviewed (Win Rate: 33.33%)
- **Parameter Diff:** no threshold changes

### [2026-11-30T18:27:47+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=37.5%, agg_net_pnl=₹-1042.42, max_dd=1.1%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 3 closed trades reviewed (Win Rate: 33.33%)
- **Parameter Diff:** no threshold changes

### [2026-12-02T01:57:58+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=36.59%, agg_net_pnl=₹-1141.57, max_dd=1.1%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 3 closed trades reviewed (Win Rate: 33.33%)
- **Parameter Diff:** no threshold changes

### [2026-12-03T07:09:10+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=30.77%, agg_net_pnl=₹-1320.60, max_dd=1.06%, stop_loss_hit=True). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 5 closed trades reviewed (Win Rate: 20.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-04T09:24:55+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=35.14%, agg_net_pnl=₹-1101.81, max_dd=0.92%, stop_loss_hit=True). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 6 closed trades reviewed (Win Rate: 16.67%)
- **Parameter Diff:** no threshold changes

### [2026-12-04T19:21:28+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=33.33%, agg_net_pnl=₹-1007.89, max_dd=0.92%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 6 closed trades reviewed (Win Rate: 16.67%)
- **Parameter Diff:** no threshold changes

### [2026-12-07T18:12:47+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=33.33%, agg_net_pnl=₹-894.44, max_dd=0.71%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 7 closed trades reviewed (Win Rate: 28.57%)
- **Parameter Diff:** no threshold changes

### [2026-12-08T19:27:07+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=34.15%, agg_net_pnl=₹-910.76, max_dd=0.71%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 7 closed trades reviewed (Win Rate: 28.57%)
- **Parameter Diff:** no threshold changes

### [2026-12-09T21:28:17+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=34.15%, agg_net_pnl=₹-910.56, max_dd=0.58%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 8 closed trades reviewed (Win Rate: 37.5%)
- **Parameter Diff:** no threshold changes

### [2026-12-10T23:14:14+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=40.0%, agg_net_pnl=₹-496.31, max_dd=0.58%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 8 closed trades reviewed (Win Rate: 37.5%)
- **Parameter Diff:** no threshold changes

### [2026-12-12T00:31:06+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=35.9%, agg_net_pnl=₹-451.96, max_dd=0.61%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 8 closed trades reviewed (Win Rate: 37.5%)
- **Parameter Diff:** no threshold changes

### [2026-12-15T00:04:15+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=33.33%, agg_net_pnl=₹-525.91, max_dd=0.61%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 8 closed trades reviewed (Win Rate: 37.5%)
- **Parameter Diff:** no threshold changes

### [2026-12-16T04:09:53+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=31.71%, agg_net_pnl=₹-730.04, max_dd=0.61%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 8 closed trades reviewed (Win Rate: 37.5%)
- **Parameter Diff:** no threshold changes

### [2026-12-16T19:28:33+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=28.89%, agg_net_pnl=₹-1332.51, max_dd=0.78%, stop_loss_hit=True). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 9 closed trades reviewed (Win Rate: 33.33%)
- **Parameter Diff:** no threshold changes

### [2026-12-17T14:47:34+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=27.66%, agg_net_pnl=₹-1623.97, max_dd=0.77%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 9 closed trades reviewed (Win Rate: 33.33%)
- **Parameter Diff:** no threshold changes

### [2026-12-17T21:27:44+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=27.66%, agg_net_pnl=₹-1616.97, max_dd=0.77%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 9 closed trades reviewed (Win Rate: 33.33%)
- **Parameter Diff:** no threshold changes

### [2026-12-18T14:41:14+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=29.79%, agg_net_pnl=₹-1208.36, max_dd=0.81%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 9 closed trades reviewed (Win Rate: 33.33%)
- **Parameter Diff:** no threshold changes

### [2026-12-18T21:24:17+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=31.91%, agg_net_pnl=₹-1143.46, max_dd=0.81%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 9 closed trades reviewed (Win Rate: 33.33%)
- **Parameter Diff:** no threshold changes

### [2026-12-21T15:36:39+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=26.67%, agg_net_pnl=₹-1551.96, max_dd=0.81%, stop_loss_hit=True). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 30.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-22T01:23:47+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=26.67%, agg_net_pnl=₹-1551.96, max_dd=0.81%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 30.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-22T15:21:19+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=22.73%, agg_net_pnl=₹-1866.56, max_dd=0.88%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 30.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-22T22:54:05+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=23.91%, agg_net_pnl=₹-2031.23, max_dd=0.92%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 30.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-23T15:05:34+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=23.91%, agg_net_pnl=₹-1982.19, max_dd=0.92%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 30.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-23T22:31:53+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=23.91%, agg_net_pnl=₹-1948.79, max_dd=0.92%, stop_loss_hit=True). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 20.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-24T15:22:33+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=23.4%, agg_net_pnl=₹-1979.31, max_dd=0.92%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 20.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-24T22:32:30+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=23.4%, agg_net_pnl=₹-1981.71, max_dd=0.92%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 20.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-25T15:24:31+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=23.4%, agg_net_pnl=₹-1981.71, max_dd=0.92%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 20.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-25T22:34:52+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=23.4%, agg_net_pnl=₹-1981.71, max_dd=0.92%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 20.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-28T16:22:21+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=25.53%, agg_net_pnl=₹-2095.39, max_dd=0.92%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 20.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-29T15:56:48+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=25.0%, agg_net_pnl=₹-1987.02, max_dd=0.92%, stop_loss_hit=True). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 20.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-29T23:44:19+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=25.0%, agg_net_pnl=₹-1987.02, max_dd=0.92%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 20.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-30T15:50:12+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=24.39%, agg_net_pnl=₹-1955.36, max_dd=0.92%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 20.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-30T23:23:15+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=24.39%, agg_net_pnl=₹-1955.36, max_dd=0.92%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 20.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-31T15:42:39+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=25.0%, agg_net_pnl=₹-1817.44, max_dd=0.92%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 20.0%)
- **Parameter Diff:** no threshold changes

### [2026-12-31T23:30:30+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=25.0%, agg_net_pnl=₹-1817.44, max_dd=0.92%, stop_loss_hit=False). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 20.0%)
- **Parameter Diff:** no threshold changes

### [2027-01-01T16:13:03+05:30] Quantitative Post-Mortem
- **Lesson:** Selectivity tightening triggered (win_rate=20.0%, agg_net_pnl=₹-2022.42, max_dd=0.92%, stop_loss_hit=True). Tuned RSI buy floor to 25, RSI momentum cap to 60, and maintained 11.0% risk sizing so winning moves overcome ₹40.00 flat brokerage.
- **Trailing Ledger:** 10 closed trades reviewed (Win Rate: 20.0%)
- **Parameter Diff:** no threshold changes
