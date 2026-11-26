# SPPU B.E. AI & DS — Data Modeling & Visualization (417522) End-Sem Prep Hub

Comprehensive study material, PYQ trend analysis, and unit-wise exam solutions for **Data Modeling & Visualization (417522)**, Savitribai Phule Pune University (SPPU) — Fourth Year B.E. Artificial Intelligence & Data Science (2019 Pattern), Semester VII.

---

## 📂 Repository Structure

```text
├── syllabus.txt                                 # SPPU Official Syllabus (Units III to VI)
├── Nov_Dec_2023.pdf                             # End-Sem Question Paper Nov/Dec 2023
├── Nov_Dec_2024.pdf                             # End-Sem Question Paper Nov/Dec 2024
├── Nov_Dec_2025.pdf                             # End-Sem Question Paper Nov/Dec 2025
├── May_Jun_2026.pdf                             # End-Sem Question Paper May/Jun 2026
├── DMV TB.pdf                                   # Reference Textbook (Units III - VI)
└── study-material/
    ├── DMV_Question_Paper_Analysis.md           # In-depth PYQ trend & frequency analysis (2023-2026)
    ├── DMV_Unit3_Answers.md                     # Unit III complete PYQ solutions with diagrams
    ├── DMV_Unit4_Answers.md                     # Unit IV complete PYQ solutions with code & charts
    ├── DMV_Unit5_Answers.md                     # Unit V complete PYQ solutions with pandas code
    └── DMV_Unit6_Answers.md                     # Unit VI complete PYQ solutions with medical imaging & tools
```

---

## 📑 Quick Navigation & Study Resources

### 1. 📊 Trend Analysis
* **[Question Paper Analysis (2023–2026)](study-material/DMV_Question_Paper_Analysis.md)**:
  * Unit-wise question distribution across all 4 previous examination papers.
  * Subtopic-wise frequency heatmaps and 100% recurring patterns.
  * Top 15 high-priority questions to secure maximum marks.
  * Year-over-year evolution and newly introduced topics from May 2026.

---

### 2. 📖 Unit-wise Solved PYQs

#### **[Unit III: Basics of Data Visualization](study-material/DMV_Unit3_Answers.md)** *(Q1 / Q2 — 17–18 Marks)*
* **Types of Data Visualization**: Temporal, Hierarchical, Network, Multidimensional, Geospatial (with examples & use cases).
* **Presentation vs. Exploratory Graphics**: Detailed comparison, workflows, and target audiences.
* **Data Handling**: Missing values, normalization, scalability, performance, and visualization accuracy.
* **Scientific Design Choices**: Color maps (perceptual uniformity), visual encodings (Cleveland-McGill hierarchy), aspect ratios.
* **Statistical Historiography & Computational Statistics**: Evolution of data graphics, integration of computation and statistical inference.
* **Static Graphics & 3-D Plots**: Features of complete plots, customization, output formats (raster vs. vector), speed considerations.

#### **[Unit IV: Data Visualization and Data Wrangling](study-material/DMV_Unit4_Answers.md)** *(Q3 / Q4 — 17–18 Marks)*
* **Force-Directed Techniques & Multidimensional Scaling (MDS)**: Spring-electrical model, metric vs. non-metric MDS, stress minimization.
* **Data Wrangling**: 6-step lifecycle (Discovery, Structuring, Cleaning, Enriching, Validating, Publishing).
* **Plotting with Matplotlib & Seaborn**: Comparison of capabilities, code examples, statistical visualizations.
* **Graph Layout Techniques**: Circular, tree/hierarchical, grid, orthogonal, spectral layouts.
* **Pulling Under Constraints Model**: Constrained graph layout optimization.
* **Reshaping, Pivoting & Bipartite Graphs**: `melt()`, `pivot()`, two-mode network modeling and applications.

#### **[Unit V: Data Aggregation and Analysis](study-material/DMV_Unit5_Answers.md)** *(Q5 / Q6 — 18 Marks)*
* **Data Aggregation**: Group operations, built-in vs. custom functions, importance in BI and reporting.
* **Group By Mechanics**: Detailed mechanics, lazy evaluation, grouping keys, multi-column grouping.
* **Split-Apply-Combine Strategy**: Hadley Wickham paradigm explained with visual flow diagrams.
* **Pivot Tables**: `pd.pivot_table()`, multi-indexing, margins/totals, code implementations.
* **Cross Tabulation**: `pd.crosstab()`, contingency tables, normalization, Chi-Square test linkage.
* **Periods & Periods Arithmetic**: `pd.Period`, frequency conversions, period shifts, financial applications.
* **Time Series Basics & Resampling**: Datetime indexing, downsampling vs. upsampling, moving window functions (`rolling`, `expanding`, `ewm`).

#### **[Unit VI: Medical Images, Reconstruction & Case Study Tools](study-material/DMV_Unit6_Answers.md)** *(Q7 / Q8 — 17–18 Marks)*
* **Data Reconstruction**: Analytical (FBP), Iterative (MLEM, OSEM, ART), Fourier, statistical, and deep learning techniques.
* **PET Images**: Principle, radiotracers (¹⁸F-FDG), positron emission, annihilation, coincidence detection, applications.
* **Ultrasound Images**: Pulse-echo physics, acoustic impedance, A/B/M modes, Color Doppler, clinical workflows.
* **Magnetic Resonance Imaging (MRI)**: Nuclear magnetic resonance, RF excitation, T1/T2 relaxation, k-space, Fourier reconstruction.
* **Enterprise Modeling Tools**:
  * **ER/Studio**: Logical/Physical modeling, forward/reverse engineering, Team Server, HIPAA/enterprise compliance.
  * **Erwin Data Modeler & DbSchema Pro**: Universal schema design, relational browsing, test data generation.
  * **LucidChart**: Cloud collaboration, real-time diagramming, advantages over traditional desktop modeling tools.
  * **SQL Database Modeler, Archi, Pgmodeler**: Cloud DDL modeling, ArchiMate enterprise architecture, PostgreSQL-native design.
* **Medical Image Case Study**: PACS workflow, DICOM data modeling, and automated medical image analysis.

---

## 🎯 Examination Strategy & Blueprint

1. **Unit V is 100% Predictable**: Data Aggregation, Pivot Tables, and Cross Tabulation have appeared in **every single paper** with near-identical wording. Preparing these guarantees full marks in Q5/Q6.
2. **Unit VI Fixed Pairs**: One alternative features PET / Ultrasound / MRI physics; the other focuses on Data Reconstruction and Modeling Tools (ER/Studio, LucidChart).
3. **Unit IV Core Theme**: Force-Directed Layouts vs. Multidimensional Scaling (MDS) appears in 4/4 papers.
4. **Code & Diagrams**: Always draw schematic flow diagrams (Split-Apply-Combine, PET coincidence ring, MRI k-space) and provide clean pandas syntax snippets for Unit IV & V.

---

*Curated for SPPU B.E. AI & DS Final Year Students (Pattern 2019).*
