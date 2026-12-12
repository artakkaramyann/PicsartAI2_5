# Шпаргалка по scikit-learn: KNN и деревья решений (decision tree)

Держи эти страницы открытыми, пока работаешь над проектами. Все примеры используют файл `data/workouts.csv` из этой папки: 600 выдуманных тренировок, которые записали смарт-часы. Вопрос такой: **может ли модель угадать вид тренировки (ходьба, бег, велосипед или футбол) по числам?**

**В твоём проекте** используй свой файл и свои названия колонок. Чтобы попробовать примеры, создай новый ноутбук в этой папке (`01_sklearn_basics`, рядом с `data/`) и копируй блоки по порядку: следующие блоки используют имена из предыдущих.

## Установка scikit-learn (один раз)

Открой папку курса `PicsartAI2_5` в VS Code и открой терминал. Проверь, что в начале строки видно `(.venv)`, и выполни:

```bash
python -m pip install -r Practice_03/student/requirements.txt
```

В Python библиотека называется `sklearn`, а не `scikit-learn`. В ноутбуке выбери ядро `.venv`, как в Practice 02.

## Начало каждого ноутбука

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

## Слова, которые нужно знать

| Слово | Что значит | В нашем примере |
|---|---|---|
| признаки (features), X | колонки, на которые смотрит модель | скорость, шаги и так далее |
| метка (label), y | колонка, которую хотим угадать | вид тренировки |
| train set | строки, на которых учится модель | 450 тренировок |
| test set | новые строки, только для проверки | 150 тренировок |
| accuracy | доля правильных ответов | 0.9 = 90% правильных |
| baseline | accuracy, если всегда говорить самую частую метку | около 0.25 |

## Рецепт: любая модель = 4 шага

**1. Выбери X и y.** X это таблица: передай в `df[...]` **список** названий колонок. y это одна колонка.

```python
features = ["duration_min", "avg_speed_kmh", "avg_heart_rate", "steps"]
X = df[features]
y = df["workout"]
```

**2. Разбей строки на train и test.**

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42, stratify=y)
```

- `test_size=0.25`: четверть строк уходит в test.
- `random_state=42`: разбиение случайное, но каждый раз одинаковое. Поставь 42, и получишь те же числа, что и одногруппники.
- `stratify=y`: в train и test одинаковое соотношение меток.

**3. Создай модель и обучи её на train.**

```python
knn = KNeighborsClassifier(n_neighbors=5)
knn.fit(X_train, y_train)
```

**4. Проверь её на test.**

```python
knn.score(X_test, y_test)                      # 0.6
```

`score` возвращает accuracy. Всегда сравнивай её с **baseline**, то есть с долей самой частой метки:

```python
y_test.value_counts(normalize=True).max()      # about 0.25
```

Наша модель лучше baseline, но ошибается в 4 случаях из 10. В следующем разделе это исправим.

## Масштабирование (scaling): дай каждому признаку честный шанс

KNN считает расстояния. `steps` измеряется в тысячах, а `avg_speed_kmh` около 10, поэтому без обработки расстояние зависит почти только от шагов. `StandardScaler` приводит все признаки к одному масштабу: он вычитает среднее и делит на стандартное отклонение (standard deviation, типичный разброс).

```python
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)   # learn from train, then scale it
X_test_scaled = scaler.transform(X_test)         # only scale: never fit on test

knn = KNeighborsClassifier(n_neighbors=5)
knn.fit(X_train_scaled, y_train)
knn.score(X_test_scaled, y_test)                 # 0.973
```

Те же данные, та же модель, но 97% вместо 60%. Дереву решений масштабирование **не** нужно.

## Угадываем одну новую строку и смотрим её соседей

```python
new = pd.DataFrame({"duration_min": [40], "avg_speed_kmh": [9.5],
                    "avg_heart_rate": [150], "steps": [6200]})
new_scaled = scaler.transform(new)

