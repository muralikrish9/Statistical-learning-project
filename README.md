# Multi-Modal Phishing Detection: A Statistical Learning Approach

**Author:** Murali Ediga  
**Date:** December 2024  
**Course:** Statistical Learning

---

## Project Overview

This project implements a comprehensive machine learning framework for phishing detection using a dataset of 52,993 URLs with 56 engineered features. The project addresses three complementary machine learning problems:

1. **Classification:** Binary classification for URL obfuscation detection
2. **Regression:** Prediction of webpage complexity (LineOfCode)
3. **Clustering:** Unsupervised discovery of phishing archetypes

---

## Current Project Status

### Completed Components

**Data Preprocessing:**
- Dataset loaded and cleaned (52,993 samples, 56 features)
- Missing value handling (< 0.1% missing data)
- Duplicate removal (11 duplicates, 0.02%)
- Outlier treatment (capped at 99th percentile in training set only)
- Proper train/test split workflow (70/30 split, stratified for classification)
- Feature scaling (StandardScaler fitted on training data only)

**Classification Task:**
- Model 1: Logistic Regression (Accuracy: 99.50%, Precision: 25.23%, Recall: 100%, F1: 40.30%)
- Model 2: Random Forest (Accuracy: 99.91%, Precision: 65.79%, Recall: 92.59%, F1: 76.92%)
- ROC curve analysis and comparison
- Confusion matrix analysis
- Feature importance analysis
- Comprehensive result interpretations

**Regression Task:**
- Model 1: Linear Regression (RMSE: 4,275.17, MAE: 699.84, R²: 0.1561)
- Model 2: Ridge Regression (RMSE: 4,274.73, MAE: 699.43, R²: 0.1563)
- Error distribution analysis
- Residual analysis and diagnostics
- Hyperparameter tuning (GridSearchCV)
- Comprehensive result interpretations

**Clustering Task:**
- Model 1: Autoencoder + K-Means (3 clusters, Silhouette: 0.402-0.544)
- Model 2: DBSCAN (6 clusters, Silhouette: 0.404, 244 noise points)
- PCA visualization for cluster comparison
- Cluster archetype identification
- Comprehensive result interpretations

**Documentation:**
- Final LaTeX report (FINAL_REPORT.tex)
- Final PDF report (ML.pdf)
- Proposal document (Proposal.pdf)
- Comprehensive result interpretations in notebook

---

## Repository Structure

```
Statistical Learning project/
├── README.md                          # This file
├── phishing_detection_baseline (2).ipynb  # Main implementation notebook
├── FINAL_REPORT.tex                   # LaTeX source for final report
├── ML.pdf                             # Final report (PDF)
├── Proposal.pdf                       # Project proposal
├── Phishing_URL_Dataset.csv           # Main dataset (52,993 samples)
├── hw3/                               # Separate homework assignment
│   ├── nutrients_clustering_hw.ipynb
│   └── NutrientsHypertension.csv
└── [Other supporting files]
```

---

## Dataset

**Primary Dataset:** Phishing_URL_Dataset.csv

- **Size:** 52,993 URLs with 56 engineered features
- **Features:** URL structure, webpage footprint, security indicators, obfuscation measures
- **Target Variables:**
  - Classification: HasObfuscation (binary, 0.2% positive class)
  - Regression: LineOfCode (continuous, range: 2 to 10,388)
- **Data Quality:** Minimal missing values (< 0.1%), clean dataset after preprocessing

---

## Key Results Summary

### Classification Results

Random Forest significantly outperformed Logistic Regression:
- **Accuracy:** 99.91% (vs. 99.50%)
- **Precision:** 65.79% (vs. 25.23%) - 40.56 percentage point improvement
- **Recall:** 92.59% (vs. 100.00%)
- **F1-Score:** 76.92% (vs. 40.30%)
- **AUC:** 0.9998 (vs. 0.9987)

**Top Predictive Features:**
1. NoOfAmpersandInURL (strongest predictor)
2. URLLength
3. DegitRatioInURL
4. NoOfOtherSpecialCharsInURL
5. LetterRatioInURL

### Regression Results

Both models achieved similar performance, indicating linear model limitations:
- **Linear Regression:** R² = 0.1561, RMSE = 4,275.17, MAE = 699.84
- **Ridge Regression:** R² = 0.1563, RMSE = 4,274.73, MAE = 699.43

**Key Insight:** Low R² (15.6%) suggests that URL features alone are insufficient for accurate complexity prediction. High residual skewness (72.3) indicates non-linear relationships.

**Top Predictive Features:**
1. NoOfImage (strongest predictor)
2. NoOfSelfRef
3. NoOfiFrame
4. NoOfExternalRef
5. NoOfJS

### Clustering Results

Both algorithms found meaningful patterns with similar quality:
- **K-Means:** 3 clusters (Silhouette: 0.402), interpretable archetypes
- **DBSCAN:** 6 clusters (Silhouette: 0.404), 244 noise points (0.46%)

