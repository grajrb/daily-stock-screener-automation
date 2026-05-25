# Daily Stock Screener Automation — Indian Market Edition

A comprehensive Python-based stock screening system for the **Indian market** (NSE).  
Scans the Nifty 500 universe using multi-factor scoring + strict checklist filters to find high-probability breakout setups.

**Daily workflow:** Weekly scan → Place trades Monday → Mid-week check → Friday backtest → Auto-learn from failures.

---

## 📦 Files Overview

| File | Purpose |
|------|---------|
| **`swing_breakout_screener.py`** | Swing-trade screener (1-2 month horizon, 10-20% target). Scoring-based, outputs top 10 picks |
| **`weekly_stock_picker.py`** | High-conviction weekly picker. Strict 8-filter checklist, outputs 1 best pick |
| **`backtester.py`** | Auto-learning backtester. Checks open picks, analyzes failures, tunes parameters |
| **`db.py`** | SQLite database layer. All picks, outcomes, params, cache, breadth in `screener.db` |
| **`indian_market_utils.py`** | **NEW** — Indian market shared utilities (Nifty 500 cache, delivery %, PE, F&O, FII/DII, trailing stop) |
| **`config.json`** | Central configuration for all thresholds and filters |
| **`WORKFLOW.md`** | Detailed workflow guide with schedules and best practices |
| **`screener.db`** | SQLite database (auto-created, contains all picks + outcomes + params + cache + breadth) |

---

## 🎯 What Makes This Different

### Screening Approach
- **Weekly Picker**: Strict checklist — ALL 8+ filters must pass (max 1-2 stocks/week)
- **Swing Screener**: Weighted scoring — stocks ranked by composite score (top 10 picks)

### Indian Market Specific Features (NEW)
| Feature | What It Does | Why It Matters |
|---------|-------------|----------------|
| **Nifty 500 DB Cache** | Symbols cached in SQLite, auto-refreshed weekly | No more NSE fetch failures |
| **Yahoo Retry Logic** | Tries `.BO` (BSE) if `.NS` (NSE) fails | Handles delisted/renamed symbols |
| **Delivery Volume %** | Rejects <45%, rewards >60% | Institutional accumulation > speculation |
| **PE Ratio Filter** | Rejects PE > 50 | Avoids overvalued stocks in premium market |
| **F&O Segment Flag** | Labels liquid F&O stocks, bonus in scoring | Better liquidity, less manipulation |
| **FII/DII Activity** | Blocks picks if FIIs selling >1000 Cr | Prevents catching a falling knife |
| **Market Breadth** | Checks % of stocks above 50-SMA | Blocks if breadth <40% (internal weakness) |
| **Trailing Stop-Loss** | Auto-activates at 10% profit, trails at 5% drawdown | Locks in profits without manual intervention |

---

## 📅 Weekly Schedule for Maximum Returns

| Day | Time | Command | Duration | Purpose |
|-----|------|---------|----------|---------|
| **Sunday** | Evening | `python swing_breakout_screener.py --update-cache` | 10 sec | Refresh Nifty 500 cache |
| **Sunday** | Evening | `python weekly_stock_picker.py` | ~15 min | Find #1 pick for Monday |
| **Sunday** | Evening | `python swing_breakout_screener.py` | ~15 min | Find top 10 swing picks |
| **Monday** | 9:30 AM | Place buy orders at Entry Price | 15 min | Execute trades |
| **Monday** | 9:45 AM | Set stop-loss SL immediately | 2 min | Protect capital |
| **Wednesday** | Anytime | `python backtester.py --check-only` | ~2 min | Mid-week check |
| **Friday** | Evening | `python backtester.py` | ~2 min | Full backtest + auto-learning |
| **Monthly** | Anytime | `python backtester.py --report` | instant | Performance review |

