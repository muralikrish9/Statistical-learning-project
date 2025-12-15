# Nutrients and Hypertension: Unsupervised Learning Analysis
## Comment Responses Report

This document contains all comment responses (📝) from the homework assignment on unsupervised learning techniques applied to nutritional data.

---

## Part 0 – Data Exploration & Preprocessing

### Q0.2. Visualize distributions

**Comments Q0.2:** Variables show different scales and some have right-skewed distributions with outliers, particularly in features like Sodium, Carbohydrate, and Cholesterol.

---

### Q0.3. Scale and clean the data

**Comments Q0.3:** Scaling is essential before clustering and PCA because it standardizes features to have zero mean and unit variance. Without scaling, features with larger magnitudes would dominate distance calculations in clustering and variance calculations in PCA, potentially masking important patterns in smaller-scale features.

---

## Part 1 – Principal Component Analysis

### Q1.2. Choose the number of components

**Comments Q1.2:** The cumulative variance plot shows how many components are needed to retain at least 85% of the variance, indicating that most information can be captured in a lower-dimensional space.

---

### Q1.3. Interpret PCA results

**Comments Q1.3:** The 2D projection shows some separation between individuals, with potential clusters visible. The distribution suggests that there may be distinct dietary patterns, though clear boundaries are not immediately apparent without applying clustering algorithms.

---

## Part 2 – K-Means Clustering

### Q2.2. Visualize the clustering result

**Comments Q2.2:** The optimal k was chosen based on the highest silhouette score, indicating better-defined clusters with good separation between groups.

---

### Q2.3. Analyze cluster vs. hypertension

**Comments Q2.3:** Some clusters show higher proportions of individuals with hypertension, suggesting that certain dietary patterns may be associated with increased hypertension risk compared to others.

---

## Part 3 – Hierarchical Clustering

### Q3.2. Choose clusters and compare

**Comments Q3.2:** Hierarchical clustering produces clusters that show similar structure to K-means. Both methods identify comparable group structures, though hierarchical clustering tends to create more compact, nested clusters while K-means creates more balanced partitions.

---

## Part 4 – DBSCAN Clustering

### Q4.2. Evaluate DBSCAN clusters

**Comments Q4.2:** DBSCAN is better suited for identifying clusters of varying densities and irregular shapes, and it can automatically detect outliers as noise. Unlike K-means and hierarchical clustering, DBSCAN doesn't require specifying the number of clusters beforehand, making it useful for discovering natural groupings in data with arbitrary cluster geometries.

---

## Part 5 – Comparison & Reflection

### Q5.1. Compare clustering methods

**Comments Q5.1:**

**K-Means:**
- Strengths: Fast, works well with spherical clusters, easy to interpret
- Weaknesses: Requires specifying k, assumes clusters are spherical and similar in size

**Hierarchical Clustering:**
- Strengths: Produces dendrograms showing cluster hierarchy, doesn't require pre-specifying k, can handle any cluster shape
- Weaknesses: Computationally expensive, sensitive to noise and outliers

**DBSCAN:**
- Strengths: Discovers clusters of arbitrary shape, identifies outliers automatically, doesn't require pre-specifying number of clusters
- Weaknesses: Sensitive to parameter tuning (eps, min_samples), may struggle with varying densities

Based on the results, K-means produced the most meaningful clusters for this dataset because it provided clear, interpretable groupings with good separation as measured by silhouette scores.

---

### Q5.2. Interpret clusters

**Comments Q5.2:** The clustering analysis reveals distinct dietary patterns in the population. Certain clusters show elevated hypertension rates, suggesting associations between specific nutrient intake profiles and cardiovascular health. These findings could inform dietary recommendations and identify at-risk populations based on nutritional patterns. Further investigation into the nutrient compositions of high-hypertension clusters could provide actionable insights for public health interventions.

---

*End of Report*


