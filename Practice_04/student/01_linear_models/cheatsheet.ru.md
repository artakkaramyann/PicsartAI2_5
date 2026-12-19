# Шпаргалка: линейная и логистическая регрессия

Держи эти страницы открытыми, пока работаешь над проектами. Все примеры используют файл `data/deliveries.csv` из этой папки: 400 выдуманных доставок приложения для заказа еды. Мы задаём два вопроса: **сколько минут займёт доставка?** (число: линейная регрессия) и **опоздает ли она?** (да или нет: логистическая регрессия).

**В твоём проекте** используй свой файл и свои названия колонок. Чтобы попробовать примеры, создай новый ноутбук (notebook) в этой папке (`01_linear_models`, рядом с `data/`) и копируй блоки по порядку: следующие блоки используют имена из предыдущих.

## Начало каждого ноутбука

Ничего нового ставить не нужно: библиотеки те же, что в Practice 03. В ноутбуке выбери ядро (kernel) `.venv`.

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

Загрузи данные примеров. В своём проекте загрузи свой файл.

```python
df = pd.read_csv("data/deliveries.csv")
```

Колонки: `distance_km`, `items` (количество блюд), `rain` (1 = шёл дождь), `hour` (от 10 до 23), `minutes` (сколько минут длилась доставка) и `late` (1 = больше 40 минут, столько приложение обещает).

## Слова, которые нужно знать

| Слово | Что значит | В нашем примере |
|---|---|---|
| вес (weight) w | насколько растёт ответ, когда признак растёт на 1 | минут на км |
| смещение (bias) b | ответ, когда все признаки равны 0 | минут при 0 км |
| остаток (residual) | настоящее значение минус ответ модели | положительный = модель сказала слишком мало |
| MSE | среднее квадратов остатков: функция потерь (cost) линейной регрессии | в минутах в квадрате |
| RMSE | корень из MSE: типичная ошибка в единицах y | около 7 мин |
| R² | 1 = идеально, 0 = так же хорошо, как всегда говорить среднее | 0.66 |
| learning rate | размер одного шага градиентного спуска (gradient descent) | 0.01 |
| вероятность (probability) p | шанс класса 1, от 0 до 1 | шанс опоздать |
| шансы (odds) | p / (1 - p) | p = 0.75 даёт шансы 3 (3 к 1) |
| log loss | функция потерь логистической регрессии: маленькая = хорошие вероятности | 0.36 |
| порог (threshold) | p, начиная с которого говорим «класс 1» | 0.5 по умолчанию |

## Линейная регрессия за 4 шага

**1. Выбери X и y.** X это таблица: передай в `df[...]` **список** названий колонок. y это одна колонка.

```python
X = df[["distance_km"]]
y = df["minutes"]
```

**2. Разбей строки на train и test.** Без `stratify`: метка здесь число, а не класс.

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42)
```

**3. Обучи модель на train и посмотри на прямую.**

```python
model = LinearRegression()
model.fit(X_train, y_train)
w = model.coef_[0]          # weight: minutes per km
b = model.intercept_        # bias: minutes for 0 km
w, b                        # (3.39, 16.61)
```

Чтобы угадать новую доставку, передай таблицу с такой же колонкой:

```python
model.predict(pd.DataFrame({"distance_km": [5]}))     # about 33.6 minutes
```

**4. Проверь на test.** Ноутбук показывает значение только последней строки ячейки, поэтому для обоих используем `print`.

```python
print(model.score(X_test, y_test))                              # R², 0.66
print(root_mean_squared_error(y_test, model.predict(X_test)))   # RMSE, 6.9 min
```

Всегда сравнивай с **baseline**: «моделью», которая всегда говорит среднее по train.

```python
baseline = np.full(len(y_test), y_train.mean())
root_mean_squared_error(y_test, baseline)                 # 11.9 minutes
```

Типичная ошибка нашей модели — 6.9 мин вместо 11.9. Нарисуй прямую поверх точек:

```python
d = np.linspace(0, 10, 100)
fig, ax = plt.subplots(figsize=(7, 3.5))
sns.scatterplot(data=df, x="distance_km", y="minutes", s=15, ax=ax)
ax.plot(d, w * d + b, color="red", label="the line")
ax.set(title="Every extra km adds about 3.4 minutes",
       xlabel="distance (km)", ylabel="delivery time (minutes)")
