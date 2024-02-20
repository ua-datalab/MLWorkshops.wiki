
## Bagging, Boosting, and Stacking in Classical Machine Learning

<img src="https://images.unsplash.com/photo-1566773573428-f1ee05187c1c?q=80&w=2770&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=840>

(Image credit: [Omar Flores, Unsplash.com](https://unsplash.com/photos/a-row-of-lego-star-wars-stormtroopers-_ryfSBc4Z6I))

***

Bagging, boosting, and stacking are ensemble learning techniques in machine learning that combine the predictions of multiple base models to improve the overall performance compared to a single model. 

However, they achieve this goal through different approaches:

**1. Bagging (Bootstrap Aggregating):**

* **Goal:** Reduce the variance of the model.
* **Method:**
    * Creates multiple subsets of the training data with replacement (bootstrap sampling).
    * Trains multiple models (usually the same type, called "weak learners") on each subset independently.
    * Combines the predictions of all models using simple averaging (regression) or majority vote (classification).
* **Scikit-learn example:**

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

**2. Boosting:**

* **Goal:** Reduce bias of the model.
* **Method:**
    * Trains models sequentially.
    * Each subsequent model focuses on the data points the previous models misclassified.
    * Assigns higher weights to misclassified points in the training data for the next model.
    * Combines the predictions of all models using a weighted sum (regression) or weighted vote (classification).
* **Scikit-learn example:**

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

**3. Stacking:**

* **Goal:** Improve accuracy.
* **Method:**
   * Utilizes diverse base models for heterogeneity and potentially better generalization. 
   * Introduces an additional model to learn from the base model predictions. 
* **Scikit-learn example:**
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

Created: 02/17/2024 (C. Lizárraga); 
Last update: 02/22/2024 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
 
