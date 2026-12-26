# statcast-eda
Exploratory analysis of MLB Statcast data using Python
## Notebooks

### Hitter summary (`day1_hitter_summary.ipynb`)

Turns every pitch Shohei Ohtani saw at the plate in the 2026 regular season into six hitting stats.

| PA | HR | Avg EV (mph) | Max EV (mph) | Hard-hit % | K % |
|---|---|---|---|---|---|
| 618 | 30 | 93.3 | 114.6 | 52.1 | 24.6 |

All six match Baseball Savant after two fixes: excluding one truncated plate appearance, and including 4 balls in play with no exit velocity in the hard-hit %.

## Data

MLB Statcast data from [Baseball Savant](https://baseballsavant.mlb.com), downloaded with [pybaseball](https://github.com/jldbc/pybaseball).

## How to run

Open a notebook in Google Colab and choose Runtime, then Run all.

### Leaderboards (`day2_leaderboards.ipynb`)

Loads two Baseball Savant CSV files and uses pandas to sort and filter 2026 hitters.

- **Home runs:** Kyle Schwarber and Pete Crow-Armstrong tied for the lead at 45. Ties at the cutoff are kept, so the list has 11 players.
- **Hardest-hit ball:** Oneil Cruz, 119.0 mph (minimum 50 batted balls).
- **Hard-hit % (300+ PA):** James Wood, 58.9%.
- **Power and contact:** Yordan Alvarez (42 HR, 17.2% K) and Junior Caminero (42 HR, 18.4% K) were among the hitters with 30+ home runs and a K% under 20.

### Charts (`day3_charts.ipynb`)

Draws four charts from 2026 Statcast data with matplotlib.

- **Bar chart:** home run leaders, with ties at the cutoff kept.
![2026 home run leaders](hr_leaders.png)
- **Scatter plot:** strikeout rate vs. walk rate for hitters with 300+ plate appearances.
- **Histogram:** Yordan Alvarez's exit velocities, with a line at the 95 mph hard-hit threshold. About 54% of his batted balls were hit that hard, within 0.2 points of Savant's 53.8%.
- **Scatter plot:** launch angle vs. exit velocity. His home runs cluster between about 20 and 40 degrees at high exit velocities.

### What correlates with home runs? (`day4_what_correlates_with_hrs.ipynb`)

Compares 10 stats for the 267 hitters with 300+ plate appearances in 2026, using correlation and a heatmap.

- **Strongest link:** barrel rate and home runs per 100 PA (r = 0.82), then hard-hit % (0.66), average exit velocity (0.62) and bat speed (0.59).
- **Count vs. rate:** the raw home run count is tied to playing time (r = 0.59 with plate appearances, vs. 0.21 for the rate), so the analysis uses home runs per 100 PA.
- **Caution:** strikeout rate also correlates with home run rate (0.48), and the power stats overlap heavily with each other. These are associations, not causes.
![Heatmap of correlations between 2026 hitting stats](correlation_heatmap.png)
![Home run rate vs. barrel rate for 2026 hitters, with a trend line](barrel_vs_hr_rate.png)

### Data cleaning (`day5_data_cleaning.ipynb`)

Cleans a messy pitch-by-pitch download of Yordan Alvarez's 2026 season and logs every step.

| Step | Rows | Columns | Home runs |
|---|---|---|---|
| Combined two overlapping downloads | 3,335 | 119 | 52 |
| Regular season only | 3,179 | 119 | 51 |
| Removed duplicate pitches | 2,752 | 119 | 42 |
| Dropped empty columns | 2,752 | 111 | 42 |
| Kept needed columns and sorted | 2,752 | 22 | 42 |

The cleaned data matches a fresh single download (2,752 rows) and Alvarez's 42 home runs. Missing exit velocity was flagged, not deleted.

### Merging tables: who got lucky in 2026? (`day6_merging_tables.ipynb`)

Merges 2026 batting stats from the MLB Stats API with Statcast expected stats from Baseball Savant on the shared MLB player ID, then compares actual and expected wOBA for hitters with 400+ plate appearances.

- **Inner vs. left merge:** 662 hitters matched in both tables. The MLB table has 751, and the 89 with no Statcast row all have zero plate appearances.
- **Luckiest:** Nolan Arenado (wOBA .349 vs. xwOBA .300), Ceddanne Rafaela and Javier Sanoja.
- **Unluckiest:** J.T. Realmuto, Bobby Witt Jr. and Salvador Perez.
- **Caution:** Two Rockies are among the 10 luckiest. Expected stats ignore ballparks, so part of a gap can be the park rather than luck.
- The merged table is saved as [hitters_2026_batting_statcast.csv](hitters_2026_batting_statcast.csv).

### Park factors: home vs. away (`day7_park_factors.ipynb`)

Uses `groupby` on all 2,429 completed 2026 games (from the MLB Stats API) to compare each team's total runs per game at home and away. The ratio is a simple park factor.

- **Most hitter-friendly:** Athletics (1.42), then Royals (1.17), Rockies (1.16) and Phillies (1.16).
- **Most pitcher-friendly:** ___
- **Biggest home/away gap in runs scored:** Royals, 3.62 per game away vs. 4.90 at home.
- **Day 6 follow-up:** the Royals' park factor is as high as the Rockies', so park alone doesn't explain why Rockies hitters looked lucky and Royals hitters unlucky.
- **Data quirks:** a rain-suspended game appeared twice (one copy removed), and one rained-out game was never made up.
- ![2026 MLB Park Factors](park_factors.png)

### Exploratory analysis: how consistent are MLB offenses? (`day8_offensive_consistency_eda.ipynb`)

Explores runs scored per game for all 30 teams in 2026 with seaborn: a histogram, boxplots, a team-by-month heatmap and a pairplot.

- **Typical game:** 4.48 runs on average (median 4), with 6.2% of team-games shutouts. The most common scores are 2 and 3 runs.
- **Consistency:** by coefficient of variation, the Rangers, Orioles and Padres were the most consistent offenses, and the Angels, Giants and Mets the least.
- **Pattern:** the five most consistent offenses won about 50% of their games and the five least consistent about 41%, with similar average runs. The least consistent group also allowed about half a run more per game (4.95 vs. 4.49), so pitching likely explains much of the gap. This is a pattern, not proof.
- **Checks:** total wins equal the number of games (2,429), and the Orioles' 79 wins in 161 games match their record.

### Probability and simulation: how much of OBP is luck? (`day9_probability_simulation.ipynb`)

Simulates thousands of seasons for a hitter with a fixed true OBP, compares the results with the binomial and normal distributions, then estimates how much of the spread in real 2026 OBP is luck.

- **Same talent, different seasons:** a true .340 hitter over 600 plate appearances has a standard deviation of .019, so the middle 95% of his seasons runs from .302 to .377.
- **Three ways to one answer:** the chance he finishes below .310 is 5.6% by simulation, 5.5% by the exact binomial and 6.0% by the normal approximation.
- **Real hitters:** among the 137 hitters with 500+ plate appearances in 2026, about 38% of the variance in OBP is luck. The talent standard deviation is about .024, against .019 for luck.
- **Takeaway:** a month of OBP (about 100 plate appearances) has a luck standard deviation of about .047, twice the talent spread, so it says very little about a hitter.
