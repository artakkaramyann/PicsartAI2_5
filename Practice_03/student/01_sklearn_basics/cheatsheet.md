# scikit-learn Cheat Sheet: KNN and Decision Trees

Keep these pages open while you work on the projects. Every example uses the file `data/workouts.csv` from this folder: 600 made-up workouts saved by a smartwatch. The question is: **can a model guess the kind of workout (walking, running, cycling or football) from the numbers?**

**In your project** use your own file and column names. To try the examples, make a new notebook in this folder (`01_sklearn_basics`, next to `data/`) and copy the blocks in order: later blocks use names from earlier ones.

## Install scikit-learn (once)

Open the course folder `PicsartAI2_5` in VS Code and open the Terminal. Check that you see `(.venv)` at the start of the line, then run:

```bash
python -m pip install -r Practice_03/student/requirements.txt
```

In Python the library is called `sklearn`, not `scikit-learn`. In the notebook choose the `.venv` kernel, as in Practice 02.

## Start of every notebook

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline
from sklearn.neighbors import KNeighborsClassifier
from sklearn.tree import DecisionTreeClassifier, plot_tree

sns.set_theme(style="whitegrid")
df = pd.read_csv("data/workouts.csv")
```

## Words you need

| Word | Meaning | In our example |
|---|---|---|
| features, X | the columns the model looks at | speed, steps and so on |
| label, y | the column we want to guess | workout |
| train set | rows the model learns from | 450 workouts |
| test set | new rows, only for checking | 150 workouts |
| accuracy | share of correct guesses | 0.9 = 90% correct |
| baseline | accuracy if you always say the most common label | about 0.25 |

## The recipe: every model = 4 steps

**1. Choose X and y.** X is a table: give `df[...]` a **list** of column names. y is one column.

```python
features = ["duration_min", "avg_speed_kmh", "avg_heart_rate", "steps"]
X = df[features]
y = df["workout"]
```

**2. Split the rows into train and test.**

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42, stratify=y)
```

- `test_size=0.25`: a quarter of the rows goes to the test set.
- `random_state=42`: the split is random, but the same every time. Use 42 and you will get the same numbers as your classmates.
- `stratify=y`: train and test get the same mix of labels.

**3. Create the model and fit it on train.**

```python
knn = KNeighborsClassifier(n_neighbors=5)
knn.fit(X_train, y_train)
```

**4. Check it on test.**

```python
knn.score(X_test, y_test)                      # 0.6
```

`score` gives the accuracy. Always compare it with the **baseline**, the share of the most common label:

```python
y_test.value_counts(normalize=True).max()      # about 0.25
```

Our model is better than the baseline, but it is wrong 4 times out of 10. The next part fixes that.

## Scaling: give every feature a fair chance

KNN measures distances. `steps` is in thousands and `avg_speed_kmh` is around 10, so a raw distance is almost only about steps. `StandardScaler` puts all features on the same scale: it subtracts the mean and divides by the standard deviation (the typical spread).

```python
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)   # learn from train, then scale it
X_test_scaled = scaler.transform(X_test)         # only scale: never fit on test

knn = KNeighborsClassifier(n_neighbors=5)
knn.fit(X_train_scaled, y_train)
knn.score(X_test_scaled, y_test)                 # 0.973
```

Same data, same model: from 60% to 97%. A decision tree does **not** need scaling.

## Guess one new row and see its neighbours

```python
new = pd.DataFrame({"duration_min": [40], "avg_speed_kmh": [9.5],
                    "avg_heart_rate": [150], "steps": [6200]})
new_scaled = scaler.transform(new)

print(knn.predict(new_scaled))         # the guess: ['Running']
print(knn.classes_)                    # the order of the labels
print(knn.predict_proba(new_scaled))   # share of votes for each label, in this order
```

Who are the 5 nearest workouts?

```python
distances, positions = knn.kneighbors(new_scaled)
df.loc[X_train.index[positions[0]]]
```

- The new row needs the same columns in the same order as X, and the same scaler.
- `distances`: how far each neighbour is. `positions`: which rows of the train set they are (0 = first row).
- The last line turns these positions into the row labels of `df` and shows the rows. To see only their kinds: `y_train.iloc[positions[0]]`.
- Is your row already in the data the model was fitted on? Then its nearest neighbour is the row itself (distance 0). To get 5 others, ask for 6: add `n_neighbors=6` inside `kneighbors(...)`.

## A pipeline: scaler + model in one object

A shortcut: the scaler and the model become one object, and you fit it once.

```python
model = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=5))
model.fit(X_train, y_train)
model.score(X_test, y_test)          # 0.973, same as before
```

