# 📊 Mall Shopper Profiling – Project Summary

## 🎯 Project Objective
The main objective of this project is to analyze mall customer data and group customers into different segments using Unsupervised Machine Learning techniques. This helps businesses understand customer behaviour and create better marketing strategies.

## 📌 Project Workflow

### 1. Data Loading & Exploratory Data Analysis (EDA)
- Loaded and explored the Mall Customer dataset.
- Checked dataset shape, data types, missing values and duplicates.
- Performed univariate and bivariate analysis.
- Studied customer distribution based on Gender, Age, Annual Income and Spending Score.

### 2. Feature Engineering & Preprocessing
- Encoded Gender into numerical values.
- Created Age Groups, Income Groups and Spending Categories.
- Selected 2D and multi-feature datasets.
- Applied StandardScaler to standardize the features.

### 3. K-Means Clustering
- Used the Elbow Method to identify the optimal number of clusters.
- Evaluated clusters using Silhouette Score.
- Visualized customer segments using scatter plots and PCA.
- Analyzed cluster profiles and customer personas.

### 4. Agglomerative Hierarchical Clustering
- Created a Dendrogram using Ward Linkage.
- Compared Ward, Complete and Average linkage methods.
- Analyzed customer groups and compared the results with K-Means.

### 5. DBSCAN Clustering
- Used the k-NN Distance Plot to estimate the epsilon value.
- Tested different epsilon and min_samples values.
- Identified Core Points, Border Points and Noise Points.
- Analyzed the clusters formed by DBSCAN.

### 6. Model Evaluation & Comparison
- Compared clustering algorithms using:
  - Silhouette Score
  - Davies-Bouldin Index
  - Calinski-Harabasz Score
- Studied clustering stability and noise percentage.
- Selected the most suitable clustering approach based on the results.

### 7. Pipeline, Deployment & GitHub Submission
- Saved the scaler and final clustering model using Joblib.
- Created a `classify_shopper()` function for new customer classification.
- Prepared project files, visualizations and documentation.
- Created a GitHub README and project summary.

## 🤖 Algorithms Used
- K-Means Clustering
- Agglomerative Hierarchical Clustering
- DBSCAN Clustering
- Principal Component Analysis (PCA)

## 💼 Business Benefits
- Identifies different types of mall customers.
- Helps understand customer spending behaviour.
- Supports targeted marketing campaigns.
- Improves customer engagement.
- Helps businesses make data-driven decisions.

## 🏁 Final Conclusion
This project demonstrates how Unsupervised Machine Learning can be used to identify meaningful customer segments without predefined labels. By comparing K-Means, Agglomerative and DBSCAN, we can understand different clustering patterns and select a suitable approach for mall customer profiling.

The final model and customer segmentation pipeline can help businesses develop better marketing strategies and improve customer experiences.