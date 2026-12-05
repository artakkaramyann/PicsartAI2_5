# Project 2 · What Does a Hit Song Look Like?

**Level:** medium   ·   **Time:** 60 min   ·   **Work:** alone or in a group

## The story

You work at a small music label. Your producers ask you: "Should our songs be shorter?", "What makes a rap song sound different from an EDM song?", "Who are the biggest artists on Spotify playlists?". You have a table of about 33 000 rows taken from Spotify playlists of six genres (one row = one song in one playlist). Use it to answer the producers. This time the data is **real**, so it is not perfectly clean: you will fix it first.

## The data

File: `data/spotify_songs.csv`. One row = one song **in one playlist**. The same song can be in several playlists, so it can appear in several rows.

| Column | Meaning |
|---|---|
| `track_id` | Song ID on Spotify (the same song always has the same ID) |
| `track_name` | Song title |
| `track_artist` | Artist |
| `track_popularity` | Popularity on Spotify, 0–100 (higher = more popular right now) |
| `track_album_name` | Album title |
| `track_album_release_date` | Album release date (text) |
| `playlist_name` | Name of the playlist the song was taken from |
| `playlist_genre` | Genre of the playlist: `edm`, `latin`, `pop`, `r&b`, `rap`, `rock` |
| `danceability` | How easy it is to dance to, 0–1 |
| `energy` | How fast, loud and intense it feels, 0–1 |
| `loudness` | Average loudness in decibels (dB), from about -60 (quiet) to 0 (loud) |
| `speechiness` | How much spoken word it has, 0–1 (rap lyrics count as speech) |
| `acousticness` | How acoustic (guitar, piano; not electronic) it is, 0–1 |
| `valence` | How happy / positive it sounds, 0–1 |
| `tempo` | Speed in beats per minute (BPM) |
| `duration_ms` | Length in milliseconds (1 minute = 60 000 ms) |

The file has a few more columns (`track_album_id`, `playlist_id`, `playlist_subgenre`, `key`, `mode`, `instrumentalness`, `liveness`). You do not need them, but you may use them in the bonus. The full list is in `data/SOURCE.md`.

The data was collected from Spotify in **January 2020**.

Source: TidyTuesday 2020-01-21, Spotify Web API. See `data/SOURCE.md`.

## Setup

1. Create a new notebook `project_2.ipynb` in this folder, next to the `data` folder.
2. In the first cell, import `pandas`, `matplotlib.pyplot` and `seaborn`, and load the file with `pd.read_csv("data/spotify_songs.csv")`. Call the table `df`.
3. Keep the plotting cheat sheet open: `01_viz_basics/cheatsheet.pdf` in the `student` folder.

## How to work

Every step has three parts:

- **Do:** what to compute or plot. You write the code yourself.
- **Questions:** after the step, add a **Markdown cell** and answer them in 1–2 sentences each, in your own words. Use numbers from your output. Example from other data: "Centers are the tallest: median 208 cm, guards only 190 cm."
- **Self-check:** a quick way to see that your code worked. It does not give the answer.

The steps take about 60 minutes in total, together with your answers. Do the bonus only if you finish early.

## Steps

### Step 1 · Open the data (5 min)

**Do:**

- Show the number of rows and columns, the first 5 rows, and the type of every column.
- Get a summary of the numeric columns.
- Count how many rows each `playlist_genre` has.

**Useful:** `df.shape`, `df.head()`, `df.dtypes`, `df.describe()`, `df["playlist_genre"].value_counts()`

**Questions:**

- How many rows are there? How many genres?
- What type does `track_album_release_date` have? Is it a number or text?
- Look at `min` and `max` in `describe()`. Does any value look strange to you?

**Self-check:** `value_counts()` shows 6 genres, and they are not very different in size.

### Step 2 · Check and clean the data (12 min)

**Do:**

- Count the missing values in every column. Show the rows where `track_name` is missing.
- Count the fully duplicated rows. Then count the extra copies of the same `track_id`.
- Show all rows of one song that appears many times: `df[df["track_name"] == "Closer (feat. Halsey)"]`. Which columns are different between these rows?
- Make a clean table `songs` with **one row per song**: drop the rows without a `track_name`, then drop the extra copies of `track_id`. Add `.copy()` at the end.
- Look at 10 values of the release date: `songs["track_album_release_date"].sample(10, random_state=1)`.
- Add two new columns to `songs`: `year` (the release year as a number) and `duration_min` (the length in minutes, 1 min = 60 000 ms).

**Useful:** `df.isna().sum()`, `df.duplicated().sum()`, `df.duplicated("track_id").sum()`, `df.dropna(subset=["track_name"])`, `df.drop_duplicates("track_id")`

The release date is text in three formats: `2019-07-08`, `2012-01` or just `2012`. The first 4 characters are always the year. `.str[:4]` takes the first 4 characters of every value, and `.astype(int)` turns the text into a number:

```python
songs["year"] = songs["track_album_release_date"].str[:4].astype(int)
```

**Note:** from now on, use `songs` for everything, not `df`. `.copy()` makes `songs` a separate table. Without it, pandas may print a warning when you add new columns.

**Questions:**

- Which rows have missing values? Is it a problem to drop them? Why?
- There are no fully duplicated rows, but many duplicated `track_id`s. How is that possible? Which columns are different in the rows of "Closer"?
- How many songs are left in `songs`?

**Self-check:** `songs["track_id"].duplicated().sum()` is 0, and `songs["year"].dtype` is `int64`.

### Step 3 · One column at a time (7 min)

**Do:**

- Draw a histogram of `duration_min` with `binwidth=0.25`.
- Show the 5 shortest songs (`track_name`, `track_artist`, `duration_min`).
- Draw a histogram of `track_popularity` with `binwidth=2`.
- Count the songs with `track_popularity` equal to 0.