ax.legend()
```

Результат:

![the line on the points](img/01_line.png)

## Градиентный спуск своими руками

Градиентный спуск находит w и b, спускаясь вниз по функции потерь (MSE): начни с w = 0 и b = 0 и делай много маленьких шагов против наклона. Наклон функции потерь равен 2 × mean(error × x) для w и 2 × mean(error) для b.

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

Передай ему numpy-массивы (`.to_numpy()`) и learning rate `lr`:

```python
x_np = df["distance_km"].to_numpy()
y_np = df["minutes"].to_numpy()
w_gd, b_gd, costs = gradient_descent(x_np, y_np, lr=0.01, steps=2000)
w_gd, b_gd                                  # (3.42, 16.46)
```

Проверь это через `LinearRegression` на тех же строках. Здесь все 400 строк, поэтому числа немного отличаются от модели выше, которая училась только на 300 строках train:

```python
full = LinearRegression().fit(df[["distance_km"]], df["minutes"])
full.coef_[0], full.intercept_              # (3.42, 16.46): the same line
```

Нарисуй функцию потерь после каждого шага:

```python
fig, ax = plt.subplots(figsize=(7, 3))
ax.plot(costs)
ax.set(title="The cost falls fast, then stays flat: the walk has arrived",
       xlabel="step", ylabel="cost (MSE), log scale", yscale="log")
```

Результат:

![cost after every step](img/02_cost.png)

Когда спуск пришёл к цели, функция потерь больше не падает: `costs[-1]` почти такое же, как `costs[-100]`.

## Остатки: где модель ошибается?

```python
test = df.loc[X_test.index].copy()
test["residual"] = y_test - model.predict(X_test)        # true minus guess
test.groupby("rain")["residual"].mean()                   # dry -2.2, rain +5.6
```

Положительный остаток значит, что модель сказала **слишком мало**. Наша модель знает только расстояние, поэтому в дождь она говорит примерно на 5 минут меньше правды. Признак (feature), которого нет в модели, часто видно в остатках.

## Много признаков: масштабируй, потом читай веса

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

- `model[-1]` это последняя часть pipeline: сама регрессия.
- После `StandardScaler` каждый признак имеет среднее 0 и одинаковый разброс. Поэтому вес означает: **на сколько минут больше, когда признак вырастает на один типичный шаг** (одно стандартное отклонение). Теперь веса можно сравнивать: расстояние (9.0) важнее всего, затем дождь (3.8) и число блюд (2.9).
- Без масштабирования вес зависит от единиц измерения: минуты на км и минуты на метр — очень разные числа.

## Полиномиальные признаки: выбираем степень

`PolynomialFeatures(degree)` добавляет новые колонки: квадраты, кубы и произведения признаков (например, distance × rain). Модель всё ещё линейная регрессия, но теперь она может рисовать кривые.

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

- Второй `StandardScaler` приводит новые колонки к одному масштабу (куб может быть огромным).
- `model[1]` это вторая часть pipeline: `PolynomialFeatures`. После `fit` она знает, сколько колонок создала.

```python
fig, ax = plt.subplots(figsize=(7, 3))
sns.lineplot(data=results, x="degree", y="train", marker="o", label="train", ax=ax)
sns.lineplot(data=results, x="degree", y="cv", marker="o",
             label="cross-validation", ax=ax)
ax.set(title="Degree 3 is best, degree 5 memorises the train set",
       xlabel="degree", ylabel="R²", ylim=(0.5, 1))
ax.set_xticks(results["degree"])
```

Результат:

![R² for different degrees](img/03_choose_degree.png)

Train R² всегда растёт вместе со степенью. Посмотри на cross-validation: лучше всего при степени 3 (0.85), а при степени 5 падает до 0.59: 126 колонок всего на 300 строках. Это **переобучение (overfitting)**: модель заучивает шум строк train наизусть и на новых строках справляется хуже. Если две степени почти одинаково хороши (отличаются меньше чем на 0.01), возьми меньшую. Test используй только один раз, для финальной модели.

## Ridge и Lasso: выбираем alpha

Ridge добавляет к функции потерь штраф (penalty) за большие веса: MSE + alpha × (сумма квадратов весов). Чем больше alpha, тем меньше и спокойнее веса.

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

Результат:

![R² for different alphas](img/04_choose_alpha.png)

При alpha = 10 степень 5 получает cross-validation R² 0.83 вместо 0.59, а её самый большой вес уменьшается с 10.7 до 4.0. Если несколько alpha почти одинаково хороши (отличаются меньше чем на 0.01), возьми **самое большое**: модель получится самой спокойной.

Lasso: функция потерь = MSE + alpha × (сумма модулей весов, то есть весов без знака). Он делает многие веса ровно 0. Выбери его alpha тем же циклом. Здесь берём alpha = 0.1:

```python
model = make_pipeline(StandardScaler(), PolynomialFeatures(5),
                      StandardScaler(), Lasso(alpha=0.1, max_iter=5000))
