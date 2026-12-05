# Plotting Cheat Sheet: matplotlib + seaborn

Keep these pages open while you work on the projects. Every example uses the file `data/basketball_players.csv` from this folder (made-up players, one row = one player in one season). Read `data/SOURCE.md` for the meaning of the columns.

**In your project** use your own file and your own column names. The code below shows the patterns; `points`, `position` and the titles are only examples.

## Start of every notebook

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

sns.set_theme(style="whitegrid")
df = pd.read_csv("data/basketball_players.csv")
```

## The recipe: one plot = 3 steps

```python
fig, ax = plt.subplots(figsize=(7, 3))        # 1. an empty plot (width, height)
sns.histplot(data=df, x="points", ax=ax)      # 2. draw: data + column names
ax.set(title="The finding in a few words",     # 3. describe it
       xlabel="name (unit)", ylabel="name (unit)")
```

- `fig` is the whole picture, `ax` is one plot inside it. Write `ax=ax` so seaborn draws on this plot.
- In a notebook the plot appears at the end of the cell. Make **one plot per cell**.
- Write column names in quotes: `x="points"`, not `x=points`.
- Write the title **after** you look at the plot: it should say what you see.

## Which plot for which question?

| Question | Plot | seaborn function |
|---|---|---|
| What values does one number take? | histogram | histplot |
| How many rows in each category? | count plot | countplot |
| Does a number differ between groups? | box plot | boxplot |
| Do two numbers go together? | scatter plot | scatterplot |
| How does something change over time? | line plot | lineplot |
| Who is the best / the biggest? | sorted bar plot | barplot |
| Which number columns move together? | correlation heatmap | heatmap |

## Histogram: one number

```python
fig, ax = plt.subplots(figsize=(7, 3))
sns.histplot(data=df, x="points", binwidth=2, ax=ax)
ax.set(title="Most players score 5-20 points, one scores over 30",
       xlabel="points per game", ylabel="number of rows")
```

![histplot](img/01_histplot.png)

`binwidth=2` sets the width of one bar; `bins=30` sets the number of bars instead. Try a few values: the picture can change.

## Count plot: one category

```python
fig, ax = plt.subplots(figsize=(7, 3))
order = df["position"].value_counts().index
sns.countplot(data=df, x="position", order=order, ax=ax)
ax.set(title="Guard is the most common position",
       xlabel="position", ylabel="number of rows")
```

![countplot](img/02_countplot.png)

`order=` puts the bars in the order you want, here from the biggest to the smallest.

## Box plot: a number by group

```python
fig, ax = plt.subplots(figsize=(7, 3))
sns.boxplot(data=df, x="position", y="height_cm",
            order=["Guard", "Forward", "Center"], ax=ax)
ax.set(title="Centers are the tallest players",
       xlabel="position", ylabel="height (cm)")
```

![boxplot](img/03_boxplot.png)

The line inside the box is the median (the middle value). The box holds the middle half of the rows. The lines above and below the box are the "whiskers"; single points outside them are outliers (unusual values).

## Scatter plot: two numbers

```python
fig, ax = plt.subplots(figsize=(7, 3.5))
sns.scatterplot(data=df, x="height_cm", y="rebounds", hue="position", ax=ax)
ax.set(title="Taller players get more rebounds",
       xlabel="height (cm)", ylabel="rebounds per game")
```

![scatterplot](img/04_scatterplot.png)

`hue="position"` gives each group its own colour and adds a legend. Many points on top of each other? Add `alpha=0.3` to make them see-through.

To get one number for the link: `df["height_cm"].corr(df["rebounds"])`. It is between -1 and 1: near 1 = both go up together, near -1 = one goes up, the other goes down, near 0 = no clear link.

## Line plot: change over time

```python
by_season = df.groupby("season")["three_pa"].mean()
fig, ax = plt.subplots(figsize=(7, 3))
sns.lineplot(x=by_season.index, y=by_season.values, marker="o", ax=ax)
ax.set(title="Players shoot more three-pointers every season",
       xlabel="season", ylabel="3-point attempts per game")
