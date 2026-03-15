## Project Title
Clustering Analysis using Hierarchical Clustering and DBSCAN

---

# Project Overview
This project explores unsupervised machine learning techniques using the Wine dataset. The goal is to analyze how clustering algorithms group similar data points without using predefined labels.

Two clustering algorithms are applied and compared:

- Agglomerative Hierarchical Clustering
- DBSCAN (Density-Based Spatial Clustering of Applications with Noise)

The project includes data preparation, clustering implementation, visualization, evaluation, and analysis of the clustering results.

---

# Dataset Information
The dataset used in this project is the Wine dataset available in the sklearn library.

### Dataset Characteristics
- Total Samples: 178
- Total Features: 13 chemical attributes
- Total Classes: 3 wine categories

Some of the features include:

- Alcohol
- Malic Acid
- Ash
- Alcalinity of Ash
- Magnesium
- Total Phenols
- Flavanoids
- Color Intensity
- Proline

The class labels are used only to evaluate clustering performance and are not used during clustering.

---

# Technologies and Libraries Used

Programming Language:
- Python

Libraries:
- pandas
- numpy
- matplotlib
- scikit-learn
- scipy

Development Environment:
- Jupyter Notebook

---

# Project Steps

## Step 1: Data Preparation and Exploration
In this step, the dataset was loaded and explored.

Tasks performed:
- Loaded the Wine dataset from sklearn.datasets
- Converted the dataset into a pandas DataFrame
- Explored the dataset using:
  - head()
  - info()
  - describe()
- Standardized the dataset using StandardScaler so that all features have the same scale.

Standardization is important because clustering algorithms are sensitive to feature scaling.

---

## Step 2: Hierarchical Clustering
Agglomerative Hierarchical Clustering was applied to the standardized dataset.

Tasks performed:
- Tested multiple values for n_clusters
- Visualized clusters using scatter plots
- Generated a dendrogram to analyze the hierarchical structure
- Selected an appropriate number of clusters based on dendrogram analysis.

Observations:
- The dendrogram suggested that three clusters provide a good representation of the data.

---

## Step 3: DBSCAN Clustering
The DBSCAN algorithm was applied to detect clusters based on density.

Tasks performed:
- Tested different values of:
  - eps
  - min_samples
- Visualized clustering results using scatter plots
- Highlighted noise points that do not belong to any cluster.

Evaluation metrics used:
- Silhouette Score
- Homogeneity Score
- Completeness Score

These metrics help measure the quality of the clustering results.

---

# Results and Analysis

## Hierarchical Clustering
Advantages:
- Easy to visualize using a dendrogram
- Provides clear cluster structures
- Works well when the number of clusters is known or can be estimated

Limitations:
- Requires specifying the number of clusters
- Computationally expensive for very large datasets

## DBSCAN
Advantages:
- Does not require specifying the number of clusters
- Detects noise and outliers automatically
- Works well with irregularly shaped clusters

Limitations:
- Highly sensitive to parameter selection
- May struggle when clusters have different densities

---

# Comparison of Algorithms

| Algorithm | Strengths | Weaknesses |
|-----------|-----------|------------|
| Hierarchical Clustering | Interpretable clusters and dendrogram visualization | Requires predefined number of clusters |
| DBSCAN | Detects noise and density-based clusters | Sensitive to eps and min_samples parameters |

---

# Conclusion
This project demonstrates how clustering algorithms can identify patterns in unlabeled data.

Key findings:
- Hierarchical clustering produced clear clusters that aligned with the natural structure of the Wine dataset.
- DBSCAN was useful for detecting noise and density-based clusters.
- Parameter tuning significantly affects clustering results.

Overall, hierarchical clustering performed better for this dataset, while DBSCAN provided valuable insights into density-based clustering.

---

# How to Run the Project

1. Install the required libraries:

2. Open the Jupyter Notebook file.

3. Run all notebook cells sequentially from Step 1 to Step 4.

4. Review the visualizations and clustering evaluation results.

---


