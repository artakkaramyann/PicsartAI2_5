# Հուշաթերթ՝ գծային և լոգիստիկ ռեգրեսիա

Այս էջերը բաց պահիր, քանի դեռ աշխատում ես նախագծերի վրա։ Բոլոր օրինակներն օգտագործում են այս պանակի `data/deliveries.csv` ֆայլը՝ սննդի առաքման հավելվածի 400 հորինված առաքում։ Տալիս ենք երկու հարց՝ **քանի՞ րոպե կտևի առաքումը** (թիվ՝ գծային ռեգրեսիա) և **կուշանա՞ արդյոք այն** (այո կամ ոչ՝ լոգիստիկ ռեգրեսիա)։

**Քո նախագծում** օգտագործիր քո ֆայլը և քո սյունակների անունները։ Եթե ուզում ես փորձել օրինակները, այս պանակում (`01_linear_models`, `data/`-ի կողքին) ստեղծիր առանձին notebook և բլոկները պատճենիր հերթականությամբ. հաջորդ բլոկներն օգտագործում են նախորդների անունները։

## Ամեն notebook-ի սկիզբը

Նոր բան տեղադրել պետք չէ. գրադարանները նույնն են, ինչ Practice 03-ում։ Notebook-ում ընտրիր `.venv` kernel-ը։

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

Բեռնիր օրինակների տվյալները։ Քո նախագծում դրա փոխարեն բեռնիր քո ֆայլը։

```python
df = pd.read_csv("data/deliveries.csv")
```

Սյունակները՝ `distance_km`, `items` (ճաշատեսակների քանակը), `rain` (1 = անձրև էր գալիս), `hour` (10-ից 23), `minutes` (քանի րոպե տևեց առաքումը) և `late` (1 = 40 րոպեից ավելի. այդքան է խոստանում հավելվածը)։

## Բառեր, որոնք պետք կգան

| Բառ | Ինչ է նշանակում | Մեր օրինակում |
|---|---|---|
| կշիռ (weight) w | որքանով է մեծանում պատասխանը, երբ հատկանիշը մեծանում է 1-ով | րոպե՝ ամեն կմ-ի համար |
| շեղում (bias) b | պատասխանը, երբ բոլոր հատկանիշները 0 են | րոպեներ 0 կմ-ի դեպքում |
| մնացորդ (residual) | իրական արժեքը հանած մոդելի պատասխանը | դրական = մոդելը քիչ ասաց |
| MSE | մնացորդների քառակուսիների միջինը՝ գծային ռեգրեսիայի կորստի ֆունկցիան (cost) | րոպեների քառակուսիով |
| RMSE | MSE-ի քառակուսի արմատը՝ սովորական սխալը y-ի միավորներով | մոտ 7 րոպե |
| R² | 1 = կատարյալ, 0 = նույնքան լավ, որքան միշտ միջինն ասելը | 0.66 |
| learning rate | գրադիենտային վայրէջքի (gradient descent) մեկ քայլի չափը | 0.01 |
| հավանականություն (probability) p | 1-ին դասի շանսը՝ 0-ից 1 | ուշանալու շանսը |
| odds (շանսերի հարաբերություն) | p / (1 - p) | p = 0.75-ը տալիս է odds = 3 (3-ը 1-ի դեմ) |
| log loss | լոգիստիկ ռեգրեսիայի կորստի ֆունկցիան՝ փոքր = լավ հավանականություններ | 0.36 |
| շեմ (threshold) | p-ն, որից սկսած ասում ենք «1-ին դաս» | լռելյայն 0.5 |

## Գծային ռեգրեսիա՝ 4 քայլով

**1. Ընտրիր X-ը և y-ը։** X-ը աղյուսակ է. `df[...]`-ին տուր սյունակների անունների **ցուցակ** (list)։ y-ը մեկ սյունակ է։

```python
X = df[["distance_km"]]
y = df["minutes"]
```

