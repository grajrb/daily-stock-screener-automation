---
name: indian-stock-screener
description: Run and explain this repository's Nifty 500 weekly and swing stock screeners, market-regime checks, portfolio checks, and historical backtests. Use when asked to screen Indian stocks or inspect this screener's picks.
---

# Indian Stock Screener

Use this skill only with the `daily-stock-screener-automation` repository. It runs the project's existing Python scripts; it does not place trades, connect to a brokerage, or guarantee investment results.

## Before running commands

- Confirm the current working directory is the repository root and that the required scripts are present.
- Explain which command you intend to run and its effects. Get explicit user confirmation before starting a full scan, portfolio check, backtest, cache refresh, or parameter reset.
- Do not install packages, change configuration, or reset learned parameters without explicit user approval.
- Never bypass the market-regime gate or invent picks when the screener is blocked or returns no candidates.
- A scan fetches external market data and can write to `screener.db` and create a dated CSV report. Portfolio checks and backtests can update trade statuses and outcomes in the database; a full backtest can also tune algorithm parameters.
- Do not place orders or present results as personalized financial advice. Explain that screening scores are not predictions and past performance does not guarantee future results.

## Available tasks

Use Python as `python` on Windows. Run commands from the repository root.

### Find candidates

- Weekly, strict checklist (normally one pick): `python weekly_stock_picker.py`
- Faster weekly scan (skips fundamental analysis): `python weekly_stock_picker.py --fast`
- Swing candidates: `python swing_breakout_screener.py`
- Faster swing scan (skips fundamental analysis): `python swing_breakout_screener.py --fast`
- Limit the number of swing results if requested: `python swing_breakout_screener.py --top N`

Full scans fetch market data, save picks to the SQLite database, and write a dated CSV. The weekly and swing screeners enforce a market-regime gate; if it blocks, report the reason and stop rather than trying to work around it.

### Review existing picks

- Check open picks without running the learning step: `python backtester.py --check-only`
- Check weekly open picks: `python weekly_stock_picker.py --check-portfolio`
- Check swing open picks: `python swing_breakout_screener.py --check-portfolio`
- Show the performance report: `python backtester.py --report`

Portfolio checks can update pick statuses and store outcomes in `screener.db`. Report the command's actual output, including data errors or missing data; do not fill in missing values.

### Learning and maintenance

- Run the full backtest and learning: `python backtester.py`
- Learn from existing history without checking current prices: `python backtester.py --learn-only`
- Refresh the Nifty 500 symbol cache: `python swing_breakout_screener.py --update-cache`
- Reset learned parameters: `python backtester.py --reset`

These commands change local state. Get explicit approval for each before running; the reset is destructive to learned parameters and must never be inferred from a general request to improve or inspect the algorithm.

## Reporting results

- State which script and mode ran, the run date if shown, whether the market-regime gate passed, and how many candidates were actually returned.
- Summarize only values present in the script output or generated CSV. Preserve ticker symbols, prices, targets, stop levels, and units exactly.
- Clearly distinguish screener output from a recommendation to buy or sell. Include any warnings, skipped analyses (such as `--fast`), errors, and blocked/no-pick results.
- If asked to explain a result, describe the filters or scoring factors used by this project and avoid claiming that a score predicts returns.