**Discovered Archetypes:**
1. Standard/Mixed Pattern (81.7% - K-Means Cluster 1)
2. Legitimate Ad-Heavy Pages (18.2% - K-Means Cluster 0)
3. Redirect Farm/Anomalous (0.1% - K-Means Cluster 2, high complexity, high obfuscation)

---

## Getting Started

### Requirements

The notebook requires the following Python packages:

```
pandas
numpy
matplotlib
seaborn
scikit-learn
tensorflow (for autoencoder)
scipy
```

### Usage

1. **Load the Dataset:**
   - Ensure `Phishing_URL_Dataset.csv` is in the same directory as the notebook
   - The notebook will load and preprocess the data automatically

2. **Run the Notebook:**
   - Open `phishing_detection_baseline (2).ipynb`
   - Execute cells sequentially from top to bottom
   - All cells should run without errors

3. **Review Results:**
   - Each section includes comprehensive result interpretations
   - Performance metrics are displayed after each model evaluation
   - Visualizations are generated for all key analyses

### Notebook Sections

1. **Data Loading and Preprocessing** (Cells 0-10)
   - Library imports and setup
   - Data loading and cleaning
   - Missing value handling
   - Outlier treatment
   - Feature scaling

2. **Exploratory Data Analysis** (Cells 11-14)
   - Summary statistics
   - Distribution analysis
   - Correlation analysis
   - Target variable analysis

3. **Classification Models** (Cells 15-23)
   - Feature selection
   - Logistic Regression implementation and evaluation
   - Random Forest implementation and evaluation
   - ROC curve comparison
   - Result interpretations

4. **Regression Models** (Cells 24-33)
   - Feature selection
   - Linear Regression implementation and evaluation
   - Ridge Regression with hyperparameter tuning
   - Error distribution analysis
   - Result interpretations

5. **Clustering Models** (Cells 34-44)
   - Feature selection for clustering
   - Autoencoder architecture and training
   - K-Means clustering on encoded features
   - DBSCAN clustering
   - PCA visualization and comparison
   - Result interpretations

---

## Key Achievements

1. **Successfully implemented multi-modal ML approach:**
   - Three distinct tasks (classification, regression, clustering)
   - Two models per task (total of 6 models)
   - Comprehensive evaluation metrics for each

2. **Addressed critical challenges:**
   - Extreme class imbalance (0.2% positive class) using balanced class weights
   - Data leakage identification and correction
   - Proper train/test split workflow to prevent data leakage

3. **Delivered actionable insights:**
   - Random Forest identified as superior classification model
   - Discovered interpretable phishing archetypes through clustering
   - Identified key predictive features across all tasks

4. **Comprehensive documentation:**
   - Detailed result interpretations for each model
   - Professional LaTeX report
   - Well-documented code with clear explanations

---

## Limitations and Future Work

### Current Limitations

1. **Regression Performance:** Low R² (15.6%) indicates limited predictive power. Linear models may not capture non-linear relationships effectively.

2. **Dataset Size:** Clustering performed on 52,971 samples (full dataset available). Some analyses used subsets due to computational constraints.

3. **Model Complexity:** Random Forest provides better performance but is less interpretable than Logistic Regression.

### Future Improvements

1. **Regression Models:**
   - Apply log transformation to target variable
   - Implement non-linear models (Random Forest Regressor, XGBoost)
   - Feature engineering: interaction terms, polynomial features

2. **Classification Models:**
   - Experiment with SMOTE for class imbalance handling
   - Try additional ensemble methods
   - Implement SHAP values for interpretability

3. **Clustering:**
   - Use UMAP for better dimensionality reduction
   - Try Hierarchical/Agglomerative clustering
   - Gaussian Mixture Models for probabilistic clustering

4. **General:**
   - Statistical significance testing between models
   - Learning curves for bias-variance analysis
   - Enhanced feature engineering (URL entropy, domain age)

---

## Files Description

### Main Implementation
- `phishing_detection_baseline (2).ipynb`: Complete implementation with all models, evaluations, and interpretations

### Reports
- `ML.pdf`: Final project report (compiled from FINAL_REPORT.tex)
- `FINAL_REPORT.tex`: LaTeX source for final report
- `Proposal.pdf`: Original project proposal

### Data
- `Phishing_URL_Dataset.csv`: Main dataset (52,993 URLs, 56 features)

### Supporting Files
- Various interim reports and proposal drafts
- `hw3/`: Separate homework assignment (Nutrients clustering)

---

## Citation

If you use this work, please cite:

```
Ediga, M. (2024). Multi-Modal Phishing Detection: A Statistical Learning Approach. 
Statistical Learning Course Project.
```

---

## License

This project is for academic purposes. The dataset may have its own licensing terms.

---

## Contact

For questions or clarifications about this project, please refer to the documentation in the notebook or final report.

---

**Last Updated:** December 2024  
**Status:** Final Submission Ready
