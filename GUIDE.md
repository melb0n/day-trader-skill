# Guide: using the Day Trader skill

A practical walkthrough of this repo, from install to a paper trade to the daily routine.
The [README](README.md) says what each skill is. This guide says what to do, in what order.

> Education and tooling, not financial advice. Most people who day trade lose money.
> Stay on paper trading until you have a long record that says otherwise.

## 1. What this is, and what it is not

- **11 small Python tools plus 11 Claude skills.** Each skill is a `SKILL.md` that tells Claude when
  and how to run its tool. Each tool is a standard-library Python script: nothing to `pip install`.
- **It is a process, not an edge.** The tools find setups, plan the exit, size the position, check your
  rules and ask for your yes. Nothing here predicts price. A stop limits a loss; it does not make a
  trade win.
- **Nothing trades by itself.** Only `trader-broker` can lead to an order, only after `trader-risk`
  passes that exact order and you type "yes" for it. Then Claude's own Allow once / Deny card asks again.

## 2. Install

You need Python 3.8+ and, for the full flow, Claude with an Alpaca connector.

```bash
git clone https://github.com/melb0n/day-trader-skill.git
```

Pick one:

- **As Claude Code skills (plain `/trader-scanner` names).** Copy the folders:
  ```bash
  cp -r day-trader-skill/trader-* ~/.claude/skills/
  ```
  For one project only, copy them into that project's `.claude/skills/` instead.
- **As a plugin.** In Claude Code: `/plugin marketplace add melb0n/day-trader-skill`, then
  `/plugin install day-trader-skill@day-trader-skill`. Skills show up namespaced, such as
  `/day-trader-skill:trader-scanner`.
- **No Claude Code.** Paste any single `SKILL.md` at the top of a chat and it runs as a mode. You lose
  the Python tools, but the method works.

The tools read and write a `trader/` folder in the directory you run them from, so run everything from
your trading project folder (not from inside this repo) and call the scripts by path.

## 3. One-time setup

### 3.1 Your rules: `trader/config.json`

Copy `trader-budget/config.example.json` to `trader/config.json` and edit it.

| Key | Default | Meaning |
| --- | --- | --- |
| `budget` | 5000 | The account size the tools size against |
| `paper` | true | Keep this `true`. Labels every ticket PAPER or LIVE |
| `max_loss_per_trade_usd` | 50 | Most one trade may lose if the stop fills at the stop |
| `max_daily_loss_usd` | 150 | Total max loss at the stops of all of today's entries |
| `max_trades_per_day` / `max_orders_per_day` | 3 / 10 | Entry and order counts |
| `max_position_pct` | 75 | Biggest single position, as a % of the account |
| `max_order_usd` / `min_order_usd` | 4000 / 5 | Order size bounds |
| `cash_buffer_pct` | 10 | Cash that is never invested |
| `min_reward_risk` | 1.0 | Blocks trades whose target is too close to the stop |
| `require_stop` | true | Every entry needs a stop |
| `no_entries_before` / `no_entries_after` | 09:45 / 15:30 | New York time. Set both to `null` to switch the window off |
| `flat_by` | 15:55 | Be out of everything by then |
| `allow_options` / `allow_margin` / `allow_short` | false | Leave these off |
| `pdt_guard` | false | Set `true` if your broker still applies the pattern-day-trader rule |
| `sec_user_agent` | | `"Your Name you@example.com"`, needed by the SEC tools (news filings, analyst) |

Notes:
- `0` or `null` on a limit means **off, not zero**. With `require_stop` on, the sizer and the risk
  check both print "NO max loss limit" if `max_loss_per_trade_usd` is off.
- `fractional: false` means whole shares. That is required for bracket orders, and in weights mode it
  means you must supply prices.

### 3.2 A paper broker

1. Create a free Alpaca paper account.
2. Copy `trader-broker/claude_desktop_config.example.json` into your Claude connector settings and put
   your paper API keys in **environment variables**, never in the chat. Keep `ALPACA_PAPER_TRADE` at
   `true`.
3. In Claude (Customize, Connectors, tool permissions), set the order tool to **Needs approval**. Never
   "Always allow": that card is your second check.

### 3.3 Optional: your account file

`trader/portfolio.json` holds your cash and positions. If it is missing, tools assume a fresh account
funded with `budget`. `ticket.py fill` creates and updates it for you.

## 4. The daily routine

```
scanner -> news -> entry -> exit -> timemachine -> budget -> risk -> broker   (one trade)
alerts: stop, target, flat by the close                                       (while it is open)
```

