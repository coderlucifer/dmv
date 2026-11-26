# 📊 DMV Unit V: Data Aggregation and Analysis — Complete Answers

> **Subject:** Data Modeling & Visualization (417522)
> **Unit V Syllabus:** Data Aggregation and Group Operations (Group By Mechanics, Data Aggregation, Split-Apply-Combine, Pivot Tables, Cross Tabulation) | Data Analysis (Time Series Basics, Date Ranges/Frequencies/Shifting, Time Zone Handling, Periods and Periods Arithmetic, Resampling and Frequency Conversion, Moving Window Functions)
> **Total questions covered:** All questions from Nov 2023, Nov 2024, Nov 2025, May 2026

---

## Subtopic 1: Data Aggregation

### Q1. "Describe in detail data aggregation with its importance for group operations." *(Nov 2023 — 8 marks)*

**Data Aggregation** is the process of transforming or summarizing multiple data values into a single result. It involves applying a function (such as sum, mean, count, min, max) to groups of data to produce a condensed, meaningful summary.

#### Definition
Data aggregation is a computational process where raw data is gathered, organized, and expressed in a summary form for statistical analysis. In pandas, aggregation typically works hand-in-hand with the `groupby()` mechanism.

#### How Data Aggregation Works

```
Raw Data → Group By Key → Apply Aggregation Function → Aggregated Result
```

**Example:**

```python
import pandas as pd

data = {
    'Department': ['Sales', 'Sales', 'HR', 'HR', 'IT', 'IT'],
    'Employee':   ['Alice', 'Bob', 'Charlie', 'Diana', 'Eve', 'Frank'],
    'Salary':     [50000, 60000, 55000, 52000, 70000, 68000]
}
df = pd.DataFrame(data)

# Aggregate: Mean salary per department
result = df.groupby('Department')['Salary'].mean()
```

**Output:**
| Department | Mean Salary |
|------------|-------------|
| HR         | 53500       |
| IT         | 69000       |
| Sales      | 55000       |

#### Common Aggregation Functions

| Function | Description | Example |
|----------|-------------|---------|
| `sum()` | Total of values | Total sales per region |
| `mean()` | Average | Average marks per subject |
| `count()` | Number of entries | Students per class |
| `min()` / `max()` | Minimum / Maximum | Lowest / highest temperature |
| `std()` / `var()` | Standard deviation / Variance | Spread of data |
| `median()` | Middle value | Median income |
| `first()` / `last()` | First / last in group | First transaction |

#### Importance for Group Operations

1. **Data Summarization:** Reduces large datasets into manageable summaries. Instead of viewing millions of rows, we see department-wise or category-wise totals.

2. **Pattern Discovery:** Aggregated views reveal trends, e.g., which product category has highest revenue, or which time period shows peak activity.

3. **Efficient Decision-Making:** Business decisions rely on KPIs (Key Performance Indicators) derived through aggregation — total revenue, average response time, customer count per region.

4. **Foundation for Visualization:** Charts and dashboards (bar plots, pie charts, heatmaps) need aggregated data, not raw records.

5. **Statistical Analysis:** Aggregation is the first step in computing statistical measures — mean, variance, percentiles — essential for modeling and hypothesis testing.

6. **Data Reduction:** Compresses data while retaining meaningful information, reducing storage and computation costs.

7. **Group Comparison:** Enables comparing different groups (e.g., male vs. female salaries, region-wise performance) by computing summary statistics within each group.

#### Multiple Aggregations Example

```python
# Apply multiple aggregation functions at once
result = df.groupby('Department')['Salary'].agg(['mean', 'sum', 'count', 'max'])
```

| Department | mean  | sum    | count | max   |
|------------|-------|--------|-------|-------|
| HR         | 53500 | 107000 | 2     | 55000 |
| IT         | 69000 | 138000 | 2     | 70000 |
| Sales      | 55000 | 110000 | 2     | 60000 |

---

### Q2. "Write a short note on Data Aggregation." *(Nov 2023 — 10 marks, Nov 2025 — 9 marks)*

**Data Aggregation** refers to the process of collecting and summarizing raw data from multiple sources into a condensed form suitable for analysis. It transforms granular, detailed data into higher-level summaries.

#### Key Aspects of Data Aggregation

**1. Purpose:**
- Convert large volumes of raw data into concise, actionable insights
- Enable statistical computations (mean, sum, count, etc.)
- Support reporting, dashboards, and decision-making

**2. Types of Aggregation:**

| Type | Description | Example |
|------|-------------|---------|
| **Temporal** | Aggregate over time periods | Daily sales → Monthly totals |
| **Spatial** | Aggregate over geographic areas | City-level data → State-level |
| **Categorical** | Aggregate by categories | Sales by product type |
| **Hierarchical** | Multi-level aggregation | Country → State → City |

**3. Aggregation in Pandas:**

```python
import pandas as pd
import numpy as np

# Sample sales data
sales = pd.DataFrame({
    'Region': ['North', 'North', 'South', 'South', 'East', 'East'],
    'Product': ['A', 'B', 'A', 'B', 'A', 'B'],
    'Revenue': [100, 150, 200, 120, 180, 90],
    'Units': [10, 15, 20, 12, 18, 9]
})

# Simple aggregation
sales.groupby('Region')['Revenue'].sum()

# Custom aggregation function
def range_func(x):
    return x.max() - x.min()

sales.groupby('Region')['Revenue'].agg(range_func)

# Named aggregation (pandas >= 0.25)
sales.groupby('Region').agg(
    total_revenue=('Revenue', 'sum'),
    avg_units=('Units', 'mean'),
    max_revenue=('Revenue', 'max')
)
```

**4. Aggregation Pipeline:**
```
Raw Data Collection → Data Cleaning → Grouping → 
Applying Aggregation Function → Result Presentation
```

**5. Applications:**
- **Business Intelligence:** Revenue reports, KPI dashboards
- **Healthcare:** Patient statistics by disease category
- **Finance:** Portfolio performance summaries
- **Education:** Average scores by subject/class
- **Government:** Census data summaries

**6. Advantages:**
- Simplifies complex data for analysis
- Reduces data volume while preserving key information
- Enables quick comparison across groups
- Facilitates visualization and reporting

