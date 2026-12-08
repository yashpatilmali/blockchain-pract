

## Index

| No. | Title of Practical | Software/Tool |
|---|---|---|
| [1](#practical-1) | Study of Data Mining concepts, KDD process, applications, and WEKA interface | WEKA |
| [2](#practical-2) | Perform Exploratory Data Analysis (EDA) on a real-world dataset using Python (summary statistics, missing values, outlier detection) | Python / WEKA |
| [3](#practical-3) | Perform data pre-processing: Handle missing values, duplicate records, and noisy data | Python / WEKA |
| [4](#practical-4) | Visualize multidimensional data using Histograms, Box Plots, Scatter Matrix, Heatmaps, and Correlation Matrix | Python / WEKA |
| [5](#practical-5) | Apply data transformation and normalization techniques (Min-Max, Z-Score) | Python |
| [6](#practical-6) | Create and analyze a multidimensional Data Cube for sales data using SQL/Excel/Python | Excel / Python |
| [7](#practical-7) | Implement Apriori algorithm for frequent itemset generation using market basket dataset | WEKA |
| [8](#practical-8) | Generate Association Rules using Apriori algorithm and analyze Support, Confidence, and Lift | WEKA |

---

## Software Setup

- WEKA 3.8
- Python 3 with Jupyter Notebook or Google Colab
- MS Excel or MySQL (for Practical 6)

Install the Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

To run a Python program, save it as a `.py` file and use `python filename.py`, or paste it into a notebook cell.

---

## Practical 1

### Aim
Study of Data Mining concepts, KDD process, applications, and WEKA interface

### Objective
- To understand data mining and the KDD process.
- To learn where data mining is used.
- To get familiar with WEKA.

### Requirements
- Computer with Windows or Linux
- WEKA 3.8
- `weather.nominal.arff` dataset

### Theory
**Data Mining** means finding useful patterns in a large amount of data.

**KDD (Knowledge Discovery in Databases)** is the full process of turning raw data into knowledge. Data mining is one step of it.

| Step | Meaning |
|---|---|
| 1. Data Cleaning | Remove errors and handle missing values |
| 2. Data Integration | Combine data from different sources |
| 3. Data Selection | Pick only the required data |
| 4. Data Transformation | Convert data into a suitable form |
| 5. Data Mining | Apply algorithms to find patterns |
| 6. Pattern Evaluation | Keep only useful patterns |
| 7. Knowledge Presentation | Show results using reports and graphs |

**Data mining tasks**
- **Classification:** predict a category (spam or not spam)
- **Regression:** predict a number (house price)
- **Clustering:** group similar records (customer groups)
- **Association:** find items that occur together (bread and butter)
- **Outlier detection:** find unusual records (fraud)

**Applications:** retail, banking, healthcare, education and telecom.

**WEKA** (Waikato Environment for Knowledge Analysis) is a free Java-based data mining tool from the University of Waikato, New Zealand.

| Explorer Tab | Use |
|---|---|
| Preprocess | Load and clean data |
| Classify | Classification and regression |
| Cluster | Grouping data |
| Associate | Association rules |
| Select attributes | Find important columns |
| Visualize | View graphs |

### Example
A shop studies its bills and finds that people who buy bread often buy butter. It keeps both items close together to increase sales.

### Procedure
1. Open WEKA and click **Explorer**.
2. In **Preprocess**, click **Open file** and select `weather.nominal.arff` from the WEKA `data` folder.
3. Note the number of instances and attributes.
4. Click each attribute to see its values.
5. Go to **Classify**, click **Choose**, and select **trees > J48**.
6. Select **Use training set** and click **Start**.

### Code
ARFF is the file format used by WEKA.

```
@relation weather.symbolic

@attribute outlook {sunny, overcast, rainy}
@attribute temperature {hot, mild, cool}
@attribute humidity {high, normal}
@attribute windy {TRUE, FALSE}
@attribute play {yes, no}

@data
sunny,hot,high,FALSE,no
sunny,hot,high,TRUE,no
overcast,hot,high,FALSE,yes
rainy,mild,high,FALSE,yes
rainy,cool,normal,FALSE,yes
rainy,cool,normal,TRUE,no
overcast,cool,normal,TRUE,yes
sunny,mild,high,FALSE,no
sunny,cool,normal,FALSE,yes
rainy,mild,normal,FALSE,yes
sunny,mild,normal,TRUE,yes
overcast,mild,high,TRUE,yes
overcast,hot,normal,FALSE,yes
rainy,mild,high,TRUE,no
```

### Result
- Instances: 14, Attributes: 5
- Class `play`: yes = 9, no = 5
- Decision tree:

```
outlook = sunny
|   humidity = high: no (3.0)
|   humidity = normal: yes (2.0)
outlook = overcast: yes (4.0)
outlook = rainy
|   windy = TRUE: no (2.0)
|   windy = FALSE: yes (3.0)
```

### Conclusion
We studied data mining, the KDD process, its applications and the WEKA interface. We also loaded and analyzed a dataset in WEKA.

---

## Practical 2

### Aim
Perform Exploratory Data Analysis (EDA) on a real-world dataset using Python (summary statistics, missing values, outlier detection).

### Objective
- To understand a dataset before mining it.
- To find summary statistics, missing values and outliers.

### Requirements
- Python 3, Jupyter Notebook or Google Colab
- pandas, seaborn, matplotlib
- Titanic dataset (internet is needed the first time)

### Theory
**EDA** means studying data using numbers and graphs to understand it.

- **Summary statistics:** count, mean, median, standard deviation, minimum, maximum
- **Missing values:** empty cells
- **Outliers:** values very far from the rest

**IQR method for outliers**
- Q1 is the 25% value and Q3 is the 75% value
- IQR = Q3 - Q1
- Lower limit = Q1 - 1.5 × IQR
- Upper limit = Q3 + 1.5 × IQR

Any value outside these limits is an outlier.

### Example
Data: 10, 12, 13, 14, 15, 16, 100

Q1 = 12.5, Q3 = 15.5, IQR = 3. The limits are 8 and 20, so **100 is an outlier**.

### Procedure
1. Import the libraries.
2. Load the Titanic dataset.
3. View the first rows and the size of the data.
4. Print summary statistics.
5. Count missing values.
6. Detect outliers using IQR.
7. Draw box plots.

### Code

```python
import seaborn as sns
import matplotlib.pyplot as plt

df = sns.load_dataset("titanic")

print(df.head())
print("Shape:", df.shape)
df.info()

print(df.describe())                  # summary statistics
print(df.isnull().sum())              # missing values
print(df["survived"].value_counts())

# Outlier detection
for col in ["age", "fare"]:
    q1, q3 = df[col].quantile([0.25, 0.75])
    iqr = q3 - q1
    low, high = q1 - 1.5 * iqr, q3 + 1.5 * iqr
    count = ((df[col] < low) | (df[col] > high)).sum()
    print(f"{col}: limits = {low:.2f} to {high:.2f}, outliers = {count}")

df[["age", "fare"]].plot(kind="box", subplots=True)
plt.show()
```

### Result
Rows: 891, Columns: 15

| Statistic | Age | Fare |
|---|---|---|
| Count | 714 | 891 |
| Mean | 29.70 | 32.20 |
| Standard deviation | 14.53 | 49.69 |
| Minimum | 0.42 | 0.00 |
| Median | 28.00 | 14.45 |
| Maximum | 80.00 | 512.33 |
| Outliers | 11 | 116 |

- Missing values: `deck` = 688, `age` = 177, `embarked` = 2, `embark_town` = 2
- Survived = 342, Not survived = 549

### Conclusion
EDA showed that the Titanic data has missing values, mainly in `deck` and `age`, and many outliers in `fare`. These should be handled before data mining.

---

## Practical 3

### Aim
Perform data pre-processing: Handle missing values, duplicate records, and noisy data

### Objective
- To clean raw data so that it is correct and complete.

### Requirements
- Python 3 with pandas and numpy, or WEKA
- Small student dataset (created in the code)

### Theory
Real data is often dirty. **Pre-processing** cleans it before mining.

| Problem | Meaning | Solution |
|---|---|---|
| Missing values | Value is not available | Delete the row, or fill with mean, median or mode |
| Duplicate records | Same row is repeated | Remove extra copies |
| Noisy data | Wrong or random values | Correct invalid values, binning, regression, clustering |

**Binning:** sort the data, divide it into groups (bins), and replace each value with the bin mean.

### Example
Bins: (4, 8, 15), (21, 21, 24), (25, 28, 34)

After smoothing by bin mean: (9, 9, 9), (22, 22, 22), (29, 29, 29)

### Procedure
1. Create the dataset.
2. Check for missing values and duplicates.
3. Remove duplicate rows.
4. Mark impossible marks (above 100 or below 0) as missing.
5. Fill missing numbers with the median and missing text with the mode.
6. Apply binning on a sample list.

**In WEKA:** use the filters `RemoveDuplicates`, `ReplaceMissingValues` and `Discretize`.

### Code

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "Name":  ["Amit", "Neha", "Rahul", "Priya", "Neha", "Sagar", "Pooja"],
    "Age":   [21, 22, np.nan, 20, 22, 21, 23],
    "Marks": [78, 85, 69, np.nan, 85, 500, 74],
    "City":  ["Akola", "Shegaon", "Khamgaon", "Akola", "Shegaon", None, "Akola"],
})
print(df)
print("Missing values:\n", df.isnull().sum())
print("Duplicate rows:", df.duplicated().sum())

# 1. Remove duplicates
df = df.drop_duplicates().reset_index(drop=True)

# 2. Handle noisy data
df.loc[(df["Marks"] < 0) | (df["Marks"] > 100), "Marks"] = np.nan

# 3. Fill missing values
df["Age"] = df["Age"].fillna(df["Age"].median())
df["Marks"] = df["Marks"].fillna(df["Marks"].median())
df["City"] = df["City"].fillna(df["City"].mode()[0])
print("Clean data:\n", df)

# 4. Smoothing by bin means
prices = np.array([4, 8, 15, 21, 21, 24, 25, 28, 34])
bin_means = prices.reshape(3, 3).mean(axis=1)
print(np.repeat(bin_means, 3))
```

### Result
**Before cleaning:** 7 rows, 1 duplicate, 3 missing values, 1 noisy value (500)

**After cleaning:**

| Name | Age | Marks | City |
|---|---|---|---|
| Amit | 21 | 78 | Akola |
| Neha | 22 | 85 | Shegaon |
| Rahul | 21 | 69 | Khamgaon |
| Priya | 20 | 76 | Akola |
| Sagar | 21 | 76 | Akola |
| Pooja | 23 | 74 | Akola |

**Binning output:** `[ 9.  9.  9. 22. 22. 22. 29. 29. 29.]`

### Conclusion
We removed duplicates, corrected noisy data and filled missing values. The dataset is now clean and ready for mining.

---

## Practical 4

### Aim
Visualize multidimensional data using Histograms, Box Plots, Scatter Matrix, Heatmaps, and Correlation Matrix.

### Objective
- To understand patterns and relationships in data using graphs.

### Requirements
- Python 3: pandas, matplotlib, seaborn, scikit-learn
- Iris dataset (150 flowers, 4 measurements, 3 species)

### Theory
**Multidimensional data** has many columns (features).

| Tool | What it shows |
|---|---|
| Histogram | How often values occur |
| Box plot | Median, quartiles, spread and outliers |
| Scatter matrix | Scatter plot of every pair of features |
| Correlation matrix | Table of relationship values between features |
| Heatmap | The same table shown with colours |

**Correlation** ranges from -1 to +1:
- Near **+1:** both values increase together
- Near **-1:** one increases while the other decreases
- Near **0:** no linear relationship

### Example
Study hours and marks usually increase together. This is a positive correlation.

### Procedure
1. Load the Iris dataset.
2. Draw histograms.
3. Draw box plots.
4. Draw the scatter matrix.
5. Calculate the correlation matrix.
6. Draw the heatmap.

**In WEKA:** open `iris.arff` from the `data` folder, click **Visualize All** in the Preprocess tab to see histograms, and open the **Visualize** tab to see the scatter matrix.

### Code

```python
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.datasets import load_iris

iris = load_iris(as_frame=True)
df = iris.frame
df["species"] = df["target"].map(dict(enumerate(iris.target_names)))
df = df.drop(columns="target")

# Histogram
df.hist(figsize=(8, 6), bins=20)
plt.show()

# Box plot
df.plot(kind="box", figsize=(9, 5))
plt.show()

# Scatter matrix
sns.pairplot(df, hue="species")
plt.show()

# Correlation matrix
corr = df.corr(numeric_only=True)
print(corr.round(2))

# Heatmap
sns.heatmap(corr, annot=True, fmt=".2f", cmap="coolwarm")
plt.show()
```

### Result

| | Sepal length | Sepal width | Petal length | Petal width |
|---|---|---|---|---|
| **Sepal length** | 1.00 | -0.12 | 0.87 | 0.82 |
| **Sepal width** | -0.12 | 1.00 | -0.43 | -0.37 |
| **Petal length** | 0.87 | -0.43 | 1.00 | 0.96 |
| **Petal width** | 0.82 | -0.37 | 0.96 | 1.00 |

- Petal length and petal width are very strongly related (0.96).
- Setosa forms a separate group in the scatter matrix.
- Sepal width has a few outliers.

### Conclusion
Graphs make it easy to see distributions, outliers and relationships. Petal features are very useful for telling the species apart.

---

## Practical 5

### Aim
Apply data transformation and normalization techniques (Min-Max, Z-Score)

### Objective
- To bring values with different ranges to a comparable scale.

### Requirements
- Python 3: pandas, scikit-learn

### Theory
**Data transformation** changes data into a form suitable for mining. **Normalization** scales numbers so that large values (salary) do not dominate small values (age).

- **Min-Max:** `x' = (x - min) / (max - min)`, giving values from 0 to 1
- **Z-Score:** `z = (x - mean) / standard deviation`, giving mean 0 and standard deviation 1

| Point | Min-Max | Z-Score |
|---|---|---|
| Range | Fixed (0 to 1) | Not fixed |
| Effect of outliers | High | Comparatively lower |
| Best used when | Minimum and maximum are known | They are unknown, or outliers exist |

### Example
Ages: 20, 30, 40, 50, 60. For age 30:
- Min-Max = (30 - 20) / (60 - 20) = **0.25**
- Mean = 40, SD = 14.14, so Z = (30 - 40) / 14.14 = **-0.71**

### Procedure
1. Create the dataset.
2. Apply Min-Max scaling.
3. Apply Z-Score scaling.
4. Compare the results.

### Code

```python
import pandas as pd
from sklearn.preprocessing import MinMaxScaler, StandardScaler

df = pd.DataFrame({
    "Age":    [20, 30, 40, 50, 60],
    "Salary": [15000, 25000, 30000, 45000, 85000],
})

minmax = pd.DataFrame(MinMaxScaler().fit_transform(df), columns=df.columns)
zscore = pd.DataFrame(StandardScaler().fit_transform(df), columns=df.columns)

print("Original:\n", df)
print("Min-Max:\n", minmax.round(4))
print("Z-Score:\n", zscore.round(4))
```

### Result

| Age | Salary | Age (Min-Max) | Salary (Min-Max) | Age (Z) | Salary (Z) |
|---|---|---|---|---|---|
| 20 | 15000 | 0.00 | 0.0000 | -1.4142 | -1.0206 |
| 30 | 25000 | 0.25 | 0.1429 | -0.7071 | -0.6124 |
| 40 | 30000 | 0.50 | 0.2143 | 0.0000 | -0.4082 |
| 50 | 45000 | 0.75 | 0.4286 | 0.7071 | 0.2041 |
| 60 | 85000 | 1.00 | 1.0000 | 1.4142 | 1.8371 |

### Conclusion
Both methods brought Age and Salary to a comparable scale. Min-Max keeps values between 0 and 1, while Z-Score centres them around 0.

---

## Practical 6

### Aim
Create and analyze a multidimensional Data Cube for sales data using SQL/Excel/Python.

### Objective
- To view and analyze sales from different angles.

### Requirements
- Python with pandas, or MS Excel, or MySQL

### Theory
A **Data Cube** shows data in multiple dimensions.
- **Dimensions:** ways of looking at data (Year, City, Product)
- **Measure:** the number being analyzed (Sales)
- **Cuboid:** one level of summary. For n dimensions there are 2ⁿ cuboids, so 3 dimensions give 8.
- **Base cuboid:** the most detailed level
- **Apex cuboid:** the grand total

### Example
"How many laptops were sold in Pune in 2026?" Select Year = 2026, City = Pune, Product = Laptop. The answer is **130**.

### Procedure
**Python**
1. Create the sales data.
2. Group it by every combination of dimensions.
3. Create a pivot table with totals.

**Excel**
1. Enter the columns Year, City, Product and Sales.
2. Select the data and choose **Insert > PivotTable**.
3. Put Year and City in Rows, Product in Columns, and Sales in Values.

### Code
**Python**

```python
import pandas as pd
from itertools import combinations

df = pd.DataFrame({
    "Year":    [2025]*4 + [2026]*4,
    "City":    ["Pune", "Pune", "Nagpur", "Nagpur"]*2,
    "Product": ["Laptop", "Mobile"]*4,
    "Sales":   [100, 150, 80, 120, 130, 170, 90, 160],
})

dims = ["Year", "City", "Product"]
print("Grand total:", df["Sales"].sum())

for r in range(1, len(dims) + 1):
    for group in combinations(dims, r):
        print("\nSales by", ", ".join(group))
        print(df.groupby(list(group))["Sales"].sum())

cube = pd.pivot_table(df, values="Sales", index=["Year", "City"],
                      columns="Product", aggfunc="sum",
                      margins=True, margins_name="Total")
print(cube)
```

**SQL**

```sql
CREATE TABLE sales (year INT, city VARCHAR(20), product VARCHAR(20), amount INT);

INSERT INTO sales VALUES
(2025,'Pune','Laptop',100),  (2025,'Pune','Mobile',150),
(2025,'Nagpur','Laptop',80), (2025,'Nagpur','Mobile',120),
(2026,'Pune','Laptop',130),  (2026,'Pune','Mobile',170),
(2026,'Nagpur','Laptop',90), (2026,'Nagpur','Mobile',160);

-- MySQL supports ROLLUP (partial cube)
SELECT year, city, product, SUM(amount) AS total
FROM sales
GROUP BY year, city, product WITH ROLLUP;

-- Full cube: use only in PostgreSQL, Oracle or SQL Server (not MySQL)
SELECT year, city, product, SUM(amount) AS total
FROM sales
GROUP BY CUBE (year, city, product);
```

### Result

| Year | City | Laptop | Mobile | Total |
|---|---|---|---|---|
| 2025 | Nagpur | 80 | 120 | 200 |
| 2025 | Pune | 100 | 150 | 250 |
| 2026 | Nagpur | 90 | 160 | 250 |
| 2026 | Pune | 130 | 170 | 300 |
| **Total** | | **400** | **600** | **1000** |

- Sales grew from 450 in 2025 to 550 in 2026 (about 22%).
- Pune (550) sold more than Nagpur (450).
- Mobiles (600) sold more than laptops (400).

### Conclusion
We created a 3-D data cube and analyzed sales by year, city and product. A cube makes summary analysis quick and easy.

---

## Practical 7

### Aim
Implement Apriori algorithm for frequent itemset generation using market basket dataset

### Objective
- To find items that are frequently bought together.

### Requirements
- WEKA 3.8
- Python 3 (optional)
- Market basket dataset of 6 transactions

### Theory
- **Itemset:** a group of items, such as {Bread, Butter}
- **Support:** transactions containing the itemset ÷ total transactions
- **Frequent itemset:** support is at least the minimum support
- **Apriori property:** every subset of a frequent itemset is also frequent

**Algorithm**
1. Count single items and keep the frequent ones (L1).
2. Join them to form pairs.
3. Remove (prune) pairs that cannot be frequent, then count the rest (L2).
4. Repeat for bigger sets until no new frequent itemset is found.

### Example
Minimum support = 50% (3 out of 6)

| Transaction | Items |
|---|---|
| T1 | Bread, Butter, Milk |
| T2 | Bread, Butter |
| T3 | Bread, Butter, Milk, Eggs |
| T4 | Milk, Eggs |
| T5 | Bread, Butter, Milk |
| T6 | Bread, Jam |

- Single items: Bread 5, Butter 4, Milk 4. Eggs (2) and Jam (1) are removed.
- Pairs: {Bread, Butter} 4, {Bread, Milk} 3, {Butter, Milk} 3
- Three items: {Bread, Butter, Milk} 3

### Procedure
1. Save the ARFF data below as `basket.arff`.
2. Open it in WEKA Explorer.
3. Go to **Associate** and choose **Apriori**.
4. Click the algorithm name. Set `lowerBoundMinSupport = 0.5` and `outputItemSets = True`.
5. Click **Start**.

### Code
**basket.arff** (`t` means bought, `?` means not bought)

```
@relation market_basket

@attribute Bread {t}
@attribute Butter {t}
@attribute Milk {t}
@attribute Eggs {t}
@attribute Jam {t}

@data
t,t,t,?,?
t,t,?,?,?
t,t,t,t,?
?,?,t,t,?
t,t,t,?,?
t,?,?,?,t
```

**Python**

```python
from itertools import combinations

transactions = [
    {"Bread", "Butter", "Milk"},
    {"Bread", "Butter"},
    {"Bread", "Butter", "Milk", "Eggs"},
    {"Milk", "Eggs"},
    {"Bread", "Butter", "Milk"},
    {"Bread", "Jam"},
]
min_support = 0.5

def support(itemset):
    return sum(itemset <= t for t in transactions) / len(transactions)

items = set().union(*transactions)
level = [frozenset([i]) for i in items if support({i}) >= min_support]
frequent = set()
k = 1

while level:
    level.sort(key=sorted)
    print(f"\nL{k}:")
    for s in level:
        print(sorted(s), "support =", round(support(s), 2))
    frequent.update(level)
    k += 1

    # Join step
    candidates = {a | b for a in level for b in level if len(a | b) == k}

    # Prune step and support check
    level = [c for c in candidates
             if all(frozenset(sub) in frequent for sub in combinations(c, k - 1))
             and support(c) >= min_support]
```

### Result

```
Large Itemsets L(1):
Bread=t 5
Butter=t 4
Milk=t 4

Large Itemsets L(2):
Bread=t Butter=t 4
Bread=t Milk=t 3
Butter=t Milk=t 3

Large Itemsets L(3):
Bread=t Butter=t Milk=t 3
```

### Conclusion
Apriori found all frequent itemsets. Bread, Butter and Milk are often bought together.

---

## Practical 8

### Aim
Generate Association Rules using Apriori algorithm and analyze Support, Confidence, and Lift

### Objective
- To create "if-then" rules and check how useful they are.

### Requirements
- WEKA 3.8
- Python 3 (optional)
- `basket.arff` from Practical 7

### Theory
An **association rule** X → Y means that a customer who buys X is likely to buy Y.

| Measure | Formula | Meaning |
|---|---|---|
| Support | count(X and Y) / total | How often X and Y occur together |
| Confidence | support(X and Y) / support(X) | How often Y is bought when X is bought |
| Lift | confidence / support(Y) | How strongly X and Y are related |

- **Lift > 1:** positive relation
- **Lift = 1:** no relation
- **Lift < 1:** negative relation

### Example
For the rule **Butter → Bread**:
- Support = 4/6 = 0.67
- Confidence = 4/4 = 1.00
- Lift = 1.00 / (5/6) = 1.20

Every customer who bought butter also bought bread.

### Procedure
1. Open `basket.arff` in WEKA.
2. Go to **Associate** and choose **Apriori**.
3. Set `lowerBoundMinSupport = 0.5`, `metricType = Confidence`, `minMetric = 0.7` and `numRules = 10`.
4. Click **Start**.
5. Compare the support, confidence and lift of the rules.

### Code
**WEKA scheme**

```
Apriori -N 10 -T 0 -C 0.7 -D 0.05 -U 1.0 -M 0.5 -S -1.0 -c -1
```

**Python**

```python
from itertools import combinations

transactions = [
    {"Bread", "Butter", "Milk"}, {"Bread", "Butter"},
    {"Bread", "Butter", "Milk", "Eggs"}, {"Milk", "Eggs"},
    {"Bread", "Butter", "Milk"}, {"Bread", "Jam"},
]
min_support, min_conf = 0.5, 0.7

def support(items):
    return sum(set(items) <= t for t in transactions) / len(transactions)

all_items = sorted(set().union(*transactions))
print("Rule | Support | Confidence | Lift")

for size in range(2, len(all_items) + 1):
    for itemset in combinations(all_items, size):
        s = support(itemset)
        if s < min_support:
            continue
        for r in range(1, size):
            for left in combinations(itemset, r):
                right = [i for i in itemset if i not in left]
                conf = s / support(left)
                if conf >= min_conf:
                    lift = conf / support(right)
                    print(f"{', '.join(left)} -> {', '.join(right)} | "
                          f"{s:.2f} | {conf:.2f} | {lift:.3f}")
```

### Result

| No. | Rule | Support | Confidence | Lift |
|---|---|---|---|---|
| 1 | Bread → Butter | 0.67 | 0.80 | 1.200 |
| 2 | Butter → Bread | 0.67 | 1.00 | 1.200 |
| 3 | Milk → Bread | 0.50 | 0.75 | 0.900 |
| 4 | Butter → Milk | 0.50 | 0.75 | 1.125 |
| 5 | Milk → Butter | 0.50 | 0.75 | 1.125 |
| 6 | Butter → Bread, Milk | 0.50 | 0.75 | 1.500 |
| 7 | Milk → Bread, Butter | 0.50 | 0.75 | 1.125 |
| 8 | Bread, Butter → Milk | 0.50 | 0.75 | 1.125 |
| 9 | Bread, Milk → Butter | 0.50 | 1.00 | 1.500 |
| 10 | Butter, Milk → Bread | 0.50 | 1.00 | 1.200 |

WEKA shows the same rules in a different order, with rounded values.

- **Bread, Milk → Butter** is a very strong rule (confidence 1.00, lift 1.50).
- **Milk → Bread** has 75% confidence but its lift is below 1, so it is not a useful rule.

### Conclusion
We generated association rules and analyzed them. High confidence alone is not enough, so lift should also be checked. These rules help in product placement and combo offers.