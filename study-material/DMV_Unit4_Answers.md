# Unit IV: Data Visualization and Data Wrangling — Complete Answers

> All questions from Nov/Dec 2023, 2024, 2025 and May/Jun 2026 papers answered in sequence.

---

## Subtopic 1: Force-Directed Techniques & Multidimensional Scaling

---

### Q1. Differentiate Force-directed Techniques and Multidimensional Scaling. [4 Marks — 2023]

**Answer:**

| Feature | Force-Directed Techniques | Multidimensional Scaling (MDS) |
|---------|--------------------------|-------------------------------|
| **Definition** | Graph layout algorithm that positions nodes using physical force simulation | Statistical technique that maps high-dimensional distances to low-dimensional space |
| **Input** | Graph / network with nodes and edges | Distance or dissimilarity matrix |
| **Model** | Physics-based: nodes repel (like electric charges), edges attract (like springs) | Mathematical optimization: preserve pairwise distances |
| **Output** | Aesthetically pleasing network layout | Low-dimensional (2D/3D) embedding of data points |
| **Data type** | Relational data (networks, graphs) | Any data with pairwise distances or similarities |
| **Objective** | Minimize edge crossings, distribute nodes evenly | Minimize stress/distortion between original and projected distances |
| **Applications** | Social networks, website link maps, biological networks | Customer segmentation, survey analysis, genomics |
| **Example algorithms** | Fruchterman-Reingold, Kamada-Kawai | Classical MDS, Non-metric MDS |
| **Interaction** | Nodes physically "move" in simulation | No physical simulation — purely mathematical |

---

### Q2. Explain in detail force-directed techniques in multidimensional Scaling. [7 Marks — 2023]

**Answer:**

### Force-Directed Techniques

**Force-directed techniques** are algorithms for drawing graphs (networks) in a visually appealing way by simulating a **physical system of forces**. Nodes are treated as physical objects that exert forces on each other.

**Core Idea:** Model the graph as a physical system where:
- **Attractive forces** (springs) pull connected nodes together.
- **Repulsive forces** (electric charges) push all nodes apart.
- The system reaches **equilibrium** when forces balance — this is the final layout.

#### Force Model

| Force | Acts Between | Effect | Analogy |
|-------|-------------|--------|---------|
| **Attractive** | Connected nodes (edges) | Pulls linked nodes closer | Spring connecting two balls |
| **Repulsive** | All node pairs | Pushes nodes apart | Same-charge particles repelling |
| **Gravity** (optional) | Each node ↔ center | Prevents disconnected components from drifting away | Gravitational pull toward center |

