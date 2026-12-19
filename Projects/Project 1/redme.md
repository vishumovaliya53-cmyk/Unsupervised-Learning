 <div align="center">

<img src="https://img.shields.io/badge/━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━-49352D?style=for-the-badge" />

# MALL CUSTOMER SEGMENTATION

### CUSTOMER INTELLIGENCE & CLUSTERING ANALYTICS

**UNSUPERVISED MACHINE LEARNING · PRACTICAL PROJECT 01**

<img src="https://img.shields.io/badge/DATA%20SCIENCE-594238?style=for-the-badge" />
<img src="https://img.shields.io/badge/PYTHON-806858?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/CLUSTERING-B58B78?style=for-the-badge" />

*Discover Patterns. Decode Behaviour. Drive Decisions.*

**RED & WHITE SKILL EDUCATION**

</div>

---

<div align="center">

## THE ANALYTICS OVERVIEW

| 200 | 05 | 03 | 01 |
|:---:|:---:|:---:|:---:|
| **CUSTOMERS** | **FEATURES** | **ALGORITHMS** | **PROJECT** |
| Customer records | Input variables | Clustering models | Case study |

</div>

## ◈ 01 — EXECUTIVE OVERVIEW

### From Raw Customer Data to Intelligent Segments

Customer segmentation is a powerful analytical approach that identifies groups of customers with similar characteristics, preferences and spending patterns.

This project explores the Mall Customers dataset using three Unsupervised Machine Learning algorithms. The objective is to discover meaningful customer groups and translate analytical findings into practical business strategies.

### Project Intelligence

| DIMENSION | PROJECT DETAILS |
|:---|:---|
| Project | Mall Customer Segmentation |
| Domain | Data Analytics & Machine Learning |
| Learning Type | Unsupervised Learning |
| Dataset | Mall Customers |
| Algorithms | K-Means, Hierarchical, DBSCAN |
| Environment | Jupyter Notebook |
| Language | Python |
| Repository | GitHub |

> **CORE OBJECTIVE:** Discover hidden customer patterns and create meaningful customer segments for better marketing decisions.

---

## ◈ 02 — DATASET INTELLIGENCE

### Understanding the Customer Dataset

**DATA SOURCE:** Kaggle

