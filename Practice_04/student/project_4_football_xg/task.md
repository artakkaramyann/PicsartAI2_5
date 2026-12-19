# Project 4 · Lucky Strikers: Expected Goals

**Level:** medium   ·   **Time:** 60 min   ·   **Work:** alone or in a group

## Your task

You are a data analyst at a football club. The club wants to buy a striker.

**Message from Aram, sporting director:**

*"Agents send me strikers with many goals. But goals can lie: some players were lucky, some only got easy chances. Please build an expected goals model (xG): the chance that a shot becomes a goal, from where it was taken. Then show me which top strikers scored more than expected and which less. I need it before Friday."*

xG is a real tool: TV and every big club use it. Inside it is a logistic regression. You will build it step by step and find out why accuracy is the wrong number for this job.

## The data

File: `data/shots.csv`. One row = one shot in the season 2017/18: the top leagues of England, Spain, Italy, Germany and France, plus the World Cup 2018 and the Euro 2016.

| Column | Meaning |
|---|---|
| `competition` | the league or the tournament |
| `team`, `player` | who took the shot |
| `minute` | minute of the match |
| `shot_type` | `open play`, `free kick` or `penalty` |
| `body_part` | `left foot`, `right foot` or `head` |
| `x_m` | how far from the goal line the shot was, in metres |
| `y_m` | how far to the side of the middle of the goal, in metres (minus = one side, plus = the other side) |
| `angle_deg` | how wide the goal looks from that point, in degrees: big = close and in front, small = far or from the side |
| `counter_attack` | 1 if the shot came from a fast counter-attack |
| `goal` | 1 = goal, 0 = no goal. **This is the label.** |

Source: Wyscout data, Pappalardo et al. (2019), CC BY 4.0. See `data/SOURCE.md`.

## Setup

1. Create a new notebook `project_4.ipynb` in this folder, next to the `data` folder. Choose the `.venv` kernel.
2. Open the cheat sheet `Practice_04/student/01_linear_models/cheatsheet.pdf` and copy the imports from the part "Start of every notebook". You will also need its parts about logistic regression and the threshold.

In every step, do the points under **Do**, then answer the **Questions** in a Markdown cell, one short sentence each. **Self-check** shows if your code worked.

## Steps

### Step 1 · A quick look (5 min)

**Do:**

- Load the file and call the table `data`. For each `shot_type`, count the shots and compute the share of goals.
- Keep only `open play` shots and call the new table `df`.
- Compute the **baseline**: the accuracy of a model that always says "no goal".
- Draw a shot map of 3 000 random shots: `y_m` on the x axis, `x_m` on the y axis, colour = `goal`.

**Useful:** `data = pd.read_csv("data/shots.csv")`, `data.groupby("shot_type")["goal"].agg(["count", "mean"])`, `df.sample(3000, random_state=42)`

**Questions:**

- How often is a penalty a goal? Why do we keep penalties and free kicks out of our model?
- What does the baseline model always say, and what is its accuracy?

**Self-check:** `df` has 42 978 shots. The baseline accuracy is above 0.85.

### Step 2 · Distance by hand (8 min)

**Do:**

- Add a column `distance_m`: the distance from the shot to the middle of the goal. Use Pythagoras: √(x_m² + y_m²). Compute its median.
- Put the shots into distance groups and compute the share of goals in each group. Draw it as a bar plot.

**Useful:** `np.sqrt(...)`, `pd.cut(df["distance_m"], bins=[0, 5, 10, 15, 20, 25, 30, 40])`, `.groupby(..., observed=True)["goal"].agg(["mean", "count"])`

**Note:** shots from more than 40 metres are not in any group. That is fine: there are very few.

**Questions:**

- How often does a shot from 5 to 10 metres become a goal? From 25 to 30 metres? How many times is the difference?

**Self-check:** the median distance is between 15 and 20 metres.

### Step 3 · Logistic regression on distance (10 min)

**Do:**