**Attractive Force (Hooke's Law):**

$$F_a = k \cdot (d - l)$$

Where $d$ = current distance, $l$ = ideal edge length, $k$ = spring constant.

**Repulsive Force (Coulomb's Law):**

$$F_r = \frac{C}{d^2}$$

Where $d$ = distance between nodes, $C$ = repulsion constant.

#### Algorithm (Fruchterman-Reingold)

```
1. Initialize: Place all nodes at random positions
2. REPEAT for each iteration:
   a. For each pair of nodes:
      - Calculate REPULSIVE force (push apart)
   b. For each edge (u, v):
      - Calculate ATTRACTIVE force (pull together)
   c. For each node:
      - Sum all forces acting on it
      - Move node in the direction of net force
      - Limit displacement by a "temperature" parameter
   d. REDUCE temperature (cooling schedule)
      - Early: Large movements (global optimization)
      - Late: Small movements (fine-tuning)
3. UNTIL convergence (forces balanced) or max iterations reached
```

#### Properties of Good Force-Directed Layouts

| Property | Description |
|----------|-------------|
| **Uniform edge length** | Edges should have similar lengths |
| **Uniform node distribution** | Nodes spread evenly across the canvas |
| **Minimal edge crossings** | Fewer crossings = more readable |
| **Symmetry** | Symmetric graphs should produce symmetric layouts |
| **Cluster revelation** | Densely connected subgroups appear as visual clusters |

#### Applications

- **Social Networks:** Visualizing friend connections, community detection.
- **Biological Networks:** Protein-protein interaction networks, metabolic pathways.
- **Web Structure:** Website link analysis, page rank visualization.
- **Software Engineering:** Call graphs, dependency diagrams.

---

### Q3. Explain the Force-directed Techniques and Multidimensional Scaling in detail. [9 Marks — 2024]

**Answer:**

*(Combines Force-Directed from Q2 above with MDS below.)*

**Force-Directed Techniques:** *(See Q2 above for complete answer.)*

---

### Multidimensional Scaling (MDS)

**MDS** is a statistical technique that takes a matrix of **pairwise distances or dissimilarities** between items and produces a **low-dimensional (usually 2D or 3D) spatial representation** that preserves these distances as faithfully as possible.

**Goal:** If two items are similar (small distance), they should be placed close together in the visualization. If dissimilar (large distance), they should be far apart.

#### How MDS Works

```
Input:  Distance/Dissimilarity matrix (n × n)
        d(i,j) = distance between item i and item j

Output: Coordinates in 2D (or 3D) space
        (x₁,y₁), (x₂,y₂), ..., (xₙ,yₙ)

Objective: Minimize STRESS
           Stress = √[ Σ(dᵢⱼ - δᵢⱼ)² / Σdᵢⱼ² ]
           
           where dᵢⱼ = original distance
                 δᵢⱼ = distance in the low-dimensional map
```

**Lower stress = better preservation of original distances.**

#### Types of MDS

| Type | Input | Assumption |
|------|-------|-----------|
| **Classical MDS (cMDS)** | Metric distances (Euclidean) | Distances are exact measurements; uses eigendecomposition |
| **Non-metric MDS** | Ordinal / rank-order data | Only the ranking of distances matters (1st closest, 2nd closest, etc.), not exact values |
| **Generalized MDS** | Mixed data types | Handles different kinds of dissimilarities |

#### Classical MDS Algorithm

```
1. Start with distance matrix D (n × n)
2. Convert D to a "doubly centered" matrix B:
   B = -½ · H · D² · H  (where H = I - 1/n · 11ᵀ is the centering matrix)
3. Compute eigenvalues and eigenvectors of B
4. Take top k eigenvectors (k = desired dimensions, usually 2)
5. Coordinates = Eigenvectors × √(Eigenvalues)
6. Plot the resulting 2D/3D coordinates
```

#### Example

5 cities with driving distances (km):

|  | Delhi | Mumbai | Chennai | Kolkata | Bangalore |
|--|-------|--------|---------|---------|-----------|
| Delhi | 0 | 1400 | 2180 | 1500 | 2150 |
| Mumbai | 1400 | 0 | 1340 | 2050 | 980 |
| Chennai | 2180 | 1340 | 0 | 1660 | 350 |
| Kolkata | 1500 | 2050 | 1660 | 0 | 1870 |
| Bangalore | 2150 | 980 | 350 | 1870 | 0 |

MDS produces a 2D map that approximately matches the geographic layout of these cities — Chennai and Bangalore appear close together, Delhi and Kolkata in the north, etc.

#### Applications of MDS

| Application | How MDS is Used |
|------------|----------------|
| **Market research** | Map brands by customer-perceived similarity — competing brands cluster together |
| **Psychology** | Map stimuli (colors, faces) based on perceived similarity ratings |
| **Ecology** | Map species communities by compositional similarity |
| **Genomics** | Visualize genetic distances between populations |
| **Text analysis** | Map documents by topic similarity |
| **Sensory science** | Map wines/foods by taste similarity |

---

### Q4. Describe the concept of Multidimensional Scaling and its role in Data Visualization. [9 Marks — 2025]

**Answer:**

*(Same as MDS section from Q3 above. For 9 marks, include all sections: definition, how it works, types, algorithm, example, and applications table.)*

---

### Q5. What are Force-directed Techniques in Graph Layout, and how do they help in visualizing complex data structures? [8 Marks — 2025]

**Answer:**

*(Same as Q2 above. For 8 marks, include the force model table, Fruchterman-Reingold algorithm, layout properties table, and applications.)*

**How Force-Directed Techniques Help Visualize Complex Data Structures:**

| Benefit | Explanation |
|---------|-------------|
| **Automatic layout** | No manual positioning needed — the algorithm finds aesthetically pleasing arrangements |
| **Cluster discovery** | Densely connected groups naturally cluster together in the layout |
| **Community detection** | Communities in social networks become visually apparent as tight clusters |
| **Hub identification** | Highly connected nodes appear central; peripheral nodes drift to edges |
| **Relationship clarity** | Strongly connected nodes are close; weakly connected are distant — distance encodes connection strength |
| **Scalability** | Can handle graphs with thousands of nodes (with optimizations like Barnes-Hut approximation) |
| **No assumptions** | Works for any graph structure — no prior knowledge of layout needed |

---

### Q6. What is multidimensional scaling (MDS) and how MDS helps in visualizing high-dimensional data. [6 Marks — May 2026]

**Answer:**

**Multidimensional Scaling (MDS)** is a dimensionality reduction technique that maps high-dimensional distance data into a low-dimensional space (2D or 3D) while preserving pairwise distances as faithfully as possible.

**How it works:**
1. Compute pairwise distances in original high-dimensional space.
2. Find low-dimensional coordinates that minimize **stress** (distortion of distances).
3. Plot the resulting 2D/3D coordinates.

$$\text{Stress} = \sqrt{\frac{\sum_{i<j}(d_{ij} - \delta_{ij})^2}{\sum_{i<j} d_{ij}^2}}$$

**How MDS Helps Visualize High-Dimensional Data:**

| # | Benefit |
|---|---------|
| 1 | **Reduces dimensions** — 100-dimensional data → 2D scatter plot viewable by humans |
| 2 | **Preserves relationships** — similar items appear close, dissimilar items far apart |
| 3 | **Reveals clusters** — natural groupings in high-dimensional space become visible as 2D clusters |
| 4 | **No feature assumption** — works from distances only, doesn't require feature vectors |
| 5 | **Intuitive interpretation** — resulting plot is a spatial map (like a geographic map of similarity) |
| 6 | **Outlier detection** — isolated points in the MDS plot indicate unusual items |

**Example:** 50 products described by 20 attributes → compute pairwise distances → MDS → 2D scatter plot where similar products cluster together → helps marketing identify product categories.

---

## Subtopic 2: Data Wrangling

---

### Q1. Describe the key steps involved in the process of data wrangling. [4 Marks — 2023]

### Q3. Describe the key steps involved in the process of data wrangling. [5 Marks — 2025]

**Answer:**

**Data Wrangling** (also called data munging) is the process of **cleaning, structuring, and transforming** raw data into a format suitable for analysis and visualization.

### Key Steps

```
Raw Data → Discovery → Structuring → Cleaning → Enriching → Validating → Publishing
```

| Step | Description | Example |
|------|-------------|---------|
| **1. Discovery** | Understanding the data — exploring structure, types, quality, and content | Examining a CSV: 10,000 rows, 25 columns, mixed types, 5% missing values |
| **2. Structuring** | Organizing data into a usable format (tables, hierarchies, reshaping) | Converting JSON API responses into tabular DataFrame |
| **3. Cleaning** | Fixing errors, handling missing values, removing duplicates, correcting types | Fill missing ages with median; remove duplicate customer IDs; fix date formats |
| **4. Enriching** | Adding new data or deriving new features | Adding "day of week" column from date; merging external weather data |
| **5. Validating** | Verifying data accuracy and consistency after transformations | Checking that all ages are between 0–120; ensuring foreign keys match |
| **6. Publishing** | Exporting the clean, structured data for downstream use | Saving as clean CSV, loading into database, passing to visualization pipeline |

---

### Q2. Explain the process of data wrangling in detail. [9 Marks — 2024]

**Answer:**

*(Expanded version for 9 marks — includes all steps with detailed sub-techniques.)*

**Data Wrangling** transforms messy, raw data into clean, structured data ready for analysis and visualization.

### Step 1: Data Discovery

Before cleaning, understand what you have:
- **Schema inspection:** Column names, data types, number of rows/columns.
- **Statistical profiling:** Min, max, mean, standard deviation for numerical columns.
- **Missing data assessment:** Percentage of nulls per column.
- **Distribution analysis:** Histograms, value counts for each column.

**Python:** `df.info()`, `df.describe()`, `df.isnull().sum()`

### Step 2: Data Structuring

| Technique | Description | Pandas Function |
|-----------|-------------|----------------|
| **Pivoting** | Convert rows to columns (long → wide format) | `df.pivot()`, `df.pivot_table()` |
| **Melting** | Convert columns to rows (wide → long format) | `pd.melt()` |
| **Stacking/Unstacking** | Reshape using hierarchical index | `df.stack()`, `df.unstack()` |
| **Flattening JSON** | Convert nested JSON to flat table | `pd.json_normalize()` |
| **Type conversion** | Ensure correct data types | `df.astype()`, `pd.to_datetime()` |

### Step 3: Data Cleaning

**a) Handling Missing Values:**

| Method | When to Use | Code |
|--------|-------------|------|
| **Drop rows** | Very few missing rows | `df.dropna()` |
| **Drop columns** | Column has >50% missing | `df.drop(columns=['col'])` |
| **Fill with mean/median** | Numerical, random missing | `df['col'].fillna(df['col'].mean())` |
| **Fill with mode** | Categorical data | `df['col'].fillna(df['col'].mode()[0])` |
| **Forward/backward fill** | Time series data | `df.fillna(method='ffill')` |
| **Interpolation** | Ordered data | `df.interpolate()` |

**b) Handling Duplicates:**
```python
df.duplicated().sum()     # Count duplicates
df.drop_duplicates()      # Remove duplicates
```

