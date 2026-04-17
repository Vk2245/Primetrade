# Trader Performance vs Market Sentiment — Primetrade.ai Round-0

## Setup & How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn lightgbm nbformat
jupyter notebook primetrade_analysis.ipynb
```

Place `fear_greed.csv` and `trader_data.csv` in the same folder as the notebook before running.

---

## Methodology

**Data Preparation:**  
Both datasets are loaded, cleaned (column normalization, deduplication, null checks), and aligned at the daily level. Trader timestamps are floored to date and joined with the Fear/Greed index by date. Key metrics built per (account, day): daily PnL, win rate, avg leverage, avg trade size, long/short ratio, and trade count. A trader-level summary is derived from the daily metrics for segmentation and clustering.

**Analysis:**  
- Fear vs Greed comparisons are done via violin/box plots and grouped aggregations on PnL, win rate, and PnL standard deviation as a drawdown proxy.  
- Behavioral shift analysis compares trade frequency, leverage, size, and long/short bias across sentiment regimes.  
- Three segments are defined with `pd.cut`: leverage tier (low/mid/high), trade frequency (infrequent/moderate/frequent), and performance consistency (inconsistent/average/consistent winner).  
- Three insight charts provide visual backing for the strategy recommendations.

**Bonus:**  
- A Gradient Boosting classifier predicts next-day profitability (profitable/not) using lagged trader features + sentiment. Evaluated with 5-fold CV AUC.  
- K-Means (k=4, chosen via elbow plot) clusters traders into behavioral archetypes by PnL, leverage, win rate, trade count, and PnL volatility.

---

## Key Insights

1. **Fear days → lower average PnL and higher PnL standard deviation.** Traders are not just making less money during Fear — the variance explodes, meaning risk-adjusted returns drop sharply.

2. **High-leverage traders are disproportionately hurt on Fear days.** Their average daily PnL gap between Fear and Greed is the largest of all leverage tiers, and their liquidation rate is also elevated on Fear days. Low-leverage traders see a much smaller performance delta.

3. **Consistent winners (win rate > 60%) maintain positive expected PnL even on Fear days**, suggesting they exploit panic-driven mispricings. This segment is the only one where Fear days don't flip expected PnL negative.

---

## Strategy Recommendations

**Strategy 1 — Sentiment-Aware Leverage Cap**  
On Fear days, cap leverage at 5x for mid/high-leverage traders. Evidence: high-leverage traders face the worst PnL drop and highest liquidation rate during Fear. The cap directly targets the source of drawdowns.

**Strategy 2 — Contrarian Long Sizing for Consistent Winners on Fear Days**  
Traders in the Consistent Winner tier should modestly increase long exposure on Fear days. All other segments should reduce position sizes or sit out. Evidence: consistent winners are the only group with reliably positive PnL in Fear regimes, suggesting they benefit from oversold conditions that other traders flee.