**7. Challenges:**
- Loss of individual-level detail (Simpson's Paradox)
- Choosing appropriate aggregation level and function
- Handling missing values during aggregation
- Ensuring statistical validity of aggregated results

---

### Q3. "Explain Data aggregation with suitable example." *(Nov 2024 — 9 marks)*

**Data Aggregation** is a data processing technique where data is collected, organized, and expressed in a summary form. It involves computing a single value from a collection of values using functions like sum, average, count, minimum, and maximum.

#### Detailed Example — Student Exam Analysis

**Raw Data:**

| Student | Subject   | Marks | Semester |
|---------|-----------|-------|----------|
| Alice   | Math      | 85    | Sem 1    |
| Alice   | Science   | 78    | Sem 1    |
| Bob     | Math      | 92    | Sem 1    |
| Bob     | Science   | 88    | Sem 1    |
| Alice   | Math      | 90    | Sem 2    |
| Alice   | Science   | 82    | Sem 2    |
| Bob     | Math      | 95    | Sem 2    |
| Bob     | Science   | 91    | Sem 2    |

**Aggregation Operations:**

```python
import pandas as pd

df = pd.DataFrame({
    'Student': ['Alice','Alice','Bob','Bob','Alice','Alice','Bob','Bob'],
    'Subject': ['Math','Science','Math','Science','Math','Science','Math','Science'],
    'Marks': [85, 78, 92, 88, 90, 82, 95, 91],
    'Semester': ['Sem1','Sem1','Sem1','Sem1','Sem2','Sem2','Sem2','Sem2']
})

# 1. Average marks per student
print(df.groupby('Student')['Marks'].mean())
# Alice    83.75
# Bob      91.50

# 2. Total marks per subject
print(df.groupby('Subject')['Marks'].sum())
# Math       362
# Science    339

# 3. Multi-level aggregation
print(df.groupby(['Student', 'Semester'])['Marks'].agg(['mean', 'sum']))
```

**Result of Multi-level Aggregation:**

| Student | Semester | Mean  | Sum |
|---------|----------|-------|-----|
| Alice   | Sem 1    | 81.5  | 163 |
| Alice   | Sem 2    | 86.0  | 172 |
| Bob     | Sem 1    | 90.0  | 180 |
| Bob     | Sem 2    | 93.0  | 186 |

#### Types of Aggregation Functions

**1. Built-in Functions:**
```python
grouped = df.groupby('Student')['Marks']
grouped.sum()       # Total
grouped.mean()      # Average
grouped.std()       # Standard Deviation
grouped.describe()  # Full statistical summary
```

**2. User-Defined Functions:**
```python
# Custom: percentage above 85
def pct_above_85(x):
    return (x > 85).sum() / len(x) * 100

df.groupby('Student')['Marks'].agg(pct_above_85)
```

**3. Multiple Aggregations on Different Columns:**
```python
df.groupby('Student').agg({
    'Marks': ['mean', 'max', 'min'],
    'Subject': 'count'
})
```

#### Why Data Aggregation Matters
- Converts 8 rows of raw data into 2-row summary → easy to compare Alice vs. Bob
- Enables trend analysis (Sem 1 vs Sem 2 improvement)
- Foundation for visualization (bar chart of average marks)
- Supports decision-making (identify top performers)

---

## Subtopic 2: Group By Mechanics

### Q1. "Explain Group by Mechanics technique in data modeling and visualization." *(Nov 2023 — 6 marks)*

**Group By Mechanics** is a fundamental data manipulation technique that involves splitting a dataset into groups based on one or more criteria, applying a function to each group independently, and then combining the results.

#### The Three Steps of Group By

```
DataFrame → Split (by key) → Apply (function) → Combine (results)
```

**Step 1: Split** — The data is divided into groups based on the values of one or more columns (the grouping keys).

**Step 2: Apply** — A function is applied to each group independently. This can be:
- Aggregation (sum, mean, count)
- Transformation (standardize, fill NAs)
- Filtration (discard groups based on condition)

**Step 3: Combine** — Results are combined back into a single data structure.

#### Example

```python
import pandas as pd

data = {
    'City': ['Mumbai', 'Mumbai', 'Delhi', 'Delhi', 'Mumbai', 'Delhi'],
    'Product': ['A', 'B', 'A', 'B', 'A', 'B'],
    'Sales': [200, 150, 300, 250, 180, 220]
}
df = pd.DataFrame(data)

# Group by City
grouped = df.groupby('City')

# Check groups
print(grouped.groups)
# {'Delhi': [2, 3, 5], 'Mumbai': [0, 1, 4]}

# Apply aggregation
print(grouped['Sales'].sum())
# City
# Delhi     770
# Mumbai    530
```

#### Key Properties of GroupBy Object
1. **Lazy evaluation** — The groupby object doesn't compute anything until an action is called
2. **Iterable** — Can iterate over (name, group) pairs
3. **Multiple keys** — Can group by multiple columns: `df.groupby(['City', 'Product'])`
4. **Column selection** — Can select columns after grouping: `grouped['Sales']`

#### Importance in Data Visualization
- Groups data for creating comparative visualizations (grouped bar charts)
- Enables faceted plots (separate chart per group)
- Provides aggregated data needed for pie charts, heatmaps
- Supports trend analysis across categories

---

### Q2. "Explain Group by Mechanics techniques in data modeling and visualization." *(Nov 2024 — 9 marks)*

#### Group By Mechanics — Detailed Explanation

The **GroupBy** mechanism in pandas follows the **split-apply-combine** paradigm, which is the most powerful technique for data aggregation and group-wise analysis.

#### Detailed Working

```
              ┌── Group 1 ── Apply f() ── Result 1 ──┐
DataFrame ────┤── Group 2 ── Apply f() ── Result 2 ──┼── Combined Result
              └── Group 3 ── Apply f() ── Result 3 ──┘
         SPLIT              APPLY                 COMBINE
```

#### Creating GroupBy Objects

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    'Category': ['Electronics', 'Clothing', 'Electronics', 'Clothing', 'Food'],
    'Store': ['A', 'A', 'B', 'B', 'A'],
    'Revenue': [1000, 500, 1200, 450, 300],
    'Quantity': [10, 25, 8, 30, 50]
})

# Method 1: Group by single column
g1 = df.groupby('Category')

# Method 2: Group by multiple columns
g2 = df.groupby(['Category', 'Store'])

# Method 3: Group by with a function (e.g., by string length)
g3 = df.groupby(df['Category'].str.len())

# Method 4: Group by with a dictionary mapping
mapping = {'Electronics': 'Tech', 'Clothing': 'Apparel', 'Food': 'Grocery'}
g4 = df.groupby(df['Category'].map(mapping))
```

#### Three Types of Operations on Groups

**1. Aggregation — Reduce each group to a single value:**
```python
# Single function
df.groupby('Category')['Revenue'].sum()

