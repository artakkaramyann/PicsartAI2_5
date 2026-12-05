# marathon_results.csv

**Synthetic data.** The runners and their results are made up for this practice session. They are not real people or a real race.

- Created: 2026-12-05, for Picsart Academy, AI course, Practice 02
- Rows: 800 (one row = one runner who finished the race)
- Missing values: none

## Columns

| Column | Meaning |
|---|---|
| `runner_id` | Runner number, `R0001` ... `R0800` |
| `sex` | `M` or `F` |
| `age` | Age in years on race day |
| `age_group` | Age group: `18-29`, `30-39`, `40-49`, `50-59`, `60+` |
| `weekly_km` | Average training distance per week before the race, in km |
| `first_marathon` | `True` if this is the runner's first marathon |
| `finish_time_min` | Finish time in minutes (for example, 240.0 = 4 hours) |

The course closes after 6 hours (360 minutes), so slower runners are not in the results.
