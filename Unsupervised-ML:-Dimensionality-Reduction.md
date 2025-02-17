## Unsupervised Machine Learning

## Sciki-Learn: Dimensionality Reduction

<img src="https://i.stack.imgur.com/bDFtz.png" width=640>

***

[Dimensionality reduction](https://en.wikipedia.org/wiki/Dimensionality_reduction) is a technique that reduces the number of dimensions in a dataset without the need for labels and can be useful for [visualization](https://en.wikipedia.org/wiki/Data_and_information_visualization), [data compression](https://en.wikipedia.org/wiki/Data_compression), and [machine learning](https://en.wikipedia.org/wiki/Machine_learning).

The most popular library for [dimensionality reduction](https://en.wikipedia.org/wiki/Dimensionality_reduction) is [**scikit-learn** (sklearn)](https://scikit-learn.org/stable/index.html). It provides three main modules for dimensionality reduction algorithms:

1. Decomposition algorithms
    - [Principal Component Analysis](https://en.wikipedia.org/wiki/Principal_component_analysis)
    - [Kernel Principal Component Analysis](https://en.wikipedia.org/wiki/Kernel_principal_component_analysis)
    - [Non-Negative Matrix Factorization](https://en.wikipedia.org/wiki/Non-negative_matrix_factorization)
    - [Singular Value Decomposition](https://en.wikipedia.org/wiki/Singular_value_decomposition)
2. Manifold learning algorithms
    - [t-Distributed Stochastic Neighbor Embedding](https://en.wikipedia.org/wiki/T-distributed_stochastic_neighbor_embedding)
    - [Spectral Embedding](https://en.wikipedia.org/wiki/T-distributed_stochastic_neighbor_embedding)
3. Discriminant Analysis
    - [Linear Discriminant Analysis](https://en.wikipedia.org/wiki/Linear_discriminant_analysis)

***

Some of the most popular [dimensionality reduction algorithms](https://scikit-learn.org/stable/modules/decomposition.html#decompositions) included in [scikit-learn](https://scikit-learn.org/stable/index.html) are:

* [Linear and Quadratic discriminant analysis (LDA)](https://scikit-learn.org/stable/modules/lda_qda.html) is a supervised dimensionality reduction algorithm that projects data points onto a lower-dimensional subspace that separates different classes of data as well as possible.
* [Principal component analysis (PCA)](https://scikit-learn.org/stable/modules/decomposition.html#principal-component-analysis-pca) is a linear dimensionality reduction algorithm that projects data points onto a lower-dimensional subspace that preserves as much of the variance of the data as possible.
* [Incremental Principal Component Analysis](https://scikit-learn.org/stable/auto_examples/decomposition/plot_incremental_pca.html#sphx-glr-auto-examples-decomposition-plot-incremental-pca-py) is used instead of PCA for large datasets, using less memory by processing data in smaller batches while still depending on the features of the data.
* [Kernel PCA (KPCA)](https://scikit-learn.org/stable/modules/decomposition.html#kernel-principal-component-analysis-kpca) is a nonlinear dimensionality reduction algorithm that projects data points onto a lower-dimensional subspace using a kernel function.
Sparse principal component analysis (SPCA) is a dimensionality reduction algorithm that preserves the sparsity of the data while reducing its dimensionality.
* [PCA using randomized SVD](https://scikit-learn.org/stable/modules/decomposition.html#pca-using-randomized-svd). Randomized SVD reduces the computational cost of [singular value decomposition](https://en.wikipedia.org/wiki/Singular_value_decomposition).
* [Nonnegative matrix factorization (NMF)](https://scikit-learn.org/stable/modules/decomposition.html#non-negative-matrix-factorization-nmf-or-nnmf) is a dimensionality reduction algorithm that decomposes a data matrix into a nonnegative basis matrix and a coefficient matrix.


The choice of which algorithm to use depends on the specific application. For example, PCA is a good choice for applications where the data is linearly correlated, while LDA is a good choice for applications where the data is not linearly correlated.

***

To use scikit-learn for dimensionality reduction, import libraries, load data, choose an algorithm, fit it to the data, transform the data, and evaluate the results.

For example: 
```
import numpy as np
from sklearn.decomposition import PCA

# Load the data
data = np.loadtxt('data.csv', delimiter=',')

# Choose a dimensionality reduction algorithm
pca = PCA(n_components=2)

# Fit the algorithm to the data
pca.fit(data)

# Transform the data
reduced_data = pca.transform(data)

# Evaluate the results
print('The explained variance ratio is:', pca.explained_variance_ratio_)
```

***

## References

* [Scikit-Learn Dimensionality Reduction Documentation](https://scikit-learn.org/stable/modules/decomposition.html#decompositions)
* [`sklearn.decomposition`]( https://scikit-learn.org/stable/api/sklearn.decomposition.html)
* [What is Dimensionality Reduction](https://www.ibm.com/think/topics/dimensionality-reduction). J. Murel, E. Kavlakoglu. IBM. 
* [Dimensionality Reduction for Machine Learning](https://neptune.ai/blog/dimensionality-reduction). N. Barla. Neptune.ai.
* [Introduction to Machine Learning with Scikit-Learn](https://carpentries-incubator.github.io/machine-learning-novice-sklearn/index.html). Carpentries lesson. 
* [6 Dimensionality Reduction Algorithms With Python](https://machinelearningmastery.com/dimensionality-reduction-algorithms-with-python/). Jason Brownlee. Machine Learning Mastery.

***

[**Please see Jupyter Notebook Example**](https://github.com/ua-datalab/MLWorkshops/blob/main/Dimensionality_Reduction/Dimensionality_Reduction.ipynb)

***
Created: 04/23/2023 (C. Lizárraga); 
Last update: 02/16/2025 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)

