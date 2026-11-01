---
title: "Exploring Random Optimization: Evaluating Random Optimization Algorithms on Machine Learning Models"
subtitle: "Comparing random optimization with backpropagation for neural network weight optimization"
category: "Classical ML"
tags: [machine-learning, optimization, neural-networks, simulated-annealing, genetic-algorithms]
order: 8
---

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> **Summary**: Random optimization algorithms are important because they provide a way to explore a search space broadly, helping to avoid getting stuck in local optima. These algorithms, such as simulated annealing and genetic algorithms, use random processes to search different parts of the solution space. This randomness allows them to potentially escape local optima and find the best overall solution in complex problems.

</div>

#### <mark class="hl-brown" markdown="span">What Random Optimization Algorithms are we exploring today?</mark>

**\[Random Hill Climbing (RHC)\]** RHC is a search algorithm that starts with a random solution and then iteratively improves it by making small changes and occasionally restarting. It navigates convex problem spaces effectively due to its simplicity, as it explores random initial guesses and moves towards higher fitness.

**\[Simulated Annealing (SA)\]** SA is a probabilistic optimization method that starts with an initial solution and explores neighboring solutions, accepting worse outcomes with decreasing probability. This approach helps balance exploration and exploitation in the search for a global optimum.

**\[Genetic Algorithm (GA)\]** GA is an optimization technique based on natural selection. It works with a population of potential solutions, applying genetic operations like selection, crossover, and mutation across generations. This mimics evolution, efficiently exploring solution spaces to find optimal or near-optimal solutions for complex problems.

#### **Traditional Approach of Identifying Weights in Neural Network**

The traditional method for finding the optimal weights in a neural network involves using backpropagation in combination with gradient descent optimization. The process begins with initializing the weights and biases of the network, often with small random values to break symmetry and enable effective learning.

Next, an input is fed through the network, and predictions are made based on the current weights and biases. The network's performance is assessed by calculating the loss, which is the difference between the predicted and actual target values.

In the backward pass, or backpropagation, the algorithm calculates the gradients of the loss function concerning each weight and bias in the network, starting from the output layer and working back to the input layer.

Using these gradients, the optimization algorithm, such as stochastic gradient descent, adjusts the weights and biases to minimize the loss and improve the network's performance. The learning rate controls the size of each adjustment.

This process of feeding inputs, calculating loss, backpropagating the gradients, and updating the weights and biases is repeated for many iterations until the neural network performs well on both the training and validation data. This iterative approach allows the model to generalize to new, unseen data effectively.

#### Problems of backpropagation

While backpropagation is the default way that machine learning specialists conduct neural network training, there’s some problems that arise from backpropagation including:

1. **Local Optima:** Backpropagation can get stuck in local optima, particularly when training deep neural networks. This can lead to suboptimal performance since the algorithm may not find the global optimum.
2. **Slow Convergence:** Depending on the complexity of the network and the choice of hyperparameters, backpropagation may converge slowly, especially in deep networks.
3. **Vanishing and Exploding Gradients:** In deep networks, gradients can become very small (vanishing) or very large (exploding) as they are backpropagated through the layers. This can hamper the network's ability to learn, particularly in earlier layers.

#### **How do we avoid these problems from backpropagation? Random Optimization!**

We wanted to test the ability and do comparison between Random Optimization and backpropagation to see which would perform better. Some reasons for why we think random optimization will work:

- **Random Exploration:** These algorithms randomly explore the weight space of the neural network to find combinations that improve performance. Instead of using gradients to guide the search like backpropagation, random optimization algorithms test different weight configurations and evaluate their performance.
- **Selection and Variation:** Depending on the algorithm, strategies like selection, crossover, mutation (in the case of genetic algorithms), or particle movement (in the case of particle swarm optimization) are used to evolve the weights towards better-performing solutions.
- **Convergence:** The optimization process continues until the algorithm converges to a satisfactory set of weights or reaches a stopping criterion.

While random optimization algorithms can be more robust and less likely to get stuck in local optima compared to traditional gradient-based methods, they may require more computational resources and time due to their exploratory nature.

#### <mark class="hl-yellow" markdown="span">Datasets Used </mark>

In this deep dive, we will be using Apple Quality dataset. EDA has also been conducted in a [previous post](/writings/classical-supervised-ml/), feel free to get a refresher if you need to!

#### <mark class="hl-green" markdown="span">What were the results?</mark>

**\[Backpropagation Tuning; Training and Testing Time: 17 seconds\]**

In line with the approach taken in earlier random optimization tasks, we initially optimized our neural network's hyperparameters by exploring different activation functions, layers, nodes, and learning rates. We assessed performance using recall scores from the validation set (2-fold cross-validation) for consistency with earlier evaluations

* * *

<div class="columns" markdown="1">

<div class="column" markdown="1">

Optimal Neural Network Structure:

</div>

<div class="column" markdown="1">

<div class="table-wrap">
<table>
  <tr><td><strong>Nodes: 64,64,64 Activation: Tanh LR: 0.0001</strong></td></tr>
  <tr><td>Val Recall: 0.87 (<strong>optimal</strong>)<br>Train Recall: 0.99</td></tr>
</table>
</div>

</div>

</div>

* * *

**\[RHC Tuning; Training and Testing Time: 22 seconds\]**

Once the neural network structure was set, we optimized parameters using Randomized Hill Climbing (RHC) by modifying the number of restarts. This resulted in a validation recall score of 0.57.

* * *

**\[SA Tuning; Training and Testing Time: 11 seconds\]**

For simulated annealing, modifying the initial temperature and decay rates alone did not significantly affect validation scores. To balance exploration and exploitation, we tested various combinations of schedules and learning rates and the optimal validation recall score is 0.53.

* * *

**\[GA Tuning; Training and Testing Time: 55,210 seconds\]**

As with previous optimization problems, we explored different population sizes and mutation rates for the genetic algorithm, and the optimal GA validation recall score is 0.64.

* * *

**\[Overall Analysis of Apple Quality Dataset\]**

After refining the backpropagation structure and incorporating the specific hyperparameters for each algorithm, we evaluated the recall score for each approach. Next, we plotted the fitness at each maximum iteration to assess their effectiveness in predicting apple quality. Although backpropagation doesn't achieve optimal performance in the fewest iterations, it consistently outperforms random optimization methods and completes the runs in the shortest time.

Backpropagation typically outperforms random optimization approaches in structured optimization problems. It excels in datasets with clear gradients (Freedman, 2019).

![](/assets/img/writings/random-optimization/02.png){: width="675"}

A "clear gradient" in this context implies that the gradient values are significant, indicating notable changes in the loss with respect to specific weights. This suggests the optimization process is making meaningful weight adjustments and the model is learning effectively. The apple quality dataset exhibits these characteristics, resulting in strong backpropagation performance, with recall scores surpassing 80%. Further fine-tuning the backpropagation model showed that removing outliers could further enhance recall scores.

![](/assets/img/writings/random-optimization/03.png)

#### Conclusion

Overall, whether random optimization would work vs backpropagation is highly dependent on the dataset (and the model chosen). In the above example, we have identified that if a dataset has clear gradients, getting a better recall score will be easier with backpropagation. Otherwise, for a simple dataset (such as in apple quality), we would unlikely require more innovative approach in identifying weights for a neural network!

Thanks for reading,

😊Marcus
