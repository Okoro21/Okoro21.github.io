---
layout: page
title: ECEN Lecture 3
permalink: /notes/reinforcement-learning/ecen-lecture-3/
math: true
---

## Overview 

- An agent can be seen as a closed loop RL system 

- A state may be made up of several observations 

## Where is the agent env boundary 

- Anything that the agent cannot change arbitrarily is part of the environment 

- If we wait till the end of a game to give a reward signal, it may be hard for the agent to learn 

    - We give partial credit throughout the entire game 

    - Without partial credit, it may be difficult to learn causal relationships 

## Cart Pole 

- The cart pole problem has two state variables velocity and position 

- In the self driving problem, imitation learning is used


## Markov Decision Process (MDP)

- The markov decision process (MDP) is a tuple (S, A, T, R, \gamma)

- The next state is conditioned on the current state and action

- The main distributions of interest are Gaussian, Binomial and Bernoullia


## Episodes in MDP 

The agent's action is sampled from the policy. The 

## Value Function 

- There are two flavors of policies 

    1) Prediction 

    2) Control 

- If you can sample

## Discrete Time Stochastic Control Processes 

Autonomous 

Controlled 

## Partially Observable MDPs (POMDP)

- The agent state is different from environment state, and it is constructed from observations from the real world 

## Recycling Robot 

- Each state transition includes a black dot which represents an action  
## Planning 

- Planning a model forward in time 

Policy can be deterministic, if there is only one action that you can take given a current state 

    - The policy is probablistic when there are multiple actions that can be taken 

## Comparing Policies 


## Bellman Expectation Equation 




## Keywords

Dynamic Programming: 

Policy: Is a function, it can be a fully specified function, a table, 



## Questions/Comments 
C: There is a Gymnasium repo that contains a bunch of RL environments 
Q: Is the partial credit distinct from the reward?  
Q: What is the difference between the q* and value function 
Q: Does dynamic programming introduce greedy algorithms  