# Multiple functions
df.groupby('Category')['Revenue'].agg(['sum', 'mean', 'max', 'count'])

# Different functions for different columns
df.groupby('Category').agg({
    'Revenue': 'sum',
    'Quantity': 'mean'
})
```

**2. Transformation — Return same-shaped result:**
```python
# Standardize within each group (z-score)
df.groupby('Category')['Revenue'].transform(lambda x: (x - x.mean()) / x.std())

# Fill missing values with group mean
df.groupby('Category')['Revenue'].transform(lambda x: x.fillna(x.mean()))
```

**3. Filtration — Discard groups based on condition:**
```python
# Keep only categories with total revenue > 500
df.groupby('Category').filter(lambda x: x['Revenue'].sum() > 500)
```

#### Iterating Over Groups

```python
for name, group in df.groupby('Category'):
    print(f"Category: {name}")
    print(group)
    print("---")
```

#### Applications in Data Modeling & Visualization

| Application | GroupBy Usage |
|-------------|-------------|
| **Bar Charts** | Group sales by region → plot bars |
| **Heatmaps** | Group by two variables → pivot → heatmap |
| **Box Plots** | Group numeric data by category → compare distributions |
| **Time Series** | Group by date/month → show trends |
| **Dashboards** | Group KPIs by department → display metrics |
| **Anomaly Detection** | Compare individual values to group statistics |

---

### Q3. "What is the Group by mechanism in data aggregation, and how does it facilitate data analysis?" *(Nov 2025 — 9 marks)*

#### Group By Mechanism

The **Group By mechanism** is a core operation in data aggregation where the dataset is partitioned into subsets based on unique values of a grouping variable, a computation is performed on each subset, and results are reassembled.

#### How GroupBy Facilitates Data Analysis

**1. Segmentation Analysis:**
GroupBy allows analysts to segment data by any categorical variable and analyze each segment independently.

```python
# Analyze customer spending by membership tier
customers.groupby('Tier')['Spending'].describe()
```

**2. Comparative Analysis:**
Enables direct comparison between groups.

```python
# Compare average delivery time across regions
orders.groupby('Region')['DeliveryDays'].mean()
# North: 3.2 days | South: 2.8 days | East: 4.1 days
```

**3. Trend Analysis:**
Group by time periods to identify patterns.

```python
# Monthly revenue trend
df['Month'] = df['Date'].dt.month
monthly = df.groupby('Month')['Revenue'].sum()
monthly.plot(kind='line')  # Shows seasonality
```

**4. Outlier Detection:**
Identify anomalies by comparing individual values to group statistics.

```python
# Flag employees with salary > 2 std deviations above department mean
grouped = df.groupby('Department')['Salary']
df['z_score'] = grouped.transform(lambda x: (x - x.mean()) / x.std())
outliers = df[df['z_score'].abs() > 2]
```

**5. Data Quality Assessment:**
Check completeness and consistency within groups.

```python
# Count missing values per category
df.groupby('Category').apply(lambda x: x.isnull().sum())
```

#### Advanced GroupBy Features

```python
# 1. Named Aggregation
df.groupby('Category').agg(
    total_rev=('Revenue', 'sum'),
    avg_qty=('Quantity', 'mean'),
    n_orders=('Revenue', 'count')
)

# 2. GroupBy with as_index=False (DataFrame output instead of Series)
df.groupby('Category', as_index=False)['Revenue'].sum()

# 3. GroupBy with sorting disabled (faster for large datasets)
df.groupby('Category', sort=False)['Revenue'].sum()
```

#### Summary Table

| Feature | Description |
|---------|-------------|
| **Split** | Divide data into groups by key |
| **Apply** | Run aggregation, transformation, or filter |
| **Combine** | Merge results into single output |
| **Multi-key** | Group by multiple columns simultaneously |
| **Custom functions** | Apply any user-defined function to groups |
| **Lazy evaluation** | Computation happens only when result is needed |

---

## Subtopic 3: Split-Apply-Combine

### Q1. "Explain the steps involved in Split Apply Combine strategy." *(Nov 2023 — 4 marks)*

The **Split-Apply-Combine** strategy is the foundational paradigm behind the GroupBy mechanism. It was formalized by Hadley Wickham (2011) and describes how data aggregation operations work in three distinct stages.

#### The Three Steps

**Step 1: SPLIT**
- The dataset is split into groups based on one or more keys
- Each group contains all rows sharing the same key value
- The splitting key can be a column, function, or index

```python
# Example: Split student data by Grade
#   Grade A: [Alice, Charlie]
#   Grade B: [Bob, Diana]
#   Grade C: [Eve]
```

**Step 2: APPLY**
- A function is applied independently to each group
- Three types of apply operations:
  - **Aggregation:** Produce a scalar per group (sum, mean)
  - **Transformation:** Produce same-shaped result (standardize)
  - **Filtration:** Accept/reject entire groups (filter groups with count < 5)

```python
# Apply: Calculate mean marks per grade
#   Grade A: mean([85, 90]) = 87.5
#   Grade B: mean([78, 82]) = 80.0
#   Grade C: mean([70]) = 70.0
```

**Step 3: COMBINE**
- Results from each group are combined into a single output
- Output format depends on the operation:
  - Aggregation → Smaller DataFrame/Series
  - Transformation → Same-sized DataFrame
  - Filtration → Subset of original DataFrame

```python
# Combine: Final result
#   Grade  |  Mean Marks
#     A    |    87.5
#     B    |    80.0
#     C    |    70.0
```

#### Visual Diagram

```
Original DataFrame
┌─────────────────────┐
│ Name    Grade Marks  │
│ Alice   A     85     │
│ Bob     B     78     │
│ Charlie A     90     │        APPLY mean()         COMBINE
│ Diana   B     82     │   ┌──────────────────┐   ┌──────────┐
│ Eve     C     70     │   │ A: mean(85,90)=87.5│   │ A  87.5  │
└─────────────────────┘   │ B: mean(78,82)=80.0│ → │ B  80.0  │
         │                │ C: mean(70)   =70.0│   │ C  70.0  │
      SPLIT               └──────────────────┘   └──────────┘
     by Grade
```

#### Complete Code Example

```python
import pandas as pd

df = pd.DataFrame({
    'Name': ['Alice', 'Bob', 'Charlie', 'Diana', 'Eve'],
    'Grade': ['A', 'B', 'A', 'B', 'C'],
    'Marks': [85, 78, 90, 82, 70]
})

