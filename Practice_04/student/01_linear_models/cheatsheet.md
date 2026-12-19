# Cheat Sheet: Linear and Logistic Regression

Keep these pages open while you work on the projects. Every example uses the file `data/deliveries.csv` from this folder: 400 made-up deliveries of a food delivery app. We ask two questions: **how many minutes will a delivery take?** (a number: linear regression) and **will it be late?** (yes or no: logistic regression).

**In your project** use your own file and column names. To try the examples, make a separate notebook in this folder (`01_linear_models`, next to `data/`) and copy the blocks in order: later blocks use names from earlier ones.

## Start of every notebook

Nothing new to install: the libraries are the same as in Practice 03. In the notebook choose the `.venv` kernel.

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.linear_model import LinearRegression, Ridge, Lasso, LogisticRegression
from sklearn.preprocessing import StandardScaler, PolynomialFeatures
from sklearn.pipeline import make_pipeline
from sklearn.metrics import root_mean_squared_error, log_loss

sns.set_theme(style="whitegrid")
```

Load the data of the examples. In your project, load your own file instead.

```python
df = pd.read_csv("data/deliveries.csv")
```

The columns: `distance_km`, `items` (number of dishes), `rain` (1 = it was raining), `hour` (10 to 23), `minutes` (how long the delivery took) and `late` (1 = more than 40 minutes, the time the app promises).

## Words you need

| Word | Meaning | In our example |
|---|---|---|
| weight w | how much the guess grows when the feature grows by 1 | minutes per km |
| bias b | the guess when all features are 0 | minutes for 0 km |
| residual | true value minus guess | positive = the model said too little |
| MSE | mean of the squared residuals: the cost of linear regression | in minutes squared |
| RMSE | square root of MSE: the typical mistake, in the units of y | about 7 minutes |
| R² | 1 = perfect, 0 = as good as always saying the mean | 0.66 |
| learning rate | the size of one step of gradient descent | 0.01 |
| probability p | the chance of class 1, from 0 to 1 | chance to be late |
| odds | p / (1 - p) | p = 0.75 gives odds 3 (3 to 1) |
| log loss | the cost of logistic regression: small = good probabilities | 0.36 |
| threshold | the p from which we say "class 1" | 0.5 by default |

## Linear regression in 4 steps

**1. Choose X and y.** X is a table: give `df[...]` a **list** of column names. y is one column.

```python
X = df[["distance_km"]]
y = df["minutes"]
```

**2. Split the rows into train and test.** No `stratify` here: the label is a number, not a class.

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42)
```

**3. Fit the model on train and read the line.**

```python
model = LinearRegression()
model.fit(X_train, y_train)
w = model.coef_[0]          # weight: minutes per km
b = model.intercept_        # bias: minutes for 0 km
w, b                        # (3.39, 16.61)
```

To guess a new delivery, give a table with the same column:

```python
model.predict(pd.DataFrame({"distance_km": [5]}))     # about 33.6 minutes
```

**4. Check it on test.** A notebook shows the value of the last line of a cell only, so we use `print` for both.

```python
print(model.score(X_test, y_test))                              # R², 0.66
print(root_mean_squared_error(y_test, model.predict(X_test)))   # RMSE, 6.9 min
```

Always compare with the **baseline**: a "model" that always says the mean of train.

```python
baseline = np.full(len(y_test), y_train.mean())
root_mean_squared_error(y_test, baseline)                 # 11.9 minutes
```

Our model's typical mistake is 6.9 minutes instead of 11.9. Draw the line on the points:

```python
d = np.linspace(0, 10, 100)
fig, ax = plt.subplots(figsize=(7, 3.5))
sns.scatterplot(data=df, x="distance_km", y="minutes", s=15, ax=ax)
ax.plot(d, w * d + b, color="red", label="the line")
ax.set(title="Every extra km adds about 3.4 minutes",
       xlabel="distance (km)", ylabel="delivery time (minutes)")
ax.legend()
```

The result:

![the line on the points](img/01_line.png)

## Gradient descent by hand