**c) Handling Outliers:**
- **IQR method:** Values below Q1-1.5×IQR or above Q3+1.5×IQR are outliers.
- **Z-score:** Values with |z| > 3 are outliers.
- **Actions:** Remove, cap (winsorize), or transform (log).

**d) String Cleaning:**
```python
df['name'] = df['name'].str.strip().str.lower().str.title()
```

### Step 4: Data Enrichment

- **Merging** external datasets (e.g., adding weather data to sales data).
- **Feature engineering** (creating new columns from existing ones).
- **Date feature extraction:** Year, month, day of week, quarter from date column.
- **Geocoding:** Converting addresses to latitude/longitude.

### Step 5: Data Validation

| Check | Validation |
|-------|-----------|
| **Range checks** | Age ∈ [0, 120], Price > 0 |
| **Uniqueness** | Primary keys should be unique |
| **Referential integrity** | Foreign keys should match primary keys |
| **Consistency** | State + PIN code should match |
| **Completeness** | Required fields should not be null |

### Step 6: Data Publishing

- Export as **CSV, Parquet, or database tables**.
- Document transformations for **reproducibility**.
- Create **data dictionaries** describing each column.
- Set up **automated pipelines** (Airflow, Prefect) for recurring wrangling.

---

## Subtopic 3: Matplotlib / Seaborn / Pandas Plotting