# Split-Apply-Combine in one line
result = df.groupby('Grade')['Marks'].mean()
# This internally: splits by Grade → applies mean() → combines results
```

#### Why Split-Apply-Combine Matters
- Provides a **mental model** for all group-wise operations
- Makes code **readable and maintainable**
- Works with **any function**, not just built-in aggregations
- Is the basis for SQL `GROUP BY`, pandas `groupby()`, and R's `dplyr`

---

## Subtopic 4: Pivot Tables

### Q1. "Write a short note on Pivot Tables." *(Nov 2023 — 10 marks, Nov 2024 — 9 marks, Nov 2025 — 9 marks, May 2026 — 10 marks)*

> [!IMPORTANT]
> This question appeared in ALL 4 papers — highest priority topic. Nearly identical wording every time.

**Pivot Table** is a data summarization tool that is used to automatically sort, count, total, or compute the average of data stored in a table. It creates a spreadsheet-style summary by reorganizing and aggregating data based on row and column labels.

#### Definition
A pivot table transforms data from a "long" format into a "wide" format by redistributing values across rows and columns with an aggregation function applied to summarize data at the intersection points.

#### Creating Pivot Tables in Pandas

**Syntax:**
```python
pd.pivot_table(
    data,              # DataFrame
    values=None,       # Column(s) to aggregate
    index=None,        # Column(s) for row labels
    columns=None,      # Column(s) for column labels
    aggfunc='mean',    # Aggregation function (default: mean)
    fill_value=None,   # Replace NaN with this value
    margins=False      # Add row/column totals
)
```

#### Detailed Example

**Raw Sales Data:**

| Date       | Region | Product | Sales | Quantity |
|------------|--------|---------|-------|----------|
| 2024-01-01 | North  | Laptop  | 50000 | 5        |
| 2024-01-01 | South  | Mobile  | 30000 | 10       |
| 2024-01-02 | North  | Mobile  | 25000 | 8        |
| 2024-01-02 | South  | Laptop  | 60000 | 6        |
| 2024-01-03 | North  | Laptop  | 45000 | 4        |
| 2024-01-03 | South  | Mobile  | 35000 | 12       |

```python
import pandas as pd

df = pd.DataFrame({
    'Date': ['2024-01-01','2024-01-01','2024-01-02','2024-01-02','2024-01-03','2024-01-03'],
    'Region': ['North','South','North','South','North','South'],
    'Product': ['Laptop','Mobile','Mobile','Laptop','Laptop','Mobile'],
    'Sales': [50000, 30000, 25000, 60000, 45000, 35000],
    'Quantity': [5, 10, 8, 6, 4, 12]
})

# Basic Pivot Table: Average Sales by Region and Product
pivot1 = pd.pivot_table(df, values='Sales', index='Region', columns='Product', aggfunc='mean')
```

**Result — pivot1:**

| Region | Laptop | Mobile |
|--------|--------|--------|
| North  | 47500  | 25000  |
| South  | 60000  | 32500  |

#### Different Aggregation Functions

```python
# 1. Sum of Sales
pivot_sum = pd.pivot_table(df, values='Sales', index='Region', 
                           columns='Product', aggfunc='sum')

# 2. Count of transactions
pivot_count = pd.pivot_table(df, values='Sales', index='Region', 
                             columns='Product', aggfunc='count')

# 3. Multiple aggregation functions
pivot_multi = pd.pivot_table(df, values='Sales', index='Region', 
                             columns='Product', aggfunc=['sum', 'mean', 'count'])

# 4. With margins (Grand totals)
pivot_margins = pd.pivot_table(df, values='Sales', index='Region', 
                               columns='Product', aggfunc='sum', margins=True)
```

**Result — pivot_margins (with Grand Totals):**

| Region | Laptop | Mobile | All    |
|--------|--------|--------|--------|
| North  | 95000  | 25000  | 120000 |
| South  | 60000  | 65000  | 125000 |
| All    | 155000 | 90000  | 245000 |

#### Multi-Index Pivot Tables

```python
# Two-level row index
pivot_multi_idx = pd.pivot_table(df, values='Sales', 
                                  index=['Region', 'Date'], 
                                  columns='Product', 
                                  aggfunc='sum', fill_value=0)
```

#### Key Features of Pivot Tables

| Feature | Description |
|---------|-------------|
| **Reorganization** | Converts rows to columns and vice versa |
| **Aggregation** | Applies sum, mean, count, etc. at intersections |
| **Multi-level** | Supports hierarchical row and column indices |
| **Margins** | Adds subtotals and grand totals |
| **Fill values** | Handles missing data with fill_value parameter |
| **Multiple values** | Can aggregate multiple columns simultaneously |
| **Custom functions** | Accepts user-defined aggregation functions |

#### Pivot Table vs GroupBy

| Aspect | Pivot Table | GroupBy |
|--------|------------|---------|
| **Output shape** | Spreadsheet (2D) | Series/DataFrame |
| **Column headers** | Values become column headers | Grouped keys as index |
| **Best for** | Cross-tabular summaries | Sequential aggregation |
| **Readability** | More readable for 2-variable analysis | Better for programmatic use |
| **Equivalent to** | Excel Pivot Tables | SQL GROUP BY |

#### Applications
1. **Sales Analysis:** Revenue by product × region
2. **Education:** Average marks by student × subject
3. **Healthcare:** Patient count by disease × age group
4. **Finance:** Transaction amount by category × month
5. **HR:** Employee count by department × experience level

---

## Subtopic 5: Cross Tabulation

### Q1. "Explain Cross Tabulation and its uses with suitable example." *(Nov 2023 — 8 marks, Nov 2025 — 9 marks, May 2026 — 9 marks)*

> [!IMPORTANT]
> Asked with nearly IDENTICAL wording in 3 out of 4 papers, and appeared in all 4.

**Cross Tabulation** (also called **contingency table** or **crosstab**) is a statistical tool used to analyze the relationship between two or more categorical variables by displaying their frequency distribution in a matrix format.

#### Definition
Cross tabulation is a method of quantitatively analyzing the relationship between multiple variables by creating a table that shows the frequency (or other aggregate) for each combination of variable values.

#### Creating Cross Tabulations in Pandas

**Syntax:**
```python
pd.crosstab(
    index,           # Row variable(s)
    columns,         # Column variable(s)
    values=None,     # Values to aggregate (optional)
    aggfunc=None,    # Aggregation function (if values given)
    margins=False,   # Add row/column totals
    normalize=False  # Normalize (show proportions)
)
```

#### Detailed Example

**Survey Data:**

| Student | Gender | Stream      | Grade |
|---------|--------|-------------|-------|
| S1      | Male   | Science     | A     |
| S2      | Female | Commerce    | B     |
| S3      | Male   | Science     | A     |
| S4      | Female | Arts        | C     |
| S5      | Male   | Commerce    | B     |
| S6      | Female | Science     | A     |
| S7      | Male   | Arts        | B     |
| S8      | Female | Science     | A     |

```python
import pandas as pd

