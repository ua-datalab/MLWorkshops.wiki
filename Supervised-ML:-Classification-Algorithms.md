

## Supervised Machine Learning Algorithms

### Scikit-learn: Classification Algorithms.

Scikit-learn is a very popular open-source machine learning library based on Python. It supports a variety of supervised (regression and classification) and unsupervised learning models.

<p><img src="https://miro.medium.com/v2/resize:fit:720/format:webp/1*589X2eXJJkatGRG-z-s_oA.png" width=640>

<p><img src="https://miro.medium.com/v2/resize:fit:720/format:webp/1*SS51laVNAHEXIcJDyHk3iw.png" width=640>

[Image credits: Jorge Leonel. Medium](https://medium.com/@jorgesleonel/supervised-learning-c16823b00c13)


One list of 10 classification algorithms from Scikit-Learn, that we need to consider.

1. [Logistics Regression](https://en.wikipedia.org/wiki/Logistic_regression)
```
from sklearn.linear_model import LogisticRegression
```
2. [Support Vector Machine](https://en.wikipedia.org/wiki/Support_vector_machine)
```
from sklearn.svm import SVC
```
3. [Naives Bayes (Gaussian Multinomial)](https://en.wikipedia.org/wiki/Naive_Bayes_classifier)
```
from sklearn.naive_bayes import GaussianNB
from sklearn.naive_bayes import MultinomialNB
```
4. [Stochastic Gradient Descent Classifier](https://en.wikipedia.org/wiki/Stochastic_gradient_descent)
```
from sklearn.linear_model import SGDClassifier
```
5. [KNN (k-nearest neighbor)](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm)
```
from sklearn.neighbors import KNeighborsClassifier
```
6. [Decision Tree Learning](https://en.wikipedia.org/wiki/Decision_tree_learning)
```
from sklearn.tree import DecisionTreeClassifier
```
7. [Random Decision Forest](https://en.wikipedia.org/wiki/Random_forest)
```
from sklearn.ensemble import RandomForestClassifier
```
8. [Gradient Boosting Classifier](https://en.wikipedia.org/wiki/Gradient_boosting)
```
from sklearn.ensemble import GradientBoostingClassifier
```
9. [LightGBM Classifier](https://en.wikipedia.org/wiki/LightGBM)
```
from lightgbm import LGBMClassifier
```
10. [XGBoost Classifier](https://en.wikipedia.org/wiki/XGBoost)
```
from xgboost.sklearn import XGBClassifier
```



**Classification**. Classification is an algorithm for predicting to which set of items, classes or categories an object belongs to.
Some examples of [Classification algorithms](https://en.wikipedia.org/wiki/Statistical_classification): <br>
- [Logistic Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) <br>
- [Support Vector Machines](https://scikit-learn.org/stable/modules/svm.html#support-vector-machines) <br>
-  [Naive Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html#naive-bayes)  <br>
- [Stochastic Gradient Descent](https://scikit-learn.org/stable/modules/sgd.html#stochastic-gradient-descent) <br>
- [K-Nearest Neighbors Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html) <br>
- [Decision Tree Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html) <br>
- [Random Decision Forest Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
- [Gradient Boosting Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingClassifier.html)
- [LightGBM Classifier (Microsoft)](https://github.com/Microsoft/LightGBM)
- [XGBoost Classifier](https://xgboost.readthedocs.io/en/stable/)




<p><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b5/Svm_separating_hyperplanes_%28SVG%29.svg/555px-Svm_separating_hyperplanes_%28SVG%29.svg.png", width=480>


***

#### Supervised Learning Evaluation

<p><img src="https://github.com/clizarraga-UAD7/Workshops/blob/main/MLProcess.png" width=840>

**Classifier evaluation metrics**:
* [Precision and Recall](https://en.wikipedia.org/wiki/Precision_and_recall). 
 * Precision = TP/(TP + FP), is the ratio of the correctly identified positive cases to all the predicted positive cases. 
 * Recall = TP/(TP + FN), also known as sensitivity, is the ratio of the correctly identified positive cases to all the actual positive cases.
* [Accuracy](https://en.wikipedia.org/wiki/Evaluation_of_binary_classifiers#Single_metrics).  Accuracy is a statistical measure that is defined as the quotient of correct predictions (both True positives (TP) and True negatives (TN)) made by a classifier divided by the sum of all predictions made by the classifier, including False positives (FP) and False negatives (FN). Accuracy = (TP + TN)/(TP + TN + FP + FN).
* [F1-score](https://en.wikipedia.org/wiki/F-score). F1 = 2(Precision * Recall)/(Precision + Recall) = 2TP/(2TP + FP + FN).
* [Area under the curve - AUC](https://en.wikipedia.org/wiki/Receiver_operating_characteristic#Area_under_the_curve)  
* The [Confusion Matrix](https://en.wikipedia.org/wiki/Confusion_matrix), is a specific table layout that allows visualization of the performance of an algorithm

<p><img src="https://github.com/clizarraga-UAD7/Workshops/blob/main/ConfusionMatrix.png?raw=true", width=480>

## Sklearn.metrics

The _scikit-learn_ library includes a [large collection of classification metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#classification-metrics) that can be used for measuring the performance of the algorithms. 

* [sklearn.metrics.PrecisionRecallDisplay](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.PrecisionRecallDisplay.html)
* [sklearn.metrics.precision_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_score.html)
* [sklearn.metrics.recall_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.recall_score.html)
* [sklearn.metrics.accuracy_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.accuracy_score.html)
* [sklearn.metrics.f1_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.f1_score.html)
* [sklearn.metrics.roc_auc_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_auc_score.html)
* [sklearn.metrics.ConfusionMatrixDisplay](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.ConfusionMatrixDisplay.html)
 
***

### Jupyter Notebook Example

Please open this [Notebook in Google Colab](https://github.com/ua-datalab/MLWorkshops/blob/main/Classification_Algorithms/MLClassificationAlgorithms.ipynb).

***

### Classification Algorithms using R.

Example R code for creating and comparing K-nearest neighbors, Decision Tree, and Support Vector Machine classification models, including splitting into training and testing data, scaling numerical variables, confusion matrix, and ROC curve:

```
# Load required packages
library(caret)
library(pROC)
library(e1071)
library(rpart)

# Load data and split into training and testing sets
data <- read.csv("dataset.csv")
set.seed(123)
trainIndex <- createDataPartition(data$target, p=0.8, list=FALSE)
trainData <- data[trainIndex, ]
testData <- data[-trainIndex, ]

# Scale numerical variables in the training and testing sets
preProcValues <- preProcess(trainData[,c("num_var1", "num_var2")], method=c("center", "scale"))
trainData[,c("num_var1", "num_var2")] <- predict(preProcValues, trainData[,c("num_var1", "num_var2")])
testData[,c("num_var1", "num_var2")] <- predict(preProcValues, testData[,c("num_var1", "num_var2")])

# Train the K-nearest neighbors model with k=5
knnModel <- train(target ~ num_var1 + num_var2 + cat_var1 + cat_var2, data=trainData, method="knn", preProcess=c("center", "scale"), tuneLength=10, trControl=trainControl(method="cv", number=10), metric="Accuracy", tuneGrid=data.frame(k=seq(1,20,2)))

# Train the Decision Tree model
dtModel <- train(target ~ num_var1 + num_var2 + cat_var1 + cat_var2, data=trainData, method="rpart", preProcess=c("center", "scale"), tuneLength=10, trControl=trainControl(method="cv", number=10), metric="Accuracy")

# Train the Support Vector Machine model
svmModel <- svm(target ~ num_var1 + num_var2 + cat_var1 + cat_var2, data=trainData, kernel="linear", cost=1)

# Make predictions on the testing set for all models
knnPredictions <- predict(knnModel, testData)
dtPredictions <- predict(dtModel, testData)
svmPredictions <- predict(svmModel, testData)

# Calculate confusion matrix for all models
knnConfMatrix <- confusionMatrix(knnPredictions, testData$target)
dtConfMatrix <- confusionMatrix(dtPredictions, testData$target)
svmConfMatrix <- confusionMatrix(svmPredictions, testData$target)

# Print confusion matrix for all models
print("K-Nearest Neighbors Confusion Matrix")
print(knnConfMatrix$table)
print("Decision Tree Confusion Matrix")
print(dtConfMatrix$table)
print("Support Vector Machine Confusion Matrix")
print(svmConfMatrix$table)

# Plot ROC curve for all models
knnROC <- roc(testData$target, predict(knnModel, testData, type="prob")[,2])
dtROC <- roc(testData$target, predict(dtModel, testData, type="prob")[,2])
svmROC <- roc(testData$target, predict(svmModel, testData, type="decision"), levels=c("0", "1"))

par(mfrow=c(1,3))
plot(knnROC, main="K-Nearest Neighbors ROC Curve", print.auc=TRUE)
plot(dtROC, main="Decision Tree ROC Curve", print.auc=TRUE)
plot(svmROC, main="Support Vector Machine ROC Curve", print.auc=TRUE)


```

### Classification metrics in R example

```
# Load required packages
library(caret)

# Load data and split into training and testing sets
data <- read.csv("dataset.csv")
set.seed(123)
trainIndex <- createDataPartition(data$target, p=0.8, list=FALSE)
trainData <- data[trainIndex, ]
testData <- data[-trainIndex, ]

# Train the classification model (e.g. K-nearest neighbors)
model <- train(target ~ num_var1 + num_var2 + cat_var1 + cat_var2, data=trainData, method="knn", preProcess=c("center", "scale"), tuneLength=10, trControl=trainControl(method="cv", number=10), metric="Accuracy", tuneGrid=data.frame(k=seq(1,20,2)))

# Make predictions on the testing set
predictions <- predict(model, testData)

# Compute confusion matrix
confMatrix <- confusionMatrix(predictions, testData$target)
print("Confusion Matrix")
print(confMatrix$table)

# Compute accuracy
accuracy <- confMatrix$overall["Accuracy"]
print(paste("Accuracy:", accuracy))

# Compute sensitivity/recall
sensitivity <- confMatrix$byClass["Sensitivity"]
print(paste("Sensitivity/Recall:", sensitivity))

# Compute specificity
specificity <- confMatrix$byClass["Specificity"]
print(paste("Specificity:", specificity))

# Compute precision
precision <- confMatrix$byClass["Precision"]
print(paste("Precision:", precision))

# Compute F1 score
f1Score <- confMatrix$byClass["F1"]
print(paste("F1 Score:", f1Score))

```



***

## References

* [Scikit-learn cheat sheet: methods for classification & regression](https://www.educative.io/blog/scikit-learn-cheat-sheet-classification-regression-methods). Aman Anand.
* [What is classification in machine learning?](https://www.ibm.com/think/topics/classification-machine-learning). Ivan Belcic, IBM.
* [10 Classification Methods from Scikit-learn we should know](https://cprosenjit.medium.com/10-classification-methods-from-scikit-learn-we-should-know-40c03ab8b077). Prosenjit Chakraborty.
* [Top 6 Machine Learning Algorithms for Classification](https://towardsdatascience.com/top-machine-learning-algorithms-for-classification-2197870ff501). Destin Gong. Towards Data Science, Medium.
* [How to explain the ROC curve and ROC AUC score?](https://www.evidentlyai.com/classification-metrics/explain-roc-curve). Evidently.AI.


***

Created: 02/09/2023 (C. Lizárraga); 
Last update: 02/12/2025 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)

