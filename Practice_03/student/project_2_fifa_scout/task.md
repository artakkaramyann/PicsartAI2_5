# Project 2 · The Scout: Find the Next Messi

**Level:** medium   ·   **Time:** 60 min   ·   **Work:** alone or in a group

## The story

You are a scout in a football club. Your star player is leaving, and the boss asks: "Find me somebody like him!" You have a table with more than 16 000 players, so you let KNN look for the most similar ones. The first answer will be very strange. You will find out why, fix it, and then use the same model to guess the position of a player from his numbers.

## The data

File: `data/fifa23_players.csv`. One row = one player from the video game FIFA 23. There are no goalkeepers.

- **Who is it:** `name`, `club`, `nationality`, `overall` (rating, 0-100).
- **`position`**, our label: `Defender`, `Midfielder` or `Forward`. Wingers (LW, RW) are forwards here, side midfielders (LM, RM) are midfielders.

The model gets **11 features**:

- **Body:** `age`, `height_cm`, `weight_kg`.
- **Money:** `value_eur` (price of the player in euros), `wage_eur` (pay per week in euros).
- **Skills**, from 0 to 100: `pace`, `shooting`, `passing`, `dribbling`, `defending`, `physical`.

Source: FIFA 23 player ratings (Hugging Face, sofifa.com). The ratings are the opinion of the game. See `data/SOURCE.md`.

## Setup

1. Create a new notebook `project_2.ipynb` in this folder, next to the `data` folder. Choose the `.venv` kernel.
2. Open the cheat sheet `Practice_03/student/01_sklearn_basics/cheatsheet.pdf` and copy the imports from the part "Start of every notebook". The words (baseline, scaling and others) are explained there too.
3. Copy the list of features:

```python
features = ["age", "height_cm", "weight_kg", "value_eur", "wage_eur",
            "pace", "shooting", "passing", "dribbling", "defending", "physical"]
```

In every step, do the points under **Do**, then answer the **Questions** in a Markdown cell, one short sentence each. **Self-check** shows if your code worked.

## Steps

### Step 1 · A quick look (5 min)

**Do:**

- Load the file and call the table `data`. Count the missing values in each column.
- KNN cannot work with missing values. Remove the players who have a missing value in one of the 11 features, and call the new table `df`.
- Show the mean, the standard deviation and the maximum of every feature.

**Useful:** `data.isna().sum()`, `data.dropna(subset=features).reset_index(drop=True)`, `df[features].describe().T`

**Questions:**

- Z. Ibrahimović has no price in this file, so we lose him. Why is it a bad idea to write 0 instead of the missing price?
- Which two features have much bigger numbers than all the others?

**Self-check:** `df` has 16 396 players.

### Step 2 · Who is similar to Messi? (10 min)

Here we only look for neighbours. We do not check any guesses yet, so we use all players, without train and test.

**Do:**

- Make `X` (the 11 features) and `y` (the column `position`) from all rows of `df`.
- Create a KNN model with k = 5 and fit it on `X` and `y`.
- Make a table `star` with one row: the 11 features of `L. Messi`. Find the 6 nearest players: Messi himself (distance 0) and 5 others.
- Show the columns `name`, `club`, `position`, `value_eur`, `shooting` and `defending` of these players.

**Useful:** `star = df.loc[df["name"] == "L. Messi", features]`, `distances, positions = knn.kneighbors(star, n_neighbors=6)`, `df.iloc[positions[0]]`

In this code `positions` means row numbers, not football positions.

**Questions:**

- Messi is a forward with `defending` 34. Would you give these 5 players to your boss? Why not?
- Which column is almost the same for all 6 players? Why does this column decide everything?

**Self-check:** the most similar player is a defender.

### Step 3 · Give every feature a fair chance (13 min)

**First on paper (3 min).** Here are two players and only two features. Player A is the nearest player from Step 2.

| | Price (euros) | Defending |
|---|---|---|
| Messi | 54 000 000 | 34 |
| Player A | 54 500 000 | 88 |
| Player B | 56 500 000 | 38 |
| Standard deviation (all players) | 7 700 000 | 16 |

1. Find the difference in price and in defending between Messi and A. Do the same for Messi and B. Look at the size of the numbers: who is closer to Messi now?
2. Divide every difference by the standard deviation of its column. This is what scaling does.
3. Compute the distance with the new numbers: √( (price)² + (defending)² ). Who is closer to Messi now?

**Now in code. Do:**

- Scale `X` with `StandardScaler`, and fit a new KNN model on the scaled table. There is no test set yet, so you can fit the scaler on all players.
- Scale `star` with the **same** scaler, and find the 5 players most similar to Messi again.
- Take one more player: your favourite one, or a name from this list: `V. van Dijk`, `H. Mkhitaryan`, `Neymar Jr`, `M. Salah`. Find his neighbours without scaling and with scaling. Ask for 6 again.