Gradient descent finds w and b by walking downhill on the cost (MSE): start at w = 0 and b = 0 and make many small steps against the slope. The slope of the cost is 2 × mean(error × x) for w and 2 × mean(error) for b.

```python
def gradient_descent(x, y, lr, steps):
    w, b = 0.0, 0.0
    costs = []
    for step in range(steps):
        error = (w * x + b) - y                # guess minus truth
        costs.append((error ** 2).mean())      # the cost (MSE) now
        w = w - lr * 2 * (error * x).mean()    # a step against the slope
        b = b - lr * 2 * error.mean()
    return w, b, costs
```

Give it numpy arrays (`.to_numpy()`) and a learning rate `lr`:

```python
x_np = df["distance_km"].to_numpy()
y_np = df["minutes"].to_numpy()
w_gd, b_gd, costs = gradient_descent(x_np, y_np, lr=0.01, steps=2000)
w_gd, b_gd                                  # (3.42, 16.46)
```

Check it with `LinearRegression` on the same rows. Here these are all 400 rows, so the numbers are a little different from the model above, which learned from the 300 train rows only:

```python
full = LinearRegression().fit(df[["distance_km"]], df["minutes"])
full.coef_[0], full.intercept_              # (3.42, 16.46): the same line
```

Draw the cost after every step:

```python
fig, ax = plt.subplots(figsize=(7, 3))
ax.plot(costs)
ax.set(title="The cost falls fast, then stays flat: the walk has arrived",
       xlabel="step", ylabel="cost (MSE), log scale", yscale="log")
```

The result:

![cost after every step](img/02_cost.png)

When the walk has arrived, the cost does not fall any more: `costs[-1]` is almost the same as `costs[-100]`.

## Residuals: where is the model wrong?

```python
test = df.loc[X_test.index].copy()
test["residual"] = y_test - model.predict(X_test)        # true minus guess
test.groupby("rain")["residual"].mean()                   # dry -2.2, rain +5.6
```

A positive residual means the model said **too little**. Our model only knows the distance, so on rainy days it says about 5 minutes too little. A feature that is missing from the model often shows up in the residuals.

## Many features: scale, then read the weights

```python
features = ["distance_km", "items", "rain", "hour"]
X = df[features]
y = df["minutes"]
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42)

model = make_pipeline(StandardScaler(), LinearRegression())
model.fit(X_train, y_train)
print(model.score(X_test, y_test))                        # R², 0.82
pd.Series(model[-1].coef_, index=features).sort_values()
```

- `model[-1]` is the last part of the pipeline: the regression.
- After `StandardScaler` every feature has mean 0 and the same spread. So a weight means: **how many minutes more when the feature grows by one typical step** (one standard deviation). Now the weights can be compared: distance (9.0) matters most, then rain (3.8) and items (2.9).
- Without scaling, a weight depends on the unit: minutes per km and minutes per metre are very different numbers.

## Polynomial features: choose the degree

`PolynomialFeatures(degree)` adds new columns: squares, cubes and products of the features (for example distance × rain). The model is still a linear regression, but now it can draw curves.

```python
rows = []
for degree in [1, 2, 3, 4, 5]:
    model = make_pipeline(StandardScaler(), PolynomialFeatures(degree),
                          StandardScaler(), LinearRegression())
    cv = cross_val_score(model, X_train, y_train, cv=5).mean()   # R² on train only
    model.fit(X_train, y_train)
    rows.append({"degree": degree, "columns": model[1].n_output_features_,
                 "train": model.score(X_train, y_train), "cv": cv})
results = pd.DataFrame(rows)
```

- The second `StandardScaler` puts the new columns on the same scale (a cube can be huge).
- `model[1]` is the second part of the pipeline: `PolynomialFeatures`. After `fit` it knows how many columns it made.

```python
fig, ax = plt.subplots(figsize=(7, 3))
sns.lineplot(data=results, x="degree", y="train", marker="o", label="train", ax=ax)
sns.lineplot(data=results, x="degree", y="cv", marker="o",
             label="cross-validation", ax=ax)
ax.set(title="Degree 3 is best, degree 5 memorises the train set",
       xlabel="degree", ylabel="R²", ylim=(0.5, 1))
ax.set_xticks(results["degree"])
```