print(knn.predict(new_scaled))         # the guess: ['Running']
print(knn.classes_)                    # the order of the labels
print(knn.predict_proba(new_scaled))   # share of votes for each label, in this order
```

Какие 5 тренировок самые близкие?

```python
distances, positions = knn.kneighbors(new_scaled)
df.loc[X_train.index[positions[0]]]
```

- В новой строке должны быть те же колонки в том же порядке, что и в X. И масштабировать её надо тем же scaler.
- `distances`: насколько далеко каждый сосед. `positions`: какие это строки в train (0 = первая строка).
- Последняя строка превращает эти номера в индексы строк `df` и показывает сами строки. Чтобы увидеть только виды тренировок: `y_train.iloc[positions[0]]`.
- Твоя строка уже есть в данных, на которых обучалась модель? Тогда её ближайший сосед она сама (расстояние 0). Чтобы получить 5 других, попроси 6: добавь `n_neighbors=6` внутрь `kneighbors(...)`.

## Pipeline: scaler и модель в одном объекте

Короткий путь: scaler и модель становятся одним объектом, и обучаешь ты его один раз.

```python
model = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=5))
model.fit(X_train, y_train)
model.score(X_test, y_test)          # 0.973, same as before
```

Передай ему исходные `X_train` и `X_test`. Он сам их масштабирует и никогда не обучает scaler на test.

## Выбираем k через cross-validation

Не выбирай k по test: он нужен только для последней проверки. Используй 5-fold cross-validation на train: train делится на 5 частей, каждая часть по очереди служит для проверки, пока модель учится на остальных 4, и мы берём среднее из 5 оценок.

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

Результат:

![accuracy для разных k](img/01_choose_k.png)

Смотри на линию cross-validation, а не на линию train: при k = 1 accuracy на train всегда (почти) 100%, потому что каждая точка сама себе сосед. Если несколько значений k почти одинаково хороши (отличаются меньше чем на 0.01), подойдёт любое из них.

## Какие метки модель путает?

```python
model = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=9))
model.fit(X_train, y_train)
pd.crosstab(y_test, model.predict(X_test), rownames=["true"], colnames=["guess"])
```

В строках настоящие метки, в столбцах ответы модели. Числа на диагонали это правильные ответы, все остальные это ошибки.

## Дерево решений (decision tree)

Тот же рецепт, меняется только модель. Масштабирование не нужно.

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

Результат:

![дерево решений](img/02_tree.png)

Как читать один блок:

- **первая строка:** вопрос. Ответ «да» ведёт **налево**, «нет» — **направо**. У самых нижних блоков вопроса нет: это листья (leaves).
- `gini`: насколько группа перемешана. 0 = в группе только одна метка.
- `samples`: сколько строк train попало в блок.
- `value`: сколько строк (или какая доля) каждой метки, в порядке `tree.classes_`.
- `class`: самая частая метка. В листе это и есть ответ модели.

Посмотри на второй лист слева: там вместе 113 тренировок по футболу и 109 по бегу, поэтому это дерево никогда не отвечает «бег». Ещё один вопрос помогает: при `max_depth=3` accuracy на test равна 0.887.

`max_depth` это наибольшее число вопросов подряд. Без ограничения (`max_depth=None`) дерево запоминает train наизусть. На настоящих, грязных данных это часто значит больше ошибок на новых строках (наши выдуманные тренировки такие чистые, что здесь это не мешает). Подбирай `max_depth` тем же циклом, что и для k. Поменяй три вещи: список значений (например, 1, 2, 3, 5, 8, 12), модель (`DecisionTreeClassifier(max_depth=depth, random_state=42)`, без scaler) и названия в `rows` и на графике.

## KNN или дерево?

| | KNN | Дерево решений |
|---|---|---|
| Как угадывает | спрашивает k самых похожих строк | задаёт несколько вопросов «да/нет» |
| Нужно масштабирование? | да, если единицы измерения разные | нет |
| Слишком простая модель, когда | k очень большое | max_depth очень маленький |
| Запоминает train наизусть, когда | k = 1 | max_depth без ограничения |
| Как объяснить ответ? | покажи соседей | покажи путь |

## Что делать, если что-то пошло не так

- `ModuleNotFoundError: No module named 'sklearn'`: установи библиотеку (см. первый раздел) и проверь, что ноутбук использует ядро `.venv`.
- `Input X contains NaN`: в данных есть пропуски. Найди их через `df.isna().sum()` и реши, что с ними делать, до разбиения на train и test.
- `could not convert string to float`: в X попала текстовая колонка. Оставь в `features` только числовые колонки.
- `Expected a 2-dimensional container` или `Expected 2D array, got 1D array`: X должен быть таблицей. Пиши `df[["steps"]]` с двойными скобками, а не `df["steps"]`.
- `The feature names should match those that were passed during fit`: у новой строки другие колонки или другой порядок. Используй `new[features]`.
- Accuracy близка к baseline у KNN: ты забыл масштабировать?
- Accuracy ровно 1.0: посмотри на признаки. Может быть, метка или колонка, сделанная из неё, попала в X.
- Твои числа отличаются от чисел соседа по парте: проверь `random_state=42`, `stratify=y` и список признаков.