---

### Q1. Discuss various functions available in matplotlib. [7 Marks — 2023]

### Q3. Discuss various functions available in matplotlib. [6 Marks — May 2026]

**Answer:**

**matplotlib** is the foundational Python library for creating static, animated, and interactive visualizations. Its primary module is `matplotlib.pyplot` (commonly imported as `plt`).

### Core Plotting Functions

| Function | Description | Example Use |
|----------|-------------|-------------|
| `plt.plot(x, y)` | Line plot / Line chart | `plt.plot([1,2,3], [4,5,6])` |
| `plt.bar(x, height)` | Vertical bar chart | `plt.bar(['A','B','C'], [10,20,15])` |
| `plt.barh(y, width)` | Horizontal bar chart | `plt.barh(['A','B','C'], [10,20,15])` |
| `plt.scatter(x, y)` | Scatter plot | `plt.scatter(age, salary)` |
| `plt.hist(data, bins)` | Histogram | `plt.hist(scores, bins=20)` |
| `plt.pie(sizes, labels)` | Pie chart | `plt.pie([40,30,20,10], labels=['A','B','C','D'])` |
| `plt.boxplot(data)` | Box-and-whisker plot | `plt.boxplot([data1, data2])` |
| `plt.contour(X, Y, Z)` | Contour plot | Topographic map of f(x,y) |
| `plt.imshow(matrix)` | Display image / heatmap | `plt.imshow(correlation_matrix)` |
| `plt.stem(x, y)` | Stem plot (lollipop) | Discrete signal visualization |
| `plt.fill_between(x, y1, y2)` | Filled area between curves | Confidence band visualization |
| `plt.errorbar(x, y, yerr)` | Plot with error bars | Experiment results with uncertainty |

### Customization Functions

| Function | Purpose |
|----------|---------|
| `plt.title('Title')` | Set chart title |
| `plt.xlabel('X')` / `plt.ylabel('Y')` | Set axis labels |
| `plt.legend()` | Display legend |
| `plt.xlim(a, b)` / `plt.ylim(a, b)` | Set axis limits |
| `plt.xticks(values, labels)` | Customize x-axis ticks |
| `plt.grid(True)` | Add gridlines |
| `plt.annotate('text', xy, xytext)` | Add annotation with arrow |
| `plt.text(x, y, 'text')` | Add text at coordinates |
| `plt.colorbar()` | Add color scale bar (for heatmaps) |
| `plt.tight_layout()` | Adjust spacing to prevent overlap |

### Figure and Subplot Management

| Function | Purpose |
|----------|---------|
| `plt.figure(figsize=(10,6))` | Create new figure with custom size |
| `plt.subplot(rows, cols, index)` | Create subplot in grid layout |
| `fig, axes = plt.subplots(2, 2)` | Create multiple subplots at once |
| `plt.savefig('chart.png', dpi=300)` | Save figure to file |
| `plt.show()` | Display the figure |
| `plt.close()` | Close current figure (free memory) |

### Style Functions

| Function | Purpose |
|----------|---------|
| `plt.style.use('seaborn')` | Apply built-in style theme |
| `plt.rcParams['font.size'] = 14` | Set global font size |

### Example: Complete Plot

```python
import matplotlib.pyplot as plt

months = ['Jan', 'Feb', 'Mar', 'Apr', 'May']
sales  = [120, 150, 180, 160, 200]

plt.figure(figsize=(8, 5))
plt.bar(months, sales, color='steelblue', edgecolor='black')
plt.title('Monthly Sales Report 2025', fontsize=16)
plt.xlabel('Month')
plt.ylabel('Sales (₹ Lakhs)')
plt.grid(axis='y', alpha=0.3)
plt.tight_layout()
plt.savefig('sales_report.png', dpi=300)
plt.show()
```

---

### Q2. How does matplotlib compare to pandas and seaborn in terms of Data Visualization capabilities? [6 Marks — 2025]

