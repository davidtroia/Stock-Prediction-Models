# Trading Rules (Robinhood agentic account)

Re-read this file at the start of every scheduled check. Take the date and time from the firing timestamp, never assume them. The owner trades in US Central time (CT). The market is 8:30-3:00 CT (9:30-4:00 ET). Confirm the market is open today before doing anything (no weekends, no NYSE holidays).

## Mandate
- Full autonomy to trade the agentic account without asking permission each time. Do the work, check it twice before every buy or sell.
- Style: trend-day breakouts, reversal plays and fades of failed gaps or fading runs, plus news-catalyst setups. Calls on a confirmed breakout up, puts on a confirmed breakdown or a failed gap-up. Watch both sides.
- Evidence note: most published retail results show long options lose on average (spreads, theta, overpaying). The edge here is selectivity. Skipping a day is a good outcome.

## Universe
Core: AAPL, TSLA, DKNG, QQQ, SPY, XSP. XSP is index-based and cash-settled.
- SPY/QQQ: intraday scalps and holds. Preferred for scalps (tightest spreads).
- XSP: 1-3 day holds only, spread must be $0.10 or less (spreads are wider than SPY, tax treatment is better).
- AAPL/TSLA/DKNG: only with opening-range volume at least 2x normal or a clear catalyst. DKNG spreads are often thin, so check carefully.

News-catalyst names (added by the owner 2026-11-25): any liquid US stock or ETF that is facing big news is fair game, such as a pivotal trial readout or FDA decision, an earnings gap, M&A, a guidance shock, or a major macro or sector move. See "News-catalyst setups" below. Anything outside the core list needs a written thesis, and VIAV stays banned.

## Hard no's
- Never touch VIAV.
- Instruments (owner update 2026-11-25): shares, single-leg options and multi-leg options (spreads, straddles, strangles, etc.) are all allowed. Prefer defined-risk structures when selling premium; no naked short options. No market orders on options (limit only).
- No entries before 8:50 CT (9:50 ET) unless the owner says so.
- No new entries after 12:00 CT (owner raised this from 11:00 CT on 2026-12-17 when the owner said to be more aggressive). If a scheduled-routine prompt still says 11:00 CT, this file's 12:00 CT governs.
- Do not chase a move that already happened.
- Never buy options expiring in under 2 days (owner lowered this from 4 on 2026-12-17; paper spreads at 2 DTE cost about 2% to cross vs about 6% at 4 DTE). Anything bought at 2-3 DTE must be closed the same day. Never hold into the last day.
- No entries on a core-list symbol the day before or day of its earnings, or within 1 hour before FOMC, CPI or NFP releases. Exception: news-catalyst setups may trade after the earnings are out, never into an unreported print.
- No contracts priced under $0.30 and no deltas under 0.35.

## Settlement
Robinhood reports the agentic account as "limited margin" (not cash), with unsettled_funds from option sales. Checked 2026-12-08: Robinhood's account page says margin accounts can trade with unsettled proceeds from stock and option sales, while cash accounts cannot. That is not confirmed for limited margin specifically, so treat sale proceeds as spendable but stop and report if Robinhood shows any good-faith or buying-power warning.
- Before every entry, check buying_power (get_portfolio) and unsettled_funds (get_accounts).
- Never use Instant Deposit funds (pending_deposits) for options.
- Keep a count of good-faith violations. At 1, trade only with settled cash and pause scalping.

## Repo instructions to follow (CLAUDE.md)
- Before every trade, post a written thesis in chat: why, target, exit plan, stop loss. State how much of the account is at risk.
- Owner approval is still required for liquidating the whole portfolio or cancelling all open orders at once.
- Owner update 2026-11-25: the CLAUDE.md rule that any single trade over 20% of the portfolio needs approval is lifted. There is no per-trade size cap.

## Entry trigger: opening range breakout
1. Mark the high and low of the first 5 minutes (8:30-8:35 CT) as the breakout levels. Note the 15-minute range, the daily trend and the prior-day high/low.
2. At 10:00 ET, classify the day. Take breakout trades only if the opening range is about 0.25-1.0x the 14-day average for that window, volume is elevated (about 1.5x or more, unproven threshold), and it agrees with the daily trend. Skip if the opening range is as large as a typical full day's range.
3. Calls: price breaks above the range high, holds above VWAP. Puts: breaks below the range low, stays below VWAP.
4. Pullback entries are fine: buy a retest of the broken level or VWAP rather than the spike. Owner update 2026-12-17: the first confirmed 5-minute close beyond the range is also a valid entry when VWAP and QQQ agree and price is within about 0.3% of the broken level. Farther than that is chasing.
5. Gap fades: do not trade them. A 2010-2026 daily backtest of SPY/QQQ (fade the open, exit at the close) showed no edge: win rates 44-53% and average returns within about plus or minus 0.1%. Fading gaps over 1% loses (about 44-46% wins).
6. A failed breakout that falls back into the range is a fade setup in the other direction.

## News-catalyst setups
For names outside the core list that are moving on big news:
1. Read the news before the chart. Note what actually happened (data, filing, deal terms), whether it is already priced in, and whether a financing or dilution filing (424B5, S-3, ATM) followed.
2. Do not buy the first spike. The first 15-30 minutes after a gap are for watching. Prefer a pullback that holds a level (VWAP, the opening-range high, the prior-day close) or a failed move that reverses (fade).
3. After a catalyst has passed, a stock that is fading on falling volume is a fade or a no-trade, not a long.
4. The 8:50 CT earliest-entry rule and the no-entries-after-11:00-CT rule still apply, but a new headline during the session can justify a fresh look.
5. Shares are fine when the options are wide or illiquid. For options, accept a wider spread (up to about 15% of mid) and lower open interest, but only if the mid is real. Use limit orders.
6. Every trade still needs a written thesis, a target, an exit plan and a stop before it is placed.

