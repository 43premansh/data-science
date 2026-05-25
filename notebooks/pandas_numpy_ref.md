# Pandas + Numpy Reference Sheet

A practical cheat sheet covering everything from CS50P Numpy Quickstart and Kaggle's Pandas course. 
Use this as your go-to when building projects.

---

# NUMPY

## Imports
```python
import numpy as np
```

## Array Creation
```python
np.array([1, 2, 3])              # from list
np.array([[1, 2], [3, 4]])       # 2D
np.zeros((3, 4))                 # 3x4 of zeros
np.ones((2, 3))                  # 2x3 of ones
np.full((2, 2), 7)               # 2x2 of 7s
np.eye(3)                        # 3x3 identity
np.arange(0, 10, 2)              # [0, 2, 4, 6, 8]
np.linspace(0, 1, 5)             # 5 evenly spaced in [0, 1]
np.random.rand(3, 3)             # uniform [0, 1)
np.random.randn(3, 3)            # standard normal
np.random.randint(0, 10, 5)      # 5 ints in [0, 10)
```

## Array Attributes
```python
a.shape       # dimensions
a.ndim        # number of axes
a.size        # total elements
a.dtype       # data type
```

## Reshaping
```python
a.reshape(3, 4)        # to specific shape
a.reshape(-1, 4)       # -1 means "figure it out"
a.ravel()              # flatten to 1D
a.T                    # transpose
```

## Indexing & Slicing
```python
a[0]              # first row (2D) or first element (1D)
a[0, 1]           # row 0, col 1
a[:, 0]           # all rows, col 0
a[1:3, :]         # rows 1-2, all cols
a[-1]             # last row/element
a[::2]            # every 2nd element
```

## Boolean Indexing — the most useful pattern
```python
a[a > 5]                    # all elements > 5
a[(a > 5) & (a < 10)]       # multiple conditions (use & and |, not and/or)
a[np.isnan(a)]              # NaN values
```

## Math Operations (vectorized — no loops needed)
```python
a + b           # element-wise
a * b           # element-wise (NOT matrix multiply)
a @ b           # matrix multiply
a ** 2          # element-wise power
np.sqrt(a)
np.exp(a)
np.log(a)
np.abs(a)
```

## Aggregations (axis parameter is key)
```python
a.sum()                # all elements
a.sum(axis=0)          # sum down columns
a.sum(axis=1)          # sum across rows
a.mean()
a.max(), a.min()
a.argmax()             # index of max
a.std(), a.var()
```

## Broadcasting (operations on different shapes)
```python
a = np.array([[1, 2, 3], [4, 5, 6]])  # 2x3
b = np.array([10, 20, 30])             # 1x3
a + b   # b broadcasts to each row: [[11, 22, 33], [14, 25, 36]]
```

---

# PANDAS

## Imports
```python
import pandas as pd
import numpy as np
```

## Creating Data

### Series (1D)
```python
pd.Series([1, 2, 3])
pd.Series([1, 2, 3], index=['a', 'b', 'c'], name='count')
```

### DataFrame (2D)
```python
pd.DataFrame({'col1': [1, 2], 'col2': [3, 4]})
pd.DataFrame({'col1': [1, 2]}, index=['row1', 'row2'])
```

## Reading & Writing
```python
df = pd.read_csv("file.csv")
df = pd.read_csv("file.csv", index_col=0)         # use first column as index
df = pd.read_csv("file.csv", nrows=1000)          # only first 1000 rows
df = pd.read_excel("file.xlsx")
df = pd.read_json("file.json")

df.to_csv("output.csv", index=False)
df.to_excel("output.xlsx", index=False)
```

## Inspecting
```python
df.head()              # first 5 rows
df.head(10)            # first 10
df.tail()              # last 5
df.shape               # (rows, cols)
df.info()              # dtypes, non-null counts
df.describe()          # summary stats for numeric cols
df.describe(include='all')  # all cols including object
df.columns             # column names
df.index               # row index
df.dtypes              # column data types
df.memory_usage()
```