**Answer:**

| Feature | matplotlib | pandas plotting | seaborn |
|---------|-----------|-----------------|---------|
| **Level** | Low-level (full control) | High-level wrapper over matplotlib | High-level statistical visualization |
| **Ease of use** | Verbose — requires many lines | Very easy — `df.plot()` | Easy — one-liners for complex plots |
| **Customization** | Maximum control over every element | Limited (delegates to matplotlib) | Good defaults, customizable via matplotlib |
| **Statistical features** | None built-in | None | Built-in (regression lines, KDE, confidence intervals) |
| **Default aesthetics** | Plain, requires manual styling | Basic (inherits matplotlib) | Beautiful defaults, modern themes |
| **Data input** | Arrays, lists | DataFrames directly | DataFrames directly |
| **Plot types** | All basic + advanced | Basic (line, bar, hist, scatter, etc.) | Statistical (violin, pair, heatmap, joint, swarm, box) |
| **Multi-plot** | Manual subplot management | Easy grouped plots | FacetGrid for automatic multi-panel |
| **Learning curve** | Steepest | Easiest | Moderate |
| **Use case** | Full custom publication-quality charts | Quick EDA on DataFrames | Statistical analysis and attractive defaults |

**When to use each:**

- **matplotlib:** When you need full control — custom annotations, unusual layouts, complex multi-panel figures.
- **pandas:** Quick exploratory plots during data analysis — `df['col'].hist()`, `df.plot.scatter(x='a', y='b')`.
- **seaborn:** Statistical visualizations — distribution plots, correlation heatmaps, pair plots, regression plots.

---

### Q4. What is seaborn? Discuss the advantages over matplotlib. [6 Marks — May 2026]

**Answer:**

### What is Seaborn?

**Seaborn** is a Python data visualization library **built on top of matplotlib** that provides a high-level interface for creating attractive and informative statistical graphics. It is tightly integrated with **pandas DataFrames**.

```python
import seaborn as sns
sns.scatterplot(data=df, x='height', y='weight', hue='gender')
```

### Key Features

| Feature | Description |
|---------|-------------|
| **Statistical plots** | Violin, swarm, strip, pair, joint, regression plots |
| **Built-in themes** | `darkgrid`, `whitegrid`, `dark`, `white`, `ticks` |
| **Color palettes** | `deep`, `muted`, `pastel`, `bright`, `colorblind` |
| **DataFrame integration** | Pass column names directly as x, y, hue parameters |
| **FacetGrid** | Automatically create multi-panel plots split by categories |
| **Aggregation** | Built-in aggregation with confidence intervals |

### Advantages of Seaborn over Matplotlib

| # | Advantage | Detail |
|---|-----------|--------|
| 1 | **Beautiful defaults** | Seaborn charts look polished out of the box. Matplotlib requires extensive manual styling. |
| 2 | **Less code** | A complex statistical plot takes 1-2 lines in seaborn vs 10-20 in matplotlib. |
| 3 | **Statistical integration** | Built-in regression lines, KDE, bootstrapped confidence intervals, distribution fitting. |
| 4 | **DataFrame-native** | Accepts column names directly — `sns.boxplot(x='dept', y='salary', data=df)`. Matplotlib needs raw arrays. |
| 5 | **Specialized plot types** | Violin plot, pair plot, joint plot, swarm plot, heatmap with annotations — not easily available in matplotlib. |
| 6 | **Automatic legend & coloring** | Adding `hue='category'` automatically colors by category and adds a legend. |
| 7 | **FacetGrid** | Automatic subplot panels split by a categorical variable — `sns.FacetGrid(df, col='region')`. |
| 8 | **Colorblind-safe palettes** | Built-in `colorblind` palette ensures accessibility. |

### Example Comparison

**Matplotlib (10 lines):**
```python
import matplotlib.pyplot as plt
fig, ax = plt.subplots()
colors = ['blue' if g=='M' else 'red' for g in df['gender']]
ax.scatter(df['height'], df['weight'], c=colors, alpha=0.6)
ax.set_xlabel('Height')
ax.set_ylabel('Weight')
ax.set_title('Height vs Weight')
# Manual legend creation needed...
plt.show()
```

**Seaborn (2 lines):**
```python
import seaborn as sns
sns.scatterplot(data=df, x='height', y='weight', hue='gender')
```

Same result, far less code, automatic legend and coloring!

---

## Subtopic 4: Graph Layout Techniques

---

### Q1. Explain effective graph layout techniques in data visualization. [6 Marks — 2023]

### Q2. Describe any two layout techniques used in graph visualization with examples. [6 Marks — May 2026]

**Answer:**

**Graph Layout Techniques** determine how nodes and edges of a graph (network) are positioned on a 2D canvas. The goal is to produce a readable, aesthetically pleasing layout that reveals the graph's structure.