The result:

![R² for different degrees](img/03_choose_degree.png)

The train R² always grows with the degree. Look at cross-validation: it is best at degree 3 (0.85) and falls at degree 5 (0.59: 126 columns for only 300 rows). This is **overfitting**: the model learns the noise of the train rows by heart and is worse on new rows. If two degrees are almost equally good (less than 0.01 apart), take the smaller one. Use the test set only once, for your final model.

## Ridge and Lasso: choose alpha

Ridge adds a penalty for big weights to the cost: MSE + alpha × (sum of the squared weights). A bigger alpha means smaller, calmer weights.

```python
rows = []
for alpha in [0.01, 0.1, 1, 10, 100, 1000]:
    model = make_pipeline(StandardScaler(), PolynomialFeatures(5),
                          StandardScaler(), Ridge(alpha=alpha))
    cv = cross_val_score(model, X_train, y_train, cv=5).mean()
    model.fit(X_train, y_train)
    rows.append({"alpha": alpha, "cv": cv,
                 "largest_weight": np.abs(model[-1].coef_).max()})
alphas = pd.DataFrame(rows)
alphas
```

```python
fig, ax = plt.subplots(figsize=(7, 3))
sns.lineplot(data=alphas, x="alpha", y="cv", marker="o", ax=ax)
ax.set(title="Ridge with alpha 10 saves degree 5", xscale="log",
       xlabel="alpha (log scale)", ylabel="cross-validation R²")
```

The result:

![R² for different alphas](img/04_choose_alpha.png)

With alpha = 10 degree 5 gets a cross-validation R² of 0.83 instead of 0.59, and its largest weight shrinks from 10.7 to 4.0. If several alphas are almost equally good (less than 0.01 apart), take the **largest**: it gives the calmest model.

Lasso: cost = MSE + alpha × (sum of the sizes of the weights, without the sign). It makes many weights exactly 0. Choose its alpha with the same loop. Here we take alpha = 0.1:

```python
model = make_pipeline(StandardScaler(), PolynomialFeatures(5),
                      StandardScaler(), Lasso(alpha=0.1, max_iter=5000))
model.fit(X_train, y_train)
(model[-1].coef_ == 0).sum()            # 92 of 126 weights are exactly 0
```

`max_iter=5000`: Lasso also walks downhill step by step. More steps remove the `ConvergenceWarning`.

## Logistic regression

The label is now 0 or 1: `late`. Logistic regression computes z = w · x + b, like the line, and turns z into a probability with the sigmoid: p = 1 / (1 + e^(-z)). The split uses `stratify=y` again, as in Practice 03.

```python
X = df[["distance_km"]]
y = df["late"]
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42, stratify=y)

model = LogisticRegression()
model.fit(X_train, y_train)
w = model.coef_[0][0]
b = model.intercept_[0]
w, b                                      # (0.83, -5.9)
```

The probabilities, from the model and by hand:

```python
p = model.predict_proba(X_test)[:, 1]     # column 1 = chance of class 1 (late)

def sigmoid(z):
    return 1 / (1 + np.exp(-z))

sigmoid(w * 8 + b)                        # 8 km: chance 0.67 to be late
```

How to read w and b:

- e^w = `np.exp(w)` = 2.29: every extra km multiplies the **odds** of being late by 2.29.
- σ(b) = `sigmoid(b)` is the chance when x = 0.
- The model says 50/50 where w · x + b = 0, so at x = -b / w = 7.1 km. This is the **decision boundary**.

How good is it?

```python
print(model.score(X_test, y_test))                              # accuracy 0.80
print(y_test.value_counts(normalize=True).max())                # baseline 0.69
print(log_loss(y_test, p))                                      # 0.36
# baseline: always the share of late deliveries in train
print(log_loss(y_test, np.full(len(y_test), y_train.mean())))   # 0.62
```

