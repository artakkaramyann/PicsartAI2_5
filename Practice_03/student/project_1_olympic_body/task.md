# Project 1 · Which Olympic Sport Fits Your Body?

**Level:** easy   ·   **Time:** 40 min   ·   **Work:** alone or in a group

## The story

A sports club gives every visitor a free test: tell us your height and weight, and we will name the Olympic sport that fits your body. The idea: find the 5 Olympic athletes who are most similar to you and look at their sports. This is the KNN method from the lecture. First you build it yourself, then you use scikit-learn and check how often the model is right.

## The data

File: `data/olympic_athletes.csv`. One row = one athlete of the Summer Olympic Games, years 2000 to 2016.

You need four columns: `sex` (`M` or `F`), `height_cm`, `weight_kg` and `sport` (`Basketball`, `Gymnastics`, `Marathon` or `Weightlifting`). There are no missing values in them. The other columns (`name`, `age`, `team`, `year`) are only for fun.

Source: "120 years of Olympic history" (TidyTuesday, Kaggle), CC0. See `data/SOURCE.md`.

## Setup

1. Create a new notebook `project_1.ipynb` in this folder, next to the `data` folder. Choose the `.venv` kernel.
2. Open the cheat sheet: `Practice_03/student/01_sklearn_basics/cheatsheet.pdf`. Its first page shows how to install scikit-learn and has all the imports. Copy them, and add `import numpy as np`.

In every step, do the points under **Do**, then answer the **Questions** in a Markdown cell, one short sentence each. **Self-check** shows if your code worked.

## Steps

### Step 1 · A quick look (5 min)

**Do:**

- Load the file and call the table `data`.
- Men and women have different typical heights and weights, so we work with one table. Choose men **or** women and call the new table `df`.
- Draw a scatter plot of `df`: height on the x axis, weight on the y axis, one colour for each sport.

**Useful:** `df = data[data["sex"] == "F"].copy()`, `sns.scatterplot(data=df, x=..., y=..., hue="sport", s=20)`

**Question:** KNN will look at this map and ask the nearest points. Which sport will be easy to guess? Which two sports will it mix up?

**Self-check:** `df` has 1 857 rows for men or 1 642 rows for women.

### Step 2 · KNN on paper (5 min)

Take a pen, paper and a calculator, no code. A visitor is **180 cm** tall and weighs **80 kg**. We know four athletes (made-up numbers):

| Athlete | Height (cm) | Weight (kg) | Sport |
|---|---|---|---|
| A | 183 | 83 | Weightlifting |
| B | 185 | 80 | Basketball |
| C | 174 | 72 | Marathon |
| D | 180 | 88 | Weightlifting |

- **Euclidean distance** (straight line): √( (difference in height)² + (difference in weight)² )
- **Manhattan distance** (along the streets): |difference in height| + |difference in weight|

**Do:**

- Compute the Euclidean distance from the visitor to each athlete. Find the 3 nearest and let them vote.
- Compute the Manhattan distance only for A and B.

**Questions:**

- What is the answer for k = 3, and what share of the votes did it get?
- For k = 1 we ask only the nearest athlete. Do the two distances give the same sport?

**Self-check:** three of the four Euclidean distances are whole numbers.

### Step 3 · Your own KNN in pandas (10 min)

Now do the same with all athletes in `df`, with the Euclidean distance and k = 5. The first visitor is the same for everybody:

- men's table: **178 cm, 84 kg**
- women's table: **168 cm, 76 kg**

**Do:**

- Compute the distance from the visitor to **every** athlete and save it in a new column `distance`. You do not need a loop: pandas computes the whole column at once.
- Show the 5 nearest athletes and count their sports. This is the vote.
- Repeat it for one more visitor: yourself, a friend, or a famous athlete. Take a person who fits your table.

| Person | Known as | Table | Height (cm) | Weight (kg) |
|---|---|---|---|---|
| Usain Bolt | sprinter | men | 196 | 95 |
| Lionel Messi | footballer | men | 169 | 67 |
| Serena Williams | tennis player | women | 175 | 70 |
| Katie Ledecky | swimmer | women | 183 | 73 |

