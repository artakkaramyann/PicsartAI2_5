# Project 1 · The Price Before the Ride

**Level:** easy   ·   **Time:** 40 min   ·   **Work:** alone or in a group

## Your task

You are a junior data analyst in a start-up that makes a taxi app. Today you get your first task.

**Message from Ani, product manager:**

*"Hi! Next month our app starts working in New York. Before a ride, the app must show the price. Can you give me a simple formula: price = start price + price per mile × miles? Please use real taxi trips from last year. And tell me how big the mistake of your formula usually is. Thanks!"*

A formula like this is a straight line, so you will fit a linear regression. You will find the line three ways: on paper, with gradient descent that you write yourself, and with scikit-learn.

## The data

File: `data/taxi_trips.csv`. One row = one trip of a yellow taxi in New York in 2025 (a random sample of 9 980 trips).

| Column | Meaning |
|---|---|
| `pickup_time` | date and time when the trip started |
| `miles` | length of the trip in miles (1 mile = 1.6 km) |
| `minutes` | time of the trip in minutes |
| `fare` | price on the taxi meter in dollars, without tips, taxes and road tolls |
| `rate` | `Standard` (the normal meter), `JFK airport` (fixed price), `Flex fare` (price agreed in an app), `Negotiated` and a few others |
| `payment` | `Card`, `Cash`, `No charge`, `Dispute` and others |
| `pickup_zone`, `pickup_borough` | where the trip started |
| `dropoff_zone`, `dropoff_borough` | where the trip ended |

Source: NYC Taxi and Limousine Commission, NYC Open Data. See `data/SOURCE.md`.

## Setup

1. Create a new notebook `project_1.ipynb` in this folder, next to the `data` folder. Choose the `.venv` kernel.
2. Open the cheat sheet `Practice_04/student/01_linear_models/cheatsheet.pdf` and copy the imports from the part "Start of every notebook". For this project you need only three parts of it: "Start of every notebook", "Linear regression in 4 steps" and "Gradient descent by hand".

In every step, do the points under **Do**, then answer the **Questions** in a Markdown cell, one short sentence each. **Self-check** shows if your code worked.

## Steps

### Step 1 · A quick look and cleaning (6 min)

**Do:**

- Load the file and call the table `data`. Count the trips of each `rate`.
- Draw a scatter plot: `miles` on the x axis, `fare` on the y axis, one colour for each `rate`.
- Keep only the trips with the `Standard` rate, more than 0 miles and a fare above 0. Call the new table `df`.

**Useful:** `data = pd.read_csv("data/taxi_trips.csv")`, `data["rate"].value_counts()`, `sns.scatterplot(data=data, x="miles", y="fare", hue="rate", s=10)`, and for the cleaning:

```python
df = data[(data["rate"] == "Standard") & (data["miles"] > 0)
          & (data["fare"] > 0)].copy()
```

**Questions:**

- There is a flat line of points at exactly $70. Which `rate` are almost all of them? Why must they not go into our formula?
- What could a fare of $0 or below mean?

**Self-check:** `df` has 6 364 trips.

### Step 2 · The line on paper (6 min)

Take a pen, paper and a calculator, no code. Here are 5 trips:

| Trip | Miles (x) | Fare (y) |
|---|---|---|
| A | 1 | 9 |
| B | 2 | 12 |
| C | 4 | 20 |
| D | 5 | 24 |
| E | 8 | 35 |

The best line (the one with the smallest squared errors) has these two numbers. x̄ and ȳ are the means of x and y.

- weight: **w** = sum of (x − x̄)·(y − ȳ)  /  sum of (x − x̄)²
- bias: **b** = ȳ − w · x̄

**Do:** compute x̄ and ȳ, then for every trip (x − x̄)·(y − ȳ) and (x − x̄)². Add them up and find w and b.

**Questions:**

- What are w and b? What do they mean for a passenger?
- What price does this line give for a trip of 3 miles?

**Self-check:** both means are whole numbers. w is between 3 and 4.

### Step 3 · The same line for all trips (6 min)

**Do:**

- Compute w and b with the same formulas for all trips in `df`. Use pandas columns, not a loop.
- Fit a `LinearRegression` model on all trips of `df`: `X = df[["miles"]]`, `y = df["fare"]`. Compare its numbers with yours.
- Draw the scatter plot of `df` again and your line on top of it.

