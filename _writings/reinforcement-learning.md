---
title: "Exploring Two Environments: Reinforcement Learning Algorithms in Blackjack and Frozen Lake Environments"
subtitle: "Exploring Value Iteration, Policy Iteration, and Q-Learning in two contrasting environments"
category: "Classical ML"
tags: [machine-learning, reinforcement-learning, q-learning, openai-gym]
order: 9
---

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> **Summary**: RL has been successful in creating AI systems capable of mastering complex tasks, such as playing advanced video games, defeating humans in strategic games like chess and Go, and even managing robotic tasks. Because of it’s inherent capability at optimizing decisions, RL has been the foundation of many AI programs that we see today. In this article, we’ll look at picking up some basic learnings on RL through environments developed by [Open AI’s Gymnasium](https://gymnasium.farama.org/index.html)!

</div>

#### <mark class="hl-brown" markdown="span">What exactly is reinforcement learning?</mark>

Reinforcement learning (RL) is a type of machine learning where an agent learns how to behave in an environment by trying different actions and observing the results. Think of it like training a pet: the agent receives feedback from its actions, either in the form of rewards (for doing something good) or penalties (for doing something bad). Over time, the agent learns which actions lead to the best outcomes and adjusts its behavior accordingly.

**\[I’ve heard of Markov Decision Process in the context of Reinforcement Learning; what is that?\]**

Generally, Reinforcement Learning uses a framework called Markov Decision Process (MDP). Think of MDPs as a mathematical way of representing decision-making in situations where outcomes are partly random and partly under the control of the agent.

Here’s how MDP connects with RL:

1. **Agent**: In an MDP, the agent is the decision-maker that interacts with the environment by taking actions.
2. **States**: The environment can be in different states, which represent the current situation the agent finds itself in. For example, in a maze, the state could be the agent's current position.
3. **Actions**: The agent can take different actions depending on the current state. For instance, in a game, the agent might choose to move left or right, jump, or stay still.
4. **Transition Probabilities**: When the agent takes an action, there is a probability that the environment will move to a new state. This is known as a state transition. MDPs account for the uncertainty of these transitions, meaning the same action in the same state might not always lead to the same new state.
5. **Rewards**: After taking an action, the agent receives a reward or penalty based on how the action affects the environment. The agent's goal is to maximize its cumulative rewards over time.
6. **Policy**: The agent follows a policy, which is a rule or strategy for choosing actions based on the current state. An optimal policy helps the agent achieve its goals by maximizing rewards over time.

By using an MDP as a framework, reinforcement learning algorithms can effectively model and solve complex decision-making problems. The agent explores different actions and learns from the rewards it receives, gradually finding the best strategy (or policy) to maximize its overall rewards.

**Note:** Some of the basic assumptions surrounding a Markov Decision Process includes **(1)** past states that the robot has been in does not matter in making the action to take; all the information of past states have already been incorporated in the current state and **(2)** the environment is relatively stationary - simply put, the environment does not have a sudden and unexpected new force that impacts all decisions.

#### What is the Bellman Equation? Value Iteration? Policy Iteration? Q Learning?

The Bellman equation is a fundamental concept in reinforcement learning. that breaks down decision-making problems into simpler mathematical subproblems. The equation describes how the value of a state (or action) in a decision-making process is related to the expected values of future states (or actions) and immediate rewards.

Put simply, the Bellman equation is a simple equation that basically tells us the value an agent can observe once it is in a state.

$$
V(s) = \max_a \Big[ R(s,a) + \gamma \sum_{s'} P(s,a,s')\, V(s') \Big]
$$

where R(s,a) is the reward for taking action ‘a’ in state ‘s’ and gamma is the discount factor applied on future rewards. P(S,a,s’) represents the probability of entering state S’ after taking action a in state s. V(s’) is the value for entering into state S’.

One would solve the Bellman Equation using model-based algorithms like Value Iteration and Policy Iteration. Model-based algorithms rely on Transition and Reward matrix to tell the agent **(1)** what is the likelihood it will reach a certain state if it takes an action and **(2)** the reward it will get for entering taking an action within a state.

Alternatively, in the event that we don’t have these transition/reward matrix to feed the agent, we can rely on model free approach such as Q Learning.

#### Value Iteration? Policy Iteration? Q Learning?

**Value Iteration** and **Policy Iteration** are two popular algorithms for solving Markov Decision Processes (MDPs) to find the optimal policy. **Q-learning** is a model-free reinforcement learning algorithm that also finds the optimal policy for an MDP.

#### **Value Iteration**

Value iteration is an algorithm for finding the optimal value function in an MDP, and hence the optimal policy. The process involves iteratively updating the value function using the Bellman equation:

1. **Initialization**: Start with an arbitrary value function (e.g., all zeros) for each state in the MDP.
2. **Update**: For each state in the MDP, compute the maximum expected value of all possible actions using the current value function, based on the Bellman equation.
3. **Convergence**: Repeat the update step for all states until the value function converges (i.e., the changes are very small).
4. **Policy Extraction**: Once the value function converges, the optimal policy can be derived by choosing the action that maximizes the value function for each state.

#### **Policy Iteration**

Policy iteration is another algorithm for solving MDPs. It consists of two main steps: policy evaluation and policy improvement.

1. **Policy Evaluation**: Given a policy, compute the value function for each state by solving the Bellman equation until convergence.
2. **Policy Improvement**: Update the policy by choosing the action that maximizes the value function for each state.
3. **Repeat**: Alternate between policy evaluation and policy improvement until the policy converges (i.e., no changes in the policy).

#### **Q-Learning**

Q-learning is a model-free reinforcement learning algorithm that finds the optimal action-value function (Q-function) and, consequently, the optimal policy for an MDP. The algorithm works as follows:

1. **Initialization**: Start with an arbitrary action-value function, often set to zero for all state-action pairs.
2. **Update**: As the agent interacts with the environment, it updates the Q-value for the state-action pair using the following equation:
   - The equation updates the Q-value based on the immediate reward and the maximum Q-value of the next state.
3. **Policy Extraction**: Once the Q-function converges, the optimal policy can be derived by selecting the action with the highest Q-value for each state.

Q-learning is popular because it does not require knowledge of the MDP model and can handle high-dimensional state spaces.

#### Environments

To illustrate these algorithms, I have chosen 2 environments built by Open AI’s Gymnasium library: [**Frozen Lake**](https://gymnasium.farama.org/environments/toy_text/frozen_lake/) and [**Blackjack**](https://gymnasium.farama.org/environments/toy_text/blackjack/).

- **Frozen Lake** is a grid-based environment where an agent must traverse from a starting point to a goal while avoiding dangerous tiles. The main challenge comes from the icy ground, which causes random movements and creates a large-scale MDP problem.
- **Blackjack** is a card game used as a simple decision-making environment in reinforcement learning. The player's aim is to achieve a hand value of 21, making choices like hitting or standing based on their hand and the dealer's card.

Key differences between the two environments include:

- **Complexity**: Frozen Lake is more complex due to its larger state space and random transitions, whereas Blackjack has a smaller state space and is easier to master.
- **Nature of Transitions**: Frozen Lake features random transitions because of the slippery ice, while Blackjack transitions are predictable and consistent.
- **Reward Structure**: Blackjack uses a straightforward reward system based on winning, losing, or tying the game. Frozen Lake has a sparse reward system, offering rewards only for reaching the goal and penalties for falling into holes, making optimization more difficult.

#### Key Results and Learnings: Frozen Lake Environment

<div class="columns" markdown="1">

<div class="column" markdown="1">

![](/assets/img/writings/reinforcement-learning/05.jpg)

</div>

<div class="column" markdown="1">

![](/assets/img/writings/reinforcement-learning/06.jpg)

</div>

</div>

**Value Iteration; Convergence**: In Frozen Lake simulations, Value Iteration consistently converges within approximately 20 iterations across different discount factors (gamma) set at 0.2 or 0.9. Differences arise in the rewards obtained, with higher gamma values in larger grid sizes (20x20) leading to greater rewards. This highlights the significance of focusing on long-term rewards over immediate gains for achieving superior policies in complex environments.

* * *

![](/assets/img/writings/reinforcement-learning/07.jpg){: width="431"}

**Value Iteration; State Space and Runtime**: Larger grid sizes in Frozen Lake lead to increased run times, especially with higher iterations, due to the expanded state space and computational demands (Figure 5).

* * *

<div class="columns" markdown="1">

<div class="column" markdown="1">

![](/assets/img/writings/reinforcement-learning/08.jpg)

Optimal Policy 4x4

</div>

<div class="column" markdown="1">

![](/assets/img/writings/reinforcement-learning/09.jpg)

Optimal Policy 20 x 20 (stochastic transition)

</div>

<div class="column" markdown="1">

![](/assets/img/writings/reinforcement-learning/10.jpg)

Optimal Policy 20 x 20 (deterministic transition)

</div>

</div>

**Value Iteration; Policies and Stochastic Transitions**: Optimal policies from Value Iteration are clear in the 4x4 grid size, while in larger grids, the stochastic nature of transitions complicates the interpretation of optimal policies and state values (Figures 6, 7, and 8).

* * *

**Policy Iteration; Convergence**: Policy Iteration converges in fewer than 10 iterations for both the 4x4 and 20x20 grid worlds (Figures 9 and 11), in contrast to Value Iteration. This method alternates between evaluating and improving the policy, resulting in quicker convergence.

* * *

![](/assets/img/writings/reinforcement-learning/11.jpg){: width="421"}

**Policy Iteration; Runtime in Policy Iteration**: Policy Iteration exhibits less pronounced differences in runtime across different grid sizes compared to Value Iteration, with more erratic runtime fluctuations (Figure 13).

* * *

![](/assets/img/writings/reinforcement-learning/12.jpg){: width="416"}

**Policies in Value Iteration and Policy Iteration; Similarity in Outcomes**: Despite differences in approaches, Policy Iteration and Value Iteration yield similar policies, particularly near the starting point, where less-defined values are observed (Figures 14 and 7). This highlights the overlap in characteristics and outcomes between the two methods.

* * *

**QLearning; Convergence Issues:** In experiments with Q-learning, we faced difficulties with convergence due to excessive iterations and time needed, especially when using a fixed epsilon. To improve this, we conducted a grid search to optimize parameters like epsilon decay, gamma, and iterations. Additionally, we modified the reward structure by introducing a penalty for each extra step taken and adjusting the rewards for the goal state and holes. These changes notably improved the algorithm's convergence rate.

* * *

![](/assets/img/writings/reinforcement-learning/13.jpg){: width="420"}

**Q Learning; State Size:** In terms of state space, Q-learning exhibited similar trends to value and policy iteration. Larger grid sizes led to exponentially longer runtimes due to increased distances and potential paths. This phase of exploration and exploitation required more iterations to fully explore and refine optimal policies, particularly in environments with large state spaces.

* * *

![](/assets/img/writings/reinforcement-learning/14.jpg){: width="397"}

**Q Learning; Exploration vs Exploitation:** Regarding exploration and exploitation, we varied the level of exploration by adjusting epsilon decay. After training a Q-table with different decay rates, we found that extreme ends of the spectrum were not optimal. Higher exploration delayed convergence, while lower exploration hindered convergence. An optimal decay rate of 0.6 resulted in the highest average reward, highlighting the need for fine-tuned decay rates to maximize rewards.

#### Key Results and Learnings: Blackjack Environment

<div class="columns" markdown="1">

<div class="column" markdown="1">

![](/assets/img/writings/reinforcement-learning/15.jpg)

</div>

<div class="column" markdown="1">

![](/assets/img/writings/reinforcement-learning/16.jpg)

</div>

</div>

**Value Iteration and Policy Iteration; Convergence:** In experimenting with Blackjack using both value iteration and policy iteration, the algorithms converged rapidly within 4 iterations. Policy iteration showed more variation between iterations compared to value iteration due to significant changes in action selections during the policy improvement step, leading to fluctuations in expected returns. The average rewards were similar across different gamma values, indicating that both iterations might have converged to the same policy.

* * *

**Value and Policy Iteration; Optimal Policy:** Upon examining the derived policies, only 6 out of 290 states exhibited differences in the policies from the two algorithms, with value iteration favoring a more aggressive approach (hitting more often). This aligns with value iteration's focus on updating the value function to maximize rewards, which may involve riskier decisions.

* * *

![](/assets/img/writings/reinforcement-learning/17.jpg)

**Value and Policy Iteration; State size**: The impact of reducing the state space was also explored, focusing only on the player's hand states. This reduction improved runtime efficiency but led to a decrease in rewards due to the limited information available to the agent, affecting its ability to make optimal decisions.

* * *

<div class="columns" markdown="1">

<div class="column" markdown="1">

![](/assets/img/writings/reinforcement-learning/18.jpg)

</div>

<div class="column" markdown="1">

![](/assets/img/writings/reinforcement-learning/18b.jpg)

</div>

</div>

**Q Learning: Convergence:** In the context of Q-learning, similar experiments were conducted as in Frozen Lake to find the optimal parameters. The grid search identified gamma, epsilon decay, and iterations, resulting in convergence charts consistent with value and policy iteration but with a slower rate. Q-learning converged at around 2,000 iterations, which is significantly slower than the less than 10 iterations required for value and policy iteration.

Despite the slower convergence, the average rewards after 10,000 iterations were similar to those of value and policy iterations. Variations in epsilon decay didn't yield significant differences in rewards, suggesting less concern for exploration vs. exploitation in smaller state spaces.

* * *

![](/assets/img/writings/reinforcement-learning/19.jpg){: width="441"}

Unlike policy and value iteration, Q-learning showed similar runtime performance across different state space sizes, averaging around 0.2 seconds. This is in contrast to Frozen Lake, where varying state sizes impacted runtime drastically. In deterministic settings, Q-learning operates efficiently because actions have predictable outcomes, requiring less exploration to discover optimal policies. In contrast, stochastic environments with uncertain outcomes necessitate more extensive exploration, causing longer runtimes in larger state spaces.

#### Conclusion

This article offers several important insights:

1. **Preference for Model-Based Algorithms in Stochastic Environments:** In large, unpredictable settings, model-based approaches are recommended as they are more likely to find the optimal policy.
2. **Challenges with Q-Learning in Large Stochastic Settings:** Q-learning may struggle to converge in larger, unpredictable environments and needs careful adjustment of parameters like grid search, epsilon decay, and reward shaping.
3. **Algorithm Choice Less Critical in Deterministic and Smaller Settings:** In simpler, more predictable environments, the choice of algorithm matters less, although value and policy iterations often result in more aggressive policies.

The article also highlights that each reinforcement learning algorithm has limitations. VI and PI require transition and reward matrices, which may not always be available, while Q-learning, though not reliant on such matrices, can take longer to converge.

Thanks for reading,

😊Marcus
