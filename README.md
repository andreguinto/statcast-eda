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