**Useful:** `np.sqrt(...)`, `df.sort_values("distance").head(5)`, `.value_counts()`

**Questions:**

- Which sport did each of your two visitors get, and with how many votes?
- Usain Bolt is a sprinter. Why can our method never answer "sprinter"?

**Self-check:** for the first visitor, all 5 distances are smaller than 3.

**Note:** several athletes can have exactly the same distance. Then your classmate may see other names or slightly different votes. This is normal.

### Step 4 · Centimetres or metres? (4 min)

**Do:**

- Take the **first** visitor again. Before you write code, guess: will the answer change if we write the height in metres?
- Add a column `height_m` (height in metres). Change the visitor's height to metres too. Compute the distances again, save them in a new column `distance_m`, and let the 5 nearest athletes vote.

**Questions:**

- Which sport wins now?
- Look at the heights of the 5 neighbours. Why did KNN almost stop looking at the height?

**Self-check:** all 5 neighbours have exactly the same weight as the visitor. If not, check that you changed the visitor's height to metres too.

In centimetres and kilograms the numbers have a similar size, so KNN works well here. In Project 2 they are very different, and you will learn what to do.

### Step 5 · The same with scikit-learn (6 min)

Go back to **centimetres**.

**Do:**

- Make `X` (what the model looks at: the columns `height_cm` and `weight_kg`) and `y` (what it should guess: the column `sport`) from all rows of `df`.
- Create a KNN model with k = 5 and fit it on `X` and `y`.
- Make a table `visitor` with one row: the first visitor. Get the predicted sport, the share of votes for each sport, and the distances to the 5 nearest athletes.

**Useful:** `visitor = pd.DataFrame({"height_cm": [...], "weight_kg": [...]})`, `knn.predict(visitor)`, `knn.predict_proba(visitor)`, `knn.classes_`, `distances, positions = knn.kneighbors(visitor)`

**Question:** KNN is called a "lazy learner". What did the model do in `fit`, and what did it do in `predict`?

**Self-check:** the sport and the 5 distances are the same as in Step 3.

### Step 6 · Train and test: how often is it right? (10 min)

One visitor is not enough to trust a model. Hide a quarter of the athletes from it (the **test** set), let it learn from the others (the **train** set), and then ask it to guess the sports of the hidden ones.

**Do:**

- Split the data. Use exactly this code, then your numbers will be the same as your classmates' (`stratify=y` keeps the same mix of sports in both parts):

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42, stratify=y)
```

- Create a new model with k = 5 and fit it on **train** only. Compute its accuracy on train and on test.
- Compute the **baseline**: the accuracy on test if you always say the most common sport.
- Do the same for k = 1 and k = 1000. Write all the numbers in a small table: k, train accuracy, test accuracy.

**Useful:** `knn.score(X_test, y_test)`, `y_test.value_counts(normalize=True).max()`

**Questions:**

- How much better is your model (k = 5) than the baseline?
- For k = 1 and k = 5, which accuracy is higher, train or test? Why? Which of the two numbers would you tell the sports club?
- What happens with k = 1000? Why?

**Self-check:** the test set has 465 athletes for men or 411 for women. With k = 5 the test accuracy is more than twice the baseline.

Here we only look at what k does. In Project 2 you will learn how to choose the best k.

### Bonus (only if you finish early)

Choose one:

- Which sports does the model mix up? Use `pd.crosstab(y_test, knn.predict(X_test))` with k = 5: rows are the true sports, columns are the guesses. Was your guess in Step 1 right?
- Create the model with `metric="manhattan"`. Does the test accuracy change a lot?
- Show the athletes from Armenia (`df[df["team"] == "Armenia"]`) on your plot from Step 1 as big black points. Where are they?

## What to show at the end

In the last Markdown cell write three sentences:

- the sport of your second visitor, and whether you believe it;
- the test accuracy of your model and the baseline;
- one reason **not** to trust this model when you choose a sport in real life.

**AI rule:** you may ask an AI assistant about syntax only ("how do I sort a table by a column?"). You write the code and the answers yourself.