Log loss is the cost from the lecture: small = good. Give it the probabilities `p`, not the classes from `predict`. Draw the curve together with the real share of late deliveries for each km (the distance rounded to whole km):

```python
df["km"] = df["distance_km"].round()
shares = df.groupby("km")["late"].mean().reset_index()
d = np.linspace(0, 10, 200)

fig, ax = plt.subplots(figsize=(7, 3))
sns.scatterplot(data=shares, x="km", y="late", s=50,
                label="share of late deliveries", ax=ax)
ax.plot(d, sigmoid(w * d + b), color="red", label="logistic regression")
ax.set(title="After 7 km most deliveries are late",
       xlabel="distance (km)", ylabel="chance of being late")
ax.legend()
```

The result:

![the sigmoid on the real shares](img/05_sigmoid.png)

## Logistic regression: the threshold

`model.predict` says 1 when p ≥ 0.5. You can choose another threshold (with 0.5 you get the same guesses as `model.predict(X_test)`):

```python
guess = (p >= 0.3).astype(int)
pd.crosstab(y_test, guess, rownames=["true"], colnames=["guess"])
```

Rows are the truth, columns are the guesses. With threshold 0.5 the model catches 19 of the 31 late deliveries in test and gives 8 false alarms. With 0.3 it catches 28 and gives 16 false alarms. A lower threshold catches more of class 1, but makes more false alarms. Which is better depends on what each mistake costs.

## Logistic regression: the decision boundary

With two features the model says 50/50 on the line w1 · x1 + w2 · x2 + b = 0. So the line is x2 = -(w1 · x1 + b) / w2.

```python
X2 = df[["distance_km", "items"]]
X2_train, X2_test, y_train, y_test = train_test_split(
    X2, y, test_size=0.25, random_state=42, stratify=y)
model2 = LogisticRegression().fit(X2_train, y_train)
w1, w2 = model2.coef_[0]
b2 = model2.intercept_[0]
w1, w2, b2                                # (0.89, 0.28, -7.6)
```

```python
fig, ax = plt.subplots(figsize=(7, 3.5))
sns.scatterplot(data=df, x="distance_km", y="items", hue="late", s=20, ax=ax)
ax.plot(d, -(w1 * d + b2) / w2, color="red", label="50/50 line")
ax.set(title="Far away with many dishes: late",
       xlabel="distance (km)", ylabel="number of dishes", ylim=(0, 9))
ax.legend()
```

The result:

![the decision boundary](img/06_boundary.png)

Above and to the right of the line the model says "late" (p above 0.5), below and to the left "on time".

## Linear or logistic?

| | Linear regression | Logistic regression |
|---|---|---|
| Label | a number | 0 or 1 |
| Guess | w · x + b | sigmoid(w · x + b), a probability |
| Cost that fit makes small | MSE | log loss |
| Check | R², RMSE | accuracy, log loss |
| Baseline | always the mean of train | always the most common class |
| Split | no stratify | stratify=y |

## When something goes wrong

- `Expected a 2-dimensional container` or `Expected 2D array, got 1D array`: X must be a table. Write `df[["distance_km"]]` with double brackets.
- `Input X contains NaN`: there are missing values. Find them with `df.isna().sum()` and decide what to do before the split.
- `RuntimeWarning: overflow` or the numbers become `nan` or `inf` in gradient descent: the walk exploded. The steps are too big for the numbers in x.
- `ConvergenceWarning` from `Lasso` or `LogisticRegression`: the walk did not finish. Add `max_iter=5000`.
- `LinAlgWarning` from `Ridge` with a small alpha: the numbers are hard to compute exactly. It is only a warning: the result is still there.
- R² below 0: the model is worse than always saying the mean. In cross-validation this often means a too high degree.
- `log_loss` is very big (like 10): you gave it the classes from `predict`, not the probabilities from `predict_proba`.
- You wrote two lines with results, but the cell shows only one number: a notebook shows only the value of the last line. Put the other lines into `print(...)`.
- Your numbers are different from your neighbour's: check `random_state=42`, `stratify` (only for classification), the features and the cleaning.
