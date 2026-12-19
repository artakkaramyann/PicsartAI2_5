# chess_games.csv

- **Source:** Lichess open database
  - Page: https://database.lichess.org/
  - File: `lichess_db_standard_rated_2013-01.pgn.zst`: all rated games played on lichess.org in January 2013, 121 332 games
- **License:** Creative Commons CC0 (public domain).
- **Downloaded:** 2026-12-19
- **Size:** 50 000 rows × 12 columns. One row = one game.

## Changes

- Only the information about each game was kept, not the moves themselves. No player names.
- Removed: correspondence games (several days per move) and games where a player did not have a stable rating yet (Lichess shows it as `1500?`).
- A random sample of 50 000 games (seed 42), sorted by date.
- `time_control`, `minutes` and `increment_sec` were taken from the game header. `moves` was counted from the moves of the game.

## Columns

| Column | Meaning |
|---|---|
| `game_id` | Address of the game: open `https://lichess.org/` + `game_id` to watch it |
| `date` | Date of the game (UTC) |
| `time_control` | `Bullet` (very fast), `Blitz` (fast) or `Classical` (slow) |
| `minutes` | Time on the clock of each player at the start, in minutes |
| `increment_sec` | Seconds added to the clock after each move |
| `white_rating` | Rating of the White player before the game |
| `black_rating` | Rating of the Black player before the game |
| `result` | Who won: `white`, `black` or `draw` |
| `termination` | `normal` (checkmate, a player gave up, or a draw) or `time` (the clock of a player ran out) |
| `moves` | Number of moves. A move of White and the answer of Black count as one move |
| `eco` | Code of the opening, `A00` to `E99` |
| `opening` | Name of the opening |