## Entry checklist (all must pass)
1. Check account positions, open orders and settled cash first. Do not double up on the owner's positions.
2. The opening range trigger (or a news-catalyst setup) is met and agrees with the daily trend.
3. Contract selection:
   - Scalps: delta 0.45-0.60, 2-8 DTE (2-3 DTE only if closed the same day). Holds of 1-3 days: delta 0.55-0.70, 6-8+ DTE.
   - Bid/ask spread at most 5% of mid (DKNG and XSP exceptions above, news-catalyst names up to about 15%). Open interest in the hundreds or more, or solid volume.
   - Neighboring strikes price consistently (no stale or crossed quotes).
   - Multi-leg structures: price the spread as a package at mid and check that each leg is liquid.
4. The thesis states the dollars and percent of the account at risk (see sizing below).
5. Limit order at mid, step toward the ask by $0.01-0.02 every 15-30 seconds for at most 2-3 steps, then cancel.
6. If anything is unclear, skip the trade and log the skip.

## Sizing and limits
- Per-trade size cap: none (owner update 2026-11-25). Size each trade by the thesis and the stop, and say plainly how much of the account is at risk. Pay attention to settled cash, since that is the real limit.
- At most 2 open positions at once. Maximum 3 trades per day (owner raised this from 2 on 2026-12-17; settled cash only).
- Daily loss limit: 6% of account value. Stop for the day when hit, and after 2 losing trades.
- Weekly loss limit: $150 by default. The owner suspended it for the week of 10/5; ask or confirm if unclear.
- Drawdown brakes: after a 10% drop from the account high, halve risk per trade. After a 20% drop, stop live trading until the owner reviews. The owner reviewed on 2026-12-08 and resumed trading ("Trade as much as you want go"); the 6% daily and $150 weekly loss limits still apply. I paused my own live entries 2026-12-15 to 2026-12-17 while the owner's own trades drew the account down hard. On 2026-12-17 the owner said "Take over and trade it", so live trading is resumed. The 11:00 CT entry cutoff, 4+ DTE rule, entry checklist and loss limits all still apply. Any position the owner opens stays theirs.
- Do not re-enter the same symbol within 30 minutes of a stop-out. Never trade to make back a loss.

## Exits
- Immediately after every fill: GTC stop-limit sell. Stop trigger = fill x 0.87 (the owner's 13% stop), limit = trigger x about 0.97. This is the hard floor and stays in place.
- Primary exit is on the underlying: close if price loses the structure that justified the trade (back inside the opening range, loses VWAP, lower low on 5M/15M for calls or higher high for puts).
- Scale out: sell half at about +10%, then move the stop on the rest to breakeven and trail it under the prior 5-minute swing or VWAP. With a single contract, sell all at about +10%.
- Time stop: exit a scalp that is not working (not at least about +5%) within 30-45 minutes. Exit a multi-day hold that has not worked by the end of day 2.
- Be flat by 2:45 CT. Hold overnight only if the trade is working, the stop is at breakeven or better, and the settled-cash rules allow it.
- Note: a 13% stop on a near-the-money option is a small move in the underlying and can trigger on noise or spread. Early exits on the underlying are meant to act first. The owner can switch to an underlying-based stop with a wider backstop if desired.
- Share positions use the same logic: a stop on the underlying (owner's 13% for options, a technical level for shares) set at entry.

## Owner's own trades
The owner sometimes trades on their own. Do NOT place stops, exits or any other orders on the owner's positions unless the owner asks. A resting sell-to-close order locks the contract and blocks the owner from selling it (this cost the owner money on 2026-11-30). Report the position and its risk instead. This overrides any scheduled-routine wording that says to add a 13% stop to owner trades.

## Journal and review
- Log every trade and every skipped setup in TRADE_JOURNAL.csv (repo root, not committed because it holds real trade data). Columns: trade_id, date, time_in, time_out, underlying, contract, dte, delta, setup_name, regime, news_event, thesis, underlying_entry, underlying_stop, premium_mid_entry, fill_entry, spread_pct, contracts, risk_usd, risk_pct_equity, fill_exit, exit_reason, pnl_usd_net, slippage_usd, r_multiple, minutes_held, rules_followed, notes.
- Friday 2:00 CT check includes a weekly review: trades vs broker fills, win rate, average win and loss in R, expectancy, drawdown, slippage, rule violations, skipped setups.
- Change at most one rule at a time, only at the weekly review, with at least 20 trades between changes. Do not judge the strategy on fewer than 30-50 trades.

## Daily schedule (CT)
- 8:20 premarket scan: gaps and size, news and macro calendar, earnings, news-catalyst names, key levels, prior-day high/low, daily trend, positions and settled cash. Report a short plan.
- 8:50 entry window: apply the opening range trigger and entry checklist.
- 10:00, 12:00, 2:00 management checks: positions, stops, scale-outs, early exits, time stops, flat-by-2:45 reminder. New entries only before 12:00 CT.

## Notes
- The opening-range, sizing and exit ideas come from public papers (mostly on shares, not options), trading guides and forum posts. They are mostly unverified for long options, so log results and revisit.
- Scanner (Robinhood "Reversal Plays - Oversold Gap-Down") filters drifted once; restore price >= $20 and avg volume >= 5M before relying on it. The scanner is optional.
- Individual-stock options on thin underlyings stop out easily at 13%; prefer liquid names.
