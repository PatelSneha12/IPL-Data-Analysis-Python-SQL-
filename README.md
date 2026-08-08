# IPL Data Analysis (Python)

Exploratory data analysis of Indian Premier League (IPL) match data (2008–2017) using Python — examining team performance, toss impact, match results and win patterns.

## Dataset

`ipl data.csv` — ball/match-level IPL data with **756 matches** across **18 columns**, including `season`, `city`, `team1`, `team2`, `toss_winner`, `toss_decision`, `winner`, `win_by_runs`, `win_by_wickets`, `result` and `player_of_match`.

> Note: the dataset file (`ipl data.csv`) is referenced in the notebook but not included in this repo — only `ipl data.xls` and the notebook are. Add the CSV to the repo root (or update the read path) before running.

## Objective

Explore IPL match history to answer questions like:
- Which players win "Player of the Match" most often?
- Which teams appear most and win most, batting first vs. chasing?
- Does winning the toss affect winning the match?
- How are match margins (runs / wickets) distributed?
- Which seasons and cities hosted the most matches?

## Analysis Performed

- Data loading and initial inspection (`.head()`, `.shape`)
- Player of the Match frequency — top performers
- Team appearance frequency (`team1` counts)
- Match result type breakdown (normal / tie / no result)
- Toss winner frequency by team
- **Batting-first wins**: filtered matches decided by `win_by_runs`, distribution histogram, top winning teams (bar chart + pie chart)
- **Chasing wins**: filtered matches decided by `win_by_wickets`, distribution histogram, top winning teams (bar chart + pie chart)
- Matches played per season and per city
- Toss winner vs. match winner — checked how often winning the toss also meant winning the match (393 of 756 matches, ~52%)
- Single-match drill-down by match `id`

## Tech Stack

- **Python**
- **Pandas** — data loading and analysis
- **Matplotlib** — bar charts, histograms, pie charts
- **Seaborn** — imported for statistical visualization
- **NumPy** — toss-vs-win comparison

## Project Structure

```
IPL-Data-Analysis-Python-SQL-/
├── ipl data.ipynb       # main analysis notebook
├── ipl data.xls         # source data (Excel)
└── README.md
```

## How to Run

```bash
git clone https://github.com/PatelSneha12/IPL-Data-Analysis-Python-SQL-.git
cd IPL-Data-Analysis-Python-SQL-
pip install pandas matplotlib seaborn numpy jupyter
jupyter notebook "ipl data.ipynb"
```

## Key Takeaways

- Winning the toss translated to winning the match in roughly half of all games (~52%) — a close to even split, suggesting toss outcome alone isn't a strong predictor of the result.
- A small number of teams and players account for a disproportionate share of wins and "Player of the Match" awards.
- Mumbai, Kolkata and Delhi hosted the highest number of matches in the dataset.

## Author

**Sneha Patel**
Data Analyst | Business Analytics Enthusiast
[LinkedIn](https://www.linkedin.com/in/snehapatel1212) · [GitHub](https://github.com/PatelSneha12)