**2. Տողերը բաժանիր train-ի և test-ի։** Այստեղ `stratify` պետք չէ. պիտակը թիվ է, ոչ թե դաս։

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42)
```

**3. Սովորեցրու մոդելը train-ի վրա (fit) և կարդա ուղիղը։**

```python
model = LinearRegression()
model.fit(X_train, y_train)
w = model.coef_[0]          # weight: minutes per km
b = model.intercept_        # bias: minutes for 0 km
w, b                        # (3.39, 16.61)
```

Նոր առաքում գուշակելու համար տուր նույն սյունակով աղյուսակ՝

```python
model.predict(pd.DataFrame({"distance_km": [5]}))     # about 33.6 minutes
```

**4. Ստուգիր test-ի վրա։** Notebook-ը ցույց է տալիս միայն բջջի վերջին տողի արժեքը, դրա համար երկուսի համար էլ օգտագործում ենք `print`։

```python
print(model.score(X_test, y_test))                              # R², 0.66
print(root_mean_squared_error(y_test, model.predict(X_test)))   # RMSE, 6.9 min
```

Միշտ համեմատիր **baseline**-ի հետ՝ «մոդել», որը միշտ ասում է train-ի միջինը։

```python
baseline = np.full(len(y_test), y_train.mean())
root_mean_squared_error(y_test, baseline)                 # 11.9 minutes
```

Մեր մոդելի սովորական սխալը 6.9 րոպե է՝ 11.9-ի փոխարեն։ Ուղիղը գծիր կետերի վրա՝

```python
d = np.linspace(0, 10, 100)
fig, ax = plt.subplots(figsize=(7, 3.5))
sns.scatterplot(data=df, x="distance_km", y="minutes", s=15, ax=ax)
ax.plot(d, w * d + b, color="red", label="the line")
ax.set(title="Every extra km adds about 3.4 minutes",
       xlabel="distance (km)", ylabel="delivery time (minutes)")
ax.legend()
```

Արդյունքը՝

![the line on the points](img/01_line.png)

## Գրադիենտային վայրէջք՝ ձեռքով

Գրադիենտային վայրէջքը w-ն և b-ն գտնում է՝ կորստի ֆունկցիայով (MSE) իջնելով ներքև. սկսիր w = 0-ից և b = 0-ից և արա շատ փոքր քայլեր թեքության հակառակ ուղղությամբ։ Կորստի ֆունկցիայի թեքությունը w-ի համար 2 × mean(error × x) է, b-ի համար՝ 2 × mean(error)։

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

Ֆունկցիային տուր numpy զանգվածներ (`.to_numpy()`) և `lr` learning rate-ը՝

```python
x_np = df["distance_km"].to_numpy()
y_np = df["minutes"].to_numpy()
w_gd, b_gd, costs = gradient_descent(x_np, y_np, lr=0.01, steps=2000)
w_gd, b_gd                                  # (3.42, 16.46)
```

Ստուգիր `LinearRegression`-ով՝ նույն տողերի վրա։ Այստեղ դրանք բոլոր 400 տողերն են, դրա համար թվերը մի փոքր տարբերվում են վերևի մոդելից, որը սովորել է միայն train-ի 300 տողից՝

```python
full = LinearRegression().fit(df[["distance_km"]], df["minutes"])
full.coef_[0], full.intercept_              # (3.42, 16.46): the same line
```

Գծիր կորստի ֆունկցիան ամեն քայլից հետո՝

```python
fig, ax = plt.subplots(figsize=(7, 3))
ax.plot(costs)
ax.set(title="The cost falls fast, then stays flat: the walk has arrived",
       xlabel="step", ylabel="cost (MSE), log scale", yscale="log")
