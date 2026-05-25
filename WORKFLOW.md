# Daily Stock Screener — Complete Workflow Guide

## What's New (Indian Market Edition)

| Feature | What It Does |
|---------|-------------|
| **Cached Nifty 500** | Symbols stored in DB, auto-refreshed weekly — no more NSE fetch failures |
| **Yahoo Retry Logic** | Tries BSE `.BO` fallback if NSE `.NS` fails for any symbol |
| **Delivery Volume %** | Rejects stocks < 45% delivery (speculative), rewards > 60% (accumulation) |
| **PE Ratio Filter** | Rejects stocks with PE > 50 (overvalued) |
| **F&O Segment Flag** | Labels liquid F&O stocks, adds bonus score for them |
| **FII/DII Activity** | Checks if FIIs are selling heavily (>1000 Cr) and blocks picks if so |
| **Market Breadth** | Logs A/D ratio and % above SMA50 daily, blocks picks if breadth < 40% |
| **Trailing Stop-Loss** | Auto-activates after 10% profit, trails at 5% drawdown |
| **Config via config.json** | All thresholds configurable from one file |
| **`--update-cache` flag** | Force refresh Nifty 500 cache anytime |

---

## Weekly Routine

### 1. Friday Evening — Run Backtester (Learn from This Week)

```bash
python backtester.py
```

This checks all open positions AND runs the learning engine. The system analyses closed trades (losers vs winners) and auto-adjusts filter thresholds and scoring weights for next week.

New: Trailing stops are also updated during the check.

### 2. Sunday Evening — Run Both Screeners

```bash
# First, optionally refresh the Nifty 500 cache:
python weekly_stock_picker.py --update-cache
python swing_breakout_screener.py --update-cache

# Full scan with fundamentals + sentiment (best accuracy, ~15 min each)
python weekly_stock_picker.py
python swing_breakout_screener.py
```

This gives you:
- **Weekly pick** — the single highest-conviction stock of the week (8-filter checklist + delivery/PE filters)
- **Swing picks** — top 10 scored/ranked picks (10-factor scoring + Indian market filters)

Both screeners now check:
- Nifty 50 vs 20-SMA
- India VIX < 20
- Market breadth (% above SMA50 > 40%)
- FII/DII activity (not selling >1000 Cr)

### 3. Monday 9:30-9:45 AM — Place Orders

- Wait 15 minutes after market open (let the noise settle)
- Buy at the **Entry Price** shown in the report
- **Immediately set stop-loss** at the SL price — never skip this
- Position size: max 10-15% of capital per stock, max 2% capital at risk per trade
- If stock goes up 10%+, the trailing stop will auto-activate

### 4. Wednesday or Thursday — Mid-Week Check

```bash
python backtester.py --check-only
```

Checks all open positions (both weekly + swing) against live prices. This now also:
- Updates trailing stops when positions are up 10%+
- Uses effective SL (trailing stop if better than original)

### 5. Monthly — Performance Review

```bash
python backtester.py --report
```

Shows win rate, avg returns, tuned parameters, recent failures (with delivery % and PE), run history, **and market breadth history**.

---

## Key Rules for Maximum Benefit

| Rule | Why |
|------|-----|
| **Run backtester every Friday** | Learning only works with data — the more it runs, the smarter it gets |
| **Never remove your stop-loss** | The math works because wins (+15%) are bigger than losses (~5-8%) |
| **Respect the market regime gate** | If the screener says "BLOCKED", don't force trades — sit out |
| **Prioritize "STRONG BUY" signals** | These passed the most factors with the highest scores |
| **Weekly = 1 stock only** | Concentrate capital on the single best opportunity, don't dilute |
| **Run `--fast` during the week** | Full scan on Sunday, quick checks mid-week |
| **Don't override the algorithm** | After 3+ closed trades, the backtester starts tuning filters based on YOUR actual results |
| **Watch delivery volume %** | >60% delivery = institutional accumulation = higher probability |
| **Use trailing stops** | After 10% profit, let the system protect your gains |

---

## Safety Mechanisms

| Mechanism | What It Does |
|-----------|--------------|
| **Market regime gate** | Blocks ALL picks if Nifty < 20-SMA, VIX > 20, breadth < 40%, or FII selling > 1000 Cr |
| **Sector cap** | Max 2 swing picks per sector — prevents correlated blowups |
| **No cross-screener duplicates** | Same stock won't appear in both weekly and swing picks |
| **Volume hard gate (swing)** | Rejects stocks with low volume AND falling OBV |
| **ADX hard gate** | Weekly: ADX ≥ 25, Swing: ADX ≥ 22 — only real trends pass |
| **R:R hard gate (swing)** | Rejects setups with risk-reward < 2:1 |
| **Delivery volume filter** | Rejects stocks with delivery % < 45% (speculative trading) |
| **PE ratio filter** | Rejects stocks with PE > 50 (too overvalued) |
| **Wider stop-losses** | 2.5× ATR or 3% below SMA50 (the wider one), giving room to breathe |
| **Trailing stop-loss** | Activates at 10% profit, trails at 5% drawdown |
| **Pure-loss learning** | Backtester tightens filters even when win rate is 0% |

---

## New Indian Market Data Stored in DB

| Column | Meaning | Source |
|--------|---------|--------|
| `delivery_vol_pct` | % of traded volume that was delivered | NSE API |
| `pe_ratio` | Price-to-Earnings ratio | Yahoo Finance / NSE |
| `fo_flag` | 1 if F&O stock, 0 otherwise | NSE F&O list |
| `trailing_stop` | Auto-updated trailing stop price | Calculated |
| `market_breadth_log` | Daily A/D + % above SMA50 + FII/DII | Computed from screen |

---

## The Self-Improvement Cycle