The commands below assume you are in your trading folder and `$R` is the path to this repo. Each step
reads the file the previous one wrote. Times are New York time.

| # | Skill | Command | Writes |
| --- | --- | --- | --- |
| 1 | Scanner | `python3 $R/trader-scanner/scan.py daily` (before the open) then `scan.py orb --at 10:15` | `trader/watchlist.json` |
| 2 | News | `python3 $R/trader-news/news.py --tickers TSLA --hours 12` | `trader/state/news.json` |
| 3 | Entry | `python3 $R/trader-entry/entry.py check TSLA --setup orb` (or `watch TSLA --every 30`) | `trader/entry.json` |
| 4 | Exit | `python3 $R/trader-exit/exit.py plan --stop or-mid --target 1R --write` | `trader/plan.json` |
| 5 | Time Machine | `python3 $R/trader-timemachine/timemachine.py run --write` | `trader/timemachine.json` |
| 6 | Budget | `python3 $R/trader-budget/size.py --write` | `trader/orders.json` |
| 7 | Risk | `python3 $R/trader-risk/check.py` | `trader/state/risk.json` |
| 8 | Broker | `python3 $R/trader-broker/ticket.py show` | `trader/state/broker.json` |
| 9 | Alerts | `python3 $R/trader-alerts/alerts.py add --from-plan` then `alerts.py check` | alert rules |

Or skip the commands and ask Claude: "run the scanner", "plan the exit for TSLA", and so on. The skills
call these tools for you.

### What each step is for

1. **Scanner.** `daily` is the pre-market pass over about 5,900 US stocks (breakouts, flags, oversold
   bounces). `orb` after 9:50 finds stocks that closed above their 15-minute opening range.
2. **News.** Headlines and SEC 8-Ks for the stocks you watch. Check for earnings or deals: a day trade
   is out before the close, but a halt or gap on news can blow through a stop.
3. **Entry.** `check` says triggered, waiting or expired. `watch` polls bar by bar. A trigger is the
   first completed 5-minute bar that **closes** above the range. A wick does not count.
4. **Exit.** Sets the stop and target before you enter. Default stop is the opening-range midpoint,
   default target is 2R (`--target 1R` for one times the risk). It refuses a stop at or above the entry.
5. **Time Machine.** Replays the rest of the day 10,000 times from the stock's own recent bars, plus the
   same rule on each past session. Read its verdict honestly: "close to a coin flip" means skip.
   It is a reality check, not a forecast.
6. **Budget.** Sizes whole shares to the smallest of: max loss, position cap, max order, cash. It writes
   one bracket order (entry, stop-loss, take-profit). If the stop is too far for your max loss, it
   writes no order.
7. **Risk.** Checks the order against every rule. PASS or BLOCK, with the reason. It records the verdict
   with a fingerprint of the exact order.
8. **Broker.** Shows the ticket in plain words, plus the exact JSON for Alpaca's `place_stock_order`.

### Placing a paper order

```bash
python3 $R/trader-broker/ticket.py show                       # is it READY?
python3 $R/trader-broker/ticket.py approve --index 1 --reply "yes"
```

- Only a reply that starts with **"yes"** counts, for one order at a time. "ok", "sure", "yes to all"
  and "yes but..." are refused. A yes that names a different stock or amount is refused.
- After you approve, Claude calls `place_stock_order` and you answer Claude's own Allow once / Deny card.
- Record the outcome:
  ```bash
  python3 $R/trader-broker/ticket.py result --index 1 --status placed --broker-id <id>
  python3 $R/trader-broker/ticket.py fill --symbol TSLA --side buy --qty 8 --price 364.20
  ```
  Use `--status denied` or `failed` if it did not go through. Record the later stop or target sell
  with `fill --side sell`, so your portfolio and the day-trade count stay right.

**A risk PASS goes stale after 15 minutes.** If you wait longer between `check.py` and your yes, the
ticket shows NOT READY. Run `check.py` again, which also re-checks the entry window and prices.

### While a trade is open

```bash
python3 $R/trader-alerts/alerts.py add --from-plan     # stop, target, and a flat-by-close alarm
python3 $R/trader-alerts/alerts.py check               # rings what hit, once
python3 $R/trader-broker/ticket.py flatten --symbol TSLA --qty 8   # sell ticket to close by flat_by
```

`flatten` writes a sell ticket that still goes through `check.py` and your yes. If the bracket's stop
and take-profit are still open, cancel them first: Alpaca holds those shares for them.

### Optional skills

