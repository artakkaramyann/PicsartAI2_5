# Project 2 · What Is a District Worth?

**Level:** medium   ·   **Time:** 60 min   ·   **Work:** alone or in a group

## Your task

The year is 1990. You are a data analyst in a real estate agency in California. The US census has just counted every district of the state, and your boss has the table.

**Message from Davit, head of the agency:**

*"Clients call us every day: 'How much is a house in my district worth?' Please build a price estimator from the census table: income, rooms, location. I want to know how wrong it is and where. And one more thing: our IT guy says that a more complex model is always better. Is he right?"*

You will start with one feature, add more, look at the mistakes on a map, and then try curves (polynomial features) and Ridge regression.

## The data

File: `data/housing.csv`. One row = one district (a small area with about 1 500 people). All numbers are for the whole district.

| Column | Meaning |
|---|---|
| `longitude`, `latitude` | where the district is (west is a more negative longitude) |
| `housing_median_age` | median age of the houses, in years |
| `total_rooms`, `total_bedrooms` | all rooms and all bedrooms in the district |
| `population`, `households` | people and households (families) in the district |
| `median_income` | median income of a household per year, in **tens of thousands** of dollars (3.5 = $35 000) |
| `median_house_value` | median price of a house in dollars. **This is the label.** |
| `ocean_proximity` | how close to the ocean: `<1H OCEAN`, `INLAND`, `NEAR OCEAN`, `NEAR BAY`, `ISLAND` |

Source: the 1990 US Census, prepared by A. Géron for his book "Hands-On Machine Learning". See `data/SOURCE.md`. The prices are 1990 prices.

## Setup

1. Create a new notebook `project_2.ipynb` in this folder, next to the `data` folder. Choose the `.venv` kernel.
2. Open the cheat sheet `Practice_04/student/01_linear_models/cheatsheet.pdf` and copy the imports from the part "Start of every notebook". You will also need its parts about linear regression, residuals, many features, polynomial features, Ridge and Lasso.

In every step, do the points under **Do**, then answer the **Questions** in a Markdown cell, one short sentence each. **Self-check** shows if your code worked.

## Steps

### Step 1 · Clean the table and draw a map (8 min)

**Do:**

- Load the file and call the table `data`. Count the missing values. Look at the largest `median_house_value` and count how many districts have exactly this price.
- Clean the table and add three new columns with this code. Its last line also removes districts where almost nobody lives all year (holiday homes, student dorms, prisons):

```python
df = data.dropna().copy()
df = df[df["median_house_value"] < 500001].copy()
df["rooms_per_household"] = df["total_rooms"] / df["households"]
df["bedrooms_per_room"] = df["total_bedrooms"] / df["total_rooms"]
df["people_per_household"] = df["population"] / df["households"]
df = df[(df["rooms_per_household"] <= 15) & (df["people_per_household"] <= 8)].copy()
```

- Draw a map: `longitude` on the x axis, `latitude` on the y axis, the colour shows `median_house_value`.

**Useful:** `data = pd.read_csv("data/housing.csv")`, `data.isna().sum()`, `(data["median_house_value"] == data["median_house_value"].max()).sum()`, `sns.scatterplot(data=df, x="longitude", y="latitude", hue="median_house_value", s=5, palette="viridis")`

**Questions:**

- Many districts have exactly the same highest price. Why is this price not real, and why do we remove these districts?
- Where are the most expensive districts on the map?

**Self-check:** `df` has 19 321 districts.

### Step 2 · One feature: income (8 min)

**Do:**

- Make `X = df[["median_income"]]` and `y = df["median_house_value"]`. Split them with exactly this code:

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42)
```

- Fit a `LinearRegression` on train and call it `model`. Look at w and b.
- On test, compute R² and RMSE. Compute the **baseline**: the RMSE if you always say the mean price of the train set.

**Useful:** the cheat sheet part "Linear regression in 4 steps"

**Questions:**

- What does w mean? Remember that `median_income` is in tens of thousands of dollars.
- Write R², RMSE and the baseline RMSE. Is income alone a good estimator?

**Self-check:** the test set has 4 831 districts. Your RMSE is smaller than the baseline RMSE.

### Step 3 · Seven features (10 min)

**Do:**

- Use these features. Make a new `X`, split it with the same code as in Step 2.

```python
features = ["median_income", "housing_median_age", "rooms_per_household",
            "bedrooms_per_room", "people_per_household", "latitude", "longitude"]