---

## Selecting Data

### Column selection
```python
df['col']              # single column (returns Series)
df[['col1', 'col2']]   # multiple columns (returns DataFrame)
df.col                 # shortcut (only if name is valid identifier)
```

### Row selection with iloc (integer position)
```python
df.iloc[0]              # first row
df.iloc[-1]             # last row
df.iloc[0:5]            # first 5 rows (exclusive end)
df.iloc[:, 0]           # first column
df.iloc[0:3, 0:2]       # first 3 rows, first 2 columns
df.iloc[[0, 2, 5]]      # specific rows by position
```

### Row selection with loc (label-based)
```python
df.loc[0, 'col']                   # row 0, column 'col'
df.loc[:, 'col']                   # all rows, single column
df.loc[:, ['col1', 'col2']]        # all rows, multiple columns
df.loc[0:5, 'col']                 # rows 0-5 INCLUSIVE (label slicing)
```

### Boolean filtering — used constantly
```python
df[df.price > 100]
df.loc[df.country == 'Italy']
df.loc[(df.price > 100) & (df.country == 'Italy')]      # AND
df.loc[(df.price > 100) | (df.country == 'France')]     # OR
df.loc[df.country.isin(['Italy', 'France', 'Spain'])]   # in a list
df.loc[df.price.notnull()]                              # not NaN
df.loc[df.price.isnull()]                               # is NaN
df.loc[~(df.price > 100)]                               # NOT
```

### Setting/Assigning
```python
df['new_col'] = value                          # constant
df['new_col'] = df['col1'] + df['col2']        # computed
df.loc[df.price > 100, 'category'] = 'expensive'  # conditional
```

---

## Summary Functions

```python
df.col.mean()
df.col.median()
df.col.std()
df.col.min(), df.col.max()
df.col.sum()
df.col.count()              # non-null count
df.col.nunique()            # unique value count
df.col.unique()             # array of unique values
df.col.value_counts()       # frequency of each value
df.col.value_counts(normalize=True)  # as proportions
df.col.describe()           # summary stats
df.col.idxmax(), df.col.idxmin()   # index of max/min
df.col.quantile(0.25)
```

## Maps & Apply (transforming columns)

```python
# Vectorized (fastest — prefer this when possible)
df['new'] = df.col - df.col.mean()

# Series.map() — element-wise on one column
df.col.map(lambda x: x.lower())
df.col.map({'old_value': 'new_value'})         # dict mapping

# DataFrame.apply() — row-wise or column-wise
df.apply(lambda row: row.col1 + row.col2, axis=1)   # row-wise
df.apply(lambda col: col.mean(), axis=0)            # column-wise
```

---

## Grouping & Sorting — THE most important pattern

### Basic groupby
```python
df.groupby('col').size()               # count per group
df.groupby('col').col2.mean()          # mean of col2 per group
df.groupby('col').col2.agg([min, max, 'mean', 'count'])
```

### Multiple aggregations
```python
df.groupby('col').agg({
    'col2': 'mean',
    'col3': 'sum',
    'col4': ['min', 'max']
})
```

### Group by multiple columns
```python
df.groupby(['col1', 'col2']).col3.mean()
```

### Reset index (flatten hierarchical index)
```python
df.groupby('col').col2.mean().reset_index()
```

### Sorting
```python
df.sort_values(by='col')                       # ascending
df.sort_values(by='col', ascending=False)
df.sort_values(by=['col1', 'col2'])            # multi-column
df.sort_index()                                # by index
```

### The combined pattern (used 100x in real work)
```python
df.groupby('country').points.mean().sort_values(ascending=False)
```

---

## Data Types & Missing Values

### Check types
```python
df.dtypes
df.col.dtype
```

### Convert types
```python
df['col'] = df['col'].astype('float')
df['col'] = df['col'].astype('int')
df['col'] = df['col'].astype('str')
df['col'] = pd.to_datetime(df['col'])
df['col'] = pd.to_numeric(df['col'], errors='coerce')  # invalid → NaN
```

