# Palmer Penguins Clustering Analysis

## Overview
This project performs unsupervised clustering on the Palmer Penguins dataset using three clustering algorithms: K-Means, DBSCAN, and Agglomerative Hierarchical Clustering.

The objective is to group penguins based on their physical measurements without using species labels during model training.

## Dataset
The dataset contains 344 penguin records with the following physical measurements:

- Bill Length (mm)
- Bill Depth (mm)
- Flipper Length (mm)
- Body Mass (g)

The `species`, `island`, and `sex` columns are excluded from clustering.

## Data Preparation
- Explored the dataset and checked for missing values.
- Removed rows with missing physical measurements.
- Selected the four numerical measurement features.
- Applied StandardScaler for feature scaling.

## Clustering Algorithms

**1. K-Means**
- Used the Elbow Method to identify the suitable number of clusters.
- Evaluated Silhouette Scores for different K values.
- Selected K = 3.

**2. DBSCAN**
- Used a k-distance graph to determine the epsilon value.
- Selected eps = 0.8 and min_samples = 5.
- Evaluated the Silhouette Score after excluding noise points.

**3. Agglomerative Clustering**
- Used Ward linkage.
- Analysed the dendrogram.
- Selected 3 clusters.

## Model Comparison

| Algorithm | Clusters | Silhouette Score |
|---|---:|---:|
| K-Means | 3 | 0.4472 |
| DBSCAN | 2 | 0.5357 |
| Agglomerative | 3 | 0.4541 |

DBSCAN achieved the highest Silhouette Score, excluding 5 noise points.

## Visualization and Validation
- Visualized cluster assignments using original scaled features.
- Compared cluster separation and overlap.
- Used species crosstabs for post-hoc validation only.

## Conclusion
DBSCAN achieved the highest Silhouette Score and showed better cluster separation. However, Agglomerative Clustering provided a more representative three-cluster structure. The comparison highlights the differences between density-based and hierarchical clustering approaches.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## How to Run
1. Clone this repository.
2. Install the required libraries.
3. Open `Palmer_Penguins_Clustering_Analysis.ipynb` in Jupyter Notebook or Google Colab.
4. Upload `penguins.csv` and update the dataset path if required.
5. Run the notebook cells sequentially.
