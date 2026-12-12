# olympic_athletes.csv

- **Source:** TidyTuesday, week 2021-07-27 "Olympic Medals"
  - Page: https://github.com/rfordatascience/tidytuesday/blob/main/data/2021/2021-07-27/readme.md
  - File: https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2021/2021-07-27/olympics.csv
- **Original data:** "120 years of Olympic history" on Kaggle (user heesoo37), collected from sports-reference.com in 2018.
- **License:** CC0 1.0 (public domain), as stated on the Kaggle page.
- **Downloaded:** 2026-12-12
- **Size:** 3 499 rows × 8 columns. One row = one athlete.

## Changes

- Only Summer Games from 2000 to 2016, only athletes with a known height and weight.
- Only four sports: Basketball, Gymnastics, Marathon, Weightlifting. Marathon is an event of Athletics in the original file; here it is its own sport.
- One row per athlete (their latest Games).
- `height` and `weight` were renamed to `height_cm` and `weight_kg`. Other columns were removed.

Some letters with accents are missing in the names. They are already missing in the original file.

## Columns

| Column | Meaning |
|---|---|
| `name` | Athlete's name |
| `sex` | `M` or `F` |
| `age` | Age in years (1 missing value) |
| `height_cm` | Height in centimetres |
| `weight_kg` | Weight in kilograms |
| `team` | Country or team |
| `year` | Year of the Games |
| `sport` | `Basketball`, `Gymnastics`, `Marathon` or `Weightlifting` |
