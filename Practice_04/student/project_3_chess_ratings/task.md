# Project 3 · Your Chance to Win

**Level:** medium   ·   **Time:** 60 min   ·   **Work:** alone or in a group

## Your task

You are a data analyst at a chess website. Every player has a rating: a number that says how strong they are.

**Message from Lilit, team lead:**

*"Before every game we want to show the player: 'Your chance to win: 64%'. Our ratings follow the Elo idea: a player who is 400 points stronger should win 10 times more often than lose. Can you build the formula from our real games? I also want to know: is the Elo formula honest, is it true that white has an advantage, and up to which rating gap is a game still fair?"*

The answer is a probability, so you will use logistic regression. You will first find the probabilities by hand, then write the sigmoid yourself, and then fit the model with scikit-learn.

## The data

File: `data/chess_games.csv`. One row = one rated game on Lichess, January 2013 (a random sample of 50 000 games).

| Column | Meaning |
|---|---|
| `game_id` | the address of the game: open `lichess.org/` + `game_id` to watch it |
| `date` | the day of the game |
| `time_control` | `Bullet` (very fast), `Blitz` (fast) or `Classical` (slow) |
| `minutes`, `increment_sec` | time for each player at the start, and seconds added after every move |
| `white_rating`, `black_rating` | ratings of the two players before the game |
| `result` | `white` (white won), `black` (black won) or `draw` |
| `termination` | `normal`, or `time`: somebody ran out of time or left the game |
| `moves` | number of moves |
| `eco`, `opening` | code and name of the opening |

Source: Lichess open database, CC0. See `data/SOURCE.md`.

## Setup

1. Create a new notebook `project_3.ipynb` in this folder, next to the `data` folder. Choose the `.venv` kernel.
2. Open the cheat sheet `Practice_04/student/01_linear_models/cheatsheet.pdf` and copy the imports from the part "Start of every notebook". You will also need its parts about logistic regression and the decision boundary.

In every step, do the points under **Do**, then answer the **Questions** in a Markdown cell, one short sentence each. **Self-check** shows if your code worked.

## Steps

### Step 1 · A quick look (5 min)

**Do:**

- Load the file and call the table `data`. Count the results.
- Remove the draws and call the new table `df`. Add the label: `df["white_wins"] = (df["result"] == "white").astype(int)`.
- Compute the **baseline**: the share of the most common label.

**Useful:** `data = pd.read_csv("data/chess_games.csv")`, `data["result"].value_counts()`, `df["white_wins"].value_counts(normalize=True)`

**Questions:**

- How often does white win? What does the baseline model always say?
- We removed the draws. Why is it fine to remove them for this website?

**Self-check:** `df` has 48 377 games.

### Step 2 · Probabilities by hand (8 min)

**Do:**

- Add a column `diff`: white rating − black rating.
- Put the games into groups of 100 points and compute the share of white wins in each group. Use this code: the label of each group is its middle.

```python
df["diff_group"] = pd.cut(df["diff"], bins=range(-600, 601, 100),
                          labels=range(-550, 551, 100))
table = df.groupby("diff_group", observed=True)["white_wins"].agg(["mean", "count"])
table = table.reset_index()
table["diff_group"] = table["diff_group"].astype(int)
```

- Draw the share of white wins in each group as points: `sns.scatterplot(data=table, x="diff_group", y="mean")`.

**Questions:**

- What is the chance that white wins when white is 300 to 400 points stronger (the group 350)? And when white is 300 to 400 points weaker (the group −350)?
- The points make an S shape. Why can it never go below 0 or above 1?

**Self-check:** the shares go from below 0.1 to above 0.9.

### Step 3 · The sigmoid and the Elo formula (8 min)

Logistic regression turns any number z into a probability with the sigmoid: σ(z) = 1 / (1 + e^(−z)).

**Do:**

- Write a function `sigmoid(z)` with `np.exp`. Check `sigmoid(0)`.
- The Elo formula says: P(white wins) = 1 / (1 + 10^(−diff / 400)). Compute it for diff = 400.
- Add the Elo curve to your plot from Step 2: make `d = np.linspace(-600, 600, 200)`, compute the Elo chance `elo` for every `d` and draw it with `plt.plot(d, elo, label="Elo")`.

**Note:** the Elo formula is a sigmoid too: it is the same as `sigmoid(0.00576 * diff)`. So Elo is a logistic regression with weight w = 0.00576 and bias b = 0.

**Questions:**

- Compare the Elo curve with your points at the big gaps (the groups −450 and 450). Is Elo too sure, not sure enough, or right?

**Self-check:** `sigmoid(0)` is 0.5. For diff = 400 the Elo formula gives 0.909: 10 wins for every loss.

### Step 4 · Logistic regression (12 min)

**Do:**

