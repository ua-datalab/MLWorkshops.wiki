## Unsupervised Machine Learning

### Scikit-Learn: Clustering Algorithms

<img src="https://scikit-learn.org/stable/_images/sphx_glr_plot_cluster_comparison_001.png" width=840>

***

[Clustering](https://en.wikipedia.org/wiki/Cluster_analysis) is a technique used in [classical machine learning](https://en.wikipedia.org/wiki/Machine_learning) to group similar data points together into [clusters](https://en.wikipedia.org/wiki/Cluster_analysis), based on the similarity of their features. It is an [unsupervised learning technique](https://en.wikipedia.org/wiki/Unsupervised_learning), which means that it does not rely on [labeled data](https://en.wikipedia.org/wiki/Labeled_data) for training, but rather on the [inherent patterns](https://en.wikipedia.org/wiki/Pattern) and [similarities](https://en.wikipedia.org/wiki/Similarity_(geometry)) within the data itself.

The goal of clustering is to identify groups of data points that are similar to each other, while also being dissimilar to data points in other groups. This can be useful for many different applications, such as [market segmentation](https://en.wikipedia.org/wiki/Market_segmentation), [image segmentation](https://en.wikipedia.org/wiki/Image_segmentation), [anomaly detection](https://en.wikipedia.org/wiki/Anomaly_detection), and more.

***

[Scikit-learn](https://scikit-learn.org/stable/index.html) includes several [clustering algorithms](https://scikit-learn.org/stable/modules/clustering.html#clustering) for [unsupervised learning]((https://en.wikipedia.org/wiki/Unsupervised_learning)). Here are some of the main clustering algorithms available in scikit-learn:

* [K-means](https://en.wikipedia.org/wiki/K-means_clustering): This is a widely used algorithm for clustering that aims to partition data into K clusters, where the user specifies K. This algorithm is widely used for image compression, market segmentation, and customer segmentation. For example, in image compression, the algorithm groups similar pixels together and represents them with the same color, reducing the number of colors needed to represent the image.

<img src="https://upload.wikimedia.org/wikipedia/commons/e/ea/K-means_convergence.gif" width=400>

* [Mean Shift](https://en.wikipedia.org/wiki/Mean_shift): This algorithm is similar to K-Means, but it does not require the user to specify the number of clusters. It starts with an initial estimate of the cluster centers and shifts the centers toward the densest areas of the data.

* [Hierarchical clustering](https://en.wikipedia.org/wiki/Hierarchical_clustering): This algorithm builds a hierarchy of clusters by either merging smaller clusters or dividing larger ones. It can be agglomerative or divisive. This algorithm is useful for gene expression analysis, document clustering, and image segmentation. For example, in gene expression analysis, the algorithm can be used to group genes based on their expression patterns, which can help identify patterns and relationships among genes.

<img src="https://scikit-learn.org/stable/_images/sphx_glr_plot_agglomerative_dendrogram_001.png" width=480>

* [DBSCAN](https://en.wikipedia.org/wiki/DBSCAN): This algorithm groups together data points that are closely packed together, and it can detect outliers that do not belong to any cluster. This algorithm is useful for anomaly detection, fraud detection, and outlier detection. For example, in fraud detection, the algorithm can identify transactions that are significantly different from other transactions and are therefore more likely to be fraudulent.

<img src="https://scikit-learn.org/stable/_images/sphx_glr_plot_dbscan_002.png" width=480>

* The [OPTICS](https://en.wikipedia.org/wiki/OPTICS_algorithm): This algorithm shares many similarities with the [DBSCAN](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.DBSCAN.html#sklearn.cluster.DBSCAN) algorithm and can be considered a generalization of DBSCAN that relaxes the _eps_ (density threshold parameter) requirement from a single value to a value range. One example of an application of the OPTICS clustering algorithm is in spatial data analysis. Spatial data analysis involves analyzing data with a geographical component, such as data collected from GPS devices or satellite imagery. In this context, the OPTICS algorithm can be used to identify clusters of data points close to each other in space.

<img src="https://scikit-learn.org/stable/_images/sphx_glr_plot_optics_001.png" width=640>

* [Spectral clustering](https://en.wikipedia.org/wiki/Spectral_clustering): This algorithm uses the eigenvectors of the similarity matrix to cluster data points, and it can handle non-linearly separable data. This algorithm is useful for community detection in social networks, image segmentation, and object recognition. For example, in object recognition, the algorithm can group pixels that belong to the same object, making it easier to identify and track objects in videos.

The present version of SpectralClustering requires the number of clusters to be specified in advance. It works well for a small number of clusters but is not advised for many clusters.

<img src="https://scikit-learn.org/stable/_images/sphx_glr_plot_segmentation_toy_001.png" width=480>

* [Gaussian mixture models (GMM)](https://en.wikipedia.org/wiki/Mixture_model#Gaussian_mixture_model): This algorithm models the data as a mixture of Gaussian distributions, and it can be used for density estimation and clustering. This algorithm is useful for image segmentation, speech recognition, and clustering of financial data. For example, in financial data clustering, the algorithm can identify groups of stocks with similar characteristics, which can help investors make more informed decisions.

* [Birch](https://en.wikipedia.org/wiki/BIRCH): This is a memory-efficient clustering algorithm that can scale well to large datasets, and it creates a hierarchical clustering structure.

These are just a few of the clustering algorithms available in scikit-learn. The choice of algorithm depends on the specific problem at hand and the nature of the data being clustered.

***

### Data Preparation (preprocessing) 

Data preparation for clustering requires scaling features to a common range.
- For Gaussian distributions, use [Z-score normalization](https://en.wikipedia.org/wiki/Standard_score). For power-law distributions, apply [log transformations](https://en.wikipedia.org/wiki/Data_transformation_(statistics)).
- When data doesn't follow standard distributions, use [quantiles](https://en.wikipedia.org/wiki/Quantile) to measure similarity between data points.
- To [handle missing data](https://en.wikipedia.org/wiki/Imputation_(statistics)), either remove the affected examples or features, or use a machine learning model to predict missing values.

Scikit-learn provides a range of [preprocessing tools](https://scikit-learn.org/stable/modules/preprocessing.html). The `sklearn.preprocessing` package helps change raw data into a better format for learning algorithms, which often work better when the data is standardized, and special methods are used when there are outliers in the data.

***

Using Scikit-learn clustering algorithms:

1. [K-means](https://scikit-learn.org/stable/modules/clustering.html#k-means) <br>
`from sklearn.cluster import KMeans`
1. [Mean shift](https://scikit-learn.org/stable/modules/clustering.html#mean-shift) <br>
`from sklearn.cluster import MeanShift`
1. [Spectral clustering](https://scikit-learn.org/stable/modules/clustering.html#spectral-clustering) <br>
`from sklearn.cluster import SpectralClustering`
1. [DBSCAN](https://scikit-learn.org/stable/modules/clustering.html#dbscan) <br>
`from sklearn.cluster import DBSCAN`
1. [OPTICS](https://scikit-learn.org/stable/modules/clustering.html#optics)<br>
`from sklearn.cluster import OPTICS`
1. [Gaussian Mixture](https://scikit-learn.org/stable/modules/mixture.html#mixture) <br>
`from sklearn.mixture import GaussianMixture`
1. [BIRCH](https://scikit-learn.org/stable/modules/clustering.html#birch) <br>
`from sklearn.cluster import Birch`

***

[**Please see Jupyter Notebook Example**](https://github.com/ua-datalab/MLWorkshops/blob/main/Clustering_Algorithms/MLClusteringAlgorithms.ipynb)

***
### Cluster metrics

The [sklearn.metrics.cluster](https://scikit-learn.org/stable/modules/classes.html#module-sklearn.metrics.cluster) submodule contains evaluation metrics for cluster analysis results. There are two forms of evaluation:

* supervised, which uses ground truth class values for each sample.
* unsupervised, which does not measure the ‘quality’ of the model itself.

Different metrics can be used to evaluate clustering algorithms, including [Silhouette score](https://scikit-learn.org/stable/modules/clustering.html#silhouette-coefficient), [Calinski-Harabasz score](https://scikit-learn.org/stable/modules/clustering.html#calinski-harabasz-index), and [Davies-Bouldin index](https://scikit-learn.org/stable/modules/clustering.html#davies-bouldin-index).

The choice of metric depends on the specific application, and it is often helpful to use multiple metrics to evaluate performance.

***

## References

* [Scikit-Learn Clustering Documentation](https://scikit-learn.org/stable/modules/clustering.html#)
* [Introduction to Machine Learning with Scikit-Learn](https://carpentries-incubator.github.io/machine-learning-novice-sklearn/index.html). Carpentries lesson. 
* [10 Clustering Algorithms With Python](https://machinelearningmastery.com/clustering-algorithms-with-python/). Jason Brownlee. Machine Learning Mastery.
* [Clustering](https://developers.google.com/machine-learning/clustering). Developers Google.

***

Created: 04/01/2023 (C. Lizárraga); 
Last update: 02/24/2025 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)

