# spotify_songs.csv

- **Source:** TidyTuesday, week 2020-01-21 "Song Genres"
  - Page: https://github.com/rfordatascience/tidytuesday/blob/main/data/2020/2020-01-21/readme.md
  - File: https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2020/2020-01-21/spotify_songs.csv
- **Original data:** Spotify Web API, collected with the `spotifyr` R package (Kaylin Pavlik).
- **License:** the TidyTuesday repository is released under CC0 1.0 Universal.
- **Downloaded:** 2026-12-05
- **Changes:** none. The file is exactly as downloaded.
- **Size:** 32 833 rows × 23 columns, 7.6 MB

## Columns

| Column | Meaning |
|---|---|
| `track_id` | Song ID on Spotify |
| `track_name` | Song title |
| `track_artist` | Artist |
| `track_popularity` | Popularity on Spotify, 0–100 (higher = more popular) |
| `track_album_id` | Album ID |
| `track_album_name` | Album title |
| `track_album_release_date` | Album release date |
| `playlist_name` | Name of the playlist the song was taken from |
| `playlist_id` | Playlist ID |
| `playlist_genre` | Playlist genre: edm, latin, pop, r&b, rap, rock |
| `playlist_subgenre` | Playlist subgenre |
| `danceability` | How easy it is to dance to, 0–1 |
| `energy` | How fast, loud and intense it feels, 0–1 |
| `key` | Musical key, 0 = C, 1 = C#, ..., 11 = B |
| `loudness` | Average loudness in decibels (dB), usually between -60 and 0 |
| `mode` | 1 = major, 0 = minor |
| `speechiness` | How much spoken word it has, 0–1 |
| `acousticness` | How acoustic (not electronic) it is, 0–1 |
| `instrumentalness` | How likely it has no vocals, 0–1 |
| `liveness` | How likely it was recorded live, 0–1 |
| `valence` | How happy / positive it sounds, 0–1 |
| `tempo` | Tempo in beats per minute (BPM) |
| `duration_ms` | Length in milliseconds |
