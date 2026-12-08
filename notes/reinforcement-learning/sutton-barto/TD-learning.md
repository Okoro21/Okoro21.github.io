---
layout: page
title: Temporal-Difference Learning
permalink: /notes/reinforcement-learning/sutton-barto/td-learning/
math: true
---

- TD learning is a combination of MC ideas and dynamic programming ideas

- TD methods can learn directly from raw experience without a model of the environments dynamics 

- RL algos such as TD, MC, and DP can be combined in a variety of ways 


## 6.1 TD Prediction 

- TD zero waits until the following time step to update its estimate for $V(S_t)$

TD and MC updates are called sample updates. Since they use a sample successor state (or state-action pair) to compute the backed-up value for the current state 

    - Where as DP methods used expected updates since they update based of a distribution of all possible successor states 

## 6.2 Advantages of TD prediction methods 


## 6.3 Optimality of TD(0)

## 6.4 Sarsa: On-policy TD Control 


## 6.5 Q-Learning: Off-policy TD Control 

- Q-learning is an off policy TD control algorithm 

    - The learned action-value function, Q, directly approximates $q_{\*} independent of the policy being followed 

## 6.7 Maximization Bias and Double Learning  


## 6.8 Games, Afterstates, and other special cases 

- The after state value function is different 


## 6.9 Summary 



## Keywords 

Stochastic Approximation Conditions: 

Positive Maximization Bias: 

After-state value function: 
maximum likely-hood estimates 

Certainty equivalence estimate: 

Batch Updates: 

Stochastic Approximation: 

TD(\lambda)

n-step algorithms: 

Double Learning: 

Contraction Mapping: 

## Questions/Comments 

C: If the value of all states V does not change during the episode, then the MC error can be written as a sum of TD errors  

Q: What is the problem behind maximization bias?  
Q: How does double learning solve the problem of maximization bias?  
---
layout: page
title: Temporal-Difference Learning
permalink: /notes/reinforcement-learning/sutton-barto/td-learning/
---

