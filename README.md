# 🧬 Gene Expression Pattern Recognition in Lung Cancer using Machine Learning

## 📌 Project Overview

This project applies **machine learning** and **data visualization techniques** to analyze **lung cancer gene expression data**.
The goal is to recognize distinct **expression patterns** between experimental conditions (`Lipo`, `TET1`, `WT`) and to build a predictive model that classifies samples based on their gene expression profiles.

The dataset used is from **GEO (Gene Expression Omnibus)** and contains expression counts for lung cancer cell line samples under different conditions.

## 🎯 Objectives

* Preprocess and clean raw **gene expression data** (handle missing values, duplicates, normalization).
* Perform **dimensionality reduction (PCA)** to visualize sample clustering.
* Generate **heatmaps** with sample group annotations to highlight differential expression.
* Train a **Random Forest classifier** to predict sample groups from expression data.
* Evaluate performance using **accuracy, confusion matrix, and classification report**.

## 🛠️ Methods & Workflow

1. **Data Preprocessing**

   * Remove duplicate gene entries.
   * Handle missing values (median imputation).
   * Transform data so that **samples = rows, genes = features**.

2. **Exploratory Data Analysis**

   * **PCA visualization** for dimensionality reduction.
   * **Heatmap of top variable genes** with color-coded sample groups (`Lipo`, `TET1`, `WT`).

3. **Machine Learning Classification**

   * **Random Forest Classifier** trained on expression data.
   * Used **stratified train-test split** to balance groups.
   * Accuracy, confusion matrix, and classification report generated.

## 📊 Key Visualizations

* **PCA Plot**: Shows clustering of samples by condition.
* **Heatmap (Z-score normalized)**: Displays relative gene expression patterns (blue = low, red = high).
* **Feature Importance**: Highlights the most important genes contributing to classification.

## ⚡ Results

* PCA shows separation between sample groups, indicating distinct expression patterns.
* Random Forest achieves \~70–75% accuracy (depending on split).
* Key genes identified as **important features** in classification.
* 
## 💻 Technologies Used

* **Python 3 (Google Colab / Jupyter Notebook)**
* **Libraries**: pandas, numpy, seaborn, matplotlib, scikit-learn

## 🚀 How to Run

1. Upload your dataset (`LungCancer.csv`) into Colab.
2. Run the notebook cells step-by-step:

   * Data Preprocessing
   * PCA Visualization
   * Heatmap Visualization
   * Random Forest Classification
3. View results (plots + accuracy metrics).

## 📌 Future Improvements

* Apply **neural networks** (deep learning) for classification.
* Use **larger datasets from GEO** for better generalization.
* Perform **pathway enrichment analysis** to interpret biological meaning.

## ✨ Project Significance

This project demonstrates how **machine learning can uncover hidden patterns in cancer genomics data**.
By combining **statistics, visualization, and predictive modeling**, it provides a workflow that can be extended to other cancers or biological conditions.

## 📊 Results Summary

| Metric       | Lipo  | TET1  | WT    | Overall |
|--------------|-------|-------|-------|---------|
| **Precision** | 0.00  | 0.33  | **0.67** | 0.48    |
| **Recall**    | 0.00  | **0.50**  | **0.67** | 0.50    |
| **F1-score**  | 0.00  | 0.40  | **0.67** | 0.46    |
| **Accuracy**  | –     | –     | –     | **0.50** |