### Missing values
```python
df.isnull()                    # boolean df
df.isnull().sum()              # count NaN per column
df.col.fillna(0)               # fill with value
df.col.fillna(df.col.mean())   # fill with mean
df.dropna()                    # drop rows with any NaN
df.dropna(subset=['col'])      # drop rows where 'col' is NaN
df.dropna(axis=1)              # drop columns with NaN
```

---

## Renaming & Combining

### Rename columns/index
```python
df.rename(columns={'old': 'new'})
df.rename(columns={'a': 'A', 'b': 'B'})
df.rename(index={0: 'first'})
df.rename_axis('rows', axis='rows').rename_axis('cols', axis='columns')
```

### Concatenate (stack DataFrames)
```python
pd.concat([df1, df2])                # vertical stack (same columns)
pd.concat([df1, df2], axis=1)        # horizontal stack
```

### Join / Merge (SQL-style)
```python
df1.join(df2, lsuffix='_left', rsuffix='_right')   # by index

pd.merge(df1, df2, on='key')                 # inner join (default)
pd.merge(df1, df2, on='key', how='left')     # left join
pd.merge(df1, df2, on='key', how='outer')    # outer join
pd.merge(df1, df2, left_on='k1', right_on='k2')  # different col names
```

---

## String Methods (str accessor)

```python
df.col.str.lower()
df.col.str.upper()
df.col.str.strip()
df.col.str.contains('pattern')
df.col.str.startswith('A')
df.col.str.endswith('.com')
df.col.str.replace('old', 'new')
df.col.str.split(',')
df.col.str.len()
```

---

## Datetime Methods (dt accessor)

```python
df['date'] = pd.to_datetime(df['date'])
df.date.dt.year
df.date.dt.month
df.date.dt.day
df.date.dt.dayofweek
df.date.dt.hour
df.date.dt.strftime('%Y-%m-%d')
```

---

## Common Patterns You'll Use Constantly

### Pattern 1: Filter, group, aggregate
```python
(df[df.year >= 2020]
   .groupby('country')
   .revenue.sum()
   .sort_values(ascending=False))
```

### Pattern 2: Add a calculated column
```python
df['profit_margin'] = df['profit'] / df['revenue']
```

### Pattern 3: Group then transform back
```python
df['country_avg'] = df.groupby('country').price.transform('mean')
# adds a column with the country's avg price, one per row
```

### Pattern 4: Top N per group
```python
df.sort_values('score', ascending=False).groupby('category').head(3)
```

### Pattern 5: Pivot table
```python
df.pivot_table(values='sales', index='month', columns='product', aggfunc='sum')
```

### Pattern 6: Count combinations
```python
df.groupby(['col1', 'col2']).size().reset_index(name='count')
```

---

## Self-Test Drills

Close this sheet. Open a Jupyter notebook. Without looking, write code for:

1. Load `data.csv`, show first 10 rows
2. Filter rows where `country == 'India'` AND `revenue > 1000`
3. Count rows per country
4. Get mean `price` per `category`, sorted descending
5. Replace all NaN values in `price` with the column mean
6. Create a new column `is_expensive` = True if price > 100 else False
7. Top 3 rows (by score) within each category
8. Group by month, get sum of sales, plot it
9. Merge two DataFrames on `customer_id` (left join)
10. For text column `name`, lowercase it and check if it contains "pvt"

If you can do 8/10 without looking — you're solid. Move on.
If you stumble on 4+ — re-read the relevant sections above.

---

## When in doubt, remember

- `iloc` = integer position, `loc` = label
- `&` and `|`, not `and`/`or`, in boolean filters
- Wrap each condition in parens: `(df.a > 1) & (df.b < 2)`
- `axis=0` = rows (down columns), `axis=1` = columns (across rows)
- Always check `.shape` and `.dtypes` after loading data
- `.value_counts()` is your fastest exploration tool
- Vectorized > .apply() > .map() > for loop (in terms of speed)