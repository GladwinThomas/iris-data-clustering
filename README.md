Clustering

Objective:
The objective of this assessment is to evaluate your understanding and ability to apply clustering techniques to real world dataset.

Dataset:
Use the Iris dataset available in the sklearn library.

Key components to be fulfilled :
Loading and Preprocessing
● Load the Iris dataset from sklearn.
● Drop the species column since this is a clustering problem.

Clustering Algorithm Implementation : 

Implement the following two clustering algorithms:

1. KMeans Clustering:
● Provide a brief description of how KMeans clustering works.
● Explain why KMeans clustering might be suitable for the Iris dataset.
● Apply KMeans clustering to the preprocessed Iris dataset and visualize the clusters.

Working of KMeans
1. Select the number of clusters (K).
2. Randomly initialize K centroids.
3. Assign each data point to the nearest centroid.
4. Recalculate the centroids.
5.  Repeat the process until centroids stop changing.

Why KMeans is Suitable for the Iris Dataset?

KMeans is suitable for the Iris dataset because:
- The dataset contains naturally separable flower groups.
- Numerical features are available.
- The dataset is relatively small and clean.
- Iris flowers form compact clusters, especially for the Setosa class.


2. Hierarchical Clustering:
● Provide a brief description of how Hierarchical clustering works.
● Explain why Hierarchical clustering might be suitable for the Iris dataset.
● Apply Hierarchical clustering to the preprocessed Iris dataset and visualize the clusters.

Hierarchical clustering creates clusters in a tree-like structure called a dendrogram.

Working of Hierarchical Clustering
1. Treat each data point as a separate cluster.
2. Compute distances between clusters.
3. Merge the closest clusters.
4. Repeat until all points belong to one cluster.

There are two types:
- Agglomerative (bottom-up)
- Divisive (top-down)

Why Hierarchical Clustering is Suitable for the Iris Dataset?

Hierarchical clustering is suitable because:
- It does not require random centroid initialization.
- It helps visualize relationships among clusters.
- The Iris dataset is small enough for dendrogram analysis.
- It can identify nested cluster structures.