model.fit(X_train, y_train)
(model[-1].coef_ == 0).sum()            # 92 of 126 weights are exactly 0
```

`max_iter=5000`: Lasso тоже идёт вниз шаг за шагом. Больше шагов убирают `ConvergenceWarning`.

## Логистическая регрессия

Метка (label) теперь 0 или 1: `late`. Логистическая регрессия считает z = w · x + b, как прямая, и превращает z в вероятность через сигмоиду (sigmoid): p = 1 / (1 + e^(-z)). При разбиении снова используем `stratify=y`, как в Practice 03.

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

Вероятности от модели и вычисленные вручную:

```python
p = model.predict_proba(X_test)[:, 1]     # column 1 = chance of class 1 (late)

def sigmoid(z):
    return 1 / (1 + np.exp(-z))

sigmoid(w * 8 + b)                        # 8 km: chance 0.67 to be late
```

Как читать w и b:

- e^w = `np.exp(w)` = 2.29: каждый дополнительный км умножает **шансы** опоздать на 2.29.
- σ(b) = `sigmoid(b)` это шанс при x = 0.
- Модель говорит 50/50 там, где w · x + b = 0, то есть при x = -b / w = 7.1 км. Это **граница решения (decision boundary)**.

Насколько модель хороша?

```python
print(model.score(X_test, y_test))                              # accuracy 0.80
print(y_test.value_counts(normalize=True).max())                # baseline 0.69
print(log_loss(y_test, p))                                      # 0.36
# baseline: always the share of late deliveries in train
print(log_loss(y_test, np.full(len(y_test), y_train.mean())))   # 0.62
```

Log loss это функция потерь из лекции: чем меньше, тем лучше. Передай в `log_loss` вероятности `p`, а не классы из `predict`. Нарисуй кривую вместе с реальной долей опоздавших доставок для каждого км (расстояние, округлённое до целых км):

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

Результат:

![the sigmoid on the real shares](img/05_sigmoid.png)

## Логистическая регрессия: порог

`model.predict` ставит 1, когда p ≥ 0.5. Можно выбрать другой порог (threshold). При 0.5 получишь те же ответы, что у `model.predict(X_test)`:

```python
guess = (p >= 0.3).astype(int)
pd.crosstab(y_test, guess, rownames=["true"], colnames=["guess"])
```

Строки — настоящие ответы, столбцы — ответы модели. При пороге 0.5 модель находит 19 из 31 опоздавшей доставки в test и даёт 8 ложных тревог (false alarm). При 0.3 она находит 28 и даёт 16 ложных тревог. Меньший порог ловит больше класса 1, но даёт больше ложных тревог. Что лучше, зависит от того, во что обходится каждая ошибка.

## Логистическая регрессия: граница решения

При двух признаках модель говорит 50/50 на прямой w1 · x1 + w2 · x2 + b = 0. Значит, прямая: x2 = -(w1 · x1 + b) / w2.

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

Результат:

![the decision boundary](img/06_boundary.png)

Выше и правее прямой модель говорит «опоздает» (p больше 0.5), ниже и левее — «вовремя».

## Линейная или логистическая?

| | Линейная регрессия | Логистическая регрессия |
|---|---|---|
| Метка | число | 0 или 1 |
| Ответ модели | w · x + b | sigmoid(w · x + b), вероятность |
| Функция потерь, которую уменьшает fit | MSE | log loss |
| Проверка | R², RMSE | accuracy, log loss |
| Baseline | всегда среднее по train | всегда самый частый класс |
| Разбиение | без stratify | stratify=y |

## Что делать, если что-то пошло не так

- `Expected a 2-dimensional container` или `Expected 2D array, got 1D array`: X должен быть таблицей. Напиши `df[["distance_km"]]` с двойными скобками.
- `Input X contains NaN`: в данных есть пропуски. Найди их через `df.isna().sum()` и реши, что с ними делать, до разбиения.
- `RuntimeWarning: overflow` или числа становятся `nan` или `inf` в градиентном спуске: спуск взорвался. Шаги слишком большие для чисел в x.
- `ConvergenceWarning` от `Lasso` или `LogisticRegression`: спуск не закончился. Добавь `max_iter=5000`.
- `LinAlgWarning` от `Ridge` при маленьком alpha: числа трудно посчитать точно. Это только предупреждение: результат всё равно есть.
- R² ниже 0: модель хуже, чем всегда говорить среднее. В cross-validation это часто значит слишком большую степень.
- `log_loss` очень большой (например, 10): в него попали классы из `predict`, а не вероятности из `predict_proba`.
- В ячейке две строки с результатами, но видно только одно число: ноутбук показывает только значение последней строки. Помести остальные строки в `print(...)`.
- Твои числа не такие, как у соседа: проверь `random_state=42`, `stratify` (только для классификации), признаки и очистку данных.
