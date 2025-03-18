




<img src="https://images.unsplash.com/photo-1566773573428-f1ee05187c1c?q=80&w=2770&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=840>

(Image credit: [Omar Flores, Unsplash.com](https://unsplash.com/photos/a-row-of-lego-star-wars-stormtroopers-_ryfSBc4Z6I))

***

## Bias-Variance Tradeoff

<img src="https://pbs.twimg.com/media/GX65lmyaUAMQv_n.jpg:large" width=480>


# Bias-Variance and Ensemble Learning in Machine Learning

## 1. Introduction

The [bias-variance tradeoff](https://en.wikipedia.org/wiki/Bias%E2%80%93variance_tradeoff) affects model generalization in machine learning. [Ensemble learning](https://en.wikipedia.org/wiki/Ensemble_learning) combines multiple models to boost accuracy and reliability. This report examines these concepts and their applications for developing effective predictive systems.

## 2. Understanding the Bias-Variance Tradeoff

### 2.1 Defining Bias

[Bias](https://en.wikipedia.org/wiki/Bias_of_an_estimator) occurs when models oversimplify problems, making basic assumptions that lead to consistent but inaccurate predictions.

### 2.2 Defining Variance

[Variance](https://en.wikipedia.org/wiki/Variance) shows how much model predictions change with different training data. High variance models [overfit](https://en.wikipedia.org/wiki/Overfitting) by learning noise, leading to unstable predictions.

### 2.3 The Interplay

<img src="https://www.andreaminini.net/data/andreaminininet/difference-between-bias-and-variance-in-machine-learning-am-net-1.gif" width=480>

Bias and variance have an inverse relationship. Finding the optimal balance depends on model complexity, data size, and problem type.

### 2.4 Relevance to Model Performance

The bias-variance tradeoff affects model effectiveness. While high bias causes underfitting and high variance leads to overfitting, successful models balance both to learn patterns and generalize well.

## 3. Ensemble Learning: A Powerful Paradigm

### 3.1 Definition and Core Principles

[Ensemble learning](https://en.wikipedia.org/wiki/Ensemble_learning) combines multiple models to create more accurate predictions than any single model. This approach uses several "weak learners" to build a stronger model, with effectiveness depending on model diversity.

### 3.2 Benefits of Ensemble Methods

Ensemble methods boost accuracy while minimizing overfitting. They improve prediction stability, handle large datasets efficiently, and perform better on new data. Some techniques also reduce model bias.

### 3.3 Types of Ensemble Learning Techniques

### 3.3.1 Bagging (Bootstrap Aggregating)

[Bagging](https://en.wikipedia.org/wiki/Bootstrap_aggregating) trains models on different data subsets and combines their outputs through averaging or voting. This reduces variance and works especially well with [decision trees](https://en.wikipedia.org/wiki/Decision_tree_learning) in [Random Forests](https://en.wikipedia.org/wiki/Random_forest).

### 3.3.2 Boosting

[Boosting](https://en.wikipedia.org/wiki/Boosting_(machine_learning)) builds sequential models that focus on correcting previous errors by weighting misclassified instances. Key implementations include [AdaBoost](https://en.wikipedia.org/wiki/AdaBoost), [GBM](https://en.wikipedia.org/wiki/Gradient_boosting), [XGBoost](https://en.wikipedia.org/wiki/XGBoost), and [LightGBM](https://en.wikipedia.org/wiki/LightGBM).

### 3.3.3 Stacking

Stacking uses a meta-learner to optimize predictions from multiple base models. The meta-learner learns optimal weights using base model predictions as features.

## 4. Good Practices for Applying Ensemble Learning

### 4.1 Ensuring Diversity of Base Learners

Base learners must be diverse to avoid similar errors. This is achieved through different algorithms, hyperparameters, or feature subsets. Higher variance models produce different predictions, improving ensemble quality.

### 4.2 Selecting Appropriate Base Learners

Choose learners based on problem type and data. **Boosting** suits weak learners, **bagging** works with high-variance algorithms, and **stacking** enables flexible model combinations.

### 4.3 Strategies for Combining Predictions

Classification uses **voting** approaches: **majority voting**, **soft voting**, and **weighted voting**.

Regression uses **averaging** or **weighted averaging**, while **stacking** trains a meta-learner on base predictions.

### 4.4 Managing Overfitting

Ensemble methods reduce overfitting through combined learners. Use regularization and cross-validation with complex models or limited data.

### 4.5 Considering Computational Cost and Interpretability

Ensembles require more resources and are harder to interpret. Simple base learners like shallow decision trees can improve interpretability.

## 5. Conclusion

The **bias-variance tradeoff** is a core challenge in machine learning, balancing error reduction against model complexity. Ensemble learning addresses this by combining multiple models' predictions. Through methods like bagging, boosting, and stacking, ensemble learning improves accuracy and reduces overfitting. Success depends on careful consideration of base learner diversity, algorithm selection, prediction combination strategies, and computational resources. When implemented effectively, these techniques help create more reliable and generalizable machine learning systems.

***

## Bagging, Boosting, and Stacking in Classical Machine Learning

[Bagging, boosting, and stacking](https://scikit-learn.org/stable/modules/ensemble.html#) are [ensemble learning techniques](https://en.wikipedia.org/wiki/Ensemble_learning) in machine learning that combine the predictions of multiple base models to improve the overall performance compared to a single model. 

However, they achieve this goal through different approaches:

:one: **[Bagging (Bootstrap Aggregating)](https://en.wikipedia.org/wiki/Bootstrap_aggregating):**

<img src="https://www.ibm.com/content/dam/connectedassets-adobe-cms/worldwide-content/creative-assets/s-migr/ul/g/4b/c9/ensemble-learning-bagging.png" width=600>

* **Goal:** Reduce the [variance](https://en.wikipedia.org/wiki/Variance) of the model.
* **Method:**
    * Creates multiple subsets of the training data with replacement ([bootstrap sampling](https://en.wikipedia.org/wiki/Bootstrapping_(statistics))).
    * Train multiple models (usually the same type, called "weak learners") on each subset independently.
    * Combines the predictions of all models using simple averaging ([regression](https://en.wikipedia.org/wiki/Regression_analysis)) or majority vote ([classification](https://en.wikipedia.org/wiki/Statistical_classification)).

There is a collection of model-based algorithms that can be used for bagging:

* [Decision Trees](https://en.wikipedia.org/wiki/Decision_tree): Bagging is most commonly used with decision trees because they are prone to high variance. By training multiple decision trees on different data subsets, bagging reduces the overall variance and improves the model's robustness. This combination is a [Random Forest](https://en.wikipedia.org/wiki/Random_forest), a powerful and popular ensemble learning method.
* [K-Nearest Neighbors (KNN)](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm): Bagging can also be beneficial for KNN as it can help reduce the sensitivity to noisy data points and improve the overall performance.
* [Support Vector Machines (SVM)](https://en.wikipedia.org/wiki/Support_vector_machine): While less common, bagging can also be applied to SVMs, particularly for multi-class classification problems.

It's important to remember that bagging is not limited to these specific algorithms. Any machine learning algorithm can be used within the bagging framework as long as it can be trained independently on different data subsets. However, the effectiveness of bagging will depend on the characteristics of the chosen algorithm and the specific problem being addressed.

**Scikit-learn example, using [BaggingClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.BaggingClassifier.html)**:

```python
from sklearn.ensemble import BaggingClassifier
from sklearn.linear_model import LogisticRegression

# Define base model
base_model = LogisticRegression()

# Create a bagging ensemble
bagging_model = BaggingClassifier(base_estimator=base_model, n_estimators=10)

# Train the ensemble on your data
bagging_model.fit(X_train, y_train)

# Make predictions using the ensemble
predictions = bagging_model.predict(X_test)
```

Similarly, there is a [BaggingRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.BaggingRegressor.html#sklearn.ensemble.BaggingRegressor), which is an ensemble meta-estimator that fits base regressors on random subsets of the original dataset and then aggregates their predictions (either by voting or by averaging) to form a final prediction. ([See example](https://scikit-learn.org/stable/auto_examples/ensemble/plot_bias_variance.html#sphx-glr-auto-examples-ensemble-plot-bias-variance-py)).

***

:two: **[Boosting](https://en.wikipedia.org/wiki/Boosting_(machine_learning)):**

<img src="https://www.ibm.com/content/dam/connectedassets-adobe-cms/worldwide-content/creative-assets/s-migr/ul/g/fc/4f/ensemble-learning-boosting.png" width=600>

* **Goal:** Reduce bias of the model.
* **Method:**
    * Trains models sequentially.
    * Each subsequent model focuses on the data points the previous models misclassified.
    * Assigns higher weights to misclassified points in the training data for the next model.
    * Combines the predictions of all models using a weighted sum (regression) or weighted vote (classification).

Common Base Models in Boosting:

* [Decision Trees](https://en.wikipedia.org/wiki/Decision_tree_learning): Similar to bagging, decision trees are popular choices for boosting due to their high bias and low variance. Commonly used algorithms include [AdaBoost](https://scikit-learn.org/stable/modules/ensemble.html#adaboost) and [Gradient Boosting](https://scikit-learn.org/stable/modules/ensemble.html#gradient-boosted-trees).
* [Linear Regression](https://en.wikipedia.org/wiki/Linear_regression): Boosting can also be applied to linear models like linear regression, often referred to as [Lasso regression](https://en.wikipedia.org/wiki/Lasso_(statistics)) or [Elastic Net](https://en.wikipedia.org/wiki/Lasso_(statistics)#Elastic_net), which can improve [sparsity](https://en.wikipedia.org/wiki/Sparse_matrix) and reduce [overfitting](https://en.wikipedia.org/wiki/Overfitting).
* [Support Vector Machines (SVM)](https://en.wikipedia.org/wiki/Support_vector_machine): Boosting can be used with SVMs, particularly for multi-class classification problems, to improve overall [accuracy](https://en.wikipedia.org/wiki/Accuracy_and_precision) and [robustness](https://en.wikipedia.org/wiki/Robustness).


**Scikit-learn example of [AdaBoostClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.AdaBoostClassifier.html#):**

```python
from sklearn.ensemble import AdaBoostClassifier

# Define base model
base_model = LogisticRegression()

# Create boosting ensemble
boosting_model = AdaBoostClassifier(base_estimator=base_model, n_estimators=10)

# Train the ensemble on your data
boosting_model.fit(X_train, y_train)

# Make predictions using the ensemble
predictions = boosting_model.predict(X_test)
```
There is the corresponding [AdaBoostRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.AdaBoostRegressor.html#) that begins by fitting a regressor on the original dataset and then fits additional copies of the regressor on the same dataset, but where the weights of instances are adjusted according to the error of the current prediction. ([See example](https://scikit-learn.org/stable/auto_examples/ensemble/plot_adaboost_regression.html#sphx-glr-auto-examples-ensemble-plot-adaboost-regression-py)).

***

:three: **[Stacking](https://en.wikipedia.org/wiki/Ensemble_learning#Stacking):**

<img src="https://www.ibm.com/content/dam/connectedassets-adobe-cms/worldwide-content/creative-assets/s-migr/ul/g/b5/87/ensemble-learning-stacking.png" width=600>

* **Goal:** Improve accuracy.
* **Method:**
   * Utilizes diverse base models for heterogeneity and potentially better generalization. 
   * Introduces an additional model to learn from the base model predictions. 

Common base models for stacking:

* [Decision Trees](https://en.wikipedia.org/wiki/Decision_tree): Popular due to their low bias and ability to handle complex relationships.
* [Support Vector Machines (SVMs)](https://en.wikipedia.org/wiki/Support_vector_machine): Effective for high-dimensional data and certain types of classification problems.
* [K-Nearest Neighbors (KNN)](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm): This can be useful for capturing local patterns in the data.
* [Neural Networks](https://en.wikipedia.org/wiki/Neural_network_(machine_learning)): Powerful models that can learn complex non-linear relationships.

**Scikit-learn example of [Voting Classifier](https://scikit-learn.org/stable/modules/ensemble.html#voting-classifier):**
```
from sklearn.ensemble import VotingClassifier

# Define base models
model1 = RandomForestClassifier(n_estimators=100)
model2 = AdaBoostClassifier(n_estimators=100)

# Define the ensemble
ensemble = VotingClassifier(estimators=[("rf", model1), ("ada", model2)], voting="hard")

# Train the ensemble
ensemble.fit(X_train, y_train)

# Make predictions
y_pred = ensemble.predict(X_test)
```
Correspondingly, there is a [Voting Regressor](https://scikit-learn.org/stable/modules/ensemble.html#voting-regressor), which combines conceptually different machine learning regressors and returns the average predicted values.

[Stacked generalization](https://scikit-learn.org/stable/modules/ensemble.html#stacked-generalization) is a method for combining estimators to reduce their [biases](https://en.wikipedia.org/wiki/Bias_(statistics)). The [StackingClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.StackingClassifier.html#sklearn.ensemble.StackingClassifier) and [StackingRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.StackingRegressor.html#sklearn.ensemble.StackingRegressor) provide such strategies which can be applied to classification and regression problems.

***

**Key differences:**

| Feature | Bagging | Boosting | Stacking |
| :--     | :-- | :-- | :-- |
| Learning Style | Parallel | Sequential | Staged |
| Base Model Diversity | Encouraged | Not necessarily | Heterogeneous |
| Focus | Reduce variance | Reduce bias | Improve accuracy |
| Strengths | Robust to overfitting, computationally efficient | Handles imbalanced data, improves underfitting | Leverages diverse models |
| Weaknesses | May not significantly improve low-bias models | Can be sensitive to noisy data | More complex to implement |
  

Choosing between bagging, boosting, or stacking depends on the specific problem and the characteristics of the base learner. Generally, bagging is preferred for high-variance learners, boosting is better suited for high-bias learners, and stacking is a better method to increase accuracy.

***

:link: :notebook_with_decorative_cover: **[See Jupyter Notebook Example for Decision Trees and Ensemble Learning](https://github.com/ua-datalab/MLWorkshops/blob/main/Ensemble_Methods/DecisionTrees_EnsembleLearning.ipynb)**

***

## References

* [What is ensemble learning?](https://www.ibm.com/think/topics/ensemble-learning?mhsrc=ibmsearch_a&mhq=ensemble%20model%20aggregation%20using%20a). IBM. 
* [Ensemble Methods](https://scikit-learn.org/stable/auto_examples/ensemble/index.html). Scikit-learn. 
* [Ensembles: Gradient boosting, random forests, bagging, voting, stacking](https://scikit-learn.org/stable/modules/ensemble.html#). Scikit-learn.

***

Created: 02/17/2024 (C. Lizárraga); 
Last update: 03/04/2025 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
 
