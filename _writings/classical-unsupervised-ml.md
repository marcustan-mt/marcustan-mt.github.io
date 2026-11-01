---
title: "Starting from Basics: Classical Unsupervised Machine Learning - Dimensionality Reduction and Unsupervised Learning"
subtitle: "Exploring clustering and dimensionality reduction on Wine and Apple Quality datasets"
category: "Classical ML"
tags: [machine-learning, unsupervised, clustering, pca, ica, k-means, em]
order: 7
---

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> **Summary**: Unsupervised learning has gained importance in recent years due to the increasing availability of large, complex datasets that are often unlabeled. Much of the data generated today, such as social media posts, images, videos, and sensor data, is unlabeled and unstructured. Unsupervised learning methods can analyze this data without the need for labeled examples. Unsupervised techniques also leads to other learning approaches such as semi-supervised and self-supervised learning.

</div>

#### <mark class="hl-brown" markdown="span">Unsupervised Learning Methodologies (Clustering)</mark>

**K-means:** K-means is a clustering algorithm that aims to partition a dataset into K clusters. It works by randomly initializing K centroids (cluster centers) and then iteratively assigning each data point to the nearest centroid. The centroids are recalculated based on the mean of the data points assigned to them, and the process repeats until the centroids stabilize or a set number of iterations is reached. K-means is known for its simplicity and speed but can be sensitive to the initial placement of centroids and the choice of K.

**Expectation Maximization (EM) Clustering:** EM is a probabilistic clustering method often used for fitting Gaussian Mixture Models. The algorithm involves two steps: Expectation and Maximization. In the Expectation step, it calculates the probability of each data point belonging to each cluster based on the current model parameters. In the Maximization step, the model parameters (such as means, variances, and mixture weights) are updated based on the calculated probabilities. The process iterates until convergence. EM is more flexible than K-means and can model more complex data distributions, but it can be computationally intensive and may require careful initialization.

**\[Why were these 2 clustering techniques selected?\]** The key difference lies in their approach to cluster assignment: K-means uses hard clustering, while EM uses soft clustering. This difference can yield varied results, especially in datasets with overlapping clusters or outliers.

#### <mark class="hl-brown" markdown="span">Unsupervised Learning Methodologies (Dimensionality Reduction)</mark>

**Principal Component Analysis (PCA):** PCA is a widely used linear transformation technique that identifies the most important features in a dataset by finding the directions of maximum variance. It projects data onto a smaller number of orthogonal axes (principal components), which capture most of the variability in the data. This reduction in dimensionality (often orthogonal in nature) helps improve computational efficiency and can even allow for reconstruction into the original number of dimensions!

**Independent Component Analysis (ICA):** ICA is a method that separates a mixed signal into its independent components. It works by identifying and isolating underlying sources of variability in the data. Unlike PCA, which focuses on maximizing variance, ICA aims to find components that are statistically independent from each other. This technique is useful for separating signals from noise and uncovering latent variables.

The easiest way to think about ICA is using an analogy of the cocktail party, where you have so many people talking at the same time. Our ear can help us to separate the mesh of people talking into individual components. In a similar way, ICA breaks up the sources of data into smaller components so you know who’s driving those data points (or in the analogy of the cocktail party problem: who’s talking!)

**Random Projection:** Random Projection is a simple and fast dimensionality reduction technique that projects data onto a lower-dimensional subspace using a random matrix. Despite being less precise than PCA or ICA, it offers a way to preserve the geometry of high-dimensional data and reduces computational complexity. Random Projection is useful for large datasets when speed is a priority.

#### <mark class="hl-yellow" markdown="span">Datasets Used/ Metrics Used</mark>

In this deep dive, we will be using both Wine Quality and Apple Quality dataset. EDA has also been conducted in a [previous post](/writings/classical-supervised-ml/), feel free to get a refresher if you need to!

In clustering, the objective is to form distinct clusters that reflect the data's properties, using the Adjusted Rand Index (ARI > 0) as the evaluation metric. In dimensionality reduction, the goal is to decrease the number of features until variance changes are minimal. For PCA, this involves keeping 90% of eigenvalues, while ICA uses the elbow point on the kurtosis curve. RP will identify optimal dimensions through the elbow point on the reconstruction error curve. In the main dataset, K-means and PCA are likely the best options for Wine Quality due to the presence of outliers, while EM and ICA could work well for Apple Quality because of fewer outliers and collinearity, leading to enhanced features for use in a neural network model.