df = pd.DataFrame({
    'Student': ['S1','S2','S3','S4','S5','S6','S7','S8'],
    'Gender': ['Male','Female','Male','Female','Male','Female','Male','Female'],
    'Stream': ['Science','Commerce','Science','Arts','Commerce','Science','Arts','Science'],
    'Grade': ['A','B','A','C','B','A','B','A']
})

# Cross tabulation: Gender vs Stream (frequency count)
ct = pd.crosstab(df['Gender'], df['Stream'])
print(ct)
```

**Result:**

| Gender\Stream | Arts | Commerce | Science |
|---------------|------|----------|---------|
| **Female**    | 1    | 1        | 2       |
| **Male**      | 1    | 1        | 2       |

#### Variations of Cross Tabulation

**1. With Margins (Totals):**
```python
ct_margins = pd.crosstab(df['Gender'], df['Stream'], margins=True)
```

| Gender\Stream | Arts | Commerce | Science | **All** |
|---------------|------|----------|---------|---------|
| Female        | 1    | 1        | 2       | **4**   |
| Male          | 1    | 1        | 2       | **4**   |
| **All**       | **2**| **2**    | **4**   | **8**   |

**2. Normalized (Proportions):**
```python
# Normalize by rows (each row sums to 1)
ct_norm = pd.crosstab(df['Gender'], df['Stream'], normalize='index')
```

| Gender\Stream | Arts | Commerce | Science |
|---------------|------|----------|---------|
| Female        | 0.25 | 0.25     | 0.50    |
| Male          | 0.25 | 0.25     | 0.50    |

**3. With Values and Aggregation:**
```python
# Average marks by Gender and Stream
ct_agg = pd.crosstab(df['Gender'], df['Stream'], 
                     values=df['Grade'].map({'A':90,'B':75,'C':60}),
                     aggfunc='mean')
```

**4. Multi-level Cross Tabulation:**
```python
ct_multi = pd.crosstab([df['Gender'], df['Grade']], df['Stream'])
```

#### Uses of Cross Tabulation

1. **Market Research:** Analyze customer preferences across demographics (Age × Product preference)

2. **Healthcare:** Study disease incidence across gender and age groups

3. **Education:** Examine student performance across streams and grades

4. **Survey Analysis:** Understand response patterns across different categories

5. **Quality Control:** Defect rates by production line and shift

6. **Social Science:** Voting patterns by age group and region

7. **Statistical Testing:** Cross tabulations are the basis for the **Chi-Square test of independence** — testing whether two categorical variables are related

#### Cross Tabulation vs Pivot Table

| Aspect | Cross Tabulation | Pivot Table |
|--------|-----------------|-------------|
| **Default** | Frequency count | Mean |
| **Input** | Series/arrays | DataFrame |
| **Purpose** | Categorical relationship | General summarization |
| **Function** | `pd.crosstab()` | `pd.pivot_table()` |
| **Statistical use** | Chi-square test | Business reporting |

---

### Q2. "Explain in detail cross tabulation and Time Series." *(Nov 2024 — 9 marks)*

#### Part A: Cross Tabulation
*(See Q1 above for complete answer)*

Cross tabulation computes a frequency table of two or more categorical variables. The `pd.crosstab()` function in pandas creates a contingency table showing how often each combination of categories occurs.

#### Part B: Time Series

**Time Series** is a sequence of data points indexed (or listed or graphed) in time order. It is a series of data recorded at successive, equally spaced points in time.

**Characteristics of Time Series Data:**
1. **Trend** — Long-term increase or decrease
2. **Seasonality** — Regular periodic patterns
3. **Cyclicity** — Non-fixed period fluctuations
4. **Noise** — Random irregular variations

**Creating Time Series in Pandas:**
```python
import pandas as pd
import numpy as np

# Create date range
dates = pd.date_range('2024-01-01', periods=12, freq='M')

# Time series data
ts = pd.Series(np.random.randn(12), index=dates)
print(ts)

# Accessing by date
print(ts['2024-06'])          # Single month
print(ts['2024-Q2'])          # Quarter
print(ts['2024-01':'2024-06']) # Range
```

**Time Series Operations:**
```python
# Resampling: Monthly → Quarterly
quarterly = ts.resample('Q').mean()

# Shifting: Lag/Lead data
ts.shift(1)   # Shift forward by 1 period
ts.shift(-1)  # Shift backward by 1 period

# Rolling window: Moving average
ts.rolling(window=3).mean()

# Date range generation
pd.date_range('2024-01-01', '2024-12-31', freq='B')  # Business days
```

**Applications of Time Series:**
- Stock price analysis and forecasting
- Weather prediction
- Sales trend analysis
- Sensor data monitoring
- Economic indicators (GDP, inflation)

---

## Subtopic 6: Periods and Periods Arithmetic

### Q1. "Write a short note on Periods and Periods Arithmetic." *(Nov 2023 — 10 marks, Nov 2024 — 9 marks, May 2026 — 10 marks)*

> [!IMPORTANT]
> Asked in 3 out of 4 papers — high priority!

**Period** in pandas represents a span of time (a time interval) rather than a single point in time. While `Timestamp` represents a moment (e.g., "January 1, 2024, 10:30 AM"), a `Period` represents a duration (e.g., "January 2024" or "Q1 2024").

#### Creating Periods

```python
import pandas as pd

# Single Period
p1 = pd.Period('2024', freq='A-DEC')     # Annual period (year 2024)
p2 = pd.Period('2024-01', freq='M')       # Monthly period (January 2024)
p3 = pd.Period('2024-Q1', freq='Q-DEC')   # Quarterly period (Q1 2024)
p4 = pd.Period('2024-01-15', freq='D')    # Daily period (Jan 15, 2024)

print(p1)  # 2024
print(p2)  # 2024-01
print(p3)  # 2024Q1
print(p4)  # 2024-01-15
```

#### Period Attributes

```python
p = pd.Period('2024-06', freq='M')