- Make `X = df[["diff"]]` and `y = df["white_wins"]`. Split with exactly this code:

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42, stratify=y)
```

- Fit `LogisticRegression()` on train. Save w (`model.coef_[0][0]`) and b (`model.intercept_[0]`).
- Add your model to the plot: `sigmoid(w * d + b)`. Now the plot has three things: the points, Elo and your model.
- Compute four numbers from w and b, using your `sigmoid` and `np.exp`:
    - the chance that white wins when the ratings are equal: σ(b);
    - how many times the odds of white grow for +100 points: e^(100·w);
    - where the model says 50/50: diff = −b / w;
    - where the stronger white has only a 60% chance: diff = (log(0.6 / 0.4) − b) / w.

**Useful:** the cheat sheet part "Logistic regression", `np.log`

**Questions:**

- Is your w bigger or smaller than Elo's 0.00576? Which curve is steeper?
- Does white really have an advantage? By how many percentage points is σ(b) above 50%?
- For Elo, +100 points multiply the odds by 1.78. What did you get?
- Up to which rating gap is a game "fair" when white is the stronger player (white has 60% or less)? Use the last number you computed.

**Self-check:** w is about 0.005. For diff = 0 your model says a little more than 0.5.

### Step 5 · How good is it? (8 min)

**Do:**

- Compute the accuracy on test and compare it with the baseline.
- Compute the **log loss** on test (the cost from the lecture: small is good) for three ways to guess:
    - your model: `model.predict_proba(X_test)[:, 1]`;
    - the Elo formula for `X_test["diff"]`;
    - always the share of white wins in train: `np.full(len(y_test), y_train.mean())`.

**Useful:** the cheat sheet part "Logistic regression", `log_loss(y_test, p)`

**Questions:**

- Which of the three has the smallest log loss? Why would you expect logistic regression to win? (Think about which cost `fit` makes small.)
- The accuracy is far from 100%. Does this mean the model is bad? What does a chance of 0.7 mean for 100 games like this?

**Self-check:** the test set has 12 095 games. The log loss of "always the same share" is about 0.69.

### Step 6 · Two ratings instead of one difference (14 min)

**Do:**

- Make `X2 = df[["white_rating", "black_rating"]]`. Split it with new names, so that your model of Step 4 stays as it is, and fit a new logistic regression:

```python
X2_train, X2_test, y_train, y_test = train_test_split(
    X2, y, test_size=0.25, random_state=42, stratify=y)
model2 = LogisticRegression().fit(X2_train, y_train)
```

- Look at the two weights: `model2.coef_[0]`.
- Draw 2 000 games of the test set: `white_rating` on the x axis, `black_rating` on the y axis, colour = `white_wins`. Use `sample = df.loc[X2_test.index].sample(2000, random_state=42)`: it has all the columns.
- Draw the decision boundary on top: the line where the model says 50/50. On this line w1·x + w2·y + b = 0, so y = −(w1·x + b) / w2. Also draw the line of equal ratings, y = x.

**Useful:** the cheat sheet part "Logistic regression: the decision boundary", `r = np.linspace(800, 2400, 100)` for the x values of the two lines

**Questions:**

- Compare the two weights. What did the model find out by itself?
- Find the point of the boundary line at `white_rating` = 1500. Is its `black_rating` above or below 1500, and by how much? Explain it with Step 4.

**Self-check:** the two weights have opposite signs and almost the same size.

### Bonus (only if you finish early)

Choose one:

- **Fast or slow.** Fit one model on `diff` for each `time_control`. Compare the three weights w and the three values of σ(b). Are the differences big?
- **Openings.** Among openings (`eco`) with at least 500 games in `df`, which one gives white the highest share of wins? Is it fair to compare without looking at the ratings?
- **Your game.** Put in your own rating and a friend's (or invent two). What chance does each of you have with white? With black?
- **Surprises.** Find the 5 biggest surprises in test: the games where the winner had the smallest chance (code below). Open the first one on lichess.org. How many moves did it last? Is it a real chess surprise?

Code for the surprises:

```python
test = df.loc[X_test.index].copy()
test["p_white"] = model.predict_proba(X_test)[:, 1]
test["p_winner"] = np.where(test["white_wins"] == 1,
                            test["p_white"], 1 - test["p_white"])
test.sort_values("p_winner").head(5)
```

## Your report to Lilit

In the last Markdown cell, write a short message to Lilit:

- the formula: P(white wins) = σ(w · diff + b), with your numbers;
- is the Elo formula honest? Give the chance of a 200-point favourite by Elo and by your model;
- how big is the advantage of white, and up to which rating gap a game is fair.

**AI rule:** you may ask an AI assistant about syntax only ("how do I sort a table by a column?"). You write the code and the answers yourself.