```

Արդյունքը՝

![cost after every step](img/02_cost.png)

Երբ վայրէջքը տեղ է հասել, կորստի ֆունկցիան այլևս չի նվազում. `costs[-1]`-ը գրեթե նույնն է, ինչ `costs[-100]`-ը։

## Մնացորդներ՝ որտե՞ղ է մոդելը սխալվում

```python
test = df.loc[X_test.index].copy()
test["residual"] = y_test - model.predict(X_test)        # true minus guess
test.groupby("rain")["residual"].mean()                   # dry -2.2, rain +5.6
```

Դրական մնացորդը նշանակում է, որ մոդելը **քիչ** ասաց։ Մեր մոդելը գիտի միայն հեռավորությունը, դրա համար անձրևոտ օրերին այն ասում է մոտ 5 րոպե պակաս։ Հատկանիշը (feature), որը մոդելում չկա, հաճախ երևում է մնացորդներում։

## Շատ հատկանիշներ՝ նախ scaling, հետո կարդա կշիռները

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

- `model[-1]`-ը pipeline-ի վերջին մասն է՝ ինքը ռեգրեսիան։
- `StandardScaler`-ից հետո ամեն հատկանիշի միջինը 0 է, և ցրվածությունը նույնն է։ Դրա համար կշիռը նշանակում է՝ **քանի րոպե ավելի, երբ հատկանիշը մեծանում է մեկ սովորական քայլով** (մեկ ստանդարտ շեղումով)։ Հիմա կշիռները կարելի է համեմատել. ամենակարևորը հեռավորությունն է (9.0), հետո անձրևը (3.8) և ճաշատեսակների քանակը (2.9)։
- Առանց scaling-ի կշիռը կախված է չափման միավորից. րոպե՝ ամեն կմ-ի համար և րոպե՝ ամեն մետրի համար, շատ տարբեր թվեր են։

## Բազմանդամային հատկանիշներ՝ ընտրում ենք աստիճանը

`PolynomialFeatures(degree)`-ը նոր սյունակներ է ավելացնում՝ հատկանիշների քառակուսիներ, խորանարդներ և արտադրյալներ (օրինակ՝ distance × rain)։ Մոդելը մնում է գծային ռեգրեսիա, բայց հիմա կարող է կորեր գծել։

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

- Երկրորդ `StandardScaler`-ը նոր սյունակները բերում է նույն մասշտաբի (խորանարդը կարող է հսկայական լինել)։
- `model[1]`-ը pipeline-ի երկրորդ մասն է՝ `PolynomialFeatures`-ը։ `fit`-ից հետո այն գիտի, թե քանի սյունակ է ստեղծել։

```python
fig, ax = plt.subplots(figsize=(7, 3))
sns.lineplot(data=results, x="degree", y="train", marker="o", label="train", ax=ax)
sns.lineplot(data=results, x="degree", y="cv", marker="o",
             label="cross-validation", ax=ax)
ax.set(title="Degree 3 is best, degree 5 memorises the train set",
       xlabel="degree", ylabel="R²", ylim=(0.5, 1))
ax.set_xticks(results["degree"])
```

Արդյունքը՝

![R² for different degrees](img/03_choose_degree.png)

Train-ի R²-ը աստիճանի հետ միշտ աճում է։ Նայիր cross-validation-ին. այն լավագույնն է 3-րդ աստիճանում (0.85) և ընկնում է 5-րդ աստիճանում (0.59՝ 126 սյունակ ընդամենը 300 տողի համար)։ Սա **գերուսուցում (overfitting)** է. մոդելն անգիր է անում train-ի տողերի աղմուկը և նոր տողերի վրա ավելի վատ է աշխատում։ Եթե երկու աստիճաններ գրեթե նույնքան լավն են (տարբերությունը 0.01-ից փոքր է), վերցրու փոքրը։ Test-ն օգտագործիր միայն մեկ անգամ՝ վերջնական մոդելի համար։

## Ridge և Lasso՝ ընտրում ենք alpha-ն

Ridge-ը կորստի ֆունկցիային ավելացնում է տուգանք (penalty) մեծ կշիռների համար՝ MSE + alpha × (կշիռների քառակուսիների գումարը)։ Որքան մեծ է alpha-ն, այնքան փոքր ու հանգիստ են կշիռները։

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

Արդյունքը՝

![R² for different alphas](img/04_choose_alpha.png)

alpha = 10-ի դեպքում 5-րդ աստիճանի cross-validation R²-ը 0.83 է (0.59-ի փոխարեն), իսկ ամենամեծ կշիռը 10.7-ից իջնում է 4.0-ի։ Եթե մի քանի alpha գրեթե նույնքան լավն են (տարբերությունը 0.01-ից փոքր է), վերցրու **ամենամեծը**. դա ամենահանգիստ մոդելն է։

Lasso՝ կորստի ֆունկցիա = MSE + alpha × (կշիռների մոդուլների գումարը, այսինքն՝ առանց նշանի)։ Այն շատ կշիռներ դարձնում է ուղիղ 0։ Նրա alpha-ն ընտրիր նույն ցիկլով։ Այստեղ վերցնում ենք alpha = 0.1՝

```python
model = make_pipeline(StandardScaler(), PolynomialFeatures(5),
                      StandardScaler(), Lasso(alpha=0.1, max_iter=5000))
