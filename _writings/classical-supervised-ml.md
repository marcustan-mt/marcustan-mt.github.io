---
title: "Starting from Basics: Classical Supervised Machine Learning (Classification) - Decision Trees, Boosting, Neural Network, KNN, SVM"
subtitle: "Comparative analysis of five classical algorithms on Wine and Apple Quality datasets"
category: "Classical ML"
tags: [machine-learning, classification, decision-trees, adaboost, neural-networks, knn, svm]
order: 6
---

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> **Summary**: Classical machine learning methodologies form the bedrock of modern artificial intelligence and are essential for anyone looking to deepen their understanding of machine learning as a whole. To do well in this field, let’s start from basics and deep dive into the pros and cons of each methodology.

</div>

**<mark class="hl-gray" markdown="span">Datasets Used</mark>**

As with all machine learning deep dive, we always start with understanding the dataset. The dataset that I’ve used are: (1) [Wine Quality](https://archive.ics.uci.edu/dataset/186/wine+quality) from UCSD and (2) [Apple Quality](https://www.kaggle.com/datasets/nelgiriyewithana/apple-quality) from Kaggle.

**\[Dataset #1: Wine Quality\]** The first dataset used is the "[winequality-white.csv](https://archive.ics.uci.edu/dataset/186/wine+quality)"  dataset which contains information about white wines, specifically their chemical properties and quality ratings. Each row in the dataset represents a different white wine, and the columns include various attributes such as acidity levels, residual sugar, alcohol content, and quality.

**\[Dataset #2: Apple Quality\]** The second dataset is the “[apple quality.csv](https://www.kaggle.com/datasets/nelgiriyewithana/apple-quality)” dataset which is a more recent dataset on Kaggle that contains different characteristics of an apple such as the size, weight, sweetness in order to determine whether an apple is a good or bad quality.

**Exploratory Data Analysis**

Qualitatively, this dataset was selected because of a genuine fascination with food, particularly intrigued by the opportunity to explore how produce from orchards and vineyards manifests distinct characteristics defining its quality. The overlap of certain columns, such as acidity and the target variable - quality, in both datasets adds a unique qualitative layer to the investigation.

Quantitatively, several intriguing characteristics have surfaced, providing valuable insights for our algorithm analysis:

- **Correlation Patterns:** In the wine quality dataset, density is strongly positively correlated with residual sugar (0.83) and negatively correlated with alcohol (-0.78). In the apple quality dataset, the most significant correlation is a weak negative one between sweetness and size (-0.32).
- **Outliers:** The wine quality dataset contains more outliers than the apple quality dataset, particularly in columns such as chlorides, which impact 1-3% of the data. In contrast, the apple dataset has fewer than 1% outliers across its columns.
- **Imbalance and Class Distribution:** The wine quality dataset shows a significant class imbalance due to its multi-class structure, with 92% of data concentrated in quality levels 5, 6, or 7, leaving the other quality levels with only 8% of the data. In contrast, the apple quality dataset is balanced and binary. This imbalance will be analyzed further to understand how algorithms manage it.

**Similarities for Controlled Analysis:** Both datasets have similar dimensions (around 4,000 rows and 8-11 features) and have been standardized for consistency. Stratified K-Fold (5) has been applied to ensure balanced representation of classes in all different folds of the datasets.

**Hypothesis**

In this analysis, the "best" algorithm is defined as the one that performs optimally in terms of recall, given the imbalanced nature of the wine quality dataset and the uneven distribution of multi-class data points. Emphasizing recall helps assess the model's ability to accurately identify instances of different quality levels.

Given the complexity of the datasets and the prevalence of outliers and imbalanced classes, the report hypothesizes that neural networks will outperform decision trees, boosted decision trees, support vector machines (SVM), and k-nearest neighbors (KNN). Neural networks can handle complex patterns and non-linear relationships, making them ideal for discerning the nuanced characteristics of the wine and apple quality datasets.

**Dataset Analysis: Decision Trees**

**Decision Trees (DTs)** are a non-parametric supervised learning method used for [classification](https://scikit-learn.org/stable/modules/tree.html#tree-classification) and [regression](https://scikit-learn.org/stable/modules/tree.html#tree-regression). The goal is to create a model that predicts the value of a target variable by learning simple decision rules inferred from the data features. A tree can be seen as a piecewise constant approximation. To evaluate decision trees' performance with imbalanced multi-class datasets, outliers, and multicollinearity, we will test different hyperparameters, specifically adjusting the maximum depth of the tree and the maximum number of leaf nodes.

![](/assets/img/writings/classical-supervised-ml/04.png)

**\[Observation\]** The chart suggests two main observations: (1) the impact of increasing max depth and max number of nodes plateaus at higher values, and (2) the apple quality dataset requires a larger number of samples for higher accuracy.

**\[Analysis\]** Based on scikit-learn's documentation of the CART algorithm (derived from Quinlan's C4.5 model), the observations may be due to decision trees' complexity limitations. Decision trees use a greedy approach that prioritizes local optimization over global data structure, which can lead to suboptimal splits. Additionally, the models may struggle to capture complex relationships, resulting in minimal performance gains with increased node or tree depth, causing the plateaus seen in the decision tree diagrams.

**Note**: For the purpose of this analysis, we are primarily focused on classification use cases. There are other Decision Tree Algorithms and implementation model that we have yet to explore here (such as ID3, C4.5, C5.0 and CART). Additionally, decision trees can also be used for numerical variables and regression purposes, which we have not discussed in this section. I found this [simple video](https://www.youtube.com/watch?v=2vIvM4zmyf4) that easily explains tree splits for numerical variable helpful. Additionally, [scikit learn](https://scikit-learn.org/stable/modules/tree.html) has many useful example of what/how to use decision trees.

**Dataset Analysis: Boosting**

Ensemble methods such as boosting combine the predictions of several base estimators built with a given learning algorithm in order to improve generalizability / robustness over a single estimator.

I’ve utilized AdaBoost algorithm to merge several "weak learners" into a more potent model. The two hyperparameters assessed in the validation curve include: (1) the number of trees (or weak learners) and (2) the maximum depth of trees.

![](/assets/img/writings/classical-supervised-ml/05.png)

**\[Observations\]** Key insights from the graphs are: (1) Wine quality requires roughly 600 trees before the incremental error stabilizes; (2) Both datasets exhibit limited overfitting; and (3) Both datasets need around 1,000–1,500 training samples before the validation score levels off.

**\[Analysis\]** Given wine quality's features such as multicollinearity, outliers, and imbalanced multiclass distribution, it's understandable that more trees are needed when employing AdaBoost for wine quality compared to apple quality. AdaBoost's use of an exponential loss function helps it adjust to difficult data points and learn from errors without overfitting to noise. Additionally, AdaBoost emphasizes instances misclassified by previous weak learners, resulting in the limited overfitting seen in the charts.

**Note**: For the purpose of this analysis, we are primarily focused on classification use cases and we relied on Adaboost as the boosting algorithm. There are other Boosting algorithms such as Gradient Boosting and even different ensemble learning algorithms (such as Bagging). I personally found that [scikit learn](https://scikit-learn.org/stable/modules/ensemble.html) has many useful example of other algorithms on Boosting.

**Dataset Analysis: Neural Networks**

Neural networks are machine learning models inspired by the human brain, featuring layers of interconnected nodes or neurons that process information. These networks have three main layers: the input layer receives data and passes it on to the hidden layers, which perform calculations and process the data before passing it to the output layer. The output layer then produces the final result or prediction.

Connections between nodes have weights, which determine how much influence one node has over another, while biases adjust the input of each node. The network learns during training by comparing its predictions to actual outcomes and adjusting the weights and biases to minimize errors and improve performance.

Activation functions introduce non-linearity to the model, allowing it to learn complex patterns in the data. Neural networks are powerful tools used in various applications such as image and speech recognition, natural language processing, and gaming.

In this deep dive, we will look at varying the number of nodes and the number of layers to see at what point will we likely see overfitting:

![](/assets/img/writings/classical-supervised-ml/07.png)

![](/assets/img/writings/classical-supervised-ml/08.png)

**\[Observations\]** There are two key findings from the above table: (1) neural networks often experience overfitting at higher node counts and depth, tending to do so at similar levels of nodes and depth, and (2) both datasets yield improved outcomes with the Adam optimizer.

**\[Analysis\]** The observations align with expectations. As nodes and depths increase, neural networks, especially those with a large number of parameters (nodes and weights), can memorize the training data instead of learning broader patterns. This can lead to subpar performance on new data, resulting in overfitting as seen above with higher nodes and depth.

Moreover, Adam optimizers are popular and effective in practice due to their adaptive learning rates and momentum-like behavior. They are versatile across various tasks and less affected by hyperparameter choices. Adam dynamically modifies learning rates for each parameter during training, blending aspects of RMSprop and Momentum, using moving averages of both gradients and their squared values. This is why Adam optimizers are effective at avoiding local optima and achieving better outcomes.

**Note:** Neural network is a big and growing field. I’ve barely scratched the surface of Neural Network and will focus some time over the next few months to dive deeper into some of the learnings here. Concepts such as RNN, CNNs, LSTMs are some of those that I intend to learn more in the coming months! You can also check out [Keras](https://keras.io/)/[Pytorch ](https://pytorch.org/)for deep learning application, and also start reading deep learning textbooks such as [this](https://tanthiamhuat.wordpress.com/wp-content/uploads/2018/03/deeplearningwithpython.pdf).

**Dataset Analysis: K Nearest Neighbor**

K-nearest neighbors (KNN) is a machine learning algorithm used for classifying or predicting data points based on their similarity to nearby points in a dataset. The process involves measuring the distance between the new data point and all other points in the training set. Then, the algorithm selects the "k" closest data points (neighbors) and uses their labels for classification or their average values for regression to make a prediction about the new data point. KNN is straightforward and intuitive, but it can slow down with large datasets as it is a non-parametric approach that stores that dataset for it to learn from. Beside suffering from large dataset, it can also be sensitive to outliers.

In this analysis, we will look at varying 2 key hyperparameters: (1) the number of neighbors and (2) the distance metric selected.

![](/assets/img/writings/classical-supervised-ml/10.png)

**\[Observations\]** During the creation of the validation and learning curves, three key findings stood out. (1) Wine quality shows a higher tendency toward overfitting compared to apple quality. (2) The optimal number of neighbors (K) for apple quality is lower than for wine quality. (3) The learning curves for the training dataset come close to 1, indicating strong performance.

**\[Analysis\]** According to Muhr et al., these findings align with the standard K-nearest neighbors (KNN) formula:

![](/assets/img/writings/classical-supervised-ml/11.png)

As per the formula, when encountering outliers, as seen in wine quality, a higher number of neighbors is required to buffer their effect (25 neighbors for wine quality vs. 4 for apple quality). The formula also underscores the importance of the distance metric in forecasting the target variable, with closer data points having a greater impact on the prediction (Muhr, Affenzeller, & Kung, 2023).

**Dataset Analysis: SVM**

It works by finding the best boundary, or hyperplane, that separates data points into different classes while maximizing the margin, or distance, between the boundary and the nearest data points from each class. SVM can handle complex data by using kernel functions to transform the data into a higher-dimensional space where a clear separation is possible. It performs well with high-dimensional spaces and smaller datasets, but can be computationally expensive for larger datasets and may require fine-tuning of hyperparameters.

To evaluate SVM on the 2 datasets, this paper varied the following hyper parameters: (1) type of Kernels (Polynomial and RBF) and (2) different degrees for polynomial kernels.

![](/assets/img/writings/classical-supervised-ml/12.png)

**\[Observations\]** Several notable points can be drawn from the above charts: (1) Utilizing RBF Kernels and adjusting the regularization parameter "c" can result in validation curves with lower error rates, (2) using polynomial kernels with a higher degree leads to overfitting, and (3) the learning curves for SVM with optimized functions indicate that more data may be needed for better predictions.

**\[Analysis\]** RBF kernels generally outperform polynomial kernels in this analysis because of their approach to weighting based on distance, similar to K-nearest neighbors. This can be seen in the formula for RBF kernels:

<div class="columns" markdown="1">

<div class="column" markdown="1">

![](/assets/img/writings/classical-supervised-ml/13.png)

</div>

<div class="column" markdown="1">

where x and y are data point vectors and σ controls the kernel function.

</div>

</div>

As the distance between data points increases, the outcome approaches zero, assigning less weight to points that are farther apart. This helps RBF kernels capture complex decision boundaries in datasets, something that polynomial curves struggle to achieve.

**Conclusion**

<div class="table-wrap">
<table>
  <tr><td></td><td><strong>Wine Quality </strong><br>Validation set – recall score</td><td><strong>Wine Quality</strong><br>wall clock times (train and test)</td><td><strong>Apple Quality</strong><br>Validation set – recall score</td><td><strong>Apple Quality</strong><br>wall clock times (train and test)</td></tr>
  <tr><td><strong>Decision Trees</strong></td><td>0.535</td><td>0.22 seconds</td><td>0.811</td><td>0.27s seconds</td></tr>
  <tr><td><strong>Adaboost</strong></td><td>0.657</td><td>122.17 seconds</td><td>0.89</td><td>66.86 seconds</td></tr>
  <tr><td><strong>Neural Network</strong></td><td>0.76</td><td>88 seconds</td><td>0.97</td><td>42 seconds</td></tr>
  <tr><td><strong>KNN</strong></td><td>0.646</td><td>1.6 seconds</td><td>0.90</td><td>0.2 seconds</td></tr>
  <tr><td><strong>SVM</strong></td><td>0.566</td><td>5.58 seconds</td><td>0.89</td><td>1.39 seconds</td></tr>
</table>
</div>

Based solely on the recall score of the validation set, the Neural Network model showed the best performance for both Wine Quality and Apple Quality datasets. There are three main reasons why neural networks excelled in these datasets.

**Reason 1: Handling Imbalanced Classes:** Neural networks can effectively manage imbalanced class distributions. They consider the gradient direction of both positive and negative classes (Huang, Sang, Sun, & Lv, 2022). Furthermore, techniques such as class weighting or specific loss functions allow neural networks to focus on the minority class, enhancing their performance in imbalanced multi-class situations.

**Reason 2: Dealing with Collinear Features:** Neural networks handle collinear features well because they use non-linear activation functions and employ regularization methods like dropout. This flexibility is advantageous when facing collinear features, such as those present in wine quality data.

**Reason 3: Tolerance for Outliers:** Neural networks tend to be resilient to outliers, particularly when trained on large datasets where outliers make up less than 15% (Khamis, Ismail, Haron, & Mohammed, 2005). Their non-linear activation functions and capacity to learn from diverse examples enable neural networks to better manage outliers compared to other algorithms like SVM or KNN.
