# shots.csv

- **Source:** "Soccer match event dataset" by Wyscout, published by Luca Pappalardo and others
  - Paper: "A public data set of spatio-temporal match events in soccer competitions", Scientific Data 6, 236 (2019), https://doi.org/10.1038/s41597-019-0247-7
  - Files: https://figshare.com/collections/Soccer_match_event_dataset/4415000
- **Original data:** every event (pass, shot, foul and so on) of 1 941 matches: season 2017/18 of the top leagues of England, France, Germany, Italy and Spain, the World Cup 2018 and Euro 2016.
- **License:** CC BY 4.0.
- **Downloaded:** 2026-12-19
- **Size:** 45 753 rows × 11 columns. One row = one shot.

## Changes

- Only shots were kept: shots in open play, free kicks shot at the goal, and penalties.
- Penalty shoot-outs after a draw (World Cup and Euro) were removed: they are not part of the match.
- 116 shots from the team's own half were removed.
- Positions were changed from per cent of the pitch to metres on a pitch of 105 × 68 m.
- The column `angle_deg` was computed from the position.
- Player and team names were added from the other files of the data set.

## Columns

| Column | Meaning |
|---|---|
| `competition` | `England`, `France`, `Germany`, `Italy`, `Spain` (season 2017/18), `World Cup 2018` or `Euro 2016` |
| `team` | Team of the player who shot |
| `player` | Short name of the player (3 missing) |
| `minute` | Minute of the match: the second half starts at 45, extra time at 90 |
| `shot_type` | `open play`, `free kick` or `penalty` |
| `body_part` | `right foot`, `left foot` or `head` |
| `x_m` | Distance in front of the goal line, in metres |
| `y_m` | Distance to the side of the middle of the goal, in metres (minus = one side, plus = the other side) |
| `angle_deg` | How wide the goal looks from that point, in degrees |
| `counter_attack` | 1 if the shot came from a counter-attack, else 0 |
| `goal` | 1 = goal, 0 = no goal |
