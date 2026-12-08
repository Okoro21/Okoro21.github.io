---
layout: page
title: David Silver Reinforcement Learning
permalink: /notes/reinforcement-learning/david-silver/
math: true
---

# Overview 

- This markdown file contains notes on David Silver's RL lecture series 

# Lecture 1 Intro to Reinforcement Learning  


- Reinforcement learning is the process of having an agent learn behaviors though its experience with an environment 

- RL can be considered to be the science of decision making 

#### Characteristics of RL 

- There is no super-visior, only a reward signal 

- In RL, the feedback can be deplayed

- in RL the agent can take actions that influences its environment

#### Fundamentals of RL 

- The reward hypothesis in RL is the following: Any goal can be described by the maximization of expected cumulative reward

- In RL we are selecting actions that maximize the total future reward 

    - This typical requires some planning 

- An RL agent is continuously getting feedback from its environment (some sort of loop)

- The trail and error loop we define in RL is made up of a time series of observations, actions, and rewards. 

    - This is similar to the "reasoning traces" within LLM based agents.  

## History And State 

- The RL algo that we are implementing is a mapping from the agent's history to an action

    - not only is the history fed to the RL agent, it is also fed to the environment 

- History takes up a considerable amount of space.

    - Instead of feeding history directly, we pass state 

## Information State 

- An information state (a.k.a markov state) contains all useful information from the the history 

    - This concept comes from information theory    

- The key implication from markov states is that you need to retain less information to predict the next state


## Major Components of an RL agent 

- An RL agent may include one or more of these components:
    
    - A Policy: Agent's behavior function (the mapping function from agent's state to actions the agent takes)

    - A value function: How good is each state and or action 

    - Model: Agent's view of the environment 

#### Policy 

- A policy can be some deterministic function, 

    - $a = \pi{s}$

- or it can be stochastic 

    $\pi(a|s) = P[A = a | S = s]$

#### Value Function  

- It is a prediction of expected future reward

    - Enables you to choose between action one or action 2

- The value function $v(s)$ gives the long-term value of being in a state $s$

## Categorizing RL agents 

- A value based agent is one thats stores the value function 

- A policy based agent stores the policy 

- Actor Critic: 

- There is a difference between model free and model based RL 

## Problems within Reinforcement Learning 

- Spatial Decision Making 

- planning: The model of the environment is fully known 

## Optimization 

- There are a variety of optimization techniques that allow you to improve the performance of a model some of which are 

1) Monte Carlo  

2) Bellman 1957 (Optimal Control Theory)

3) Policy Iteration   

4) Gradient Descent 
    
5) Exploration vs Exploitation   

## Q-Learning 

- Q-learning allows you to learn policy and value functions simultaneously 

## Lecture 2: Markov Decision Process

#### Introduction to MDP 

- Markov decision processes formally describe an environment for RL 

- Markov processes can be visualized with a markov chain 

    - In a markov chain there is some terminal state 

- Sampling from a markov chain is a sequence of steps (a trace) 


#### Markov Property 

- The current state captures everything that the agent needs to know 


#### State Transition Matrix 

- For a Markov state s and state `s'`, the state transition probability is defined 

- For a sample

#### Markov Reward Process 

A Markov reward process is a Markov chain with values  

- In a markov reward process, in addition to assigning probabilites to the transitions, you can also assign rewards to the transitions 

- The **return** G_t is the total discounted reward from tiem-step t 
    
    - In RL our goal is to maximize the return

- There are some instances of undiscounted Markov reward processes if all sequences terminate 


#### Bellman Equation for MRPs 

- The value function can be decomposed into two parts 

1) The immediate reward $R_{t+1}$

2) Discounted Value of successor states $\gamma \cdot v (S_{t+1})$ 

- The idea is that the value function can be made up of some recursive decomposition

#### Bellman Equation in Matrix Form 

- We can solve for the value of all states, when placing the bellman equation in matrix form 

    - The only information needed is the reward produced by each state, the discount factor, transition and transition probabilities 

    - The computational complexity for inverting the matrix is $O(n^3)$


## Markov Decision Process 

- A Markov decision process is a tuple $(S, A, P, R, \gamma)$  

    - $S$ is the state space, A is the action space, P is the transition matrix  

- The transition probability matrix is now dependent on the action selected 

## Policies 

- A policy $\pi(a \mid s)$ is a distribution over actions given states 

- A policy completely defines how the agent will behave 


## MDP Value Function

- The state-value function $v_{\pi}(s) = $ 

#### MDP State Value Function 

- The state value function tells us how good it is to be in a specific state given a policy 

#### MDP Action-Value Function

- Tells us how good it is to take a specific action from a particular state  


## Optimal Value Function 

- The optimal state-value function is the maximum value function over all policies 

- The action-value function is the maximum action-value function over all policies


## Optimal policy 

- Describes the best possible way to behave in an MDP 

- policy $\pi$ is better than policy $\pi`$ if $v_{\pi}(s) \ge v_{\pi `}(s)$ for all possible states 

- For and MDP there exists an optimal policy that is better than or equal to all other policies 


#### Bellman Optimality Equation 

- The optimal value functions are recursively related by the Bellman optimality equations  

- The bellman optimality equations are non-linear 

- To determine these equations, we need to leverage iterative solutions 

    1) Value Iteration 2) Policy Iteration 3) Q-Learning 4) Sarsa 

# Lecture 3 Dynamic Programming 