**Useful:** `scaler.fit_transform(X)`, `scaler.transform(star)`, `df[df["name"].str.contains("Mbapp")]` to find how a name is written

**Note:** different players can have the same name. If your `star` table has more than one row, choose the club too: `df[(df["name"] == ...) & (df["club"] == ...)][features]`.

**Questions:**

- Who are the new 5 players for Messi? What do they have in common with him?
- Player B is one of them. Who is he?
- Your second player: which list is better, without scaling or with scaling? Why do you think so?

**Self-check:** all 5 new neighbours of Messi are forwards.

### Step 4 · Can the model guess the position? (8 min)

"These players look similar" is only our opinion. Now we measure it: KNN must guess the `position` of players it has never seen.

**Do:**

- Split the data. Use exactly this code, then your numbers will be the same as your classmates':

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42, stratify=y)
```

- Compute the **baseline**: the accuracy on test if you always say the most common position.
- Fit KNN with k = 5 on train **without** scaling. Compute its accuracy on test.
- Do the same **with** scaling. Fit the scaler on train only, or use a pipeline, which does it for you.

**Useful:** `y_test.value_counts(normalize=True).max()`, `make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=5))`

**Questions:**

- Write the three numbers: baseline, without scaling, with scaling. How much did KNN add to the baseline, and how much did scaling add after that?
- Why must the scaler not see the test players?

**Self-check:** the test set has 4 099 players. With scaling the accuracy is above 80%.

### Step 5 · Choose the best k (13 min)

We took k = 5 without any reason. Now we choose k with cross-validation on the **train** set. Do not use the test set yet.

**Do:**

- For each k in `[1, 5, 15, 25, 51, 101, 301, 1001]`, compute two numbers: the train accuracy and the mean accuracy of 5-fold cross-validation. Use the pipeline. The code can run for about half a minute.
- Draw one plot: k on the x axis (log scale), accuracy on the y axis, one line for train and one for cross-validation. Write your own title: it must say what **you** found.
- Choose one k. Make a new pipeline with this k and call it `model` (after the loop, `model` is still the one with k = 1001). Fit it on train, and check it on test **once**.

**Useful:** the code in the cheat sheet, part "Choose k with cross-validation". Change the list of k and the title.

**Questions:**

- For k = 1 the train accuracy is 100%. Why is k = 1 still a bad choice?
- What happens with the two lines when k is very large? Why?
- Which values of k are almost equally good? Which one did you choose?

**Self-check:** the test accuracy of your final model is between 81% and 84%. If not, look at the cross-validation line again: is your k really one of the best?

### Step 6 · Where is the model wrong? (11 min)

Your model is right about 8 times out of 10. Let us look at the other 2.

**Do:**

- Make a table of true and guessed positions for the test players, with your final model.
- Show the 10 most famous mistakes: the wrongly guessed test players with the highest `overall`.
- Count the positions of all players in `df` who cost more than 80 million euros.

**Useful:** `pd.crosstab(y_test, model.predict(X_test))`, and for the mistakes:

```python
test = df.loc[X_test.index].copy()
test["guess"] = model.predict(X_test)
mistakes = test[test["guess"] != test["position"]]
mistakes.sort_values("overall", ascending=False).head(10)
```

**Questions:**

- Which two positions does the model almost never mix up? Which position is part of almost every mistake? Explain it with football, not with mathematics.
- Find Rúben Dias in your list. He is one of the best defenders in the world, and his `defending` is 88. Now look at his price and at your last count. What kind of players are near him, and why does the model get him wrong?

**Self-check:** fewer than 20 players are mixed up between `Defender` and `Forward`.

### Bonus (only if you finish early)

Choose one:

- **The boss has no money.** Find players similar to Messi who cost less than half of his price. Make a table with only the cheaper players. Use only the 6 skills as features. Fit a new scaler and a new KNN on this table, and ask for 5 neighbours (Messi is not in it). Whom would you buy?
- **Without money.** Remove `value_eur` and `wage_eur` from the features and repeat Step 4, without and with scaling. Do you still need scaling? Why?
- **Other settings.** Try `metric="manhattan"` or `weights="distance"` inside `KNeighborsClassifier(...)` in your final model. Does the accuracy change a lot?

## What to show at the end

In the last Markdown cell write one sentence for each point:

- your second player from Step 3 and the player you would buy instead of him;
- the accuracy without scaling, with scaling, and the k you chose;
- one thing a real scout knows about a player that is not in this table.

Be ready to show your plot from Step 5.

**AI rule:** you may ask an AI assistant about syntax only ("how do I sort a table by a column?"). You write the code and the answers yourself.
