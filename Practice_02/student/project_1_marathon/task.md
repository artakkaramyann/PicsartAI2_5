# Project 1 · What Makes a Fast Marathon Runner?

**Level:** easy   ·   **Time:** 30 min   ·   **Work:** alone or in a group

## The story

You are the coach of a running club. The city marathon has published the results of everyone who finished: 800 runners. Your club members keep asking you: "Does training more really help?", "Am I too old to run fast?", "How long will my first marathon take?". Use the data to answer them, and find the stars of the race.

## The data

File: `data/marathon_results.csv`. One row = one runner who finished the race.

| Column | Meaning |
|---|---|
| `runner_id` | Runner number, `R0001` ... `R0800` |
| `sex` | `M` or `F` |
| `age` | Age on race day (years) |
| `age_group` | `18-29`, `30-39`, `40-49`, `50-59`, `60+` |
| `weekly_km` | Average training distance per week before the race (km) |
| `first_marathon` | `True` if this is the runner's first marathon, else `False` |
| `finish_time_min` | Finish time (minutes) |

Times are in **minutes**. To read them as hours:

| Minutes | 150 | 180 | 210 | 240 | 270 | 300 | 360 |
|---|---|---|---|---|---|---|---|
| Hours | 2:30 | 3:00 | 3:30 | 4:00 | 4:30 | 5:00 | 6:00 |

The course closes after **6 hours** (360 min).

Source: synthetic data made for this course (not real people). See `data/SOURCE.md`.

## Setup

1. Create a new notebook `project_1.ipynb` in this folder, next to the `data` folder.
2. In the first cell, import `pandas`, `matplotlib.pyplot` and `seaborn`, and load the file with `pd.read_csv("data/marathon_results.csv")`.
3. Keep the plotting cheat sheet open: `01_viz_basics/cheatsheet.pdf` in the `student` folder.

## How to work

Every step has three parts:

- **Do:** what to compute or plot. You write the code yourself.
- **Questions:** after the step, add a **Markdown cell** and answer them in 1–2 sentences each, in your own words. Use numbers from your output. Example from other data: "Centers are the tallest: median 208 cm, guards only 190 cm."
- **Self-check:** a quick way to see that your code worked. It does not give the answer.

The steps take about 30 minutes in total. Do the bonus only if you finish early.

## Steps

### Step 1 · Open the data (4 min)

**Do:**

- Show the number of rows and columns, the first 5 rows, and the type of every column.
- Get a summary of the numeric columns (count, mean, min, max, ...).

**Useful:** `df.shape`, `df.head()`, `df.dtypes`, `df.describe()`

**Note:** `first_marathon` has the type `bool`: it holds only `True` or `False`. `describe()` does not show it.

**Questions:**

- How many runners are there?
- Which columns are numbers and which are groups (categories)?
- What are the fastest and the slowest finish times? Write them in hours too (use the table above).

**Self-check:** in `describe()`, the `count` row is the same for every column.

### Step 2 · Check the data quality (2 min)

**Do:**

- Count the missing values in every column.
- Count the duplicated rows.

**Useful:** `df.isna().sum()`, `df.duplicated().sum()`

**Questions:**

- Do you need to clean anything before you go on? Why?

**Self-check:** `df.isna().sum()` prints one number for each of the 7 columns.

### Step 3 · Finish times and age groups (7 min)

**Do:**

- Draw a histogram of `finish_time_min` with `binwidth=10, binrange=(120, 360)`.
- Draw the same histogram again with `binwidth=3, binrange=(120, 360)`.
- Draw a count plot of `age_group`, with the groups in age order.

**Useful:** `sns.histplot(...)`, `sns.countplot(...)`, `order=["18-29", "30-39", "40-49", "50-59", "60+"]`

`binrange=(120, 360)` makes the bars start at 120 min, so their edges fall on round numbers (120, 123, 126, ...).

**Questions:**