- Dynamic programming breaks down one large problem into multiple sub-problems 

    - The idea is that solving these smaller problems provides insight into the optimal soultion 

    - After all of these sub-problems have been solved, the solutions are combined  

- Cache solutions to problems that occur often 

- dyanmic prgoramming needs two have two properties 

1) Optimal sub-structure (Principle of optimality applies)
    
    - 

2) Overlapping subproblems: Subproblems  Reoccur many times 

    - The solution to these sub-problems can be cached 

- MDPs satisfy both of these properties 

- We are caching the value functions 

## Planning Via DP 

- dynamic programming assumes full knowledge of an MDP 

    - The env dynamics are provided and the reward structure are provided 

- There are two types of pkanning considered 1) Prediction and 2) Control


## Policy Evaluation 

- In this stage we receive the MDP and a policy of interest 

    - 

- The bellman expectation equation is used during policy eval 

- Bellman optimaility equations is used during control 

- Start off with some arbitrary value function. One way to interpret the value function is that it is the vector of values from all states 

- This iterative update does converge to a value overtime 

# Lecture 4 Model Free Prediction

- There are a handful of methods that fall under the model-free methods 

1) Monte Carlo Learning 

    - Methods that go all the way to the end of a trajectory and estimate the value by looking at sample returns 

2) Temporal Difference Learning 

    - Methods that look one step ahead and estimate our return after one steps  

3) TD($\lambda$)



# Lecture 9 Exploration and Exploitation 


- There are techniques to balance the trade-offs between exploration and exploitation. Some of which include:

    1) Random exploration: As injecting explortation at random time period  

    2) Optimism in the face of uncertainty 

    3) Information state space: This is the most computationally difficult





## Keywords 

Reward: A scalar feedback signal that indicates how well an agent is doing at step t. An Agent's job is to maximize cumulative rewards  

Dynamic Issues: Have some sequential or temporal component to the problem

Synchronous Backups: For every iteration, completely modify the value of all states  

Policy Evaluation: Techniques of identifying how much reward a policy can provide 

Principle of Optimaility 

Regret: The difference between the optimal value $v_{*}*$ and the value returned by the action selected. Regret can also be interpreted as the total opportunity loss.

Instantaneous Regret: The difference in the value of the current action value and the optimal action

Markov Process 

Gap: The difference between an action's true expected value

MDP Dynamics: The dynamics describe how the environment changes when an agent takes an action 

Contextual bandits: 


State Action Space:

Parameter Space: 

Parameter Exploration

Discount factor: Is a quantity that affects how much I care about future rewards  


State: Is a summary of the history that captures the information needed to determine what happens nex.

    S_t = f(H_t)

Markov State: A state S_t is Markov if and only if 

    P[P_{t + 1} | S_t] = P[S_{t + 1} | S_1, ..., S_t]

Markov Process: A Markov Process is a memoryless random process, i.e. a sequence of random states with the Markov Property

Parital Observable Problems:

Intermediate Rewards: 

State Transition Model:  

Q-learning: 

Agent History: The sequence of observations,actions and rewards 

    H_t = A_1, O_1, R_1, ...., A_t, O_t, R_t

Embodided Agent: 

Transfer learning in RL: 

Fully Observable Environment State: Where the agent has complete visibility into its environment 

Partial Observability: An agent indirectly get to determine its environment

Markov Decision Processes: 

Model Free RL: We do not explicitly try to understand the environment.  

Model Based RL: The first step is to build up a model of how the environment works, then we plan with it   

State 

State Action Pairs: 

Expectation: The average outcome one should expect 

Exploitation: Make the best decision given the current information 

Exploration: Gather More information. This may yield higher rewards in the long term  

Online learning: 

Offline Learning: 

Action Value: The mean reward for action `a`

Value Function: The expected return from a particular state

Optimal Control: 

## Questions/Comments 

C: The action that we predict is completely dependent on how we represent the environment  
C: We evaluate multiple policies 
C: Dynamic programming are the core building blocks that predict all of this 
C: The agent and environment are determined based off of the specific decision making problem that you want to solve 
C: Dynamic Programming is used in graph algorithms and graphical models 
C: Subjecting the agent to a large volume of experiments allows the user to determine V(s). This V(s) that is learned from experience allows the agent to make better descions about the future   

Q: What factors influence the state transition probability?   
Q: How does one define the environment that the agent interacts with? Are environmental constraints necessary? 
A: The agent and environment are determined based off of the specific decision making problem that you want to solve. For an RL agent to operate in the real-world, one must set some environmental constraints on the agents action space. For example, getting the agent to  

Q: How does one determine the probability of a sample 
Q: What are some of the differences between Markov Chains and State machines  
Q: How is reinforcement learning used with simulations?     
Q: What is reward shaping?   
Q: What are residual networks?  
Q: What are the differences between LLM powered agents and RL agents?  
Q: How do we construct models of 
Q: How does RL relate to deep learning?  
Q: Any success stories of using RL in the context of finance?   
Q: What is the difference between expected value and the return?
Q: How does the agent learn the policy 
Q: What is the distinction between planning and RL 
Q: What is the difference between the bellman optimality equation and bellman equation?  


## Resources/Links 

Introduction to RL by David Silver: https://www.youtube.com/watch?v=2pWv7GOvuf0&list=PLzuuYNsE1EZAXYR4FJ75jcJseBmo4KQ9 