```

- Fit a pipeline: `StandardScaler` and then `LinearRegression`. Call it `model` again. Compute R² and RMSE on test.
- Show the 7 weights in a table, sorted.

**Useful:** the cheat sheet part "Many features: scale, then read the weights", `pd.Series(model[-1].coef_, index=features).sort_values()` (`model[-1]` is the last part of the pipeline: the regression)

**Questions:**

- Which two weights are the largest (by size, without the sign)? What does this say about the price of a house?
- Why can we compare these weights only after scaling?

**Self-check:** R² on test is above 0.6.

### Step 4 · Where is the model wrong? (8 min)

**Do:**

- Compute the predictions and the residuals (true price − predicted price) for the test set.
- Count the predicted prices below 0 and show the smallest prediction: `pred = model.predict(X_test)`, then `(pred < 0).sum()` and `pred.min()`.
- Draw the residuals on a map: the same map as in Step 1, but only test districts, and the colour shows the residual.

**Useful:** the cheat sheet part "Residuals: where is the model wrong?", and for the map:

```python
test = df.loc[X_test.index].copy()
test["residual"] = y_test - model.predict(X_test)
sns.scatterplot(data=test, x="longitude", y="latitude", hue="residual", s=5,
                palette="coolwarm", hue_norm=(-150000, 150000))
```

**Questions:**

- Can a real house cost less than 0 dollars? Why does a linear model do this?
- Where on the map are the districts with a big positive residual (dark red: the model asks too little)? Are they cheap or expensive districts in the map of Step 1? Why does a line make this mistake?

**Self-check:** at least one predicted price is below 0.

### Step 5 · Curves: polynomial features (12 min)

A straight line (or flat plane) cannot follow curves. `PolynomialFeatures` adds new columns: squares and products of the features. Then the same linear regression can draw curves.

**Do:**

- For degree 1, 2, 3 and 4, make this pipeline and compute two numbers: R² on train and the mean R² of 5-fold cross-validation on **train**. Do not use the test set here.

```python
model = make_pipeline(StandardScaler(), PolynomialFeatures(degree),
                      StandardScaler(), LinearRegression())
```

- Also save how many columns the model gets: `model[1].n_output_features_` (after `fit`).
- Draw one plot: degree on the x axis, R² on the y axis, one line for train and one for cross-validation. Write a title that says what you found.

**Useful:** the cheat sheet part "Polynomial features: choose the degree". The loop for degree 4 can take a few seconds.

**Questions:**

- Which degree is the best by cross-validation? If two degrees are less than 0.01 apart, take the smaller one: it is simpler. How many columns does degree 4 have?
- What happens with degree 4 on train and in cross-validation? What is this called?

**Self-check:** the degree 4 model has 330 columns.

### Step 6 · Ridge: keep the weights small (12 min)

Ridge adds a penalty for big weights: cost = MSE + alpha × (sum of the squared weights). A bigger alpha means calmer, smaller weights.

**Do:**

- Take degree 4 and replace `LinearRegression()` with `Ridge(alpha=alpha)` (the cheat sheet uses degree 5: change it to 4). For alpha in `[0.01, 0.1, 1, 10, 100, 1000, 10000]` compute the mean R² of 5-fold cross-validation on train.
- Draw the cross-validation R² against alpha (log scale on the x axis).
- Choose alpha. If several values are almost equally good (less than 0.01 apart), take the **largest** one: it gives the calmest model.
- Compare the largest weight (by size) of the model with alpha = 0.01 and with your alpha.
- Choose your final model: compare your best degree from Step 5 with Ridge and your alpha. Take the one with the higher cross-validation R². If they are less than 0.01 apart, take the simpler one (fewer columns). Fit it on train and check it on test **once**.

**Useful:** the cheat sheet part "Ridge and Lasso: choose alpha", `np.abs(model[-1].coef_).max()`

**Note:** with a small alpha Ridge may print `LinAlgWarning`. It is only a warning, the result is fine.

**Questions:**

- How much did Ridge improve the cross-validation R² of degree 4?
- What happened to the largest weight? Why does this help on new districts?
- What is your final model and its R² on test? Is the IT guy right that a more complex model is always better?

**Self-check:** with a good alpha, the cross-validation R² of degree 4 is above 0.65. Your final R² on test is between 0.67 and 0.71.

### Bonus (only if you finish early)

Choose one:

- **Lasso.** Use `Lasso(alpha=100, max_iter=5000)` instead of Ridge with degree 4. How many of the 330 weights are exactly 0? How good is the model on test?
- **The ocean.** Add `ocean_proximity` to the 7 features of Step 3 with `pd.get_dummies(df[features + ["ocean_proximity"]], dtype=float)`. Does R² on test grow? Which new weight is the largest?
- **Your district.** Invent a district: income $60 000 (so `median_income` = 6.0), houses 20 years old, 5 rooms and 1 bedroom per household (so 0.2 bedrooms per room), 3 people per household, in San Francisco (latitude 37.77, longitude −122.42). What price does your final model give? Then move it to Fresno (36.74, −119.79).

## Your report to Davit

In the last Markdown cell, write a short message to Davit:

- how wrong the estimator is on new districts (RMSE in dollars) and how that compares with the baseline;
- which feature matters most, and one area where the estimator often asks too little;
- your answer about the IT guy, with numbers from Steps 5 and 6.

**AI rule:** you may ask an AI assistant about syntax only ("how do I sort a Series?"). You write the code and the answers yourself.