Give it the raw `X_train` and `X_test`. It scales them for you, and it never fits the scaler on test.

## Choose k with cross-validation

Do not choose k with the test set: it is for the last check only. Use 5-fold cross-validation on train: the train set is cut into 5 parts, each part is used once for checking while the model learns from the other 4, and we take the mean of the 5 scores.

```python
rows = []
for k in [1, 3, 5, 9, 15, 25, 51, 101, 201, 301]:
    model = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=k))
    cv = cross_val_score(model, X_train, y_train, cv=5).mean()
    model.fit(X_train, y_train)
    rows.append({"k": k, "train": model.score(X_train, y_train), "cv": cv})
results = pd.DataFrame(rows)
```

```python
fig, ax = plt.subplots(figsize=(7, 3))
sns.lineplot(data=results, x="k", y="train", marker="o", label="train", ax=ax)
sns.lineplot(data=results, x="k", y="cv", marker="o",
             label="cross-validation", ax=ax)
ax.set(title="k from 3 to 15 works best, a very large k is too simple", xscale="log",
       xlabel="k (number of neighbours, log scale)", ylabel="accuracy")
ax.set_xticks(results["k"], results["k"])      # show our k values on the axis
```

The result:

![accuracy for different k](img/01_choose_k.png)

Look at the cross-validation line, not at the train line: with k = 1 the train accuracy is always (almost) 100%, because every point is its own neighbour. If several values of k are almost equally good (less than 0.01 apart), any of them is fine.

## Which labels does the model mix up?

```python
model = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=9))
model.fit(X_train, y_train)
pd.crosstab(y_test, model.predict(X_test), rownames=["true"], colnames=["guess"])
```

Rows are the true labels, columns are the guesses. Numbers on the diagonal are correct, all other numbers are mistakes.

## Decision tree

The same recipe, only the model changes. No scaling needed.

```python
tree = DecisionTreeClassifier(max_depth=2, random_state=42)
tree.fit(X_train, y_train)
tree.score(X_test, y_test)           # 0.687
```

```python
fig, ax = plt.subplots(figsize=(9, 4))
plot_tree(tree, feature_names=features, class_names=list(tree.classes_),
          filled=True, rounded=True, fontsize=9, ax=ax)
ax.set(title="Two questions find walking and cycling, but mix football and running")
```

The result:

![decision tree](img/02_tree.png)

How to read one box:

- **first line:** the question. Yes goes **left**, no goes **right**. The boxes at the bottom have no question: they are the leaves.
- `gini`: how mixed the group is. 0 = only one label.
- `samples`: how many train rows are in the box.
- `value`: how many rows (or what share) of each label, in the order of `tree.classes_`.
- `class`: the most common label. In a leaf this is the guess.

Look at the second leaf from the left: 113 football and 109 running workouts are together, so this tree never guesses running. One more question helps: with `max_depth=3` the test accuracy is 0.887.

`max_depth` is the largest number of questions in a row. Without a limit (`max_depth=None`) the tree memorises the train set. On real, messy data this often means more mistakes on new rows (our made-up workouts are so clean that it does not hurt here). Choose `max_depth` with the same loop as k. Change three things: the list of values (for example 1, 2, 3, 5, 8, 12), the model (`DecisionTreeClassifier(max_depth=depth, random_state=42)`, no scaler) and the names in `rows` and in the plot.

## KNN or tree?

| | KNN | Decision tree |
|---|---|---|
| How it guesses | asks the k most similar rows | asks a few yes/no questions |
| Needs scaling? | yes, if units are different | no |
| Too simple when | k is very large | max_depth is very small |
| Memorises train when | k = 1 | max_depth has no limit |
| Can you explain a guess? | show the neighbours | show the path |

## When something goes wrong

- `ModuleNotFoundError: No module named 'sklearn'`: install it (see the first section) and check that the notebook uses the `.venv` kernel.
- `Input X contains NaN`: there are missing values. Find them with `df.isna().sum()` and decide what to do before the split.
- `could not convert string to float`: a text column is in X. Keep only number columns in `features`.
- `Expected a 2-dimensional container` or `Expected 2D array, got 1D array`: X must be a table. Write `df[["steps"]]` with double brackets, not `df["steps"]`.
- `The feature names should match those that were passed during fit`: the new row has other columns, or another order. Use `new[features]`.
- Accuracy close to the baseline with KNN: did you forget to scale?
- Accuracy is exactly 1.0: look at your features. Maybe the label, or a column made from it, is in X.
- Your numbers are different from your neighbour's: check `random_state=42`, `stratify=y` and the list of features.
