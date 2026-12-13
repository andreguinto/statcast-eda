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

## Coming next

- Home run and exit velocity leaderboards
- Charts, such as an exit velocity histogram and launch angle vs. home runs