- `trader-analyst`: `python3 $R/trader-analyst/facts.py TSLA` summarizes the last quarters (revenue,
  EPS, growth) from SEC filings. Needs `sec_user_agent`.
- `trader-pelosi`: `python3 $R/trader-pelosi/ptr.py index --member pelosi` lists Congress's disclosed
  trades. These are filed up to 45 days after the trade, so they are public history, not a signal.

## 5. Try it with no network and no money

The tests use real, saved data, so you can run the whole flow on the repo's own TSLA example (Mon
2026-10-19, entry 364.18) without Yahoo:

```bash
mkdir -p paper/trader && cd paper
cp $R/trader-budget/config.example.json trader/config.json     # then delete the sec_user_agent line
N="2026-10-19 10:15"
python3 $R/trader-exit/exit.py plan --symbol TSLA --entry 364.18 --or-high 362.18 --or-low 354.47 \
    --stop or-mid --target 1R --now "$N" --write
python3 $R/trader-budget/size.py --now "$N" --write            # 8 shares, $46.88 max loss
python3 $R/trader-risk/check.py --now "$N"                     # PASS
python3 $R/trader-broker/ticket.py show --now "$N"             # READY
```

`--now "YYYY-MM-DD HH:MM"` pins the New York clock on every tool, which is how you replay a day.

## 6. Where everything lives

```
trader/
  config.json        your rules
  watchlist.json     scanner hits
  entry.json         the trigger from trader-entry
  plan.json          entry, stop, target (trader-exit)
  timemachine.json   the replay results
  orders.json        the proposed bracket order (trader-budget)
  portfolio.json     cash and positions
  prices.json        quotes (alerts.py quote --write)
  state/             risk.json, broker.json (decision log), news.json
```

`state/broker.json` is the decision log: every yes, no, placement and fill. `trader-risk` reads it to
count today's entries, losses at risk and day trades.

## 7. The risk rules, in one place

`check.py` blocks an entry for any of these (an exit that only reduces a position is never blocked,
and its other problems become warnings): bad order format; options or non-stock assets; selling more
than you hold; a blocked ticker; order too small or too big; position or cash buffer breached, or
margin needed; a duplicate symbol and side; the daily order limit; no stop or a stop on the wrong
side; max loss per trade; reward:risk too low; daily loss limit; trades per day; outside the entry
window or market closed (weekends, NYSE holidays, early closes); and, with `pdt_guard`, a 4th day
trade in 5 business days.

The daily loss counts the max loss at the stop of each entry placed today, win or lose. It does not
include slippage past a stop.

## 8. Troubleshooting

| Symptom | Fix |
| --- | --- |
| Ticket says NOT READY: "has not checked" | Run `check.py` |
| NOT READY: risk check is N minutes old | Run `check.py` again, then approve |
| NOT READY: "this exact order was not in the last risk check" | The order changed. Re-run `check.py` |
| BLOCKED by trader-risk | Read the reasons it prints. Fix the order or your rules |
| `size.py` writes no order, "more than your max loss" | The stop is too far for your cap. Skip, or plan a closer stop |
| `size.py --weights` errors "whole shares need a price" | Pass `--prices trader/prices.json` (make it with `alerts.py quote ... --write`), or set `"fractional": true` |
| "the plan is for <date> and today is ..." | The plan is from another day. Run `exit.py plan` again |
| Yahoo errors or 429 | The data is free and unofficial and rate-limits. Wait and retry, or use `--offline` |
| "market is closed" | The window check knows weekends, NYSE holidays and early closes for 2026 and 2027 only |
| SEC tools skipped | Set `sec_user_agent` in `trader/config.json` or `SEC_USER_AGENT` |

## 9. Before real money

1. Paper trade for months. Log every trade. Compare against simply holding an index fund.
2. Read the Time Machine's verdict on each setup and skip anything near a coin flip.
3. Keep "Needs approval" on the broker's order tool.
4. Set `pdt_guard` if your broker still applies the old pattern-day-trader rule (FINRA removed the
   $25,000 minimum on 2026-06-04, but brokers may phase it in until 2027-10-20).
5. Know that a stop is a plan, not a guarantee: a gap or fast market can fill well past it.
6. Remember that day-trading gains are short-term gains, and frequent trading makes wash sales likely.

## 10. Developing and testing

```bash
python3 -m pytest tests -q          # or: python3 -m unittest discover -s tests -v
```

The suite runs offline on fixtures cut from real data and reproduces the numbers in the README's
example. Add a test with any change.