print(p.start_time)   # 2024-06-01 00:00:00
print(p.end_time)     # 2024-06-30 23:59:59.999999999
print(p.year)         # 2024
print(p.month)        # 6
print(p.day)          # (depends on freq)
print(p.quarter)      # 2
print(p.freq)         # <MonthEnd>
print(p.freqstr)      # 'M'
```

#### Period Arithmetic

Periods support addition and subtraction with integers, which shifts the period by the given number of frequency units.

**1. Adding/Subtracting Integers:**
```python
p = pd.Period('2024-01', freq='M')

print(p + 1)    # 2024-02   (next month)
print(p + 3)    # 2024-04   (3 months later)
print(p - 1)    # 2023-12   (previous month)
print(p + 12)   # 2025-01   (12 months = 1 year later)
```

**2. Difference Between Periods:**
```python
p1 = pd.Period('2024-01', freq='M')
p2 = pd.Period('2024-06', freq='M')

diff = p2 - p1
print(diff)     # <5 * MonthEnds>  (5 months difference)

# Annual periods
y1 = pd.Period('2020', freq='A-DEC')
y2 = pd.Period('2024', freq='A-DEC')
print(y2 - y1)  # <4 * YearEnds: month=12>
```

**3. Comparison Operators:**
```python
p1 = pd.Period('2024-01', freq='M')
p2 = pd.Period('2024-06', freq='M')

print(p1 < p2)   # True
print(p1 == p2)   # False
print(p1 != p2)   # True
```

#### PeriodIndex — Arrays of Periods

```python
# Create PeriodIndex
pi = pd.period_range('2024-01', periods=6, freq='M')
print(pi)
# PeriodIndex(['2024-01', '2024-02', '2024-03', '2024-04', '2024-05', '2024-06'], 
#             dtype='period[M]')

# Use as DataFrame index
df = pd.DataFrame({
    'Revenue': [100, 150, 200, 180, 220, 250]
}, index=pi)
```

#### Frequency Conversion

```python
# Monthly to Annual
p = pd.Period('2024-06', freq='M')
print(p.asfreq('A-DEC'))     # 2024    (which year does June belong to?)
print(p.asfreq('A-JUN'))     # 2024    (fiscal year ending June)

# Annual to Monthly
p = pd.Period('2024', freq='A-DEC')
print(p.asfreq('M', how='start'))  # 2024-01  (first month of year)
print(p.asfreq('M', how='end'))    # 2024-12  (last month of year)

# Quarterly to Monthly
q = pd.Period('2024Q2', freq='Q-DEC')
print(q.asfreq('M', how='start'))  # 2024-04
print(q.asfreq('M', how='end'))    # 2024-06
```

#### Converting Between Timestamps and Periods

```python
# Timestamp → Period
ts = pd.Timestamp('2024-06-15 10:30:00')
p = ts.to_period('M')
print(p)  # 2024-06

# Period → Timestamp
p = pd.Period('2024-06', freq='M')
ts = p.to_timestamp()
print(ts)  # 2024-06-01 00:00:00

# DatetimeIndex → PeriodIndex
dates = pd.date_range('2024-01-01', periods=5, freq='M')
periods = dates.to_period()
```

#### Common Frequencies

| Code | Meaning | Example |
|------|---------|---------|
| `D` | Calendar day | 2024-01-15 |
| `B` | Business day | Mon–Fri |
| `W` | Weekly | 2024-W03 |
| `M` | Month end | 2024-01 |
| `Q` | Quarter end | 2024Q1 |
| `A` / `Y` | Annual | 2024 |
| `H` | Hourly | 2024-01-15 10:00 |
| `T` / `min` | Minute | 2024-01-15 10:30 |
| `S` | Second | 2024-01-15 10:30:00 |

#### Practical Application

```python
# Financial reporting with Periods
quarters = pd.period_range('2023Q1', '2024Q4', freq='Q')
revenue = pd.Series([100, 120, 90, 150, 110, 130, 95, 160], index=quarters)

# Which quarter had highest revenue?
print(revenue.idxmax())  # 2024Q4

# Year-over-year comparison (using Period arithmetic)
current = revenue['2024Q1']     # 110
previous = revenue['2023Q1']    # 100
yoy_growth = (current - previous) / previous * 100
print(f"YoY Growth: {yoy_growth}%")  # 10%
```

---

## Subtopic 7: Time Series Basics

### Q1. "Explain Time Series Basics with a suitable example and how time indexed data differs from regular datasets." *(May 2026 — 9 marks)*

#### What is a Time Series?

A **Time Series** is a sequence of data points collected or recorded at successive, equally spaced intervals of time. Time series data is fundamental in many domains — finance, weather, IoT sensors, economics, healthcare.

#### Key Components of Time Series

```
Time Series = Trend + Seasonality + Cyclicity + Noise (Residual)
```

| Component | Description | Example |
|-----------|-------------|---------|
| **Trend** | Long-term direction (upward/downward) | Population growth over decades |
| **Seasonality** | Regular, fixed-period patterns | Ice cream sales peaking every summer |
| **Cyclicity** | Irregular, non-fixed cycles | Business cycles (boom–recession) |
| **Noise** | Random, unpredictable variations | Daily stock price fluctuations |

#### Creating Time Series in Pandas

```python
import pandas as pd
import numpy as np

# Method 1: From DatetimeIndex
dates = pd.date_range('2024-01-01', periods=12, freq='M')
sales = pd.Series([200, 220, 250, 280, 300, 350, 320, 310, 290, 270, 240, 230], 
                  index=dates)
print(sales)

# Method 2: From a DataFrame with date column
df = pd.DataFrame({
    'Date': pd.date_range('2024-01-01', periods=5, freq='D'),
    'Temperature': [22, 24, 23, 25, 21]
})
df.set_index('Date', inplace=True)
```

#### How Time-Indexed Data Differs from Regular Datasets

| Feature | Regular Dataset | Time-Indexed Dataset |
|---------|----------------|---------------------|
| **Index** | Integer (0, 1, 2...) or arbitrary labels | DateTime (timestamps or periods) |
| **Ordering** | No inherent order | Chronological order is essential |
| **Slicing** | By position or label | By date/time ranges: `ts['2024-Q1']` |
| **Missing data** | Rows just absent | Gaps in time must be handled (interpolation) |
| **Resampling** | Not applicable | Can up/down-sample: daily → monthly |
| **Shifting** | Meaningless | Lag/lead analysis: `ts.shift(1)` |
| **Rolling** | Generic window | Time-aware windows: `rolling('30D')` |
| **Joining** | On keys | On time alignment (asof joins) |
| **Visualization** | Bar, scatter plots | Line plots with x-axis = time |
| **Stationarity** | Not relevant | Critical for modeling (mean/variance constant) |

#### Time Series Operations Example

```python
import pandas as pd
import numpy as np