### Key Graph Layout Techniques

#### 1. Force-Directed Layout

- Simulates a **physical system** — nodes repel each other (like charges), edges attract connected nodes (like springs).
- Iterates until equilibrium.
- **Best for:** General-purpose network visualization, community detection.
- **Example:** Visualizing a social network — friend groups naturally cluster.
- **Algorithms:** Fruchterman-Reingold, Kamada-Kawai, ForceAtlas2.

```
      A --- B            After Force-Directed:
      |     |            Nodes spread out evenly,
      C --- D            connected nodes stay close.
      |
      E
```

#### 2. Hierarchical / Tree Layout

- Arranges nodes in **layers/levels** (top-down or left-right).
- Root at the top, children below.
- **Best for:** Organizational charts, file systems, family trees, decision trees.
- **Example:** Company hierarchy — CEO at top, departments below, employees at bottom.
- **Algorithms:** Sugiyama (layered), Reingold-Tilford (tree).

```
         CEO
       /     \
     VP1      VP2
    / \      / \
  Mgr1 Mgr2 Mgr3 Mgr4
```

#### 3. Circular Layout

- Places all nodes on a **circle**.
- Edges are drawn as lines (or curves) between positions on the circle.
- **Best for:** Showing connections in a fixed set of entities, chord diagrams.
- **Example:** Trade relationships between countries — countries around a circle, trade volume as edge thickness.

```
        A
      /   \
    F       B
    |       |
    E       C
      \   /
        D
```

#### 4. Grid / Matrix Layout

- Arranges nodes in a **regular grid** pattern.
- Useful when topological structure is less important than systematic positioning.
- **Best for:** Adjacency matrices, circuit diagrams, periodic tables.
- **Example:** Chip layout design — components placed on a grid.

#### 5. Spectral Layout

- Uses **eigenvectors of the graph's adjacency or Laplacian matrix** to determine node positions.
- Mathematically optimal in terms of minimizing edge lengths.
- **Best for:** Graphs with clear community structure.

### Properties of Good Graph Layouts

| Property | Description |
|----------|-------------|
| Minimal edge crossings | Fewer crossings = easier to read |
| Uniform edge length | Edges should be similar length |
| Symmetry | Symmetric structures should look symmetric |
| Cluster visibility | Dense subgroups should be visually grouped |
| Label readability | Nodes and labels should not overlap |

---

## Subtopic 5: Bipartite Graphs

---

### Q1. Explain Bipartite Graph and its applications. [6 Marks — 2023]

**Answer:**

### Bipartite Graph

A **Bipartite Graph** is a graph whose nodes can be divided into **two disjoint sets** (U and V) such that every edge connects a node in U to a node in V. No edge connects nodes within the same set.

**Formal Definition:** A graph G = (V, E) is bipartite if V can be partitioned into two sets U and W such that every edge (u, w) ∈ E has u ∈ U and w ∈ W.

```
    Set U              Set V
    
    u1 ─────────────── v1
    u2 ─────────────── v2
    u1 ─────────────── v3
    u3 ─────────────── v2
    u3 ─────────────── v3
```

### Properties

| Property | Description |
|----------|-------------|
| **Two disjoint sets** | Nodes split into exactly two groups |
| **No intra-set edges** | No edges within U or within V |
| **2-colorable** | Can color all U nodes red and V nodes blue with no two adjacent nodes sharing a color |
| **Can have unequal sets** | |U| and |V| can be different sizes |

### Visualization

Bipartite graphs are typically visualized with:
- **Two-column layout:** U nodes on the left, V nodes on the right, edges connecting across.
- **Adjacency matrix:** U as rows, V as columns, edges as filled cells.

### Applications

| # | Application | U (Set 1) | V (Set 2) | Edges |
|---|-------------|-----------|-----------|-------|
| 1 | **Recommendation systems** | Users | Products | User purchased/rated product |
| 2 | **Job matching** | Candidates | Jobs | Candidate qualified for job |
| 3 | **Student-Course enrollment** | Students | Courses | Student enrolled in course |
| 4 | **Author-Paper networks** | Authors | Papers | Author wrote paper |
| 5 | **Doctor-Patient** | Doctors | Patients | Doctor treats patient |
| 6 | **Movie-Actor** | Movies | Actors | Actor appeared in movie |
| 7 | **Supply chain** | Suppliers | Retailers | Supplier provides to retailer |
| 8 | **Matching problems** | Men | Women | Preference for stable matching (Gale-Shapley algorithm) |

### Algorithms on Bipartite Graphs

| Algorithm | Purpose |
|-----------|---------|
| **Maximum Matching** | Find largest set of edges with no shared nodes (e.g., maximum job assignments) |
| **Hungarian Algorithm** | Optimal assignment with minimum cost |
| **Bipartite checking** | BFS/DFS to verify 2-colorability |

