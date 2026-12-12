# Project 3 · Defender or Forward? Ask a Tree

**Level:** medium   ·   **Time:** 60 min   ·   **Work:** alone or in a group

## The story

You play a game with a friend. The friend thinks of a football player, and you must guess his position. You may ask only questions like "Is his shooting 50 or less?". Which question is the best one to start with? A decision tree plays exactly this game. First you choose a question yourself, then you let the tree choose, and then you find out why a small tree calls one of the best strikers in the world a "defender".

## The data

File: `data/fifa23_players.csv`, the same players as in Project 2. One row = one player from the video game FIFA 23. There are no goalkeepers.

- **`position`**, our label: `Defender`, `Midfielder` or `Forward`. Wingers (LW, RW) are forwards here, side midfielders (LM, RM) are midfielders.
- **6 features**, the skills from 0 to 100: `pace`, `shooting`, `passing`, `dribbling`, `defending`, `physical`. They have no missing values.
- **Who is it:** `name`, `club`, `overall` (rating, 0-100).

Source: FIFA 23 player ratings (Hugging Face, sofifa.com). The ratings are the opinion of the game. See `data/SOURCE.md`.

## Setup

1. Create a new notebook `project_3.ipynb` in this folder, next to the `data` folder. Choose the `.venv` kernel.
2. Open the cheat sheet `Practice_03/student/01_sklearn_basics/cheatsheet.pdf` and copy the imports from the part "Start of every notebook". Today you need the parts "Decision tree" and "Choose k with cross-validation".
3. Copy the list of features:

```python
features = ["pace", "shooting", "passing", "dribbling", "defending", "physical"]
```

In every step, do the points under **Do**, then answer the **Questions** in a Markdown cell, one or two short sentences each. **Self-check** shows if your code worked.

## Steps

### Step 1 · A quick look (5 min)

We start with an easy game: only defenders and forwards.

**Do:**

- Load the file and call the table `data`. Make a new table `duel` without the midfielders.
- Draw a scatter plot of `duel`: `defending` on the x axis, `shooting` on the y axis, one colour for each position.
- Write a title that says what you see.

**Useful:** `duel = data[data["position"] != "Midfielder"].copy()`, `sns.scatterplot(data=duel, x=..., y=..., hue="position", s=10)`

**Question:** You may draw one straight line on this plot, vertical or horizontal, to separate the two colours. Where do you draw it? Write the skill and the number.

**Self-check:** `duel` has 9 811 players.

### Step 2 · Which question is the best? (13 min)

A good question makes two groups that are almost "clean": one group with only defenders, the other with only forwards. **Gini** measures how mixed a group is:

Gini = 1 - (share of defenders)² - (share of forwards)²

A clean group has Gini 0. A half-and-half group has Gini 0.5, the worst value for two labels.

**First on paper (4 min).** We have 10 players: 5 defenders and 5 forwards. Here are two questions:

| Question | Group "yes" | Group "no" |
|---|---|---|
| A: defending 50 or less? | 4 forwards | 5 defenders, 1 forward |
| B: pace 70 or less? | 3 defenders, 2 forwards | 2 defenders, 3 forwards |

1. Compute the Gini of the two groups of question A. For question B both groups have Gini 0.48.
2. For each question compute the **weighted Gini**: (share of players in "yes") × (Gini of "yes") + (share of players in "no") × (Gini of "no").
3. A smaller weighted Gini is better. Which question wins?

**Now in code. Do:**

- Write a function `gini(labels)`. It takes a column of positions and returns one number. Try it on `duel["position"]`.
- Write a function `question_gini(column, limit)`, for example `question_gini("defending", 50)`. It splits `duel` into two groups, "yes" (50 or less) and "no" (more than 50), and returns the weighted Gini.
- Compute it for three questions: `defending <= 50`, `shooting <= 50`, `pace <= 70`.

**Useful:** `shares = labels.value_counts(normalize=True)`, `(shares ** 2).sum()`, `yes = duel[duel[column] <= limit]`, `gini(yes["position"])`, `len(yes) / len(duel)`

**Questions:**

- Which of the three questions is the best? Which one is almost useless? Compare with the Gini of `duel` before any question.
- Explain with football why the best question works.

**Self-check:** `gini(duel["position"])` is about 0.46. The best weighted Gini is below 0.1.

### Step 3 · Let the tree choose the question (7 min)

**Do:**

