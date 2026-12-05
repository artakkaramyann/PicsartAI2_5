# Шпаргалка по графикам: matplotlib + seaborn

Держи эти страницы открытыми, пока работаешь над проектами. Все примеры используют файл `data/basketball_players.csv` из этой папки (выдуманные игроки, одна строка = один игрок в одном сезоне). Значения колонок смотри в `data/SOURCE.md`.

**В твоём проекте** используй свой файл и свои названия колонок. Код ниже показывает шаблоны; `points`, `position` и заголовки — это только примеры.

## Начало каждого ноутбука (notebook)

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

sns.set_theme(style="whitegrid")
df = pd.read_csv("data/basketball_players.csv")
```

## Рецепт: один график = 3 шага

```python
fig, ax = plt.subplots(figsize=(7, 3))        # 1. an empty plot (width, height)
sns.histplot(data=df, x="points", ax=ax)      # 2. draw: data + column names
ax.set(title="The finding in a few words",     # 3. describe it
       xlabel="name (unit)", ylabel="name (unit)")
```

- `fig` — это вся картинка, `ax` — один график внутри неё. Пиши `ax=ax`, чтобы seaborn рисовал на этом графике.
- В ноутбуке график появляется в конце ячейки. Делай **один график на ячейку**.
- Названия колонок пиши в кавычках: `x="points"`, а не `x=points`.
- Заголовок пиши **после того**, как посмотришь на график: он должен говорить, что ты видишь.

## Какой график для какого вопроса?

| Вопрос | График | Функция seaborn |
|---|---|---|
| Какие значения принимает одно число? | гистограмма (histogram) | histplot |
| Сколько строк в каждой категории? | countplot | countplot |
| Отличается ли число между группами? | боксплот (box plot) | boxplot |
| Связаны ли два числа между собой? | скаттерплот (scatter plot) | scatterplot |
| Как что-то меняется со временем? | линейный график (line plot) | lineplot |
| Кто лучший / самый большой? | отсортированная столбчатая диаграмма (bar plot) | barplot |
| Какие числовые колонки меняются вместе? | тепловая карта (heatmap) | heatmap |

## Гистограмма (histogram): одно число

```python
fig, ax = plt.subplots(figsize=(7, 3))
sns.histplot(data=df, x="points", binwidth=2, ax=ax)
ax.set(title="Most players score 5-20 points, one scores over 30",
       xlabel="points per game", ylabel="number of rows")
```

![гистограмма](img/01_histplot.png)

`binwidth=2` задаёт ширину одного столбика; `bins=30` задаёт количество столбиков. Попробуй несколько значений: картинка может сильно меняться.

## Countplot: одна категория

```python
fig, ax = plt.subplots(figsize=(7, 3))
order = df["position"].value_counts().index
sns.countplot(data=df, x="position", order=order, ax=ax)
ax.set(title="Guard is the most common position",
       xlabel="position", ylabel="number of rows")
```

![countplot](img/02_countplot.png)

`order=` ставит столбики в нужном порядке, здесь — от самого большого к самому маленькому.

## Боксплот (box plot): число по группам

```python
fig, ax = plt.subplots(figsize=(7, 3))
sns.boxplot(data=df, x="position", y="height_cm",
            order=["Guard", "Forward", "Center"], ax=ax)
ax.set(title="Centers are the tallest players",
       xlabel="position", ylabel="height (cm)")
```

![боксплот](img/03_boxplot.png)

Линия внутри ящика — это медиана (median): значение посередине, если отсортировать все числа. В ящике лежит средняя половина значений. Линии над и под ящиком называются «усами» (whiskers), а отдельные точки за их пределами — это выбросы (outliers), то есть необычные значения.

## Скаттерплот (scatter plot): два числа

```python
fig, ax = plt.subplots(figsize=(7, 3.5))
sns.scatterplot(data=df, x="height_cm", y="rebounds", hue="position", ax=ax)
ax.set(title="Taller players get more rebounds",
       xlabel="height (cm)", ylabel="rebounds per game")
```

![скаттерплот](img/04_scatterplot.png)

`hue="position"` даёт каждой группе свой цвет и добавляет легенду (legend). Много точек лежит друг на друге? Добавь `alpha=0.3`, чтобы сделать их полупрозрачными.

Чтобы описать связь одним числом, посчитай корреляцию (correlation): `df["height_cm"].corr(df["rebounds"])`. Оно лежит между -1 и 1: около 1 = оба растут вместе, около -1 = один растёт, другой падает, около 0 = явной связи нет.

## Линейный график (line plot): изменение во времени

```python
by_season = df.groupby("season")["three_pa"].mean()
fig, ax = plt.subplots(figsize=(7, 3))
sns.lineplot(x=by_season.index, y=by_season.values, marker="o", ax=ax)
ax.set(title="Players shoot more three-pointers every season",
       xlabel="season", ylabel="3-point attempts per game")
