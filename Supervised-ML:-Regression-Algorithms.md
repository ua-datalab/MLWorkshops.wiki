
## Supervised Machine Learning Algorithms

### Scikit-learn: Regression Algorithms.

[Scikit-learn](https://scikit-learn.org/stable/index.html) is a very popular open-source machine-learning library based on Python. It supports a variety of [supervised learning](https://en.wikipedia.org/wiki/Supervised_learning) (regression and classification) and [unsupervised learning](https://en.wikipedia.org/wiki/Unsupervised_learning) models.

<p><img src="https://miro.medium.com/v2/resize:fit:720/format:webp/1*589X2eXJJkatGRG-z-s_oA.png" width=640>


[Image credits: Jorge Leonel. Medium](https://medium.com/@jorgesleonel/supervised-learning-c16823b00c13)


One list of 10 [regression algorithms](https://en.wikipedia.org/wiki/Regression_analysis) from [Scikit-Learn](https://scikit-learn.org/stable/index.html), that we need to consider.

1. [Linear Regression(Ordinary Least Squares)](https://en.wikipedia.org/wiki/Linear_regression)
```
from sklearn.linear_model import LinearRegression
```

2. [Stochastic Gradient Descent Regressor](https://en.wikipedia.org/wiki/Stochastic_gradient_descent)
```
from sklearn.linear_model import SGDRegressor
```


3. [Polynomial Regression](https://en.wikipedia.org/wiki/Polynomial_regression)
```
from sklearn.preprocessing import PolynomialFeatures
```


4. [Ridge Regression](https://en.wikipedia.org/wiki/Ridge_regression)
```
from sklearn.linear_model import Ridge
```


5. [Lasso Regression](https://en.wikipedia.org/wiki/Lasso_(statistics))
```
from sklearn import.linear_model import Lasso
```


6. [Elastic Net](https://en.wikipedia.org/wiki/Elastic_net_regularization)
```
from sklearn.linear_model import ElasticNet
```


7. [Logistic Regression](https://en.wikipedia.org/wiki/Logistic_regression)
```
from sklearn.linear_model import LogisticRegression
```


8. [Support Vector Machine Regression](https://en.wikipedia.org/wiki/Support_vector_machine)
```
from sklearn.svm import SVR
```

9. [Decision Tree Learning](https://en.wikipedia.org/wiki/Decision_tree_learning)
```
from sklearn.tree import DecisionTreeRegressor()
```

10. [Random Decision Forest](https://en.wikipedia.org/wiki/Random_forest)
```
from sklearn.ensemble import RandomForestRegressor
```

11. [KNN (k-nearest neighbor)](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm)
```
from sklearn.neighbors import KNeighborsRegressor
```

****

**Regression**. [Regression](https://en.wikipedia.org/wiki/Regression_analysis) is predicting a continuous-valued attribute associated with an object.
Some examples of [Regression algorithms](https://scikit-learn.org/stable/supervised_learning.html#supervised-learning) included in [Scikit-Learn](https://scikit-learn.org/stable/index.html): <br>
- [Linear Regression (Ordinary Least Squares)](https://scikit-learn.org/stable/modules/linear_model.html#ordinary-least-squares)
- [Stochastic Gradient Descent](https://scikit-learn.org/stable/modules/sgd.html#regression) <br>
- [Polynomial Regression](https://scikit-learn.org/stable/modules/linear_model.html#polynomial-regression-extending-linear-models-with-basis-functions) <br>
- [Ridge Regression](https://scikit-learn.org/stable/modules/linear_model.html#ridge-regression-and-classification) <br>
- [Lasso Regression](https://scikit-learn.org/stable/modules/linear_model.html#lasso) <br>
- [Elastic Net](https://scikit-learn.org/stable/modules/linear_model.html#elastic-net) <br>
- [Logistic Regression](https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression) <be>
- [Support Vector Machines Regressor](https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVR.html#sklearn.svm.SVR) <be>
- [Decision Tree Regressor](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeRegressor.html#sklearn.tree.DecisionTreeRegressor) <br>
- [Random Forest Regressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestRegressor.html#sklearn.ensemble.RandomForestRegressor) <br>
- [K-Nearest Neighbors Regressor](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsRegressor.html#sklearn.neighbors.KNeighborsRegressor) <br>

<p><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/8b/Polyreg_scheffe.svg/640px-Polyreg_scheffe.svg.png", width=480>


***

#### Supervised Learning Evaluation


**Regression metrics**:
* [R squared or coefficient of determination](https://en.wikipedia.org/wiki/Coefficient_of_determination)
* [Mean squared error (MSE)](https://en.wikipedia.org/wiki/Mean_squared_error)
* [Root-mean-squared error (RMSE)](https://en.wikipedia.org/wiki/Root-mean-square_deviation)
* [Sum of squares residuals (SSR)](https://en.wikipedia.org/wiki/Residual_sum_of_squares)
* [Mean absolute error (MAE)](https://en.wikipedia.org/wiki/Mean_absolute_error)


## Sklearn.metrics

The _scikit-learn_ library includes a [large collection of regression metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#regression-metrics) that can be used for measuring the performance of the algorithms. 

* [sklearn.metrics.mean_squared_error](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.mean_squared_error.html#sklearn.metrics.mean_squared_error)
* [sklearn.metrics.mean_absolute_error](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.mean_absolute_error.html#sklearn.metrics.mean_absolute_error)
* [sklearn.metrics.r2_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.r2_score.html#sklearn.metrics.r2_score)
* [sklearn.metrics.explained_variance_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.explained_variance_score.html#sklearn.metrics.explained_variance_score)
* [sklearn.metrics.mean_pinball_loss](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.mean_pinball_loss.html#sklearn.metrics.mean_pinball_loss)
* [sklearn.metrics.d2_pinball_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.d2_pinball_score.html#sklearn.metrics.d2_pinball_score)
* [sklearn.metrics.d2_absolute_error_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.d2_absolute_error_score.html#sklearn.metrics.d2_absolute_error_score)
 
***

### Jupyter Notebook Example

Please open this **[Notebook in Google Colab](https://github.com/ua-datalab/MLWorkshops/blob/main/Regression_Algorithms/MLRegressionAlgorithms.ipynb)**

***

## Regression Algorithms in R

An example R script for performing a linear regression (ordinary least squares):
```

# Load the dataset
data <- read.csv("dataset.csv")

# View the first few rows of the dataset
head(data)

# Perform a linear regression
fit <- lm(dependent_variable ~ independent_variable, data=data)

# View the summary of the regression results
summary(fit)

# Calculate R-squared
rsq <- summary(fit)$r.squared

# Calculate MSE
predicted_values <- predict(fit, data)
mse <- mean((predicted_values - data$dependent_variable)^2)

# Calculate RMSE
rmse <- sqrt(mse)

# Print the metrics
cat("R-squared:", round(rsq, 3), "\n")
cat("MSE:", round(mse, 3), "\n")
cat("RMSE:", round(rmse, 3), "\n")

# Plot the regression line
plot(data$independent_variable, data$dependent_variable, main="Linear Regression", xlab="Independent Variable", ylab="Dependent Variable")
abline(fit, col="red")

```

An example R script for performing a polynomial regression of order _n=2_:

```
# Load the dataset
data <- read.csv("dataset.csv")

# View the first few rows of the dataset
head(data)

# Perform a polynomial regression
fit <- lm(dependent_variable ~ poly(independent_variable, 2), data=data)

# View the summary of the regression results
summary(fit)

# Plot the regression line
plot(data$independent_variable, data$dependent_variable, main="Polynomial Regression", xlab="Independent Variable", ylab="Dependent Variable")
lines(data$independent_variable, predict(fit), col="red")

```
***

## References

* [Introduction to Machine Learning with Scikit-Learn](https://carpentries-incubator.github.io/machine-learning-novice-sklearn/index.html). Carpentries lesson.
* [Scikit-learn cheat sheet: methods for classification & regression](https://www.educative.io/blog/scikit-learn-cheat-sheet-classification-regression-methods). Aman Anand.
* [A Beginner’s Guide to Regression Analysis in Machine Learning](https://towardsdatascience.com/a-beginners-guide-to-regression-analysis-in-machine-learning-8a828b491bbf). Aqeel Anwar. Towards Data Science, Medium.
* [Learn regression algorithms using Python and scikit-learn](https://developer.ibm.com/learningpaths/learning-path-machine-learning-for-developers/learn-regression-algorithms/). IBM Developer.
* [7 of the Most Used Regression Algorithms and How to Choose the Right One](https://towardsdatascience.com/7-of-the-most-commonly-used-regression-algorithms-and-how-to-choose-the-right-one-fc3c8890f9e3). Dominik Polzer. Towards Data Science, Medium.
* [Regression Analysis in Machine learning](https://www.javatpoint.com/regression-analysis-in-machine-learning). Java T Point.

***

Created: 02/22/2023 (C. Lizárraga); 
Last update: 02/04/2025 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