### Quick Commands
```bash
# Refresh cache (run once after install / monthly)
python swing_breakout_screener.py --update-cache

# Full scans (Sunday evening)
python weekly_stock_picker.py                    # ~15 min
python swing_breakout_screener.py                # ~15 min

# Faster scans (skip fundamentals)
python weekly_stock_picker.py --fast             # ~5 min
python swing_breakout_screener.py --fast         # ~5 min

# Portfolio checks (mid-week)
python backtester.py --check-only                # Check all open trades
python backtester.py --update-trailing           # Update trailing stops only
python backtester.py --report                    # Full performance report

# Check specific screener's portfolio
python weekly_stock_picker.py --check-portfolio
python swing_breakout_screener.py --check-portfolio

# Learning/Auto-tuning
python backtester.py                             # Full (check + learn)
python backtester.py --learn-only                # Learn only (no price check)
python backtester.py --reset                     # Reset all tuned params
```

---

## 📊 How Each Screener Works

### `weekly_stock_picker.py` — The 8-Filter Checklist

| # | Filter | What It Checks | Threshold |
|---|--------|---------------|-----------|
| 1 | **TREND** | Price > SMA50 > SMA200, both rising | Stage-2 uptrend |
| 2 | **MOMENTUM** | RSI 50-75, MACD bullish, ADX ≥ 25 | Strong trend |
| 3 | **VOLUME** | Spike > 1.3x avg, OBV rising | Institutional buying |
| 4 | **REL STRENGTH** | Outperform Nifty 50 over 1 month | Beating the market |
| 5 | **52W POSITION** | Within 15% of high, above 25% from low | Momentum intact |
| 6 | **FUNDAMENTALS** | Revenue + Profit growth > 8% YoY | Business growing |
| 7 | **SENTIMENT** | News sentiment > -0.05 | Not negative |
| 8 | **RISK-REWARD** | R:R ≥ 2:1 | Good risk/reward |
| **NEW** | **DELIVERY %** | Delivery volume > 45% | Institutional accumulation |
| **NEW** | **PE RATIO** | PE < 50 | Not overvalued |

Output: **1 best stock** (the highest ranked) → `monday_picks_YYYY-MM-DD.csv`

### `swing_breakout_screener.py` — 10-Factor Scoring

| Factor | Weight | What It Scores |
|--------|--------|----------------|
| Trend | 2.0 | Stage-2 uptrend strength |
| Momentum | 2.0 | RSI, MACD, ADX |
| Volume | 1.8 | Volume spike, OBV trend |
| Bollinger | 1.2 | Squeeze setup, near upper band |
| Rel Strength | 1.5 | vs Nifty 50 (1m + 3m) |
| Consolidation | 1.3 | Tight range, near high |
| Fundamentals | 1.5 | Revenue + profit growth |
| Sentiment | 1.0 | News polarity |
| 52W Proximity | 0.8 | Near high, off low |
| Bulk Deals | 0.6 | NSE bulk/block deals |

**Hard gates**: ADX ≥ 22, Delivery % ≥ 45, PE ≤ 50, R:R ≥ 2:1, Min composite score ≥ 58  
**Sector cap**: Max 2 per sector | **No duplicates**: Skipped if in weekly picks  
**Output**: Top 10 picks → `swing_picks_YYYY-MM-DD.csv`

---

## 🔄 Auto-Learning System (`backtester.py`)

The system **learns from every trade** using 3 modes:

### Mode 1: Win/Loss Analysis
Compares winners vs losers on RSI, ADX, volume, delivery %, PE — adjusts thresholds toward winning ranges.

### Mode 2: Pure-Loss Tightening
When win rate = 0% (no winners to compare), tightens all filters from loser characteristics alone.

### Mode 3: Scoring Weight Tuning (Swing only)
Uses statistical separation analysis to find which scoring factors best predict wins vs losses and adjusts weights accordingly.

**When learning kicks in**: After **3+ closed trades** per screener.

---

## 🗄️ Database Schema (`screener.db`)

### Tables

