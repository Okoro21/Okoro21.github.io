---
layout: page
title: Sutton and Barto Introduction
permalink: /notes/reinforcement-learning/sutton-barto/introduction/
math: true
---

# Chapter 1 

- Reinforcement learning problems involve learning how to map situations to actions as to maximize a reward signal 

    - The learner is not explicitly told which actions to take, instead it learns the optimal actions on its own 

- In RL it is assumed that an agent has to operate despite the uncertainty surrounding its envionment 


## 1.2 Examples 

- The state of an agent's environment can include information about the state of the machine or organism in which the agent resides 

## 1.3 Elements of RL 

The reward signal is the primary basis for altering the policy

- The value function specifies what is good in the long run

    - Where by the reward signal may only 

- We seek actions that bring about states of highest value, not highest rewards 

- Values must be estimated and re-estimated from the sequences of observations an agent makes over its lifetime

- Modern RL spans the  spectrum from low-level, train and error to high-level, deliberative planning 

## 1.4 Limitations and Scope 


## 1.5 An Extended Example: Tic-Tac-Toe 

- Evolution based methods have a fixed policy and assign a score to each policy.

    - Evolution methods must run many experiments across many different policies 

- An RL system that can generalize from its past experience can work in problems with large state sets.

- temporal difference allows the value of a previous state to get updated given the value of the next state

    - If $V(S)$ has a low value given its subsequent state $V(S_{t+1})$, temporal difference will enable the value $V(S_t)$ to get updated


## 1.6 Summary 

- RL uses the formal framework for Markov Decision Processes to define the interaction between a learning agent and its environment in terms of states actions and rewards 


# Chapter 2 

- We can represent approximate value functions as tables or arrays 

- Bandit problems only have a single state 

- There are three methods for solving finite Markov Decision Problems 1) dynamic programmin, 2) Monte Carlo Methods and 3 Temporal-difference learning 

    - These methods can also be combined 

## 2.1 Multi-armed Bandits 

- Instructive feedback provides the correct actions 

- The accumulated reward is smaller in the short term when performing exploration, but higher in the long run because you may have discovered actions that have a higher value.

There are methods for balancing exploration and exploitation in the k-armed bandit problem 

## 2.2 Action-value methods 

- The **sample average** method averages the reward(s) produced by that action over the past iterations

- A greedy action selection strategy would follow 

$$
A_t = \text{argmax}_a Q_t(a)
$$
- Greedy action selection always exploits current knowledge to maximize reward 

## 2.3 The 10-armed Testbed 

- Consider 2000 randomly generated k-armed bandit problems where k=10 (number of actions to select)

- When taking the epsilon greedy approach, we can vary the epsilon value a bit

- The advantage of epsilon greedy over greedy methods depends on the tasks 

    - Tasks that have a reward distribution with a larger variance may benefit from more exploration. A larger reward variance is indicative of a noisier reward signal  

## Tracking a Nonstationary Problem

- Some RL problems are effectively non-stationary. 


    
## 2.6 Optimistic Initial Values 

- Care needs to be taken to select the initial action-value estimates $Q_1(a)$ 

    - Insofar the methods to compute expected value for an action are biased by their initial estimates  

- Setting the initial value $Q_1(a)$ of an action to a value far above its reward distribution is called an optimistic initial value 

    - Optimistic initial values promote exploration since the reward distribution yields a value much smaller than the optimistic initial value 

## 2.7 Upper-Confidence-Bound Action Selection 

- The problem with epsilon-greedy is that during the exploration phase, the next action is determined at random without regard for an action's potential estimated value 

- One way to think of UCB is that it gives actions with uncertain value estimates the "benefit of the doubt"

- The term within the square root determines the uncertainty of an action  

- The cons associated with UCB is that it cannot be applied well to large state spaces 

## 2.9 Associative Search (contextual bandits)

- In non-associative actions the learner tries to find a single best action when the task is stationary

- In a general RL task the goal is to learn a policy, instead of learning the single best action to take given a situation 

- In associative tasks, the best action to take is dependent on the state that you are in

    - In associative tasks, you are asking what is the best action to take given the current context/situation. 

## 2.10 Summary 


# Chapter 3 Finite Markov Decision Processes 

- Markov Decision Processes are a classical formalization of sequential decision making 

    - MDPs involve the trade-off between immediate and delayed rewards

- In MDPs the agent estimates the value of q*(s,a)* of each action $a$ in each state, or we estimate the value of $v_{*}(s)*$ given optimal action selections 

## 3.1 The Agent-Environment Interface 