```

![lineplot](img/05_lineplot.png)

First make one number per year with `groupby`, then draw it. If you draw the raw rows instead, you get a messy zigzag.

To draw **how many rows** there are per year, only the first line changes:

```python
per_season = df["season"].value_counts().sort_index()
fig, ax = plt.subplots(figsize=(7, 3))
sns.lineplot(x=per_season.index, y=per_season.values, marker="o", ax=ax)
```

Your data has a date as text? Make a year column first: `df["year"] = pd.to_datetime(df["date"]).dt.year`.

## Bar plot: top 10

```python
top = df.groupby("player")["points"].mean().sort_values(ascending=False).head(10)
fig, ax = plt.subplots(figsize=(7, 3.5))
sns.barplot(x=top.values, y=top.index, ax=ax)
ax.set(title="D. Varga scores about twice as much as anyone else",
       xlabel="average points per game", ylabel="")
```

![barplot top 10](img/06_barplot_top.png)

The first line: for every player take the mean of `points`, sort from big to small, keep the first 10. `top.index` holds the names, `top.values` the numbers. Names on the **y** axis make horizontal bars, so long names stay readable. For "who has the most rows" use `df["player"].value_counts().head(10)` in the first line instead.

## Heatmap: correlations

```python
cols = ["height_cm", "rebounds", "three_pa", "points"]
fig, ax = plt.subplots(figsize=(6, 4))
sns.heatmap(df[cols].corr(), annot=True, fmt=".2f",
            cmap="vlag", vmin=-1, vmax=1, ax=ax)
ax.set(title="Tall players: more rebounds, fewer three-pointers")
ax.tick_params(axis="y", rotation=0)
```

![heatmap](img/07_heatmap.png)

Red = go up together, blue = one goes up, the other goes down, white = no link. Use only number columns in `cols`. The last line keeps the row names horizontal.

## Two plots side by side

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 3))
sns.histplot(data=df, x="height_cm", binwidth=5, ax=axes[0])
axes[0].set(title="Height of players", xlabel="height (cm)")
sns.boxplot(data=df, x="position", y="rebounds",
            order=["Guard", "Forward", "Center"], ax=axes[1])
axes[1].set(title="Centers get the most rebounds", ylabel="rebounds per game")
fig.tight_layout()
```

![two plots](img/08_side_by_side.png)

`plt.subplots(1, 2)` = 1 row, 2 plots. `axes[0]` is the left one, `axes[1]` the right one. `fig.tight_layout()` stops labels from overlapping.

## Useful extras

- `hue="column"`: a colour for each group, also in `histplot`, `countplot` and `boxplot`.
- Plot only some rows: `recent = df[df["season"] >= 2020]`, then use `data=recent`.
- `ax.axvline(20, color="red", linestyle="--")`: a vertical line at x = 20 (`axhline` for a horizontal one).
- `ax.tick_params(axis="x", rotation=45)`: turn long labels on the x axis.
- `pd.crosstab(df["team"], df["position"])`: a table that counts rows for every team and position. Draw it with `sns.heatmap(..., annot=True, fmt="d")`.
- `log_scale=True` in `histplot`: for numbers where a few values are huge (the axis goes 1, 10, 100, ...).

## A good plot

- **One message.** The title says what you see: "Centers are the tallest", not "Boxplot of height".
- **Axis labels with units:** "height (cm)", not `height_cm`.
- **Readable:** no overlapping labels, not more than about 10 categories.

## When something goes wrong

- `KeyError: 'Points'` or `ValueError: Could not interpret value`: the column name is wrong. Check `df.columns`, names are case-sensitive (`points`, not `Points`).
- `NameError: name 'points' is not defined`: you forgot the quotes. Write `x="points"`, not `x=points`.
- Thousands of tiny bars or a messy line: you plotted raw rows. Make a summary first with `groupby` or `value_counts`.
- Two plots drawn on top of each other: start each plot with its own `fig, ax = plt.subplots()`.
- Years look wrong or are sorted strangely: make a year column, `df["year"] = pd.to_datetime(df["date"]).dt.year`.
- `ValueError: could not convert string to float` in `.corr()`: a text column is in your list. Keep only number columns.