| Table | Contents | 
|-------|----------|
| **`picks`** | Every stock pick ever made (weekly + swing) — includes delivery_vol_pct, pe_ratio, fo_flag, trailing_stop |
| **`trade_outcomes`** | Actual results after backtest checks |
| **`algo_params`** | Self-tuning filter parameters (learned from wins/losses) |
| **`run_log`** | Audit trail of every screener run |
| **`symbol_cache`** | Nifty 500 / Nifty 50 cached constituents |
| **`market_breadth_log`** | Daily A/D ratio, % above SMA50, FII/DII activity |

### New Columns in `picks` (auto-migrated)

| Column | Type | Meaning |
|--------|------|---------|
| `delivery_vol_pct` | REAL | % of traded volume delivered (NSE) |
| `pe_ratio` | REAL | Price-to-Earnings ratio |
| `fo_flag` | INTEGER | 1 = F&O segment stock |
| `fii_net_activity` | REAL | FII net buy/sell (if available) |
| `trailing_stop` | REAL | Auto-updated trailing stop price |

---

## ⚙️ Configuration (`config.json`)

All major thresholds configurable:

```json
{
  "screener_settings": {
    "delivery_vol_min_pct": 45,       // Min delivery % to avoid speculation
    "max_pe_ratio": 50,               // Max PE to avoid overvalued stocks
    "trailing_stop_activate_pct": 10, // % profit to activate trailing stop
    "trailing_stop_drawdown_pct": 5,  // % drawdown from peak for stop
    "symbol_cache_max_age_days": 7    // Refresh Nifty 500 cache weekly
  },
  "weekly_filters": {
    "rsi_min": 50, "rsi_max": 75,
    "adx_min": 25, "volume_spike_min": 1.3
  },
  "swing_weights": {
    "w_trend": 2.0, "w_momentum": 2.0,
    "w_volume": 1.8, "w_bollinger": 1.2
  },
  "swing_filters": {
    "rsi_low": 45, "rsi_high": 75,
    "min_adx": 22, "min_composite_score": 58
  }
}
```

---

## 🚀 Getting Started

### Installation
```bash
pip install -r requirements.txt
```

### First Run (Cache + Test)
```bash
# 1. Refresh the symbol cache
python swing_breakout_screener.py --update-cache

# 2. Run a fast scan to test
python swing_breakout_screener.py --fast --top 3

# 3. Check the backtester report
python backtester.py --report
```

### Troubleshooting

| Problem | Solution |
|---------|----------|
| No stocks pass filters | Market conditions are weak — wait, don't lower filters |
| "FATAL: No stocks loaded" | Run `--update-cache` first |
| Yahoo data errors for specific symbols | Retry logic handles most cases automatically |
| DB schema errors | `_migrate_schema()` runs automatically on first connection |
| Win rate dropping | Run `python backtester.py` to trigger learning |
| Algo feels off | `python backtester.py --reset` to go back to defaults |
| Slow scan | Use `--fast` to skip fundamentals + sentiment |

---

## ⚠️ Important Disclaimers

1. **No system guarantees 100% success** — stock markets carry inherent risk
2. **Always use stop-losses** — every pick comes with a calculated SL
3. **Position sizing** — never risk >2% of capital on a single trade
4. **Maximum 15% of capital per stock** — diversification protects you
5. **Expected win rate**: ~60-70% (not 100%) — winners (+15%) > losers (~5-7%)
6. **Respect market regime gates** — if blocked, sit out

---

## 🔍 Recent Changes (Commit History)

| Commit | Description |
|--------|-------------|
| `ed54642` | Major update: Indian market features (Nifty 500 cache, delivery %, PE, F&O, trailing stop, breadth) |
| `ec42595` | Backtester analytics for Indian market (trailing stop, delivery %, PE learning) |
| `7970dcc` | Config restructure + DB schema extension |
| `9f33e21` | Bug fix: KeyError crash on empty picks in display_results |