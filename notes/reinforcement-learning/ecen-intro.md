---
layout: page
title: ECEN Introduction
permalink: /notes/reinforcement-learning/ecen-intro/
math: true
---

# Overview 

## Learning Types(Slide 1) 

- Learning via example 

- Learning via patterns 

- Learning via rewards 

    - Rewards when it works, penalized when you make "mistakes"

## Learning in ML (Slide 2)

- In RL an agent learns by interacting with an environment    

- RL is relatively slow at learning

    (What does it mean slow learning)

## What is reinforcement learning (slide 3)

- Want to make a sequence of good decisions, you are working with a degree of uncertainty 


## What is RL 

- An agent interacts with its environment so that it can acheive a goal 

    - Sometimes feedback from the environment is delayed  

- One of the prime examples of RL is imitation learning is self driving via tesla

- One important aspect of RL is generalization  

## Intersection of Multiple Disciplines 

- RL is the intersection of multiple fields 

- Look into system identification

- Optimization is  

## Delayed Consequences 

- We need to reason about the future impact of a local descision, before we act on it 

    - In lieu of taking a less optimal path 

- What we want to learn in RL is casual effects and confounding effect 

## Exploration vs Exploitation 


- The exploitation vs exploration trade off balances the act of taking actions now that have a high chance of producing a positive reward vs choosing actions that may turn out better (delayed) 

What is a causal effects model 

- If we do not have a causal model of our system, we can learn bad causal relationships 
    
    - Our model may incorrectly learn that some frivolus fact causes the observation/behavior that we see  

- There is a trade off between exploration and explotation 

    - Explore means we have to take an action 

- The effect of high initial values are 


#### Techniques for Exploration 

- E


## RL vs the Rest 

- Imitation learning is the fastest way towards learning RL 

## Basic Principles of Statistics 

- Probability mass function 

- Cummulative mass function 

## Bandit Problems 

- Bandit problems are a solid introduction to RL 
    
    - They are simple since they do not include state 

UCB1: Sampling strategy 


## Bayesian/Thomposn Sampling 



#### Random Strategy 

- What is a dynamic decision?  

- Expected Gain

Random static decision 

Random Dynamic Decision


## Greedy Strategy 

- Always chasing the outcome with the highest probability 

    - Greedy strategies are suseptible to bad luck 


## Basic Principles of Statistics 

- 

## Keywords 

Expected Gain:  

Chernoff-Hoeffding Bound:

UCB1:

Bayesian/Thompson Sampling:   


Epsilion Greedy Strategy: 

Random Walk: 

Jev (12 million hits on the internet since last saturday):

Actor Critic Models:

Aligned Model Loop: 

Confounding Effects: 

TRPO,

PPO:

Planner (In the context of RL):  

DPO:

GRPO: 

Planner (RL): 

Tagged System In RL: 

Beta Distribution:  

Posterior Distribution:  

Uniform Distribution: 

Discount Factor: Is a weight that determines how important future rewards are relative to immediate rewards.   

Causal Inference: 

## Questions/Comments 

C: When learning about probabilty distributions you speak about two things (mean and variance)
C: The planner is responsible for planning the sequence of actions. The planner needs to learn the proper way of stitching the correct sequence of actions 
C: Random sampling strategies 
C: Pulling the lever and possibly getting two outcomes is an example of a Bernoulli distribution  

C: RL learning is slow relative to human learning
Q: What are causal relationships in the context of RL
Q: What does it mean to model a random process as a gaussian?   


Q: What is a causal effects model? 
A(Incomplete): A Causal model attempts to represent cause and effect relationships between the internal variables of a system and it state.

C: We will be using the grokking reinforcement learning for practical code examples
C: We want to detect some level of causality, delayed rewards makes it a challenge 
Q: Earlier you mentioned that RL is slow, can you elaborate on what you mean? It is slow relative to what?  

Q: How do we define the state of our agent
Q: Before we start an RL experiment we should confirm that we have a causal model of our system? 