```

![линейный график](img/05_lineplot.png)

Сначала сделай одно число на каждый год через `groupby`, а потом рисуй. Если нарисовать сырые строки, получится беспорядочный зигзаг.

Чтобы нарисовать **сколько строк** приходится на каждый год, меняется только первая строка:

```python
per_season = df["season"].value_counts().sort_index()
fig, ax = plt.subplots(figsize=(7, 3))
sns.lineplot(x=per_season.index, y=per_season.values, marker="o", ax=ax)
```

Дата у тебя записана текстом? Сначала сделай колонку с годом: `df["year"] = pd.to_datetime(df["date"]).dt.year`.

## Столбчатая диаграмма (bar plot): топ-10

```python
top = df.groupby("player")["points"].mean().sort_values(ascending=False).head(10)
fig, ax = plt.subplots(figsize=(7, 3.5))
sns.barplot(x=top.values, y=top.index, ax=ax)
ax.set(title="D. Varga scores about twice as much as anyone else",
       xlabel="average points per game", ylabel="")
```

![столбчатая диаграмма, топ-10](img/06_barplot_top.png)

Первая строка: для каждого игрока берём среднее `points`, сортируем от большего к меньшему и оставляем первые 10. `top.index` — это имена, `top.values` — числа. Имена на оси **y** делают горизонтальные столбики, поэтому длинные имена остаются читаемыми. Для вопроса «у кого больше всего строк» используй в первой строке `df["player"].value_counts().head(10)`.

## Тепловая карта (heatmap): корреляции

```python
cols = ["height_cm", "rebounds", "three_pa", "points"]
fig, ax = plt.subplots(figsize=(6, 4))
sns.heatmap(df[cols].corr(), annot=True, fmt=".2f",
            cmap="vlag", vmin=-1, vmax=1, ax=ax)
ax.set(title="Tall players: more rebounds, fewer three-pointers")
ax.tick_params(axis="y", rotation=0)
```

![тепловая карта](img/07_heatmap.png)

Красный = растут вместе, синий = один растёт, другой падает, белый = связи нет. В `cols` используй только числовые колонки. Последняя строка оставляет подписи строк горизонтальными.

## Два графика рядом

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 3))
sns.histplot(data=df, x="height_cm", binwidth=5, ax=axes[0])
axes[0].set(title="Height of players", xlabel="height (cm)")
sns.boxplot(data=df, x="position", y="rebounds",
            order=["Guard", "Forward", "Center"], ax=axes[1])
axes[1].set(title="Centers get the most rebounds", ylabel="rebounds per game")
fig.tight_layout()
```

![два графика рядом](img/08_side_by_side.png)

`plt.subplots(1, 2)` = 1 строка, 2 графика. `axes[0]` — левый, `axes[1]` — правый. `fig.tight_layout()` не даёт подписям наезжать друг на друга.

## Полезные дополнения

- `hue="column"`: цвет для каждой группы, работает также в `histplot`, `countplot` и `boxplot`.
- Построить только некоторые строки: `recent = df[df["season"] >= 2020]`, затем используй `data=recent`.
- `ax.axvline(20, color="red", linestyle="--")`: вертикальная линия при x = 20 (`axhline` — для горизонтальной).
- `ax.tick_params(axis="x", rotation=45)`: повернуть длинные подписи на оси x.
- `pd.crosstab(df["team"], df["position"])`: таблица, которая считает строки для каждой команды и позиции. Нарисуй её через `sns.heatmap(..., annot=True, fmt="d")`.
- `log_scale=True` в `histplot`: для чисел, где несколько значений очень большие (ось идёт 1, 10, 100, ...).

## Хороший график

- **Одна мысль.** Заголовок говорит, что ты видишь: «Центровые самые высокие», а не «Боксплот роста».
- **Подписи осей с единицами:** «рост (см)», а не `height_cm`.
- **Читаемо:** без наложения подписей и не больше примерно 10 категорий.

## Что делать, если что-то пошло не так

- `KeyError: 'Points'` или `ValueError: Could not interpret value`: название колонки неверное. Проверь `df.columns`: названия чувствительны к регистру (`points`, а не `Points`).
- `NameError: name 'points' is not defined`: забыты кавычки. Пиши `x="points"`, а не `x=points`.
- Тысячи мелких столбиков или беспорядочная линия: нарисованы сырые строки. Сначала сделай сводку через `groupby` или `value_counts`.
- Два графика нарисованы друг на друге: начинай каждый график с собственного `fig, ax = plt.subplots()`.
- Годы выглядят неправильно или отсортированы странно: сделай колонку с годом, `df["year"] = pd.to_datetime(df["date"]).dt.year`.
- `ValueError: could not convert string to float` в `.corr()`: в твоём списке есть текстовая колонка. Оставь только числовые колонки.