---

## Subtopic 6: Reshaping and Pivoting

---

### Q1. Explain importance of reshaping and pivoting in data visualization. [8 Marks — 2024]

### Q2. Write short notes on Reshaping and Pivoting. [6 Marks — May 2026]

**Answer:**

### Reshaping

**Reshaping** is the process of converting data between different structural formats — typically between **wide format** and **long (tidy) format** — to suit the requirements of analysis and visualization tools.

**Wide Format:**
| Student | Math | Science | English |
|---------|------|---------|---------|
| Alice | 85 | 90 | 78 |
| Bob | 72 | 88 | 95 |

**Long Format (after melting/reshaping):**
| Student | Subject | Score |
|---------|---------|-------|
| Alice | Math | 85 |
| Alice | Science | 90 |
| Alice | English | 78 |
| Bob | Math | 72 |
| Bob | Science | 88 |
| Bob | English | 95 |

### Key Reshaping Operations in Pandas

| Operation | Function | Direction | Description |
|-----------|----------|-----------|-------------|
| **Melt** | `pd.melt()` | Wide → Long | Unpivots columns into rows |
| **Pivot** | `df.pivot()` | Long → Wide | Converts rows into columns |
| **Stack** | `df.stack()` | Columns → Index | Pivots column level to innermost row index |
| **Unstack** | `df.unstack()` | Index → Columns | Pivots innermost row index to columns |
| **Transpose** | `df.T` | Rows ↔ Columns | Swaps rows and columns |

### Pivoting

**Pivoting** creates a **summary table** by reorganizing data — one column becomes the new index, another becomes columns, and values fill the cells.

```python
# Long format → Pivot table
df.pivot(index='Student', columns='Subject', values='Score')
```

**Pivot Table** (with aggregation):
```python
pd.pivot_table(df, values='Sales', index='Region',
               columns='Quarter', aggfunc='sum')
```

| Region | Q1 | Q2 | Q3 | Q4 |
|--------|-----|-----|-----|-----|
| North | 120 | 150 | 130 | 180 |
| South | 90 | 110 | 100 | 140 |

### Importance in Data Visualization

| # | Importance |
|---|-----------|
| 1 | **Visualization libraries require specific formats** — seaborn's `hue` parameter needs long format; heatmaps need wide format. Reshaping ensures data matches the tool's expectation. |
| 2 | **Grouped bar charts** need long format with a "category" column to split bars by group. Melting converts wide data to this format. |
| 3 | **Heatmaps** need wide format (matrix) — pivoting creates the rows × columns matrix for `sns.heatmap()`. |
| 4 | **Faceted plots** (small multiples) need long format with a column to split by — melting provides this. |
| 5 | **Aggregation before visualization** — pivot tables pre-compute summaries (totals, averages) that can be directly plotted. |
| 6 | **Cross-tabulation** is a form of pivoting that counts frequencies — directly usable for bar charts and heatmaps. |
| 7 | **Time series analysis** often requires reshaping — dates as index, variables as columns (wide) or stacked (long). |

---

## Subtopic 7: Pulling Under Constraints Model

---

### Q1. Write a short note on Pulling Under Constraints Model. [8 Marks — 2024]

### Q2. Describe the pulling under constraints model in graph visualization. [6 Marks — May 2026]

**Answer:**

### Pulling Under Constraints Model

The **Pulling Under Constraints (PUC)** model is a graph layout technique that positions nodes by **pulling them toward desired positions** while respecting a set of **constraints**. It is an extension of force-directed methods that adds the ability to enforce specific layout requirements.

### Core Concept

In a standard force-directed layout, nodes move freely based on forces. The PUC model adds **constraints** that restrict or guide node positions:

```
Standard Force-Directed:  Nodes move freely under forces
PUC Model:                Nodes move under forces + must satisfy constraints
```

### How It Works

1. **Define the graph** — nodes and edges.
2. **Define constraints** — rules that the layout must satisfy:
   - **Position constraints:** "Node A must be at position (x, y)"
   - **Alignment constraints:** "Nodes A, B, C must be on the same horizontal line"
   - **Ordering constraints:** "Node A must be to the left of Node B"
   - **Clustering constraints:** "Nodes in group G must stay within a bounding box"
   - **Separation constraints:** "Minimum distance between nodes ≥ d"
   - **Non-overlap constraints:** "No two nodes can overlap"
3. **Apply forces** — attractive (spring) and repulsive (charge) forces as in standard force-directed layout.
4. **Project onto constraints** — after each force iteration, adjust node positions to satisfy all constraints.
5. **Iterate** until convergence — forces are balanced AND all constraints are satisfied.

### Mathematical Formulation