**Useful:** `sns.histplot(...)`, `songs.nsmallest(5, "duration_min")`, `(songs["track_popularity"] == 0).sum()`

**Questions:**

- How long is a typical song, in minutes?
- What is the shortest song? Is it a real song or something else?
- The popularity histogram has one bar that is very different from its neighbours. Where is it? How many songs have popularity exactly 0?
- Popularity is a score from 0 to 100, not the number of plays. Do you think these songs are really never played, or is popularity 0 a sign of missing data? We keep them, but write one reason for each side.

**Self-check:** the duration histogram has one big hill. Its right end is close to `max` of `duration_min` in `describe()`.

### Step 4 · Are songs getting shorter? (10 min)

**Do:**

- Draw a line plot of the **number of songs** per `year`.
- Compute the **mean** `duration_min` for every `year` and draw it as a line plot.
- Draw the same mean duration again, but only for songs from 1980 and later: `songs[songs["year"] >= 1980]`.

**Useful:** see the cheat sheet, "Line plot". First make one number per year, then draw it:

```python
per_year = songs["year"].value_counts().sort_index()
sns.lineplot(x=per_year.index, y=per_year.values, marker="o")
```

For the mean duration, only the first line changes: `songs.groupby("year")["duration_min"].mean()`. To get one value, use `.loc`, for example `mean_dur.loc[1990]`.

**Questions:**

- Which year has the most songs, by far? Why could this be? (Remember when the data was collected.) Why is 2020 so small?
- Why does the mean duration line jump up and down so much on the left side, before 1980?
- What was the mean length in 1990 and in 2020? Print the two numbers with `.loc`. From which year does the line go down steeply?
- What would you tell the producers?

**Self-check:** the number-of-songs line is low and almost flat on the left and goes up very fast on the right.

### Step 5 · What makes each genre sound different? (10 min)

**Do:**

- Draw three box plots by `playlist_genre`, one per cell: of `speechiness`, of `tempo` and of `danceability`.
- Compute the **median** of these three columns for every genre in one table.

**Useful:** `sns.boxplot(data=songs, x="playlist_genre", y="speechiness")`, `songs.groupby("playlist_genre")[["speechiness", "tempo", "danceability"]].median()`

**Note:** a song can be in playlists of different genres (remember "Closer"). `drop_duplicates` keeps the first row of every song, so in `songs` each song has the genre of that first row. This is good enough to see big differences.

**Questions:**

- Which genre is very different from all others in `speechiness`? Why does that make sense?
- Look at the box of `tempo` for `edm`. Is it narrow or wide, compared with the other genres? (A very narrow box can look almost like a line: that is not a bug.) Around which BPM are most EDM songs?
- Which genre is the least danceable? Does that surprise you?

**Self-check:** every box plot has 6 boxes, one for each genre.

### Step 6 · Which features go together? (8 min)

**Do:**

- Draw a correlation heatmap of these columns: `danceability`, `energy`, `loudness`, `speechiness`, `acousticness`, `valence`, `tempo`, `duration_min`, `track_popularity`.
- Read the heatmap: find the two columns with the strongest positive correlation (the darkest red, not the 1.00 diagonal) and the two with the strongest negative one (the darkest blue). Draw a scatter plot for the strongest positive pair.

**Useful:** `sns.heatmap(songs[cols].corr(), annot=True, fmt=".2f", cmap="vlag", vmin=-1, vmax=1)` (see the cheat sheet), `sns.scatterplot(data=songs, x="...", y="...", alpha=0.1, s=5)` (put your two column names)

`songs` has about 28 000 rows, so the points cover each other and you see one dark area. `alpha=0.1` makes the points see-through and `s=5` makes them small, so you see where most points are.

**Questions:**

- Which two columns have the strongest positive correlation? Explain in simple words why they go together.
- Which two columns have the strongest negative correlation? Why could that be?
- Look at the row of `track_popularity`. Can any sound feature tell you if a song will be popular?

**Self-check:** the diagonal of the heatmap is all 1.00 (every column with itself).

### Step 7 · The stars (8 min)

**Do:**

- Find the 10 artists with the most songs in `songs` and draw them as a bar plot.
- Show the 10 most popular songs: `track_name`, `track_artist`, `year`, `track_popularity`.

**Useful:** see the cheat sheet, "Bar plot: top 10", and `songs.nlargest(10, "track_popularity")`.

```python
top = songs["track_artist"].value_counts().head(10)
sns.barplot(x=top.values, y=top.index)
```

**Questions:**

- Which artist has the most songs? How far ahead of number 2 are they?
- What year are almost all of the 10 most popular songs from? Why? (Read again what `track_popularity` means.)
- Count the songs of the top artist in `df` too. Why is the number different? Which one is right? (Hint: Step 2.)

**Self-check:** the bars are sorted, the longest bar is at the top.

### Bonus · Your own question (only if you finish early)

Ask one question of your own and answer it with one plot. Ideas: Did rock songs also get shorter, or only pop? Which genre is the happiest (`valence`)? Are songs in a major key (`mode` = 1) happier than songs in minor (`mode` = 0)? Which genre has the highest mean `track_popularity`?

## What to show at the end

In the last Markdown cell of your notebook, write your **3 most interesting findings**, one sentence each. For each finding, name the step and the plot (you may improve its title). Also write one thing in the data that surprised you, and one problem you found in the data.

**Plot rules:** one message per plot · the title says what you found ("Centers are the tallest", not "Boxplot of height") · axis labels with units ("duration (min)", "tempo (BPM)").

**AI rule:** you may ask an AI assistant about syntax only ("how do I sort a table by a column?"). You write the code and the answers yourself.