**Useful:** `x = df["miles"]`, `((x - x.mean()) * (y - y.mean())).sum()`, `model.coef_[0]` (this is w), `model.intercept_` (this is b), the cheat sheet part "Linear regression in 4 steps"

**Note:** the official New York taxi meter: **$3.00** at the start, then $0.70 for every 1/5 mile (**$3.50 per mile**), or $0.70 for every minute when the car is slow or stopped in traffic.

**Questions:**

- What start price and price per mile did you find? Write the formula for Ani.
- Both numbers are higher than the official $3.00 and $3.50. Why? Look at the rule for slow traffic.

**Self-check:** your w and `model.coef_[0]` are the same to 2 decimals.

### Step 4 · Gradient descent, written by you (12 min)

`LinearRegression` used an exact formula. Now find w and b by walking downhill, as in the lecture: start somewhere and make many small steps against the slope.

**Do:**

- Copy the function `gradient_descent` from the cheat sheet part "Gradient descent by hand". It starts with w = 0 and b = 0 and saves the cost (the mean squared error) after every step.
- Run it with `x_np = df["miles"].to_numpy()`, `y_np = df["fare"].to_numpy()`, learning rate 0.01 and 2000 steps.
- Plot the cost against the step number. Compare your final w and b with Step 3.
- Run it again with learning rate 0.0001, and then with 0.1. For every run, write down the final w, b and the last cost (`costs[-1]`).
- Go back to learning rate 0.01, but give the distance in metres: `x_np * 1609`.

**Note:** if you see `RuntimeWarning: overflow` or the numbers become `nan` or `inf`, the walk "exploded". This is not a bug in your code, it is the answer to the first question below.

**Questions:**

- What happened with learning rate 0.0001? And with 0.1? Why?
- Why does the same learning rate 0.01 explode when the distance is in metres? How can you fix it without changing the learning rate? (Hint: what can you do with x itself?)

**Self-check:** with learning rate 0.01, after 2000 steps your w and b are the same as in Step 3 to 2 decimals.

### Step 5 · How big is the mistake? (10 min)

Ani wants to know how wrong the app will be for **new** trips. So you hide a quarter of the trips from the model.

**Do:**

- Split the data with exactly this code. There is no `stratify` here: the label is a number, not a class.

```python
X = df[["miles"]]
y = df["fare"]
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42)
```

- Fit `LinearRegression` on train. On test, compute R² (`model.score`) and RMSE, the typical mistake in dollars.
- Compute the **baseline**: the RMSE on test if the app always shows the mean fare of the train set.
- Compute the residuals on test (true fare − predicted fare) and their mean for every hour of the day. Draw it as a bar plot.

**Useful:** the cheat sheet part "Linear regression in 4 steps", and for the hours:

```python
test = df.loc[X_test.index].copy()
test["residual"] = y_test - model.predict(X_test)
test["hour"] = pd.to_datetime(test["pickup_time"]).dt.hour
sns.barplot(data=test, x="hour", y="residual", errorbar=None)
```

**Questions:**

- Write R², your RMSE and the baseline RMSE. How many times smaller is your mistake than the baseline's?
- At which hours does the formula ask too little money, and at which hours too much? Why? (A positive residual means that the formula asked too little.)

**Self-check:** the test set has 1 591 trips. R² on test is above 0.9.

### Bonus (only if you finish early)

Choose one:

- **Time is money.** Keep the trips with 1 to 120 minutes and fit a model with two features: `miles` and `minutes`. Write the new formula and compare it with the official meter ($3.00 at the start, $3.50 per mile or $0.70 per slow minute). How much did R² grow?
- **The airport.** The median `JFK airport` trip in `data` is about 17.6 miles. What price does your formula give for it? Is the fixed price of $70 good or bad for the passenger?
- **Night and day.** Fit one line for trips from 22:00 to 6:00 and one for 10:00 to 18:00. Compare the two start prices and prices per mile. Use `hour = pd.to_datetime(df["pickup_time"]).dt.hour`, then `df[(hour >= 22) | (hour < 6)]` for the night.

## Your report to Ani

In the last Markdown cell, write a short message to Ani:

- the formula: price = ... + ... × miles;
- the typical mistake (RMSE) on test, and the baseline for comparison;
- one kind of trip where the formula is often wrong, and one idea to make it better.

**AI rule:** you may ask an AI assistant about syntax only ("how do I compute the mean of a column?"). You write the code and the answers yourself.