model.fit(X_train, y_train)
(model[-1].coef_ == 0).sum()            # 92 of 126 weights are exactly 0
```

`max_iter=5000`՝ Lasso-ն էլ է իջնում քայլ առ քայլ։ Ավելի շատ քայլերը վերացնում են `ConvergenceWarning`-ը։

## Լոգիստիկ ռեգրեսիա

Պիտակն այժմ 0 կամ 1 է՝ `late`։ Լոգիստիկ ռեգրեսիան հաշվում է z = w · x + b՝ ուղղի նման, և z-ը սիգմոիդով (sigmoid) վերածում է հավանականության՝ p = 1 / (1 + e^(-z))։ Բաժանելիս նորից օգտագործում ենք `stratify=y`, ինչպես Practice 03-ում։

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

Մոդելի տված և ձեռքով հաշված հավանականությունները՝

```python
p = model.predict_proba(X_test)[:, 1]     # column 1 = chance of class 1 (late)

def sigmoid(z):
    return 1 / (1 + np.exp(-z))

sigmoid(w * 8 + b)                        # 8 km: chance 0.67 to be late
```

Ինչպես կարդալ w-ն և b-ն՝

- e^w = `np.exp(w)` = 2.29՝ ամեն լրացուցիչ կմ ուշանալու **odds**-ը բազմապատկում է 2.29-ով։
- σ(b) = `sigmoid(b)`-ն շանսն է, երբ x = 0։
- Մոդելն ասում է 50/50 այնտեղ, որտեղ w · x + b = 0, այսինքն՝ x = -b / w = 7.1 կմ-ի դեպքում։ Սա **որոշման սահմանն** է (decision boundary)։

Որքա՞ն լավն է մոդելը

```python
print(model.score(X_test, y_test))                              # accuracy 0.80
print(y_test.value_counts(normalize=True).max())                # baseline 0.69
print(log_loss(y_test, p))                                      # 0.36
# baseline: always the share of late deliveries in train
print(log_loss(y_test, np.full(len(y_test), y_train.mean())))   # 0.62
```

Log loss-ը դասախոսության կորստի ֆունկցիան է. որքան փոքր, այնքան լավ։ Նրան տուր `p` հավանականությունները, ոչ թե `predict`-ի դասերը։ Կորը գծիր ամեն կմ-ի համար ուշացած առաքումների իրական բաժնի հետ միասին (հեռավորությունը կլորացված է մինչև ամբողջ կմ)՝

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

Արդյունքը՝

![the sigmoid on the real shares](img/05_sigmoid.png)

## Լոգիստիկ ռեգրեսիա՝ շեմը

`model.predict`-ը ասում է 1, երբ p ≥ 0.5։ Կարող ես ընտրել ուրիշ շեմ (threshold). 0.5-ի դեպքում կստանաս նույն պատասխանները, ինչ `model.predict(X_test)`-ը՝

```python
guess = (p >= 0.3).astype(int)
pd.crosstab(y_test, guess, rownames=["true"], colnames=["guess"])
```

Տողերն իրական պատասխաններն են, սյունակները՝ մոդելի պատասխանները։ 0.5 շեմի դեպքում մոդելը test-ի 31 ուշացած առաքումներից բռնում է 19-ը և տալիս է 8 կեղծ ահազանգ (false alarm)։ 0.3-ի դեպքում բռնում է 28-ը և տալիս է 16 կեղծ ահազանգ։ Ավելի ցածր շեմը 1-ին դասից ավելի շատ է բռնում, բայց ավելի շատ կեղծ ահազանգ է տալիս։ Թե որն է ավելի լավ, կախված է նրանից, թե ինչ արժե ամեն սխալը։

## Լոգիստիկ ռեգրեսիա՝ որոշման սահմանը

Երկու հատկանիշի դեպքում մոդելն ասում է 50/50 w1 · x1 + w2 · x2 + b = 0 ուղղի վրա։ Ուրեմն ուղիղը x2 = -(w1 · x1 + b) / w2 է։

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

Արդյունքը՝

![the decision boundary](img/06_boundary.png)

Ուղղից վերև և աջ մոդելն ասում է «կուշանա» (p-ն 0.5-ից մեծ է), ներքև և ձախ՝ «ժամանակին»։

## Գծայի՞ն, թե՞ լոգիստիկ

| | Գծային ռեգրեսիա | Լոգիստիկ ռեգրեսիա |
|---|---|---|
| Պիտակ | թիվ | 0 կամ 1 |
| Մոդելի պատասխանը | w · x + b | sigmoid(w · x + b), հավանականություն |
| Կորստի ֆունկցիա, որը fit-ը փոքրացնում է | MSE | log loss |
| Ստուգում | R², RMSE | accuracy, log loss |
| Baseline | միշտ train-ի միջինը | միշտ ամենահաճախ հանդիպող դասը |
| Բաժանում | առանց stratify | stratify=y |

## Եթե ինչ-որ բան այն չէ

- `Expected a 2-dimensional container` կամ `Expected 2D array, got 1D array`՝ X-ը պետք է աղյուսակ լինի։ Գրիր `df[["distance_km"]]`՝ կրկնակի փակագծերով։
- `Input X contains NaN`՝ կան բաց թողնված արժեքներ։ Գտիր դրանք `df.isna().sum()`-ով և որոշիր, թե ինչ անել, մինչև բաժանելը։
- `RuntimeWarning: overflow`, կամ գրադիենտային վայրէջքում թվերը դառնում են `nan` կամ `inf`՝ վայրէջքը «պայթեց»։ Քայլերը չափազանց մեծ են x-ի թվերի համար։
- `Lasso`-ն կամ `LogisticRegression`-ը տալիս է `ConvergenceWarning`. վայրէջքը չի ավարտվել։ Ավելացրու `max_iter=5000`։
- Փոքր alpha-ի դեպքում `Ridge`-ը տալիս է `LinAlgWarning`. թվերը դժվար է ճշգրիտ հաշվել։ Սա միայն նախազգուշացում է, արդյունքը կա։
- R²-ը 0-ից փոքր է՝ մոդելն ավելի վատն է, քան միշտ միջինն ասելը։ Cross-validation-ում սա հաճախ նշանակում է չափազանց բարձր աստիճան։
- `log_loss`-ը շատ մեծ է (օրինակ՝ 10)՝ նրան տվել ես `predict`-ի դասերը, ոչ թե `predict_proba`-ի հավանականությունները։
- Բջջում երկու տող արդյունք կա, բայց երևում է միայն մեկ թիվ. notebook-ը ցույց է տալիս միայն վերջին տողի արժեքը։ Մյուս տողերը դիր `print(...)`-ի մեջ։
- Թվերդ տարբերվում են կողքինիդ թվերից. ստուգիր `random_state=42`-ը, `stratify`-ը (միայն դասակարգման համար), հատկանիշները և տվյալների մաքրումը։