- Make `X` (the 6 features) and `y` (the column `position`) from `duel`. Split the data with exactly this code:

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42, stratify=y)
```

- Compute the **baseline**: the accuracy on test if you always say the most common position.
- Create a tree that may ask only **one** question: `tree = DecisionTreeClassifier(max_depth=1, random_state=42)`. Fit it on train, draw it with `plot_tree` and compute its accuracy on test.

**Questions:**

- Which question did the tree choose? Is it the same skill as your best question?
- You tried only 50. The tree tried every possible number. Why did it choose another one?
- How much better than the baseline is this one question?

**Self-check:** the test accuracy is above 95%.

### Step 4 · The midfielders come back (14 min)

Now the real game, with all three positions.

**Do:**

- Make `X` and `y` again, now from the full table `data`. Split them with the same code as in Step 3 (the new `X_train`, `X_test`, `y_train` and `y_test` replace the old ones). Compute the new baseline.
- Fit a new `tree` with `max_depth=3`. Compute its accuracy on test and draw it on a big figure.
- Find `E. Haaland` in `data` and look at his 6 skills. Follow the tree with your finger from the top box to a leaf (a box at the bottom). Write his path in words, for example: "pace 60 is not <= 70.5, so go right, then ...".
- Let the tree guess the positions of five stars (the code is below). Show `name`, `position` and `guess`.

**Useful:**

```python
fig, ax = plt.subplots(figsize=(20, 9))
plot_tree(tree, feature_names=features, class_names=list(tree.classes_),
          filled=True, rounded=True, fontsize=10, ax=ax)
```

```python
names = ["E. Haaland", "L. Messi", "K. Mbappé", "V. van Dijk", "L. Modrić"]
stars = data[data["name"].isin(names)].copy()
stars["guess"] = tree.predict(stars[features])
```

In a box, `value` counts the players in the order of `tree.classes_`: defenders, forwards, midfielders.

**Questions:**

- One question was enough for two positions. Why is the game much harder with midfielders?
- Haaland is one of the best strikers in the world. Which question in his path sent him to the wrong side? How far is his number from the limit?
- Look at `value` in his leaf. Is the tree sure that he is a defender?
- Which other stars are wrong?

**Self-check:** the tree has 8 leaves, and its test accuracy is between 70% and 75%. Some of the stars are guessed wrong: this is not an error in your code.

### Step 5 · How deep should the tree be? (13 min)

Three questions in a row are not enough for Haaland. Should we allow 10, or even 25? Choose `max_depth` with cross-validation on the **train** set. Do not use the test set yet.

**Do:**

- For each depth in `[1, 2, 3, 5, 8, 10, 12, 16, 20, 25]`, compute three numbers: the train accuracy, the mean accuracy of 5-fold cross-validation, and the number of leaves. (25 is almost the same as no limit.)
- Draw one plot: depth on the x axis, accuracy on the y axis, one line for train and one for cross-validation. Write your own title: it must say what **you** found.
- Choose the depth with the best cross-validation accuracy. If several are almost equal (less than 0.01 apart), take the smallest of them. Make a new tree with this depth, call it `model`, fit it on train and check it on test **once**.
- Let `model` guess the five stars from Step 4 again.

**Useful:** the loop from the cheat sheet, part "Choose k with cross-validation". Change the list, the model (no scaler) and the names, and remove the log scale. The number of leaves is `model.get_n_leaves()`, after `fit`.

**Questions:**

- What happens with the two lines when the tree gets deeper? From which depth is the train line clearly higher?
- The deepest tree guesses almost every train player correctly. How many leaves does it have? Why is it still not the best tree for new players?
- Which depth did you choose, and which stars are correct now?

**Self-check:** the test accuracy of your final tree is between 78% and 81%. If not, look at the cross-validation line again.

### Step 6 · Tree against KNN (8 min)

**Do:**

Use the train and test sets with all three positions. Compute the test accuracy of four models and write them in a small table:

- your tree from Step 5;
- the same tree with scaling: put `StandardScaler()` and the tree in a pipeline;
- KNN with k = 15, without scaling;
- KNN with k = 15, with scaling.

**Questions:**

- What does scaling change for the tree? Why? Think about what the tree does with one question.
- In Project 2 scaling helped KNN a lot: from 60% to 81%. And here? Compare the features of the two projects: what is different?
- A coach asks: "Why do you say that this player is a forward?" Which model is easier to explain, a tree with depth 3 or KNN? What would you show?

**Self-check:** all four accuracies are between 78% and 83%.

### Bonus (only if you finish early)

Choose one:

- **You as a player.** Give yourself the 6 skills from 0 to 100 and make a table with one row. What position does the tree with depth 3 give you? Write your path. Which skill must you change, and by how much, to get another position?
- **Another way to stop the tree.** Use `min_samples_leaf` (the smallest number of train players in a leaf) and no `max_depth`. Try 1, 5, 20, 50 and 200 with cross-validation. Is the best tree better than your tree from Step 5?
- **Famous mistakes.** Show the 10 wrongly guessed test players with the highest `overall` (the code is in Project 2, Step 6; write `data` instead of `df`), and `pd.crosstab(y_test, model.predict(X_test))`. Which position is part of almost every mistake?

## What to show at the end

In the last Markdown cell write one sentence for each point:

- the best first question, and why it is the best;
- the depth you chose, with its train and test accuracy;
- which model you would give to a coach, KNN or the tree, and why.

Be ready to show your plot from Step 5 and to tell Haaland's path.

**AI rule:** you may ask an AI assistant about syntax only ("how do I sort a table by a column?"). You write the code and the answers yourself.