- The agent and the environment interact continually

    - The agent selects actions and the environment responding to those actions 

- MDPs can be represented as transition graphs. Where the nodes on the graph can represent actions and states 

    - After receiving an action the environment defines the transitions. More precisely, the environment dynamics is what determines the next transition 

## 3.2 Goals and Rewards 

- An agents goal is to maximize cumulative reward 

- The reward signals is the way to communicate to the agent what we wan it to achieve, not how you we want the agent to achieve it.

## 3.3 Returns and Episodes 

-

## 3.4 Unified Notation for Episodic and Continuing Tasks 

- We number the time steps of each episode starting anew from zero 

- To unify the definition of continuing tasks and episodic tasks, we introduce the notion of an absorbing state.

    
## 3.5 Policies and Value Functions 

- Almost all RL algo involves estimating value functions  

- RL methods specify how the agent's policy is changed as a result of its experience 

- $v_{\pi}(s)$ is the state value function for following a specific policy 

- $q_{\pi}(a \vert s)$ is the action-state value function for policy $\pi$ 

- Back-up operations transfer value information back to a state from it successor states 

## 3.6 Optimal Policies and Optimal Value Functions 

- Solving an RL problem means finding a policy that yields a lot of reward in the long run  

## 3.7 Optimality and Approximations 

- Typically optimal can only be generated with extreme computational costs 

- In the real world the agent can only approximate the optimal policy and value functions 
    
    - The main factor baring this is the computation cost that the agent must perform at each time step 

## 3.7 Optimality and Approximation 

- There are two ways to approach RL problems 1) tabular methods and 2) Function approximation 



## Keywords 

MDP Dynamics: The dynamics describe how the environment changes when an agent takes an action. The dynamics are a property of the environment 

Episodes: A complete interaction between the agent and environment. An episode starts at the initial state and ends at the terminal state. An episode is a sequence consisting of states, actions and rewards 

Episodic Tasks;

Absorbing State: A special state that transitions only to itself and generates only rewards of zero 

Continuing Tasks: Task that are never ending, or have a long time horizon

Partial Orderings: 

Trajectory: A sequence of state,actions, and rewards that is an outcome of an agent interacting with its environment over multiple time steps


Near-Greedy Action Selection: An action rule that is greedy most of the time, but once in a while samples randomly from the action space, where each action has an equal probability of being sampled   
Evaluative Feedback:

Associative Aspects: 


Policy: defines the agent's way of behaving at a given time. Policies may be stochastic, specifying probabilities for each action  

Evaluative Feedback: Provides a score on how good the action taken was 

Instructive Feedback: Indicates the correct action to take, irrespective of how to get there. instructive feedback is independent on the action taken 

Reward Signal = A signal that the environment produces in response to an action that an agent took

Parameterized Approximation: 

State: Whatever information is available to the agent about its environment 

Evolutionary Methods:  


Temporal Difference: TD is a learning technique that adjusts the value V(S) associated with states after many experiments. 

Stationary Bandit Problem: Bandit Problems where the reward probabilities do not change over time.

Generalized Policy Iteration (GPI): 

Bellman Equation of $V_{\pi}(s)$: Expresses the relationship between the value of a state and the values of its successor states 


## Questions/comments 

C: The amount of exploration that an agent should take decreases as the confidence of the estimated expected values decreases  
C: The expected return $G_t$ can take on more forms outside of a simple summation 
C: An agent can use its experience to improve its performance over time 

C: The exploration vs exploitation phenomena has been studied extensively in mathematics for decades

C: In RL we are interested in seeing how the consequences of our actions play out over extended periods of time 

C: Neither exploration or exploitation can be pursued exclusively without failing at the task. The agent must try many actions, fail at them, and progressively favor those that appear to be best.

Backup Operations In RL: 

Q: What is the difference between the reward and the return $G_t$ in the context of a Markov Reward process?  
A: The reward is the immediate feedback the agent gets from transitioning to a state. The return is the reward accumulated from the current state on-ward. The **return** often uses a discount factor $\gamma$  
Q: There is a mechanism for efficiently estimating values
Q: How does memory relate to building approximations?  


Q: What is the tabula rasa view of intelligence and learning?   
Q: What are non-stationary problems in RL?  
Q: Is there a way to quantify the uncertainty of our estimates?

## Resources/Links 
A video that describes the difference between the epsilon-greedy and UCB action selection strategies: https://www.youtube.com/watch?v=8CquWcViBfg&t=99s

---
layout: page
title: Sutton and Barto Introduction
permalink: /notes/reinforcement-learning/sutton-barto/introduction/
---