The PUC model solves an optimization problem:

$$\text{Minimize: } \sum_{(i,j) \in E} w_{ij} \|p_i - p_j - d_{ij}\|^2$$

**Subject to constraints:**
- $x_i \leq x_j$ (ordering)
- $y_i = y_j$ (alignment)
- $\|p_i - p_j\| \geq d_{\min}$ (separation)

Where $p_i$ = position of node $i$, $w_{ij}$ = edge weight, $d_{ij}$ = desired edge length.

### Advantages over Standard Force-Directed

| # | Advantage |
|---|-----------|
| 1 | **Preserves domain semantics** — can enforce that a manager is above subordinates |
| 2 | **Prevents overlap** — labels and nodes don't collide |
| 3 | **Maintains ordering** — timelines, hierarchies, workflows respect left-to-right or top-to-bottom order |
| 4 | **Group coherence** — related nodes stay within defined regions |
| 5 | **User control** — allows manual pinning of important nodes while auto-laying out the rest |

### Applications

| Application | Constraints Used |
|------------|-----------------|
| **Organizational charts** | Hierarchy levels, left-to-right ordering by seniority |
| **UML diagrams** | Class alignment, non-overlap, inheritance direction |
| **Workflow diagrams** | Left-to-right temporal ordering |
| **Map overlays** | Geographic position constraints |
| **Circuit layouts** | Component placement within board boundaries |

---

## Subtopic 8: Combining and Merging Data Sets

---

### Q1. Explain the differences between Combining and Merging Data Sets. When should each technique be used? [6 Marks — 2025]

**Answer:**

### Combining Data Sets (Concatenation)

**Combining** (concatenation) stacks datasets **vertically** (adding rows) or **horizontally** (adding columns) without any matching on keys.

```python
pd.concat([df1, df2], axis=0)   # Vertical (stack rows)
pd.concat([df1, df2], axis=1)   # Horizontal (stack columns)
```

**Vertical Concatenation (axis=0):**
```
df1:  | Name  | Age |      df2:  | Name  | Age |
      | Alice | 25  |            | Dave  | 30  |
      | Bob   | 28  |            | Eve   | 22  |

Result: | Name  | Age |
        | Alice | 25  |
        | Bob   | 28  |
        | Dave  | 30  |
        | Eve   | 22  |
```

### Merging Data Sets (Join)

**Merging** combines datasets based on a **common key column** (like SQL JOIN). Rows are matched on shared values.

```python
pd.merge(df1, df2, on='StudentID', how='inner')
```

**Example:**
```
df1: | StudentID | Name  |      df2: | StudentID | Grade |
     | 101       | Alice |           | 101       | A     |
     | 102       | Bob   |           | 103       | B     |

Inner Merge: | StudentID | Name  | Grade |
             | 101       | Alice | A     |
```

### Types of Merge (Join)

| Type | Keeps |
|------|-------|
| **Inner** | Only matching keys in both datasets |
| **Left** | All rows from left + matching from right (NaN for no match) |
| **Right** | All rows from right + matching from left |
| **Outer** | All rows from both (NaN for no match) |

### Comparison

| Feature | Combining (Concatenation) | Merging (Join) |
|---------|--------------------------|----------------|
| **Mechanism** | Stacking rows or columns | Matching on key columns |
| **Key required?** | No | Yes (common column) |
| **Data relationship** | Same structure, different observations | Related tables with shared key |
| **SQL equivalent** | UNION ALL | JOIN |
| **Function** | `pd.concat()` | `pd.merge()`, `df.join()` |
| **Direction** | Vertical (axis=0) or Horizontal (axis=1) | Based on key matching |

### When to Use Each

| Scenario | Use |
|----------|-----|
| Appending monthly sales files (Jan.csv + Feb.csv + Mar.csv) | **Combine** (concat vertically) |
| Adding new columns from a different source (same rows) | **Combine** (concat horizontally) |
| Joining customer table with orders table on CustomerID | **Merge** (inner/left join) |
| Combining student info with grades on StudentID | **Merge** |
| Stacking survey responses from multiple cities | **Combine** (concat vertically) |
| Linking products to categories via CategoryID | **Merge** |

---

> [!TIP]
> **Exam Strategy for Unit IV:**
> - **Force-Directed Techniques & MDS** appeared in ALL 4 papers — this is THE most important topic. Know both concepts with formulas and examples.
> - **Data Wrangling** (3/4 papers) — memorize the 6-step process (Discovery → Publishing).
> - **Matplotlib** (3/4 papers) — know the main plotting functions table and a code example.
> - **Pulling Under Constraints** appeared twice (2024, May 2026) — rising priority, prepare it.
> - **Reshaping & Pivoting** — know melt vs pivot with DataFrame examples.
> - Budget ~30 min for Unit IV (17–18 marks).
