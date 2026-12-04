# Shot Efficiency and Home Advantage in the English Premier League

## Research Questions

This project analyzes 1,140 English Premier League matches across the 2023–24, 2024–25, and 2025–26 seasons to answer two questions:

1. In each season, how far apart were home and away win percentages (with draws included in the 380-match denominator)?
2. Across the three seasons, how did a team's full-time goal count vary with its shots on target in the same match?

## Dataset Source and Usage Permissions

Match statistics come from [Football-Data.co.uk](https://www.football-data.co.uk/englandm.php) (380 completed Premier League fixtures per season). Football-Data.co.uk provides these files for personal and academic research use under its [fair data usage policy](https://www.football-data.co.uk/contact.php). To respect redistribution guidelines, the raw CSV files are not stored in this public repository; download them directly from the links below and place them in a local `data/` folder:

- [2023–24 Premier League CSV](https://www.football-data.co.uk/mmz4281/2324/E0.csv) -> `data/Premier-League-2023-24.csv`
- [2024–25 Premier League CSV](https://www.football-data.co.uk/mmz4281/2425/E0.csv) -> `data/Premier-League-2024-25.csv`
- [2025–26 Premier League CSV](https://www.football-data.co.uk/mmz4281/2526/E0.csv) -> `data/Premier-League-2025-26.csv`

Field descriptions are available in [codebook.md](codebook.md) and the [Football-Data.co.uk notes](https://www.football-data.co.uk/notes.txt).

## Methods and Tools

- **Tools**: Python 3, Pandas, Matplotlib, and Jupyter Notebook.
- **Data checks**: Verified 380 Premier League (`E0`) rows per season with zero missing values, duplicate match keys, invalid dates, or score/result mismatches.
- **Home vs. away win rates**: Counted `FTR` outcomes (`H`, `D`, `A`) per season, divided by all 380 matches, and computed the percentage-point gap from unrounded rates.
- **Shots on target vs. goals**: Reshaped each match into two side-level records (`HST` with `FTHG` and `AST` with `FTAG`; 2,280 total appearances), calculated Pearson correlation, and encoded exact-pair overlap by circle area.
- **Supplementary efficiency**: Calculated seasonal goals per match and goals per 100 total shots (`HS`, `AS`).

## Key Findings

- **Home advantage persisted in all three seasons**, with home win rates exceeding away win rates by **13.7 percentage points** in 2023–24 (46.1% vs. 32.4%), **6.1 percentage points** in 2024–25 (40.8% vs. 34.7%), and **12.6 percentage points** in 2025–26 (42.6% vs. 30.0%).

![Home and away win rates](figures/01_home_away_win_rates.png)

- **Goals rose moderately with shots on target** across 2,280 team appearances (Pearson *r* = 0.593), while individual match outcomes varied widely at the same shot count. At five shots on target, 323 team appearances produced between 0 and 5 goals (47 ended with 0 goals, 108 with 1 goal, and 101 with 2 goals).

![Shots on target and full-time goals](figures/02_shots_on_target_and_goals.png)

- **Volume vs. conversion**: Home teams averaged more goals per match and took more total shots each season, while away teams recorded slightly higher goals per 100 total shots in 2023–24 (12.14 vs. 11.69) and 2024–25 (11.68 vs. 11.00).

## Limitation

The source datasets report full-time match totals rather than event-level shot records, so shot location, chance quality (expected goals / xG), and individual shot outcomes are not captured.

## Running the Analysis

1. Download the three CSV files listed above into a `data/` directory inside this repository.
2. Install dependencies and launch Jupyter Notebook:

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook Premier_League_Analysis.ipynb

# macOS / Linux:
# .venv/bin/python -m pip install -r requirements.txt
# .venv/bin/python -m notebook Premier_League_Analysis.ipynb
```

3. Choose **Kernel -> Restart Kernel and Run All Cells** to regenerate the figures in `figures/` and summary tables in `results/`. Saved outputs are also visible directly inside `Premier_League_Analysis.ipynb`.
