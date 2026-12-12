# scikit-learn հուշաթերթ՝ KNN և որոշումների ծառ

Այս էջերը բաց պահիր, քանի դեռ աշխատում ես նախագծերի վրա։ Բոլոր օրինակներն օգտագործում են այս պանակի `data/workouts.csv` ֆայլը՝ խելացի ժամացույցի գրանցած 600 հորինված մարզում։ Հարցն այսպիսին է՝ **կարո՞ղ է մոդելը թվերով գուշակել մարզման տեսակը (քայլք, վազք, հեծանիվ թե ֆուտբոլ)։**

**Քո նախագծում** օգտագործիր քո ֆայլը և քո սյունակների անունները։ Եթե ուզում ես փորձել օրինակները, այս պանակում (`01_sklearn_basics`, `data/`-ի կողքին) ստեղծիր նոր notebook և բլոկները պատճենիր հերթականությամբ. հաջորդ բլոկներն օգտագործում են նախորդների անունները։

## Տեղադրում ենք scikit-learn-ը (մեկ անգամ)

VS Code-ում բացիր դասընթացի `PicsartAI2_5` պանակը և բացիր Terminal-ը։ Ստուգիր, որ տողի սկզբում գրված է `(.venv)`, հետո գործարկիր՝

```bash
python -m pip install -r Practice_03/student/requirements.txt
```

Python-ում գրադարանի անունը `sklearn` է, ոչ թե `scikit-learn`։ Notebook-ում ընտրիր `.venv` kernel-ը, ինչպես Practice 02-ում։

## Ամեն notebook-ի սկիզբը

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

## Բառեր, որոնք պետք կգան

| Բառ | Ինչ է նշանակում | Մեր օրինակում |
|---|---|---|
| features (հատկանիշներ), X | սյունակները, որոնց նայում է մոդելը | արագություն, քայլեր և այլն |
| label (պիտակ), y | սյունակը, որն ուզում ենք գուշակել | մարզման տեսակը |
| train set | տողերը, որոնցից մոդելը սովորում է | 450 մարզում |
| test set | նոր տողեր, միայն ստուգելու համար | 150 մարզում |
| accuracy | ճիշտ պատասխանների բաժինը | 0.9 = 90% ճիշտ |
| baseline | accuracy-ն, եթե միշտ ասես ամենահաճախ հանդիպող պիտակը | մոտ 0.25 |

## Բաղադրատոմս՝ ամեն մոդել = 4 քայլ

**1. Ընտրիր X-ը և y-ը։** X-ը աղյուսակ է. `df[...]`-ին տուր սյունակների անունների **ցուցակ** (list)։ y-ը մեկ սյունակ է։

```python
features = ["duration_min", "avg_speed_kmh", "avg_heart_rate", "steps"]
X = df[features]
y = df["workout"]
```

**2. Տողերը բաժանիր train-ի և test-ի։**

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42, stratify=y)
```

- `test_size=0.25`՝ տողերի մեկ քառորդը գնում է test։
- `random_state=42`՝ բաժանումը պատահական է, բայց ամեն անգամ նույնն է։ Գրիր 42, և թվերդ նույնը կլինեն, ինչ դասընկերներինդ։
- `stratify=y`՝ train-ում և test-ում պիտակների հարաբերակցությունը նույնն է։

**3. Ստեղծիր մոդելը և սովորեցրու train-ի վրա (fit)։**

```python
knn = KNeighborsClassifier(n_neighbors=5)
knn.fit(X_train, y_train)
```

**4. Ստուգիր test-ի վրա։**

```python
knn.score(X_test, y_test)                      # 0.6
```

`score`-ը տալիս է accuracy-ն։ Միշտ համեմատիր այն **baseline**-ի հետ, այսինքն՝ ամենահաճախ հանդիպող պիտակի բաժնի հետ՝

```python
y_test.value_counts(normalize=True).max()      # about 0.25
```

Մեր մոդելը baseline-ից լավն է, բայց 10 դեպքից 4-ում սխալվում է։ Հաջորդ բաժնում դա կուղղենք։

## Scaling՝ ամեն հատկանիշին հավասար հնարավորություն

KNN-ը չափում է հեռավորություններ։ `steps`-ը հազարներով է, իսկ `avg_speed_kmh`-ը՝ մոտ 10, ուստի առանց մշակման հեռավորությունը կախված է գրեթե միայն քայլերից։ `StandardScaler`-ը բոլոր հատկանիշները բերում է նույն սանդղակի (սա էլ հենց scaling-ն է). հանում է միջինը և բաժանում ստանդարտ շեղման վրա (standard deviation, արժեքների սովորական ցրվածությունը)։

```python
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)   # learn from train, then scale it
X_test_scaled = scaler.transform(X_test)         # only scale: never fit on test

