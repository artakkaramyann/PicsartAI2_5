# Project 3 · 150 Years of International Football

**Level:** medium   ·   **Time:** 60 min   ·   **Work:** alone or in a group

## The story

The 2026 World Cup is over, and you write for a sports website. Your editor wants a big article about the history of national teams. The questions are: "Is football more boring now, with fewer goals?", "Does playing at home really help?", "What was the biggest win ever?", "Which national team is the best of all time?". You have a table of every international match of men's national teams since 1872, about 50 000 rows. The data is **real**. It is clean, but you need to prepare it before you can answer.

## The data

File: `data/results.csv`. One row = one match between two national teams.

| Column | Meaning |
|---|---|
| `date` | Date of the match (text, for example `2026-07-19`) |
| `home_team` | Home team (the team written first) |
| `away_team` | Away team |
| `home_score` | Goals of the home team (penalty shootouts not counted) |
| `away_score` | Goals of the away team |
| `tournament` | Tournament, for example `Friendly` or `FIFA World Cup` |
| `city` | City where the match was played |
| `country` | Country where the match was played |
| `neutral` | `True` if the match was played in a third country (neither team at home) |

The data goes from the first international match in 1872 to **17 November 2026**. Most teams are official national teams, but the table also has some unofficial ones (for example Tibet, Provence, Kurdistan).

Source: "International football results" by Mart Jürisoo, CC0 (public domain). See `data/SOURCE.md`.

## Setup

1. Create a new notebook `project_3.ipynb` in this folder, next to the `data` folder.
2. In the first cell, import `pandas`, `matplotlib.pyplot` and `seaborn`, and load the file with `pd.read_csv("data/results.csv")`. Call the table `df`.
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
- Show the earliest and the latest date in the table.

**Useful:** `df.shape`, `df.head()`, `df.dtypes`, `df.describe()`, `df["date"].min()`, `df["date"].max()`

**Questions:**

- How many matches are there?
- What type does `date` have? (`object` or `str`: both mean text.) Can you get the year out of it easily right now?
- Look at `max` of `home_score` in `describe()`. Is this a normal score for a football match?

**Self-check:** the table has 9 columns, and `neutral` has the type `bool`.

### Step 2 · Check and prepare the data (10 min)

**Do:**

- Count the missing values in every column and the fully duplicated rows.
- Turn the text in `date` into the date type with `pd.to_datetime`. Then add a column `year`.
- Add a column `total_goals`: the goals of both teams together.
- Add a column `result` with three values: `"home win"`, `"draw"` or `"away win"`. Use this code:

```python
df["result"] = "draw"
df.loc[df["home_score"] > df["away_score"], "result"] = "home win"
df.loc[df["home_score"] < df["away_score"], "result"] = "away win"
```

- Count how many different teams there are in the `home_team` column.

**Useful:** `df.isna().sum()`, `df.duplicated().sum()`, `df["date"] = pd.to_datetime(df["date"])`, `df["year"] = df["date"].dt.year`, `df["result"].value_counts()`, `df["home_team"].nunique()`

**Note:** the first line of the `result` code writes `"draw"` in every row. The next two lines change it only in the rows where the condition is `True`.

**Questions:**

- Are there missing values or duplicates? Is the data clean?
- The data ends on 17 November 2026. Is 2026 a full year of data? Why is that important when we count matches per year?
- Some teams in the table do not exist anymore. Show the rows where `home_team` is `"Yugoslavia"`, then the same for `"Czechoslovakia"`. In which years did they play? (Use `.min()` and `.max()` of the `year` column of these rows.) Why are they in the table?

**Self-check:** `df["date"].dtype` is `datetime64`, and the three counts of `df["result"].value_counts()` add up to the number of rows.

### Step 3 · One column at a time (10 min)

**Do:**

- Draw a histogram of `total_goals` with `discrete=True` (one bar for every number of goals).
- Find the outliers of `total_goals` with the **IQR rule** (the same code as in Project 1, Step 6). Count them.
- Show the 5 matches with the most goals (`date`, `home_team`, `away_team`, `home_score`, `away_score`, `tournament`).
- Find the 10 most common tournaments and draw them as a bar plot.

**Useful:** `sns.histplot(data=df, x="total_goals", discrete=True)`, `df.nlargest(5, "total_goals")`, `len(outliers)`

The IQR rule, as in Project 1:

```python
q1 = df["total_goals"].quantile(0.25)
q3 = df["total_goals"].quantile(0.75)
iqr = q3 - q1
high = q3 + 1.5 * iqr
outliers = df[df["total_goals"] > high]
```

(We skip the lower limit here: it is below 0, and a match cannot have fewer than 0 goals.)

**Note:** the bars on the right of the histogram are so small that you cannot see them. To look closer, add `plt.xlim(0, 15)` after the plot.

For the tournaments, first make the top 10, then draw it like in the cheat sheet, "Bar plot: top 10":

```python
top_t = df["tournament"].value_counts().head(10)
sns.barplot(x=top_t.values, y=top_t.index)
```

**Questions:**

- How many goals does a typical match have? Does the histogram look like a symmetric hill, or are most bars on the left with a long thin tail to the right?
- How many matches are outliers by the IQR rule? Are they mistakes in the data, or real matches? Should we delete them?
- Look at the match with the most goals. Who played, when, and what was the score? It is also the biggest win in the table.
- Which tournament has the most matches, by far? What part of all matches is it? (`normalize=True` gives the share instead of the count: try `df["tournament"].value_counts(normalize=True).head(3)`.)