# Create monthly sales data
dates = pd.date_range('2023-01', '2024-12', freq='M')
np.random.seed(42)
sales = pd.Series(np.random.randint(100, 500, len(dates)), index=dates)

# 1. Date-based slicing
q1_2024 = sales['2024-01':'2024-03']
print("Q1 2024 Sales:\n", q1_2024)

# 2. Resampling: Monthly → Quarterly
quarterly = sales.resample('Q').sum()
print("Quarterly Totals:\n", quarterly)

# 3. Shifting: Compare with previous month
monthly_change = sales - sales.shift(1)
print("Month-over-Month Change:\n", monthly_change)

# 4. Rolling: 3-month moving average
ma_3 = sales.rolling(window=3).mean()
print("3-Month MA:\n", ma_3)

# 5. Year selection
print(sales['2024'])  # All 2024 data
```

#### Practical Importance
- **Forecasting:** Predict future values (stock prices, demand)
- **Anomaly detection:** Identify unusual patterns (fraud, equipment failure)
- **Trend analysis:** Understand growth, decline, seasonality
- **Policy decisions:** Economic data drives monetary/fiscal policy

---

## Subtopic 8: Resampling and Frequency Conversion

### Q1. "Explain the concept of Resampling and its role in data analysis and smoothing." *(May 2026 — 8 marks)*

#### What is Resampling?

**Resampling** is the process of converting a time series from one frequency to another. It is a time-based version of group-by aggregation — instead of grouping by categories, you group by time intervals.

#### Two Types of Resampling

| Type | Direction | Description | Example |
|------|-----------|-------------|---------|
| **Downsampling** | High → Low frequency | Aggregate finer intervals into coarser | Daily → Monthly |
| **Upsampling** | Low → High frequency | Expand coarser intervals into finer | Monthly → Daily |

#### Downsampling (Most Common)

```python
import pandas as pd
import numpy as np

# Daily stock prices for 3 months
dates = pd.date_range('2024-01-01', '2024-03-31', freq='D')
prices = pd.Series(np.random.uniform(100, 200, len(dates)), index=dates)

# Downsample: Daily → Weekly (using mean)
weekly = prices.resample('W').mean()
print(weekly.head())

# Daily → Monthly (using different aggregations)
monthly_mean = prices.resample('M').mean()
monthly_sum = prices.resample('M').sum()
monthly_ohlc = prices.resample('M').ohlc()  # Open-High-Low-Close (finance)
monthly_last = prices.resample('M').last()   # Last day's value

# Multiple aggregations
monthly = prices.resample('M').agg(['mean', 'std', 'min', 'max', 'count'])
```

#### Upsampling

```python
# Monthly data
monthly_data = pd.Series([100, 150, 120], 
                         index=pd.date_range('2024-01', periods=3, freq='M'))

# Upsample: Monthly → Daily
daily = monthly_data.resample('D').asfreq()  # NaN for new dates
print(daily.head(10))

# Fill methods for upsampled data
daily_ffill = monthly_data.resample('D').ffill()     # Forward fill
daily_bfill = monthly_data.resample('D').bfill()     # Backward fill
daily_interp = monthly_data.resample('D').interpolate()  # Linear interpolation
```

#### Role in Data Smoothing

Resampling plays a critical role in **smoothing** noisy time series data:

**1. Noise Reduction through Downsampling:**
```python
# Noisy hourly sensor data → Smooth daily averages
hourly_temp = pd.Series(...)  # Very noisy
daily_avg = hourly_temp.resample('D').mean()  # Much smoother
```

**2. Combined with Rolling Windows:**
```python
# First resample to regular frequency, then apply rolling
regular = irregular_data.resample('H').mean()
smooth = regular.rolling(window=24).mean()  # 24-hour moving average
```

**3. Frequency Alignment:**
```python
# Align datasets with different frequencies
# Dataset A: Daily prices
# Dataset B: Monthly economic indicators
# → Resample A to monthly for comparison
monthly_prices = daily_prices.resample('M').mean()
comparison = pd.concat([monthly_prices, economic_indicators], axis=1)
```

#### Common Resampling Frequencies

| Code | Description |
|------|-------------|
| `T` / `min` | Minutely |
| `H` | Hourly |
| `D` | Calendar day |
| `B` | Business day |
| `W` | Weekly |
| `M` | Month end |
| `MS` | Month start |
| `Q` | Quarter end |
| `A` / `Y` | Year end |

#### Applications
- **Finance:** Tick data → 1-minute/5-minute candles → daily OHLC
- **IoT/Sensors:** Per-second readings → hourly/daily summaries
- **Weather:** Hourly observations → daily min/max/mean temperature
- **Business:** Daily transactions → weekly/monthly sales reports
- **Signal Processing:** Audio signal resampling for different sample rates

---

## Subtopic 9: Moving Window Functions

### Q1. "What are Moving Window Functions, and how are they useful in smoothing and analyzing time series data?" *(Nov 2025 — 9 marks)*

#### What are Moving Window Functions?

**Moving Window Functions** (also called **rolling window** or **sliding window** functions) compute a statistic over a fixed-size window of data points that "slides" across the time series. At each position, the window includes a set number of preceding (and optionally following) observations.

#### How It Works

```
Data:     [10, 20, 30, 40, 50, 60, 70]
Window=3:
  Step 1: [10, 20, 30]           → mean = 20
  Step 2:     [20, 30, 40]       → mean = 30
  Step 3:         [30, 40, 50]   → mean = 40
  Step 4:             [40, 50, 60]   → mean = 50
  Step 5:                 [50, 60, 70]   → mean = 60
Result:   [NaN, NaN, 20, 30, 40, 50, 60]
```

#### Types of Moving Window Functions in Pandas

**1. Rolling Window (`rolling`):**
Fixed-size window that moves one step at a time.

```python
import pandas as pd
import numpy as np

# Create noisy time series
dates = pd.date_range('2024-01-01', periods=30, freq='D')
np.random.seed(42)
data = pd.Series(np.cumsum(np.random.randn(30)) + 50, index=dates)