```
Week 1-2:   Screener uses default parameters + Nifty 500 cached
             ↓
Week 3+:    backtester.py has enough closed trades (3+)
             ↓  analyses: "losers had RSI > 72, winners had RSI 55-65"
             ↓  auto-adjusts: rsi_max from 75 → 70
             ↓  also learns: delivery_vol_min_pct and max_pe_ratio from actual trades
             ↓  (if 0% wins: tightens ADX, volume, delivery %, 52W from loser data alone)
             ↓
Week 4+:    Screeners load tuned params from DB
             ↓  picks are now filtered with learned thresholds
             ↓
             Win rate improves over time
```

The system needs **at least 3 closed trades** per screener before learning kicks in. After that, every `python backtester.py` run makes the next scan smarter.

---

## Quick Reference

| When | Command | Time |
|------|---------|------|
| Weekly (refresh cache) | `python swing_breakout_screener.py --update-cache` | ~10 sec |
| Friday evening | `python backtester.py` | ~2 min |
| Sunday evening | `python weekly_stock_picker.py` | ~15 min |
| Sunday evening | `python swing_breakout_screener.py` | ~15 min |
| Mid-week | `python backtester.py --check-only` | ~2 min |
| Mid-week (trailing only) | `python backtester.py --update-trailing` | ~1 min |
| Monthly | `python backtester.py --report` | instant |
| If algo acting weird | `python backtester.py --reset` | instant |

---

## What Each Script Does

### `indian_market_utils.py` (NEW)
- Nifty 500 fetching with DB caching (auto-refresh every 7 days)
- Yahoo Finance retry logic (tries `.BO` if `.NS` fails)
- Delivery volume % from NSE API
- PE ratio from Yahoo / NSE
- F&O segment detection
- FII/DII net activity
- Market breadth computation
- Trailing stop-loss calculation
- Enhanced market regime check

### `weekly_stock_picker.py`
- Checks market regime first (Nifty vs 20-SMA, India VIX, breadth, FII activity)
- Scans Nifty 500 through **8 strict filters** (ALL must pass) + delivery/PE filters
- Filters: Trend, Momentum (RSI 50-75, ADX ≥ 25), Volume (1.3x+ spike), Relative Strength, 52-Week, Fundamentals, Sentiment, Risk-Reward, Delivery %, PE
- Ranks all passing stocks and outputs **only the #1 best pick**
- Target: **+15%** | Stop-loss: **wider of 2.5× ATR or 3% below SMA50**
- Trailing stop: activates at 10% profit
- Best for: Concentrated high-conviction weekly trade

### `swing_breakout_screener.py`
- Checks market regime first — **blocks picks if market is weak**
- Scores Nifty 500 across **10 weighted factors** + delivery/PE filters
- Factors: Trend, Momentum, Volume, Bollinger, Relative Strength, Consolidation, Fundamentals, Sentiment, 52W Proximity, Bulk Deals
- **Hard gates**: ADX ≥ 22, delivery % ≥ 45, PE ≤ 50, volume+OBV check, risk-reward ≥ 2:1, min composite score 58
- **Sector cap**: max 2 picks per industry — no correlated blowups
- **No duplicates**: skips stocks already in weekly picks
- Only outputs **STRONG BUY** and **BUY** signals (no WATCH)
- Target: **+10-20%** | Stop-loss: **wider of 2.5× ATR or 3% below SMA50**
- Trailing stop: activates at 10% profit
- Best for: Medium-term swing trades with bigger upside

### `backtester.py`
- Checks all open positions against live market prices (with trailing stop awareness)
- Auto-closes positions that hit target, stop-loss, or expiry
- **Learns from failures**: compares technical profiles of losers vs winners
- **NEW: Learns from delivery % and PE patterns** in failures
- **Pure-loss learning**: when win rate is 0%, tightens all filter thresholds from loser data alone
- Adjusts filter thresholds and scoring weights automatically (learning rate 0.3)
- Market breadth logging and display
- Kicks in after **3+ closed trades**

### `db.py`
- Shared SQLite database layer (`screener.db`)
- Tables: `picks`, `trade_outcomes`, `algo_params`, `run_log`, **`symbol_cache`**, **`market_breadth_log`**
- All picks, outcomes, tuned parameters, Nifty 500 cache, and market breadth in one file

---

## Position Sizing Guide

| Capital | Per Trade (15%) | Risk Per Trade (2%) | Max Open Trades |
|---------|----------------|---------------------|-----------------|
| ₹1,00,000 | ₹15,000 | ₹2,000 | 6-7 |
| ₹5,00,000 | ₹75,000 | ₹10,000 | 6-7 |
| ₹10,00,000 | ₹1,50,000 | ₹20,000 | 6-7 |

**Never put more than 15% of total capital into a single stock.**

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| No stocks pass filters | Market conditions are weak — wait, don't lower filters |
| Too many picks | Use `--top 5` to limit |
| Slow scan | Use `--fast` to skip fundamentals + sentiment |
| Win rate dropping | Run `python backtester.py` to trigger learning |
| Algo feels off | `python backtester.py --reset` to go back to defaults |
| Nifty 500 not loading | Run `python swing_breakout_screener.py --update-cache` |
| Want to see DB contents | Use any SQLite viewer on `screener.db` |

---

## Configuration (config.json)

All major thresholds can be tuned in `config.json`:
- `delivery_vol_min_pct`: Minimum delivery volume % (default: 45)
- `max_pe_ratio`: Maximum PE ratio (default: 50)
- `trailing_stop_activate_pct`: Profit % to activate trailing stop (default: 10)
- `trailing_stop_drawdown_pct`: Max drawdown from peak (default: 5)
- `symbol_cache_max_age_days`: How often to refresh Nifty 500 cache (default: 7)