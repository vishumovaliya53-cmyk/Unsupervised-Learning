# 💜 MALL SHOPPER PROFILING

### Customer Segmentation Using Unsupervised Machine Learning

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/PROJECT-MACHINE%20LEARNING-8E7CC3?style=for-the-badge](https://img.shields.io/badge/PROJECT-MACHINE%20LEARNING-8E7CC3?style=for-the-badge)"/>
&#x20; \<img src="[https://img.shields.io/badge/DOMAIN-RETAIL%20ANALYTICS-B4A7D6?style=for-the-badge](https://img.shields.io/badge/DOMAIN-RETAIL%20ANALYTICS-B4A7D6?style=for-the-badge)"/>
&#x20; \<img src="[https://img.shields.io/badge/LEARNING-UNSUPERVISED-D9D2E9?style=for-the-badge](https://img.shields.io/badge/LEARNING-UNSUPERVISED-D9D2E9?style=for-the-badge)"/>
\</p>

---

## ✦ PROJECT OVERVIEW

Welcome to **Mall Shopper Profiling**, a retail analytics project designed to discover hidden customer patterns using Unsupervised Machine Learning.

This project analyses customer demographics, annual income and spending behaviour to identify meaningful shopper segments.

The goal is to help retail businesses understand their customers, improve promotional strategies, optimise store layouts and create personalised shopping experiences.

---

## ◈ PROJECT DASHBOARD

| PROJECT DETAILS  | INFORMATION                                   |
| :--------------- | :-------------------------------------------- |
| Project Name     | Mall Shopper Profiling                        |
| Project Type     | Practical Examination                         |
| Domain           | Retail Analytics                              |
| Learning Type    | Unsupervised Learning                         |
| Dataset Size     | 200 Customers                                 |
| Dataset Features | 5 Original Columns                            |
| Algorithms       | K-Means, Agglomerative, DBSCAN                |
| Evaluation       | Silhouette, Davies-Bouldin, Calinski-Harabasz |
| Language         | Python                                        |
| Environment      | Jupyter Notebook                              |

---

## ✦ BUSINESS OBJECTIVE

**The main objective is to answer three important questions:**

1. Who are the high-spending customers?
2. Which customers prefer budget-friendly shopping?
3. How can malls create personalised shopping experiences for different customer groups?

---

## ◈ DATASET INFORMATION

**Dataset:** Mall Customer Segmentation

**Source:** [Download Dataset from Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

| Feature       | Description                       |
| :------------ | :-------------------------------- |
| CustomerID    | Unique customer identifier        |
| Gender        | Customer gender                   |
| Age           | Customer age                      |
| AnnualIncome  | Annual income in thousand dollars |
| SpendingScore | Shopping behaviour score (1–100)  |

---

## ✦ PROJECT WORKFLOW

| PHASE | TASK             | DESCRIPTION                                      |
| :---: | :--------------- | :----------------------------------------------- |
|   01  | Data Exploration | Dataset inspection and EDA                       |
|   02  | Preprocessing    | Encoding, feature engineering and scaling        |
|   03  | K-Means          | Elbow method and silhouette analysis             |
|   04  | Hierarchical     | Dendrogram and linkage comparison                |
|   05  | DBSCAN           | Density-based clustering and tuning              |
|   06  | Evaluation       | Algorithm comparison and business interpretation |
|   07  | Deployment       | Model saving and shopper classification          |

---

## ◈ MACHINE LEARNING ALGORITHMS

### 01 — K-Means Clustering

Identifies customer groups using centroid-based clustering.

### 02 — Agglomerative Hierarchical Clustering

Builds customer groups through a hierarchical merging process.

### 03 — DBSCAN

Identifies dense customer regions and detects noise points.

---

## ✦ SHOPPER PERSONA COLLECTION

The project interprets customer clusters as retail personas.

| PERSONA              | SHOPPER PROFILE             | BUSINESS STRATEGY                      |
| :------------------- | :-------------------------- | :------------------------------------- |
| Premium Big Spenders | High income, high spending  | VIP rewards and luxury promotions      |
| Young Aspirers       | Lower income, high spending | Fashion offers and student discounts   |
| Careful Savers       | High income, low spending   | Premium recommendations and cashback   |
| Budget Conscious     | Lower income, low spending  | Affordable products and seasonal deals |
| Balanced Shoppers    | Moderate shopping behaviour | Personalised recommendations           |

*Final persona names and cluster descriptions will be matched with the actual model results.*

---

## ◈ MODEL EVALUATION

The clustering algorithms are evaluated using three internal metrics.

| METRIC                  | BEST DIRECTION | PURPOSE             |
| :---------------------- | :------------: | :------------------ |
| Silhouette Score        |    ↑ Higher    | Cluster separation  |
| Davies-Bouldin Index    |     ↓ Lower    | Cluster compactness |
| Calinski-Harabasz Index |    ↑ Higher    | Cluster quality     |

**Final Results:** Refer to the executed notebook's Step 6 comparison table for actual scores and algorithm rankings.

---

## ✦ VISUAL ANALYTICS GALLERY

The project generates visualisations to understand customer behaviour and clustering performance.

- Customer age, income and spending distributions.
- Gender-wise customer analysis.
- Income vs Spending Score scatter plots.
- K-Means Elbow and Silhouette curves.
- Hierarchical clustering dendrograms.
- DBSCAN k-NN distance plots.
- DBSCAN parameter tuning heatmap.
- PCA-based cluster visualisation.
- Algorithm stability comparison.

---

## ◈ TECHNOLOGY STACK

| CATEGORY              | TOOLS               |
| :-------------------- | :------------------ |
| Programming           | Python              |
| Data Analysis         | Pandas, NumPy       |
| Visualisation         | Matplotlib, Seaborn |
| Machine Learning      | Scikit-learn        |
| Hierarchical Analysis | SciPy               |
| Model Deployment      | Joblib              |
| Development           | Jupyter Notebook    |
| Version Control       | GitHub              |

---

## ✦ PROJECT STRUCTURE

```text
Mall-Shopper-Segmentation/
│
├── MallShopperSegmentation_UnsupervisedLearning.ipynb
│
├── mall_scaler.pkl
│
├── mall_segmentation_model.pkl
│
├── summary_report.md
│
├── requirements.txt
│
└── README.md
```

---

## ◈ INSTALLATION & EXECUTION

### Step 01 — Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/mall-shopper-segmentation-unsupervised-learning.git
```

### Step 02 — Open Project Folder

```bash
cd mall-shopper-segmentation-unsupervised-learning
```

### Step 03 — Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 04 — Run Jupyter Notebook

```bash
jupyter notebook
```

Open `MallShopperSegmentation_UnsupervisedLearning.ipynb` and execute the notebook cells sequentially.

---

## ✦ DEPLOYMENT & PREDICTION

The project includes a saved StandardScaler and K-Means model.

A custom `classify_shopper()` function accepts customer information and returns:

- Predicted cluster label.
- Retail persona name.

Five hypothetical shoppers are tested to demonstrate the prediction pipeline.

---

## ◈ BUSINESS IMPACT

The project demonstrates how customer segmentation can support:

- Personalised promotional campaigns.
- Better retail store placement.
- Customer loyalty programmes.
- Targeted shopping experiences.
- Data-driven retail decisions.

---

## ✦ RECORDED PROJECT PRESENTATION

**Practical Examination Video**

- Format: MP4 / MOV
- Duration: 5–10 Minutes
- Includes: Face + Screen Recording

**Video Link:** [https://drive.google.com/file/d/1Z7Lkt79-pOpChgk6jcb09pncAlroaDZ8/view?usp=sharing]

---

## ◈ FUTURE ENHANCEMENTS

- Integrate real customer purchase history.
- Analyse mall visit frequency.
- Include customer loyalty programme data.
- Build a real-time shopper classification API.
- Develop an interactive retail analytics dashboard.

---

## ✦ FINAL PROJECT STATEMENT

This project demonstrates the practical application of Unsupervised Machine Learning in retail analytics.

By identifying different shopper behaviours, the project transforms raw customer data into meaningful business insights that can help malls improve customer engagement, marketing strategies and shopping experiences.

---

\<p align="center">   \<b>✦ MALL SHOPPER PROFILING ✦\</b>   \<br/>   \<i>Turning Customer Data Into Retail Intelligence\</i>   \<br/>\<br/>   \<img src="[https://img.shields.io/badge/CRAFTED%20WITH-PYTHON-8E7CC3?style=flat-square](https://img.shields.io/badge/CRAFTED%20WITH-PYTHON-8E7CC3?style=flat-square)"/>   \<img src="[https://img.shields.io/badge/POWERED%20BY-UNSUPERVISED%20ML-B4A7D6?style=flat-square](https://img.shields.io/badge/POWERED%20BY-UNSUPERVISED%20ML-B4A7D6?style=flat-square)"/> \</p>