# Simple Moving Average (SMA)
sma_7 = data.rolling(window=7).mean()
sma_14 = data.rolling(window=14).mean()

# Rolling standard deviation
rolling_std = data.rolling(window=7).std()

# Rolling min and max
rolling_min = data.rolling(window=7).min()
rolling_max = data.rolling(window=7).max()
```

**2. Expanding Window (`expanding`):**
Window grows with each step — includes all data from start to current point.

```python
# Cumulative/expanding mean
expanding_mean = data.expanding().mean()

# Cumulative sum
cumsum = data.expanding().sum()

# Expanding min (running minimum)
running_min = data.expanding().min()
```

**3. Exponentially Weighted Moving (EWM) (`ewm`):**
Gives more weight to recent observations; older data points decay exponentially.

```python
# Exponentially Weighted Moving Average
ewma = data.ewm(span=7).mean()         # span-based decay
ewma2 = data.ewm(alpha=0.3).mean()     # direct alpha
ewma3 = data.ewm(halflife=3).mean()    # halflife-based decay
```

#### Comparison of Window Types

| Feature | Rolling | Expanding | EWM |
|---------|---------|-----------|-----|
| **Window size** | Fixed | Grows from 1 to n | All (weighted) |
| **Equal weights?** | Yes | Yes | No (exponential decay) |
| **Responsiveness** | Moderate | Low | High |
| **Smoothing** | Moderate | Heavy | Adaptive |
| **NaN at start** | window−1 NaNs | 0 NaNs | 0 NaNs |
| **Best for** | Trend detection | Cumulative metrics | Recent-trend focus |

#### How Moving Windows Help in Smoothing

**Problem:** Raw time series data is often noisy — random fluctuations make it hard to see trends.

**Solution:** Moving averages smooth out short-term noise while preserving the underlying trend.

```python
# Example: Smoothing noisy stock price data
# Raw data:  [100, 95, 105, 98, 110, 92, 108, 115, 90, 120]
# 3-day SMA: [NaN, NaN, 100, 99.3, 104.3, 100, 103.3, 105, 104.3, 108.3]
# → Much smoother! Trend becomes visible.
```

**Window Size Effect:**
- **Small window (3-5):** Less smoothing, more responsive to changes
- **Large window (20-50):** More smoothing, slower to respond
- **Trade-off:** Smoothness vs. responsiveness

#### How Moving Windows Help in Analysis

1. **Trend Identification:** Moving averages reveal upward/downward trends hidden in noisy data

2. **Support/Resistance in Finance:** 50-day and 200-day moving averages are used as support/resistance levels in stock analysis

3. **Crossover Signals:** When short-term MA crosses above long-term MA → bullish signal (Golden Cross); when below → bearish signal (Death Cross)

4. **Volatility Measurement:** Rolling standard deviation measures how volatile data is over time

5. **Anomaly Detection:** Points far from the moving average (outside rolling mean ± 2×rolling_std) may be anomalies

6. **Bollinger Bands:**
```python
# Upper and lower bounds for anomaly detection
rolling_mean = data.rolling(20).mean()
rolling_std = data.rolling(20).std()
upper_band = rolling_mean + 2 * rolling_std
lower_band = rolling_mean - 2 * rolling_std
```

#### Custom Rolling Functions

```python
# Custom function: rolling range (max - min)
data.rolling(window=7).apply(lambda x: x.max() - x.min())

# Rolling median (more robust than mean)
data.rolling(window=7).median()

# Rolling correlation between two series
series_a.rolling(window=30).corr(series_b)
```

---

## 📝 Exam Tips for Unit V

> [!TIP]
> **Guaranteed Questions:** Data Aggregation, Pivot Tables, and Cross Tabulation appeared in ALL 4 papers. These are free marks — memorize at least one code example for each.

> [!TIP]
> **Code is Important:** Unit V is very practical. Always include pandas code examples with output tables in your answers. Examiners expect `groupby()`, `pd.pivot_table()`, `pd.crosstab()`, `pd.Period()`, `rolling()`, and `resample()`.

### Quick-Reference Cheat Sheet

| Topic | Key Function | Must-Know Parameter |
|-------|-------------|-------------------|
| GroupBy | `df.groupby('col')` | `agg()`, `transform()`, `filter()` |
| Aggregation | `.agg(['sum','mean'])` | Multiple functions, named agg |
| Split-Apply-Combine | `groupby → apply → combine` | Three steps |
| Pivot Table | `pd.pivot_table()` | `values`, `index`, `columns`, `aggfunc`, `margins` |
| Cross Tabulation | `pd.crosstab()` | `margins`, `normalize` |
| Period | `pd.Period('2024-01', freq='M')` | `+`, `-`, `asfreq()` |
| Time Series | `pd.date_range()` | `freq` codes: D, M, Q, A |
| Resampling | `ts.resample('M').mean()` | Downsampling vs Upsampling |
| Rolling Window | `ts.rolling(window=7).mean()` | `window` size, `min_periods` |
| EWM | `ts.ewm(span=7).mean()` | `span`, `alpha`, `halflife` |

---

## ✅ All Unit V Questions Covered

| # | Question | Source | ✅ |
|---|----------|--------|---|
| 1 | Data Aggregation — importance for group operations | Nov 2023, 8m | ✅ |
| 2 | Short note on Data Aggregation | Nov 2023/2025, 10/9m | ✅ |
| 3 | Data Aggregation with example | Nov 2024, 9m | ✅ |
| 4 | Group By Mechanics technique | Nov 2023, 6m | ✅ |
| 5 | Group By Mechanics techniques (detailed) | Nov 2024, 9m | ✅ |
| 6 | Group By mechanism in data aggregation | Nov 2025, 9m | ✅ |
| 7 | Split-Apply-Combine steps | Nov 2023, 4m | ✅ |
| 8 | Pivot Tables (short note) | ALL 4 papers, 9-10m | ✅ |
| 9 | Cross Tabulation with example | 2023/2025/May2026, 8-9m | ✅ |
| 10 | Cross Tabulation and Time Series | Nov 2024, 9m | ✅ |
| 11 | Periods and Periods Arithmetic | 2023/2024/May2026, 9-10m | ✅ |
| 12 | Time Series Basics — time-indexed vs regular | May 2026, 9m | ✅ |
| 13 | Resampling — role in analysis and smoothing | May 2026, 8m | ✅ |
| 14 | Moving Window Functions | Nov 2025, 9m | ✅ |