[Explore Original Dataset →](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

| FEATURE | TYPE | DESCRIPTION |
|:---|:---|:---|
| CustomerID | Identifier | Unique customer ID |
| Gender | Categorical | Customer gender |
| Age | Numerical | Customer age |
| Annual_Income | Numerical | Annual income |
| Spending_Score | Numerical | Spending score (1–100) |

### Dataset Snapshot

| ATTRIBUTE | VALUE |
|:---|:---|
| Total Rows | 200 |
| Total Columns | 5 |
| Dataset Format | CSV |
| Target Variable | Not required |
| Learning Approach | Unsupervised |

---

## ◈ 03 — ANALYTICS PIPELINE

### End-to-End Project Architecture

```text
                 DATA COLLECTION
                       |
                       v
               EXPLORATORY ANALYSIS
                       |
                       v
                DATA PREPROCESSING
                       |
                       v
                FEATURE SELECTION
                       |
                       v
                  DATA SCALING
                       |
          +------------+------------+
          |            |            |
          v            v            v
       K-MEANS     HIERARCHICAL   DBSCAN
          |            |            |
          +------------+------------+
                       |
                       v
                MODEL COMPARISON
                       |
                       v
                 CUSTOMER INSIGHTS
                       |
                       v
               BUSINESS STRATEGIES
```

---

## ◈ 04 — CLUSTERING ENGINE

### Three Algorithms. Three Analytical Perspectives.

<table>
<tr>
<td>

**01 / K-MEANS**

<img src="https://img.shields.io/badge/CENTROID-BASED-806858?style=flat-square" />

K-Means divides customers into a predefined number of clusters using centroid-based distance calculations.

**Implementation:**
- Elbow Method
- Optimal K Selection
- Silhouette Score
- Cluster Visualization
- Customer Profiling

**Analytical Focus:** Customer similarity and spending patterns.

</td>
</tr>
<tr>
<td>

**02 / AGGLOMERATIVE HIERARCHICAL**

<img src="https://img.shields.io/badge/HIERARCHY-BASED-B58B78?style=flat-square" />

Hierarchical clustering creates a tree-like structure by repeatedly merging similar customer groups.

**Implementation:**
- Ward Linkage
- Dendrogram
- Cluster Selection
- Hierarchical Visualization
- Cluster Profiling

**Analytical Focus:** Relationships between customer groups.

</td>
</tr>
<tr>
<td>

**03 / DBSCAN**

<img src="https://img.shields.io/badge/DENSITY-BASED-594238?style=flat-square" />

DBSCAN identifies dense customer regions and distinguishes unusual observations as noise.

**Implementation:**
- K-Distance Graph
- Epsilon Estimation
- Min Samples Selection
- Parameter Grid Search
- Noise Detection

**Analytical Focus:** Density-based customer groups and outliers.

</td>
</tr>
</table>

---

## ◈ 05 — VISUAL ANALYTICS STUDIO

### Exploratory Data Analysis

**DATA UNDERSTANDING / PHASE 01**

| VISUAL | ANALYTICAL PURPOSE |
|:---|:---|
| Distribution Plots | Feature distributions |
| Pairplot | Relationships between variables |
| Correlation Heatmap | Feature correlation |

### K-Means Visualization

**MODEL 01 / CENTROID ANALYSIS**

![K-Means Elbow Method](screenshots/KMeans_Elbow_Method.png)

*01 — Optimal cluster selection through the Elbow Method.*

![K-Means Cluster Analysis](screenshots/KMeans_Clusters.png)

*02 — Customer groups identified using K-Means.*

### Hierarchical Visualization

**MODEL 02 / TREE STRUCTURE ANALYSIS**

![Hierarchical Dendrogram](screenshots/Hierarchical_Dendrogram.png)

*03 — Dendrogram for hierarchical cluster analysis.*

![Hierarchical Clusters](screenshots/Hierarchical_Clusters.png)

*04 — Customer segmentation through hierarchical clustering.*

### DBSCAN Visualization

**MODEL 03 / DENSITY ANALYSIS**

![DBSCAN K Distance](screenshots/DBSCAN_K_Distance_Graph.png)

*05 — K-Distance Graph for epsilon estimation.*

![DBSCAN Clusters](screenshots/DBSCAN_Clusters.png)

*06 — Density-based clusters and noise observations.*

### Final Comparative Visualization

**THREE-MODEL ANALYTICS PANEL**

![Algorithm Comparison](screenshots/Algorithm_Comparison.png)

*07 — Comparative visualization of K-Means, Hierarchical and DBSCAN.*

---

## ◈ 06 — MODEL PERFORMANCE DASHBOARD

### Evaluation Framework

The algorithms are compared using clustering metrics and model characteristics.

| METRIC | ANALYTICAL PURPOSE |
|:---|:---|
| Number of Clusters | Measures identified customer groups |
| Noise Points | Identifies unusual observations |
| Silhouette Score | Evaluates cluster separation and cohesion |

### Algorithm Comparison Matrix

| CRITERIA | K-MEANS | HIERARCHICAL | DBSCAN |
|:---|:---|:---|:---|
| Approach | Centroid | Hierarchy | Density |
| Cluster Count | Predefined | Selected | Data-driven |
| Noise Detection | No | No | Yes |
| Visualization | Scatter | Dendrogram | Scatter |

**Model Selection:** The final choice should be based on the actual evaluation scores, cluster quality and business requirements.

---

## ◈ 07 — BUSINESS INTELLIGENCE

### Converting Customer Segments Into Marketing Strategies

| CUSTOMER GROUP | BUSINESS STRATEGY |
|:---|:---|
| High Income + High Spending | Premium offers and loyalty rewards |
| High Income + Low Spending | Personalized promotions |
| Low Income + High Spending | Attractive product offers |
| Low Income + Low Spending | Budget-friendly discounts |
| Average Income + Spending | Membership and seasonal offers |

### Strategic Intelligence

**01 — RETENTION STRATEGY**

Build loyalty programs to encourage repeat purchases.

**02 — TARGETED MARKETING**

Create customized offers based on customer spending patterns.

**03 — CUSTOMER EXPERIENCE**

Understand customer needs and improve shopping experiences.

**04 — BUSINESS OPTIMIZATION**

Use analytical findings to support data-driven marketing decisions.

---

## ◈ 08 — TECHNOLOGY STACK

| TECHNOLOGY | ROLE |
|:---|:---|
| Python | Core Programming |
| Pandas | Data Manipulation |
| NumPy | Numerical Operations |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Clustering Algorithms |
| SciPy | Hierarchical Clustering |
| Jupyter Notebook | Development Environment |
| GitHub | Version Control |

---

## ◈ 09 — REPOSITORY ARCHITECTURE

```text
UL_PR1/
│
├── UL_PR1.ipynb
├── UL_PR1.html
├── README.md
├── requirements.txt
│
├── Dataset/
│   └── Mall_Customers.csv
│
└── screenshots/
    ├── EDA_Pairplot.png
    ├── EDA_Correlation_Heatmap.png
    ├── KMeans_Elbow_Method.png
    ├── KMeans_Clusters.png
    ├── Hierarchical_Dendrogram.png
    ├── Hierarchical_Clusters.png
    ├── DBSCAN_K_Distance_Graph.png
    ├── DBSCAN_Clusters.png
    └── Algorithm_Comparison.png
```

---

## ◈ 10 — EXECUTION GUIDE

### Environment Setup

**STEP 01 / CLONE REPOSITORY**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**STEP 02 / OPEN PROJECT DIRECTORY**

```bash
cd UL_PR1
```

**STEP 03 / INSTALL LIBRARIES**

```bash
pip install -r requirements.txt
```

**STEP 04 / START JUPYTER**

```bash
jupyter notebook
```

**STEP 05 / EXECUTE ANALYSIS**

Open `UL_PR1.ipynb` and run all cells sequentially.

### Requirements

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
scipy
```

---

## ◈ 11 — PROJECT PRESENTATION

### WATCH THE COMPLETE PROJECT

A demonstration of the data analysis, clustering implementation, visualization and final findings.

<div align="center">

[▶ WATCH PROJECT PRESENTATION](https://drive.google.com/file/d/12UsfhFIQohWUbYCNEgOu7p82nlyW3p16/view?usp=sharing)

</div>

---

## ◈ 12 — DEVELOPMENT HISTORY

### GitHub Commit Strategy

The repository development process is documented through meaningful commits.

| COMMIT | DESCRIPTION |
|:---|:---|
| 01 | Add dataset and exploratory analysis visualizations |
| 02 | Implement K-Means and Hierarchical clustering |
| 03 | Add DBSCAN tuning, evaluation and final comparison |

*Use these as suggested commit messages when making the corresponding changes.*

---

## ◈ 13 — PROJECT AUTHOR

<div align="center">

# VISHU

**DATA ANALYTICS & MACHINE LEARNING LEARNER**

RED & WHITE SKILL EDUCATION

*Turning Data Into Understanding.*

---

**MALL CUSTOMER SEGMENTATION**

*EXPLORE · ANALYZE · DISCOVER · INNOVATE*

<img src="https://img.shields.io/badge/CRAFTED_WITH-PYTHON-594238?style=for-the-badge&logo=python&logoColor=white" />

</div>