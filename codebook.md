# Project codebook

The three original `E0.csv` files contain one row per English Premier League match. The analysis adds `season` from the filename. The match key is `season`, `Date`, `HomeTeam` and `AwayTeam`. Other source columns remain in the original CSVs.

| Source field | Meaning in this analysis |
| --- | --- |
| `Div` | Provider league code. `E0` identifies the Premier League. |
| `Date` | Match date in day/month/year order. |
| `HomeTeam`, `AwayTeam` | Club listed as home or away for this match. |
| `FTR` | Full-time result. `H` means home win, `D` means draw and `A` means away win. |
| `FTHG`, `FTAG` | Home and away full-time goal counts. |
| `HS`, `AS` | Home and away total shot counts. |
| `HST`, `AST` | Home and away shots on target as counted by the provider. |

Source definitions are available in the [Football-Data.co.uk field notes](https://football-data.co.uk/notes.txt).

## Calculated measures

| Measure | Calculation |
| --- | --- |
| `home_win_pct` | 100 × home wins ÷ all matches in the season. |
| `away_win_pct` | 100 × away wins ÷ all matches in the season. |
| `draw_pct` | 100 × draws ÷ all matches in the season. |
| `gap_pp` | Exact home win rate minus exact away win rate, in percentage points. |
| `home_goals_per_match`, `away_goals_per_match` | Side's total goals ÷ matches in the season. |
| `home_goals_per_100_shots`, `away_goals_per_100_shots` | 100 × side's total goals ÷ side's total shots for the season. |
| `shots_on_target`, `goals` | Two same-side pairs per match, `HST` with `FTHG` and `AST` with `FTAG`. |
| `appearances` | Number of team appearances at an exact shots-on-target and goals pair. |

The two win rates and draw share use the same denominator. The gap uses unrounded rates. The supplementary shot ratio uses season totals and includes the provider's full-time scoring totals.

## Output tables

| File in `results/` | Grain and contents |
| --- | --- |
| `data_audit.csv` | One row per season. It records row counts and data checks. `goals_gt_sot` counts team appearances with goals above recorded shots on target. Those seven entries stay in the analysis. |
| `season_summary.csv` | One row per season. It contains match outcomes, win rates, the percentage-point gap, seasonal totals and the two supporting scoring ratios. |
| `goals_by_shots_on_target.csv` | One row per observed shots-on-target count. It gives the appearance count, mean goals, minimum goals and maximum goals. |
| `shooting_pairs.csv` | One row per exact pair in Figure 2. It gives shots on target, goals and the number of appearances at that pair. |
| `results.json` | The audit, season summaries, combined outcome counts, shooting correlation and five-shot distribution used in the report and slides. |
