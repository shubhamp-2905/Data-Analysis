# IPL 2025 Batters — EDA & Visualizations

This repository contains an exploratory data analysis (EDA) and visualizations for the **IPL 2025 Batters** dataset (156 players).

## Files
- `ipl2025_batters_analysis.ipynb` — Jupyter notebook with Seaborn & Matplotlib visualizations and commentary.
- `34eb2149-6d5d-4a03-88d8-8790fc27791c.csv` — the dataset (CSV).
- `images/` — sample screenshots of plots (generated here using Matplotlib for compatibility).

## Sample Graphs (screenshots)
Top 10 Run Scorers (horizontal bar):
![Top10 Runs](images/top10_runs_bar.png)

Distribution of Runs:
![Runs Distribution](images/runs_distribution_hist.png)

Batting Average by Team (boxplot):
![AVG by Team](images/avg_by_team_boxplot.png)

Runs vs Strike Rate (scatter + regression):
![Runs vs SR](images/runs_vs_sr_scatter.png)

Correlation matrix:
![Correlation](images/corr_heatmap.png)

## How to run
1. Open the notebook `ipl2025_batters_analysis.ipynb` in JupyterLab or Jupyter Notebook.
2. Ensure you have these packages installed: `pandas`, `numpy`, `matplotlib`, `seaborn`.
3. Run the notebook cells sequentially.

## Example insights / observations
- Top scorers: The top 10 list shows the leading run-scorers of the season; use the bar chart to compare absolute runs.
- Runs distribution: Most players have runs clustered in the lower-to-mid range; only a few have very high totals.
- Team averages: Some teams show higher median batting averages and tighter spreads, indicating consistent performers.
- Strike rate vs runs: There may be only a weak positive relationship — players with very high strike rates don't always have the highest runs (depends on matches & role).
- Boundaries & power: Players with high numbers of sixes are often big-hitting finishers; look at 4s vs 6s scatter to identify styles.
