# fifa23_players.csv

- **Source:** FIFA23 dataset on Hugging Face
  - Page: https://huggingface.co/datasets/jsulz/FIFA23
  - File: `male_players (legacy).csv`
- **Original data:** player ratings from the video game FIFA 23 (EA Sports), collected from sofifa.com. The ratings are the game's opinion, not official football statistics.
- **License:** the Hugging Face page says MIT. The ratings themselves come from the game and belong to its publisher. Used here only for teaching.
- **Downloaded:** 2026-12-12
- **Size:** 16 467 rows × 17 columns. One row = one player.

## Changes

- Only FIFA 23 (update of 2022-09-26). The original file has FIFA 15 to FIFA 23.
- Goalkeepers were removed: they have no pace, shooting, passing and so on in this file.
- The column `position` was added. It is made from the **first** position in `all_positions`:
  - `Defender`: CB, LB, RB, LWB, RWB
  - `Midfielder`: CDM, CM, CAM, LM, RM
  - `Forward`: ST, CF, LW, RW
- 17 columns were kept, some were renamed (`physic` is now `physical`).
- Missing values were left as they are.

## Columns

| Column | Meaning |
|---|---|
| `name` | Short name. Not unique: different players can have the same one |
| `nationality` | Country |
| `club` | Club (60 missing values) |
| `all_positions` | All positions the player can play, the main one first |
| `position` | `Defender`, `Midfielder` or `Forward` |
| `overall` | Overall rating, 0-100 |
| `age` | Age in years |
| `height_cm` | Height in centimetres |
| `weight_kg` | Weight in kilograms |
| `value_eur` | Price of the player in euros (71 missing values) |
| `wage_eur` | Wage per week in euros (60 missing values) |
| `pace` | Speed, 0-100 |
| `shooting` | Shooting, 0-100 |
| `passing` | Passing, 0-100 |
| `dribbling` | Dribbling, 0-100 |
| `defending` | Defending, 0-100 |
| `physical` | Strength and stamina, 0-100 |
