# IPL 2025 Batters — EDA & Visualizations

This repository contains an exploratory data analysis (EDA) and visualizations for the **IPL 2025 Batters** dataset (156 players).

## Files
- `ipl2025_batters_analysis.ipynb` — Jupyter notebook with Seaborn & Matplotlib visualizations and commentary.
- `IPL2025Batters.csv` — the dataset (CSV).

## Sample Graphs (screenshots)
Top 10 Run Scorers (horizontal bar):
<img width="1410" height="814" alt="image" src="https://github.com/user-attachments/assets/4ecfb050-3d79-424e-a3d7-b66508d84312" />


Distribution of Runs:
<img width="1421" height="697" alt="image" src="https://github.com/user-attachments/assets/85896c98-1781-4743-b678-98959bb94347" />


Batting Average by Team (boxplot):
<img width="1401" height="690" alt="image" src="https://github.com/user-attachments/assets/9d97294c-8ffa-4bd4-ab5f-c1376dc5d60e" />


Runs vs Strike Rate (scatter + regression):
<img width="1397" height="693" alt="image" src="https://github.com/user-attachments/assets/8993a51d-5d9e-4083-b6bd-9f79e08723cd" />


Correlation matrix:
<img width="1261" height="811" alt="image" src="https://github.com/user-attachments/assets/cca0d1e3-921f-4316-9caf-b8072cb764f2" />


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