**Self-check:** the biggest match has more than 25 goals. The tournament bar plot has 10 bars, the longest at the top.

### Step 4 · How did football change over time? (10 min)

**Do:**

- Draw a line plot of the **number of matches** per `year`.
- Add a column `decade`: `df["decade"] = df["year"] // 10 * 10` (for example, 1987 becomes 1980).
- Compute the **mean** `total_goals` for every `decade` and draw it as a line plot with `marker="o"`.

**Useful:** see the cheat sheet, "Line plot". First make one number per year, then draw it:

```python
per_year = df["year"].value_counts().sort_index()
sns.lineplot(x=per_year.index, y=per_year.values)
```

For the goals per decade, it is the same idea:

```python
goals = df.groupby("decade")["total_goals"].mean()
sns.lineplot(x=goals.index, y=goals.values, marker="o")
```

To get one value, use `.loc`, for example `goals.loc[1950]` or `per_year.loc[2020]`.

**Questions:**

- Find the two biggest drops in the number of matches. In which years? What happened in the world then? (Use what you know about history. One of them is very recent.)
- Now print `per_year.loc[1910:1920]`. Do you see a drop there too? Why is it hard to see on the plot?
- How many matches were there in 2019, 2020 and 2021? Print them with `.loc`.
- In which decade were the most goals per match? How many goals per match were there then, and how many in the 2020s? From which decade does the line stay almost flat?
- How many matches were played in the decade with the most goals? (Use `df["decade"].value_counts().sort_index()`.) Can we trust this high number as much as the numbers of later decades?
- Is football "more boring" now? What would you write in the article?

**Self-check:** the number-of-matches line is very low on the left and goes up a lot after 1950. The decade line has 16 points.

### Step 5 · Does playing at home help? (10 min)

**Do:**

- Show the share of every `result` for all matches: `df["result"].value_counts(normalize=True)`.
- Make a table with `pd.crosstab` that shows the share of every result, separately for `neutral` = `False` (one team plays at home) and `neutral` = `True` (both teams are away from home). Add `normalize="index"`, so that every row adds up to 1.
- Draw this table as a heatmap with numbers inside.

**Useful:** `table = pd.crosstab(df["neutral"], df["result"], normalize="index")`, `sns.heatmap(table, annot=True, fmt=".2f", cmap="Blues")`. To see one row, use `table.loc[True]` or `table.loc[False]`.

**Questions:**

- When one team plays at home, how often does the home team win? How often does the away team win?
- Now look at the row `neutral = True`. Is the gap between home wins and away wins smaller or bigger? Why does that make sense?
- On neutral ground, does the team in `home_team` still win more often than the team in `away_team`? If yes, write one guess why. (Hint: a team can play in a "neutral" country right next to its own, with many of its fans in the stadium.)

**Self-check:** every row of your crosstab adds up to 1.00.

### Step 6 · The best team of all time (15 min)

Every match has two teams: one in `home_team` and one in `away_team`. To count the matches and wins of a team, we need one table with **one row per team per match**. Use this code: it puts the home teams and the away teams under each other.

```python
home = pd.DataFrame({"team": df["home_team"],
                     "scored": df["home_score"],
                     "conceded": df["away_score"]})
away = pd.DataFrame({"team": df["away_team"],
                     "scored": df["away_score"],
                     "conceded": df["home_score"]})
teams = pd.concat([home, away], ignore_index=True)
teams["win"] = teams["scored"] > teams["conceded"]
```

**Do:**

- Run the code above. Check the size of `teams`.
- For every team, compute the number of matches and the share of wins. `agg` makes two new columns: `matches` (how many rows the team has) and `win_rate` (the mean of `win`):

```python
stats = teams.groupby("team")["win"].agg(matches="count", win_rate="mean")
```

- Show the 10 teams with the most matches.
- Keep only the teams with **at least 300 matches**. Find the 10 teams with the highest `win_rate` among them and draw them as a bar plot.

**Useful:** `stats.nlargest(10, "matches")`, and for the bar plot:

```python
best = stats[stats["matches"] >= 300].nlargest(10, "win_rate")
sns.barplot(x=best["win_rate"], y=best.index)
```

**Note:** `win` is `True` or `False`. The mean of `True`/`False` values is the share of `True`: for example, the mean of `[True, False, True, True]` is 0.75.

**Questions:**

- Which team played the most matches? How many?
- Which team has the highest share of wins? How far ahead of number 2 is it, in percent?
- Why do we keep only teams with at least 300 matches? What could happen without this filter? (Try `stats.nlargest(5, "win_rate")` and look.)

**Self-check:** `teams` has twice as many rows as `df`. All values of `win_rate` are between 0 and 1.

### Bonus · Your own question (only if you finish early)

Ask one question of your own and answer it with one plot. Ideas: How did Armenia do compared with its neighbours? (Use `stats.loc[["Armenia", "Georgia", "Azerbaijan", "Iran", "Turkey"]]` and draw a bar plot of `win_rate`.) Did the number of goals per match at the `FIFA World Cup` change over time? Which country hosted the most matches (`country`)? Are there more goals in friendlies or in World Cup qualification?

## What to show at the end

In the last Markdown cell of your notebook, write your **3 most interesting findings**, one sentence each. For each finding, name the step and the plot (you may improve its title). Also write one thing in the data that surprised you, and one problem you found in the data.

**Plot rules:** one message per plot · the title says what you found ("Centers are the tallest", not "Boxplot of height") · axis labels with units ("goals per match", "number of matches").

**AI rule:** you may ask an AI assistant about syntax only ("how do I sort a table by a column?"). You write the code and the answers yourself.