#### Clustering Results and Learnings

![](/assets/img/writings/classical-unsupervised-ml/03.png)

![](/assets/img/writings/classical-unsupervised-ml/04.png)

To determine the ideal number of clusters, we use a two-step method that includes qualitative identification of elbow points and quantitative evaluation of silhouette scores. These decisions are validated using labels and an Adjusted Rand Index (ARI) cutoff greater than 0. In the Apple Quality dataset, the EM algorithm deviates from this norm, favoring two clusters based on silhouette scores but suggesting four clusters based on elbow points, resulting in an ARI of 0.5. EM with k-means 'init\_params' proves to be more sensitive to outliers compared to 'k-means++', aligning with research on EM's role as an anomaly detection tool and underscoring the need to remove outliers during data preprocessing.

K-means and EM yield meaningful clustering patterns in both datasets. In the wine quality dataset, clusters clearly differentiate based on factors such as alcohol, acidity, and density, all strongly linked to wine quality. Smaller clusters lead to clearer distinctions, with potential ARI improvements upon outlier removal. In the apple quality dataset, the clusters are less straightforward to interpret due to their larger size, yet they remain consistent, evidenced by higher ARI scores. This suggests that the original binary labels have been further refined into multiple categories.

#### Dimensionality Results and Learnings

![](/assets/img/writings/classical-unsupervised-ml/05.png)

Each method of dimensionality reduction is chosen for its specific approach: PCA finds the fewest components to explain 90% variance, ICA selects the most kurtosis-rich components, RP checks for elbow points in reconstruction error and variance plots.

Pairplot visualizations of transformed spaces show that PCA and ICA present data points in closely packed, concentric clusters, whereas RP’s feature are more dispersed points with outliers, retaining the original dataset's outliers. PCA's eigenvalues exhibit nonlinear behavior, with earlier components explaining more variance. ICA highlights higher kurtosis values in the Wine Quality dataset, pointing to the presence of outliers. RP's data reconstruction varies with the chosen random state, at times mirroring PCA and ICA and other times showing irregular shapes with many outliers.

Components from PCA, ICA demonstrate low correlations (r &lt; 0.01), whereas RP yields high correlation scores (r > 0.6), potentially leading to collinearity and prompting us to avoid RP as a linear method in further analyses. Research suggests that RP is less suitable for data with complex structures or essential pairwise distances, as well as datasets with high noise or outliers, like the Wine Quality dataset.

#### Clustering and Dimensionality Reduction Used in Conjunction

Given the good results that we’ve observed through ICA and Expectation Maximization, we’ll look at what happens to their ARI if we conduct clustering on the reduced dimensions generated by ICA (from previous section).

![](/assets/img/writings/classical-unsupervised-ml/06.png)

![](/assets/img/writings/classical-unsupervised-ml/07.png)

After applying dimensionality reduction, we noticed variations in cluster counts and ARI scores between the original and transformed datasets. In the wine quality dataset, the reduction led to an increase in segments and a slight improvement in ARI scores. This was intriguing due to an additional cluster that seemed to identify outliers, capturing less than 10% of data points, which aligns with the proportion of outliers in the original dataset. This suggests EM could be a useful tool for detecting outliers in this context.

In contrast, the apple quality dataset experienced a decrease in cluster counts and ARI scores after reduction. Despite these shifts, both datasets displayed clear and distinct cluster patterns in the pairplots.

A surprising finding was the lower ARI score from ICA-EM clustering in the apple dataset compared to the original EM clustering. Further investigation showed that EM depends on gaussianity in features, which can be tested with Shapiro-Wilk tests. The original apple dataset contained two Gaussian-like features that likely aided successful clustering. However, after the ICA projection, these features were absent, reducing EM's effectiveness. This underscores the necessity of Gaussian features in datasets for EM clustering.

#### Conclusion

Overall, these experiments have unveiled significant insights into both dimensionality reduction and clustering algo-rithms. Particularly notable is the sensitivity of clustering algorithms like EM and dimensionality reduction techniques such as manifold learning to outliers. In contrast, ICA is heavily influenced by collinear features as it aims to find independence among features. A crucial insight for readers is to proactively manage collinearity and outliers during preprocessing in upcoming data science workflows

Thanks for reading,

😊Marcus