- Make `X = df[["distance_m"]]` and `y = df["goal"]`. Split with exactly this code:

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42, stratify=y)
```

- Fit `LogisticRegression()` on train. Save w and b.
- Write a function `sigmoid(z)` and compute the chance of a goal from 6, 11 and 25 metres: σ(w · distance + b). Check one of them with `model.predict_proba`.
- Draw your model as a curve for distances from 0 to 40 metres, with the group shares of Step 2 as points. Put each point in the middle of its group: 2.5, 7.5, 12.5, 17.5, 22.5, 27.5 and 35 metres.

**Useful:** the cheat sheet part "Logistic regression", `pd.DataFrame({"distance_m": [6, 11, 25]})` for `predict_proba`

**Questions:**

- By how many times do the odds of a goal change with every extra metre? (e^w)
- The penalty spot is 11 metres from the goal. What does your model say for 11 metres? In Step 1 penalties were goals 73% of the time. Why is the model so different? (Think about which shots are in `df`.)

**Self-check:** w is negative. Your `sigmoid` and `predict_proba` give the same number.

### Step 4 · The accuracy trap (10 min)

**Do:**

- Compute the accuracy on test and compare it with the baseline.
- Count how many test shots the model calls a goal: `model.predict(X_test).sum()`.
- Make a table of true and guessed classes with the normal threshold 0.5. Then make your own guesses with the threshold 0.2 and make the table again.
- Add up the probabilities of all test shots and compare with the real number of goals in test.

**Useful:** the cheat sheet part "Logistic regression: the threshold", and:

```python
p = model.predict_proba(X_test)[:, 1]
guess = (p >= 0.2).astype(int)
pd.crosstab(y_test, guess, rownames=["true"], colnames=["guess"])
```

**Questions:**

- Why is the accuracy almost exactly the baseline? How many goals does the model guess with threshold 0.5?
- With threshold 0.2, how many real goals does it catch, and how many false alarms does it make?
- The sum of probabilities is very close to the real number of goals. Why is the probability more useful for Aram than the class "goal / no goal"?

**Self-check:** the test set has 10 745 shots and 1 122 goals. With threshold 0.5 the model says "goal" 0 times.

### Step 5 · Angle and headers (10 min)

**Do:**

- Add a column `header`: 1 if `body_part` is `head`, else 0.
- Compare headers (`header` = 1) with shots by foot (`header` = 0): the share of goals and the median distance.
- Fit a new model on three features: `distance_m`, `angle_deg` and `header` (same split code, new `X`). Look at the three weights.
- Compute e^w for `header`.

**Useful:** `df.groupby("header")[["goal", "distance_m"]].agg(["mean", "median"])`, `features = ["distance_m", "angle_deg", "header"]`

**Questions:**

- Your first table shows that headers are goals more often than foot shots. But the weight of `header` is negative. Who is right? Explain with the distances.
- With the same distance and angle, how many times smaller are the odds of a goal for a header?

**Self-check:** the weight of `header` is below −0.5.

### Step 6 · Who was lucky? (12 min)

The xG of one shot is its chance to be a goal. The xG of a player is the sum over all their shots: how many goals an average player would score from the same chances.

**Do:**

- With your model of Step 5, compute the xG of every shot in `df` and add up per player and team:

```python
df["xg"] = model.predict_proba(df[features])[:, 1]
players = df.groupby(["player", "team"]).agg(
    shots=("goal", "size"), goals=("goal", "sum"), xg=("xg", "sum"))
players["goals_minus_xg"] = players["goals"] - players["xg"]
```

- Show the 10 players with the most goals, with their xG: `players.sort_values("goals", ascending=False).head(10)`.
- Draw a scatter plot of the players with at least 50 shots (`players[players["shots"] >= 50]`): `xg` on the x axis, `goals` on the y axis, and the line goals = xG (`plt.plot([0, 30], [0, 30])`).

**Note:** 3 shots have no player name. `groupby` leaves them out, that is fine.

**Questions:**

- Who scored much more than expected? Among the top 10, who has the smallest `goals_minus_xg`?
- Aram wants to pay a lot for the player with the biggest `goals_minus_xg`. What could go wrong next season?

**Self-check:** the top player in your list has more than 25 goals.

### Bonus (only if you finish early)

Choose one:

- **Mkhitaryan.** Find H. Mkhitaryan in `players` with `players.loc["H. Mkhitaryan"]`. He played for two clubs this season: how many shots, goals and xG at each?
- **Counter-attacks.** Add `counter_attack` to the features. Are shots from counter-attacks more dangerous with the same distance and angle?
- **Teams.** Add up goals and xG per team in the 5 leagues. Which team had the most xG? Which team scored much more than its xG?

## Your report to Aram

In the last Markdown cell, write a short message to Aram:

- what the model says in words: what one extra metre and a header do to the chance of a goal;
- one striker you would buy and one you would not, with goals and xG;
- why accuracy is the wrong number for this model.

**AI rule:** you may ask an AI assistant about syntax only ("how do I add up a column for each group?"). You write the code and the answers yourself.