- What is a typical finish time, in hours?
- What happens at the right end of the histogram? Why?
- With `binwidth=3`, a few bars are much taller than the bars next to them. At which times are they? Are they just before or just after a round time from the table above? Why could many runners finish exactly there?
- Which age group has the most runners? How many runners are 60+?

**Self-check:** the two histograms have the same overall shape, but the `binwidth=3` one has many more bars.

To check an exact place on the x axis, draw a vertical line: `ax.axvline(200, color="red", linestyle="--")` (put your own number instead of 200).

### Step 4 · Who is faster? (7 min)

**Do:**

- Draw three box plots of `finish_time_min`: by `sex`, by `age_group` (in age order), and by `first_marathon`.
- For each of the three, compute the **median** finish time of every group.

**Useful:** `sns.boxplot(data=df, x="sex", y="finish_time_min")`, `df.groupby("sex")["finish_time_min"].median()`

**Note:** a **lower** time means a **faster** runner.

**Questions:**

- Who is faster, men or women? How many minutes is the difference between the two medians?
- How does the time change with age? Between which two neighbouring age groups is the biggest jump?
- How much slower are first-time runners? What would you tell a club member before their first marathon?

**Self-check:** the medians give 2 numbers for `sex`, 5 for `age_group` and 2 for `first_marathon`.

### Step 5 · Does training help? (4 min)

**Do:**

- Draw a scatter plot: `weekly_km` on the x axis, `finish_time_min` on the y axis.
- Compute the correlation between the two columns.

**Useful:** `sns.scatterplot(...)`, `df["weekly_km"].corr(df["finish_time_min"])`

The correlation is a number from -1 to 1. Minus: when one goes up, the other goes down. Strong: further than 0.5 from zero. Weak: closer than 0.3 to zero.

**Questions:**

- When the training km go up, what happens to the finish time? Is the link strong or weak?
- Does the sign of the correlation (+ or -) match the direction of the cloud of points?
- Which points look very different from all the others?

**Self-check:** the x axis ends near the `max` of `weekly_km` from `describe()`.

### Step 6 · The stars of the race (6 min)

**Do:**

- Show the 5 fastest runners with all their columns.
- Find the outliers of `finish_time_min` with the IQR rule (from the lecture).

**Useful:** `df.sort_values("finish_time_min").head(5)` or `df.nsmallest(5, "finish_time_min")`

The IQR rule: Q1 is the value with 25% of the runners below it, Q3 the value with 75% below it, and IQR = Q3 - Q1. A value is an **outlier** if it is below Q1 - 1.5 · IQR or above Q3 + 1.5 · IQR. In code:

```python
q1 = df["finish_time_min"].quantile(0.25)
q3 = df["finish_time_min"].quantile(0.75)
iqr = q3 - q1
low = q1 - 1.5 * iqr
high = q3 + 1.5 * iqr
outliers = df[(df["finish_time_min"] < low) | (df["finish_time_min"] > high)]
```

**Questions:**

- What are the times of the top 3? How much faster is the winner than number 4?
- Look at the other columns of the top runners. What is special about them?
- How many outliers did you find? Are they too fast or too slow? Are they mistakes, or real runners we should keep?

**Self-check:** the first row of your top 5 has the same time as `min` in `describe()`.

### Bonus · Your own question (only if you finish early)

Ask one question of your own and answer it with one plot. Ideas: Do first-time runners also train less? Are women in the 60+ group slower than men? Do older runners train more or less?

## What to show at the end

In the last Markdown cell of your notebook, write your **3 most interesting findings**, one sentence each. For each finding, point to one plot from your steps (you may improve its title). Also write one thing in the data that surprised you.

**Plot rules:** one message per plot · the title says what you found ("Centers are the tallest", not "Boxplot of height") · axis labels with units ("finish time (min)").

**AI rule:** you may ask an AI assistant about syntax only ("how do I sort a table by a column?"). You write the code and the answers yourself.
