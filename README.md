# TESLA-Best-Worst-Day-Volume-Morocco-Context
Jupyter notebook analyzing 6 months of TSLA intraday moves (Close - Open) and top volume  days with pandas, yfinance, and Matplotlib, paired with 2026 Morocco rollout notes.
## What It Does- Downloads 6 months of daily (`1d`) `TSLA` prices using `multi_level_index=False` for flat 
columns.- Computes `Daily_Change = Close - Open` and isolates extremes with `idxmax()` and `idxmin()`.- Sorts trading sessions by `Volume` to list the top 5 busiest days.- Exports a 300 DPI side-by-side horizontal bar chart (`tesla_morocco_performance.png`).- Stores a `morocco_tesla` summary `DataFrame` (Feb 6, 2026 AnfaPlace Mall pop-up, Jul 2026 
deliveries, Dec 2026 Casablanca sales/service hub, 24 Supercharger stations, Model 3 from 
389,990 MAD and Model Y from 419,990 MAD before fees; unit sales undisclosed outside AIVAM).
## Setup & Usage
```bash
pip install pandas yfinance matplotlib jupyter
jupyter notebook tesla_performance_morocco.ipynb
