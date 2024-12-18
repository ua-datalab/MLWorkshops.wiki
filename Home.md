
# Welcome to the Machine Learning Workshops Wiki!

<p><img src="https://images.unsplash.com/photo-1644325349124-d1756b79dd42?q=80&w=2075&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width="900">

(Image by Author: [Conny Schneider](https://unsplash.com/@choys_). Unsplash.com)
***

## Main Classical Machine Learning Algorithms

In the field of [Machine Learning](https://en.wikipedia.org/wiki/Machine_learning) three main paradigms are used: [supervised](https://en.wikipedia.org/wiki/Supervised_learning), [unsupervised](https://en.wikipedia.org/wiki/Unsupervised_learning), and [reinforcement learning](https://en.wikipedia.org/wiki/Reinforcement_learning), which differ in their tasks and data presentation. Supervised Learning is the most common task used. They can be combined together to obtain better results.

<p><img src="https://i.vas3k.blog/7w1.jpg" width="640" />

(Image credit: [Vas3k's Blog](https://vas3k.com/blog/machine_learning/))

### Supervised Learning

[Supervised learning algorithms](https://en.wikipedia.org/wiki/Supervised_learning) are trained on a dataset that includes both input and output values. The algorithm is trained to learn to map the input values to the output values. For example, a supervised learning algorithm could be trained to predict the price of a house based on its features, such as the number of bedrooms, the square footage, and the location.

Some of the most common supervised learning algorithms include:

* [Linear regression](https://en.wikipedia.org/wiki/Linear_regression): A simple algorithm that predicts a continuous value based on a set of input values ([Regression](https://en.wikipedia.org/wiki/Regression_analysis)). 

<img src="https://i.vas3k.blog/7w5.jpg" width=480>

(Image credit: [Vas3k's Blog](https://vas3k.com/blog/machine_learning/))

* [Logistic regression](https://en.wikipedia.org/wiki/Logistic_regression): Is a [statistical model](https://en.wikipedia.org/wiki/Statistical_model) algorithm that models the [probability](https://en.wikipedia.org/wiki/Probability) of a categorical value event based on a set of input values ([Classification](https://en.wikipedia.org/wiki/Statistical_classification)).
* [Decision trees](https://en.wikipedia.org/wiki/Decision_tree_learning): A more powerful algorithm that can be used to classify or predict both continuous and categorical values.

<img src="https://i.vas3k.blog/7w3.jpg" width=480>

(Image credit: [Vas3k's Blog](https://vas3k.com/blog/machine_learning/))

* [Random Forest](https://en.wikipedia.org/wiki/Random_forest): Also known as random decision forests, is an [ensemble learning method](https://en.wikipedia.org/wiki/Ensemble_learning) for classification and regression.  
* [Support vector machines (SVMs)](https://en.wikipedia.org/wiki/Support_vector_machine): SVMs is a versatile and robust algorithm that can be used for both classification and regression tasks.

<img src="https://i.vas3k.blog/7w4.jpg" width=480>

(Image credit: [Vas3k's Blog](https://vas3k.com/blog/machine_learning/))

* [Naive Bayes classifier](https://en.wikipedia.org/wiki/Naive_Bayes_classifier): A simple but effective algorithm for classification tasks.

<img src="https://i.vas3k.blog/7w2.jpg" width=480>

(Image credit: [Vas3k's Blog](https://vas3k.com/blog/machine_learning/))

* [k-Nearest Neighbors](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm): Is an algorithm used in both classification and regression tasks. 
* [Artificial Neural Networks](https://en.wikipedia.org/wiki/Artificial_neural_network): Is an interconnected group of nodes, inspired by a simplification of neurons in a brain. They are widely used in classification of images for example.

### Unsupervised Learning

[Unsupervised learning algorithms](https://en.wikipedia.org/wiki/Unsupervised_learning) are trained on a dataset that only includes input values. The algorithm learns to find patterns in the data without any guidance from labeled output values. For example, an unsupervised learning algorithm could be used to cluster customers into groups based on their spending habits.

Some of the most common unsupervised learning algorithms include:

* [Principal component analysis (PCA)](https://en.wikipedia.org/wiki/Principal_component_analysis): PCA is a dimensionality reduction algorithm that reduces the number of features in a dataset while preserving as much information as possible.

<img src="https://i.stack.imgur.com/Q7HIP.gif" width=480>

* [K-means clustering](https://en.wikipedia.org/wiki/K-means_clustering): K-means [clustering]
(https://en.wikipedia.org/wiki/Cluster_analysis) is an algorithm that groups similar data points together.

<img src="https://i.vas3k.blog/7w6.jpg" width=480>

(Image credit: [Vas3k's Blog](https://vas3k.com/blog/machine_learning/))

* [Latent Semantic Analysis](https://en.wikipedia.org/wiki/Latent_semantic_analysis),  is a natural language processing method that analyzes relationships between a set of documents and the terms contained within.

<img src="https://i.vas3k.blog/7w7.jpg" width=480>

(Image credit: [Vas3k's Blog](https://vas3k.com/blog/machine_learning/))

* [Hierarchical clustering](https://en.wikipedia.org/wiki/Hierarchical_clustering): Hierarchical [clustering](https://en.wikipedia.org/wiki/Cluster_analysis) is an algorithm that creates a hierarchy of clusters.
* [Gaussian mixture models (GMMs)](https://en.wikipedia.org/wiki/Mixture_model): GMMs are a probabilistic model that can be used to cluster data.
* [DBSCAN](https://en.wikipedia.org/wiki/DBSCAN): The _Density-based spatial clustering of applications with noise_ is one of the most common clustering algorithms used.
* [Association Rule Learning](https://en.wikipedia.org/wiki/Association_rule_learning): Is a [rule-based machine learning](https://en.wikipedia.org/wiki/Rule-based_machine_learning) for discovering relations between variables in large databases. Examples of these type of algorithms are the [Apriori algorithm](https://en.wikipedia.org/wiki/Association_rule_learning#Apriori_algorithm) and the [Eclat algorithm](https://en.wikipedia.org/wiki/Association_rule_learning#Eclat_algorithm).

### Reinforcement Learning

[Reinforcement learning algorithms](https://en.wikipedia.org/wiki/Reinforcement_learning) learn to make decisions in an environment by trial and error. The algorithm is given a reward for taking actions that lead to a desired outcome. For example, a reinforcement learning algorithm could be used to train a robot to play a game of Pong. The robot would be given a reward for hitting the ball and a penalty for missing the ball. Over time, the robot would learn how to play the game by trial and error.

Some of the most common reinforcement learning algorithms include:

* [Q-learning](https://en.wikipedia.org/wiki/Q-learning): An algorithm that learns to map states to actions that maximize the expected reward.
* [Policy gradient methods](https://en.wikipedia.org/wiki/Reinforcement_learning#Direct_policy_search): Policy gradient methods learn to directly map states to actions.
* [Actor-critic methods](https://en.wikipedia.org/wiki/Reinforcement_learning#Temporal_difference_methods): Actor-critic methods combine _Q-learning_ and _policy gradient methods_.

### Other types of Learning Algorithms

There are many other machine learning algorithms that do not fit neatly into the categories of supervised learning, unsupervised learning, or reinforcement learning. Some of these algorithms include:

* [Semi-supervised Learning or Weak Supervision](https://en.wikipedia.org/wiki/Weak_supervision#Semi-supervised_learning): These type of algorithms combine a small amount of [labeled data](https://en.wikipedia.org/wiki/Labeled_data) with a large amount of unlabeled data during training. An example of these types of algorithms is the [Label propagation algorithm](https://en.wikipedia.org/wiki/Label_propagation_algorithm).
* [Ensemble Learning](https://en.wikipedia.org/wiki/Ensemble_learning): A concrete set of learning algorithms is used to obtain better prediction performance. Some common types of ensembles are:
   * [Bootstrap aggregating (bagging)](https://en.wikipedia.org/wiki/Ensemble_learning#Bootstrap_aggregating_(bagging)). Bootstrap aggregation (bagging) involves training an ensemble on bootstrapped data sets. A bootstrapped set is created by selecting from the original training data set with replacement.

<img src="https://i.vas3k.blog/7wd.jpg" width=480>

(Image credit: [Vas3k's Blog](https://vas3k.com/blog/machine_learning/))

   * [Boosting](https://en.wikipedia.org/wiki/Ensemble_learning#Boosting). Boosting involves training successive models by emphasizing training data misclassified by previously learned models.

<img src="https://i.vas3k.blog/7we.jpg" width=480>

(Image credit: [Vas3k's Blog](https://vas3k.com/blog/machine_learning/))

   * [Voting](https://en.wikipedia.org/wiki/Ensemble_learning#Voting). Used to construct a compound algorithm from a pool of prediction algorithms.

<img src="https://i.vas3k.blog/7wb.jpg" width=480>

(Image credit: [Vas3k's Blog](https://vas3k.com/blog/machine_learning/))

* [Dimensionality reduction](https://en.wikipedia.org/wiki/Dimensionality_reduction): It is the transformation of data from a high-dimensional space into a low-dimensional space so that the low-dimensional representation retains some meaningful properties of the original data. Examples of these types of algorithms are:
  * [Principal Component Analysis (PCA)](https://en.wikipedia.org/wiki/Principal_component_analysis). It is a statistical technique for reducing the dimensionality of a dataset. It is accomplished by transforming the data into a new [coordinate system](https://en.wikipedia.org/wiki/Coordinate_system), that preserves most of the variability of the original data.
  * [Linear Discriminant Analysis](https://en.wikipedia.org/wiki/Linear_discriminant_analysis). It is very closely related to the PCA, since it looks for linear combinations of variables that best explain the original data.
  * [t-distributed Stochastic Neighbor Embedding (t-SNE)](https://en.wikipedia.org/wiki/T-distributed_stochastic_neighbor_embedding). It is a statistical method for visualizing high-dimensional data in a low-dimensional space of two or three dimensions. 
* [Natural language processing (NLP) algorithms](https://en.wikipedia.org/wiki/Natural_language_processing): NLP algorithms are used to process and understand [natural language](https://en.wikipedia.org/wiki/Natural_language).
* [Computer vision algorithms](https://en.wikipedia.org/wiki/Computer_vision): Computer vision algorithms are used to [acquire](https://en.wikipedia.org/wiki/Image_sensor), [process](https://en.wikipedia.org/wiki/Digital_image_processing), [analyze](https://en.wikipedia.org/wiki/Image_analysis) and understand digital images and videos, to extract high-dimensional data from the real world in order to produce numerical or symbolic information in the form of decisions. 
* [Speech recognition algorithms](https://en.wikipedia.org/wiki/Speech_recognition): Speech recognition algorithms are used to convert spoken language into text. The reverse process is known as [speech synthesis](https://en.wikipedia.org/wiki/Speech_synthesis), which is the artificial production of [human speech](https://en.wikipedia.org/wiki/Speech). 
* [Recommendation systems](https://en.wikipedia.org/wiki/Recommender_system): Recommendation systems are used to recommend products or services that are pertinent to a particular user.

These are just a small list of the many machine learning algorithms that are available. The best algorithm for a particular task will depend on the specific requirements of the task.

*** 

### The Scikit-learn Library 

The [Scikit-learn library](https://scikit-learn.org/stable/) includes a collection of algorithms in Python for building [Machine Learning](https://en.wikipedia.org/wiki/Machine_learning) models that are used to make predictions. 

<img src="https://upload.wikimedia.org/wikipedia/commons/a/a4/Scikit-learn_machine_learning_decision_tree.png" width=1000>

Classical Machine Learning refers to three paradigms of learning processes: [Supervised Learning](https://en.wikipedia.org/wiki/Supervised_learning), [Unsupervised Learning](https://en.wikipedia.org/wiki/Unsupervised_learning) and [Reinforcement Learning](https://en.wikipedia.org/wiki/Reinforcement_learning). 

### Learning goals

* Identify the Machine Learning modeling process.
* Classify the main [Classification algorithms](https://en.wikipedia.org/wiki/Statistical_classification), for identifying categories of objects.
* Describe the main [Regression algorithms](https://en.wikipedia.org/wiki/Regression_analysis), for predicting numerical values. 
* Identify the main [Clustering algorithms](https://en.wikipedia.org/wiki/Cluster_analysis), for grouping objects automatically.
* Recognize the main [Dimensionality reduction algorithms](https://en.wikipedia.org/wiki/Dimensionality_reduction), for reducing the number of variables in a multidimensional experiment.

#### Topics
* [Intro to Scikit-Learn](https://github.com/ua-datalab/MLWorkshops/wiki/An-Overview-of-Deep-Learning-Algorithms)
* [Supervised Learning: Regression](https://github.com/ua-datalab/MLWorkshops/wiki/An-Overview-of-ML-Algorithms)
* [Supervised Learning: Classification](https://github.com/ua-datalab/MLWorkshops/wiki/An-Overview-of-ML-Algorithms)
* [Unsupervised Learning: Dimensionality Reduction](https://github.com/ua-datalab/MLWorkshops/wiki/Unsupervised-ML:-Dimensionality-Reduction)
* [Unsupervised Learning: Clustering](https://github.com/ua-datalab/MLWorkshops/wiki/Unsupervised-ML:-Clustering-Algorithms)
* [Ensemble Learning: Bagging](https://github.com/ua-datalab/MLWorkshops/wiki/Ensemble-Methods:-Bagging,-Boosting,-and-Stacking.)
* [Ensemble Learning: Boosting](https://github.com/ua-datalab/MLWorkshops/wiki/Ensemble-Methods:-Bagging,-Boosting,-and-Stacking.)
* [Reinforcement Learning](https://github.com/ua-datalab/MLWorkshops/tree/main/ReinforcementLearning)
* [Perceptrons](https://github.com/ua-datalab/MLWorkshops/tree/main/Perceptrons_and_Neural_Networks)
* [Convolutional Neural Networks (CNN)](https://github.com/ua-datalab/MLWorkshops/tree/main/Convolutional_Neural_Networks)
* [Recurrent Neural Networks (RNN)](https://github.com/ua-datalab/MLWorkshops/tree/main/RNN)
* [Generative Adversarial Networks (GAN)]()
* [Autoencoders](https://github.com/ua-datalab/MLWorkshops/tree/main/Autoencoders)
* [LLMs]()

***

### General references

* [Machine Learning Glossary](https://developers.google.com/machine-learning/glossary/fundamentals). Google Developers.
* [Cheat Sheets for Machine Learning and Data Science](https://sites.google.com/view/datascience-cheat-sheets). Aqeel Anwar. 
* [Machine Learning for Everyone](https://vas3k.com/blog/machine_learning/). Vask3's Blog.
* [Google Machine Learning Education](https://developers.google.com/machine-learning)
* [Machine Learning Online Resources](https://github.com/ua-data7/LearningResources/wiki/Machine-Learning). UA Data Science Institute. 

***

Created: 01-16-2023 (C. Lizárraga); Updated: 01-18-2024 (C. Lizárraga).

<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu) 