knn = KNeighborsClassifier(n_neighbors=5)
knn.fit(X_train_scaled, y_train)
knn.score(X_test_scaled, y_test)                 # 0.973
```

Նույն տվյալները, նույն մոդելը, բայց 60%-ի փոխարեն՝ 97%։ Որոշումների ծառին scaling պետք **չէ**։

## Գուշակում ենք մեկ նոր տող և նայում հարևաններին

```python
new = pd.DataFrame({"duration_min": [40], "avg_speed_kmh": [9.5],
                    "avg_heart_rate": [150], "steps": [6200]})
new_scaled = scaler.transform(new)

print(knn.predict(new_scaled))         # the guess: ['Running']
print(knn.classes_)                    # the order of the labels
print(knn.predict_proba(new_scaled))   # share of votes for each label, in this order
```

Որո՞նք են 5 ամենամոտ մարզումները։

```python
distances, positions = knn.kneighbors(new_scaled)
df.loc[X_train.index[positions[0]]]
```

- Նոր տողում պետք է լինեն նույն սյունակները, նույն հերթականությամբ, ինչ X-ում, և պետք է օգտագործել նույն scaler-ը։
- `distances`՝ որքան հեռու է ամեն հարևանը։ `positions`՝ train-ի որ տողերն են դրանք (0 = առաջին տողը)։
- Վերջին տողը այս համարներով գտնում է `df`-ի համապատասխան տողերը և ցույց տալիս դրանք։ Միայն մարզման տեսակները տեսնելու համար՝ `y_train.iloc[positions[0]]`։
- Քո տողն արդեն կա՞ այն տվյալներում, որոնց վրա մոդելը սովորել է։ Ուրեմն ամենամոտ հարևանը հենց ինքը՝ տողն է (հեռավորությունը 0)։ Որ ստանաս 5 ուրիշ հարևան, խնդրիր 6-ը՝ `kneighbors(...)`-ի մեջ ավելացրու `n_neighbors=6`։

## Pipeline՝ scaler + մոդել մեկ օբյեկտում

Կարճ ճանապարհ. scaler-ը և մոդելը դառնում են մեկ օբյեկտ, և `fit` անում ես մեկ անգամ։

```python
model = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=5))
model.fit(X_train, y_train)
model.score(X_test, y_test)          # 0.973, same as before
```

Տուր նրան սկզբնական `X_train`-ը և `X_test`-ը։ Scaling-ը նա ինքը կանի, և scaler-ը երբեք test-ից չի սովորի։

## Ընտրում ենք k-ն cross-validation-ով

k-ն test-ով մի՛ ընտրիր. test-ը միայն վերջին ստուգման համար է։ Օգտագործիր 5-fold cross-validation train-ի վրա. train-ը բաժանվում է 5 մասի, ամեն մասը մեկ անգամ ծառայում է ստուգման համար, իսկ մոդելն այդ ժամանակ սովորում է մյուս 4-ի վրա։ Վերջում վերցնում ենք 5 արդյունքների միջինը։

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

Արդյունքը՝

![accuracy-ն տարբեր k-երի համար](img/01_choose_k.png)

Նայիր cross-validation-ի գծին, ոչ թե train-ի։ Երբ k = 1, train-ի accuracy-ն միշտ (գրեթե) 100% է, որովհետև ամեն կետ ինքն իր հարևանն է։ Եթե k-ի մի քանի արժեք գրեթե նույնքան լավն են (տարբերությունը 0.01-ից փոքր է), կարող ես ընտրել դրանցից ցանկացածը։

## Ո՞ր պիտակներն է մոդելը շփոթում

```python
model = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=9))
model.fit(X_train, y_train)
pd.crosstab(y_test, model.predict(X_test), rownames=["true"], colnames=["guess"])
```

Տողերը իրական պիտակներն են, սյունակները՝ մոդելի պատասխանները։ Անկյունագծի թվերը ճիշտ պատասխաններն են, մնացած բոլոր թվերը՝ սխալները։

## Որոշումների ծառ (decision tree)

Բաղադրատոմսը նույնն է, փոխվում է միայն մոդելը։ Scaling պետք չէ։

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

Արդյունքը՝

![որոշումների ծառ](img/02_tree.png)

Ինչպես կարդալ մեկ վանդակը՝

- **առաջին տողը**՝ հարցը։ «Այո»-ն գնում է **ձախ**, «ոչ»-ը՝ **աջ**։ Ամենաներքևի վանդակները հարց չունեն. դրանք տերևներն են (leaves)։
- `gini`՝ որքան խառն է խումբը։ 0 = միայն մեկ պիտակ։
- `samples`՝ train-ի քանի տող կա վանդակում։
- `value`՝ ամեն պիտակից քանի տող կա (կամ ինչ բաժին), `tree.classes_`-ի հերթականությամբ։
- `class`՝ ամենահաճախ հանդիպող պիտակը։ Տերևում սա հենց մոդելի պատասխանն է։

Նայիր ձախից երկրորդ տերևին. 113 ֆուտբոլ և 109 վազք միասին են, դրա համար այս ծառը երբեք «վազք» չի պատասխանում։ Եվս մեկ հարցը օգնում է. `max_depth=3`-ով accuracy-ն test-ի վրա 0.887 է։

`max_depth`-ը անընդմեջ տրվող հարցերի առավելագույն քանակն է։ Առանց սահմանափակման (`max_depth=None`) ծառը train-ը անգիր է անում։ Իրական, «կեղտոտ» տվյալների վրա դա հաճախ նշանակում է ավելի շատ սխալ նոր տողերի վրա (մեր հորինված մարզումներն այնքան մաքուր են, որ այստեղ դա չի խանգարում)։ `max_depth`-ը ընտրիր նույն ցիկլով, ինչ k-ն։ Փոխիր երեք բան՝ արժեքների ցուցակը (օրինակ՝ 1, 2, 3, 5, 8, 12), մոդելը (`DecisionTreeClassifier(max_depth=depth, random_state=42)`, առանց scaler-ի) և անունները `rows`-ում ու գրաֆիկում։

## KNN թե՞ ծառ

| | KNN | Որոշումների ծառ |
|---|---|---|
| Ինչպես է գուշակում | հարցնում է k ամենանման տողերին | տալիս է մի քանի «այո/ոչ» հարց |
| Scaling պե՞տք է | այո, եթե չափման միավորները տարբեր են | ոչ |
| Չափազանց պարզ է, երբ | k-ն շատ մեծ է | max_depth-ը շատ փոքր է |
| Train-ը անգիր է անում, երբ | k = 1 | max_depth-ը սահմանափակված չէ |
| Ինչպե՞ս բացատրել պատասխանը | ցույց տուր հարևաններին | ցույց տուր ճանապարհը |

## Եթե ինչ-որ բան այն չէ

- `ModuleNotFoundError: No module named 'sklearn'`՝ տեղադրիր գրադարանը (տես առաջին բաժինը) և ստուգիր, որ notebook-ը օգտագործում է `.venv` kernel-ը։
- `Input X contains NaN`՝ կան բաց թողնված արժեքներ։ Գտիր դրանք `df.isna().sum()`-ով և որոշիր, թե ինչ անել, մինչև տվյալները train-ի և test-ի բաժանելը։
- `could not convert string to float`՝ X-ի մեջ տեքստային սյունակ կա։ `features`-ում թող միայն թվային սյունակները։
- `Expected a 2-dimensional container` կամ `Expected 2D array, got 1D array`՝ X-ը պետք է աղյուսակ լինի։ Գրիր `df[["steps"]]`՝ կրկնակի փակագծերով, ոչ թե `df["steps"]`։
- `The feature names should match those that were passed during fit`՝ նոր տողում ուրիշ սյունակներ են կամ ուրիշ հերթականություն։ Օգտագործիր `new[features]`։
- KNN-ի accuracy-ն մոտ է baseline-ին. չե՞ս մոռացել scaling-ը։
- Accuracy-ն ուղիղ 1.0 է. ստուգիր հատկանիշներդ։ Գուցե X-ի մեջ հենց պիտակն է կամ դրանից ստացված սյունակ։
- Թվերդ տարբերվում են կողքինիդ թվերից. ստուգիր `random_state=42`-ը, `stratify=y`-ը և հատկանիշների ցուցակը։
