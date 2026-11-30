# Funding-Rate Contrarian — a BTC perpetual-futures strategy

> When perpetual-futures funding rates get extreme, the crowd is leaning one way. This strategy bets on the snap-back — and is stress-tested for overfitting, not just curve-fit to look good.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white)
![Backtest](https://img.shields.io/badge/backtest-walk--forward-success)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

On crypto perpetual futures, **funding rates** are what longs pay shorts (or vice-versa) to keep the contract pegged to spot. When funding spikes to an extreme, one side of the trade is crowded and paying dearly to stay in — and crowded positions tend to unwind within hours. This project systematically **fades the crowd**: when the funding z-score blows past a threshold, it takes the opposite side and holds for ~8 hours. It's built end-to-end on real Binance data with a full walk-forward and overfitting audit.

## 📈 Results

**Optimal parameters:** z-threshold 2.5 · 60-day lookback · 8-hour hold (BTC-USDT, 2020–2024)

| Metric | Value |
|---|---|
| Sharpe | 0.771 |
| Calmar | 0.111 |
| Max drawdown | 13.77% |
| Win rate | 54.40% |
| Trades | 125 |

![Equity curves](./data/fig_equity_curves.png)

**Walk-forward out-of-sample (the honest part):**

| Year | Calmar | Trades |
|---|---|---|
| 2021 | −0.587 | 23 |
| 2022 | −0.249 | 25 |
| 2023 | +0.567 | 28 |
| 2024 | +0.634 | 23 |

The strategy *loses* in 2021–22 (low-funding trending markets) and recovers in 2023–24 as funding volatility returns — shown plainly rather than hidden. Overfitting is checked with a Deflated Sharpe Ratio, bootstrap Sharpe distribution, and top-N-trade removal.

<table>
<tr>
<td><img src="./data/fig_walkforward.png" width="100%"/></td>
<td><img src="./data/fig_bootstrap_sharpe.png" width="100%"/></td>
</tr>
<tr>
<td align="center"><em>Walk-forward analysis</em></td>
<td align="center"><em>Bootstrap Sharpe distribution</em></td>
</tr>
</table>

## 🧠 How the signal works

```
z = (funding_rate − rolling_mean(window)) / rolling_std(window)
signal = +1  if z < −threshold   # fade crowded shorts
signal = −1  if z > +threshold   # fade crowded longs
```
Enter at next open, hold `hold_hours`, optional 0.5% stop and open-interest filter, 0.04% taker fee each side, no leverage. The objective is the **Calmar ratio** (return / max drawdown) — chosen over Sharpe because crypto's fat tails inflate Sharpe.

## 🚀 Reproduce

```bash
pip install numpy pandas scipy matplotlib statsmodels jupyter nbformat requests
python data/fetch_data.py --start 2020-01-01 --end 2024-12-31 --symbols BTC ETH  # optional
jupyter notebook strategy_notebook.ipynb
```
Data comes from Binance's public USDT-M futures API (no key needed); the notebook falls back to clearly-flagged synthetic data if the API is unreachable.

## 🗂️ Project structure

```
strategy_notebook.ipynb   # the full analysis, 10 sections
src/signals.py            # signal generation
src/backtest.py           # vectorized backtester + metrics
src/optimization.py       # grid search + simulated annealing
src/overfitting.py        # DSR, bootstrap Sharpe, top-N removal
data/                     # Binance CSVs + generated figures
```

## ⚠️ Disclaimer

Research and education only — **not financial advice**. Past backtested performance does not predict future returns; this strategy has losing regimes by design.

## 📄 License

MIT — see [LICENSE](./LICENSE).

---

*Originally built for UW CFRM 422/522. References in `references.bib` (Bailey & López de Prado 2014; Brunnermeier & Pedersen 2009; Pardo 2008).*
