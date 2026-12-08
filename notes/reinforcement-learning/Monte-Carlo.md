---
layout: page
title: Monte Carlo
permalink: /notes/reinforcement-learning/monte-carlo/
math: true
---
Monte Carlo Methods is one method that enables an agent to learn from interacting with its environment

## Monte Carlo Prediction 

Monte Carlo prediction estimates the value function $V_{\pi}(s) \space \text{for all} \space s \in S$ by computing the average return from that state across episodes 

$$
V_{\pi}(S) = \frac{1}{N(S)} \Sigma_{i = 0}^{N} G_i

\space \\ \space \\  

N(S): \text{The number of times state s has been visited (counter)}
$$

for some policy be computing  are built via the agents experience interacting with its environment 

In interacting with the agent's environment, the agent updates it value function estimates after completing an episode.

The back-up diagram for MC can be represented with:

![Monte Carlo backup diagram from a single episode](../../assets/img/monte-carlo/mc-back-diagram.png)


## Greedy In The limit exploration (GLIE)

## 5.10 Summary 

In many applications it is easy to simulate sample episodes even though it is difficult to construct the actual environment dynamics 

In on-policy MC methods the agent tries to find the best policy and still attempts to maintain exploration 

## Keywords 

**Boot Strapping**: The act of building the value estimates of the current state using the values of neighboring or successive states

**First Visit MC**:

**Every visit MC**: 

**Exploring Starts**: A mechanism for injecting exploration by way of starting the agent in alternative starting positions 

**Geometric Distribution**:  

**Systemic Error**: How far the average estimate is from the true value $\text{sys error} = V - \hat{v}$ 

**Empirical Mean Return**: 


## Questions/Comments 

C: One characteristic of MC methods is that they do not bootstrap.  

C: methods that do not bootstrap are less harmed by violating the markov property 


Q: What are sample models in MC?
A(Incomplete): Sample "methods" are methods that estimate value functions by way of collection samples of rewards/returns. Instead of estimating values via expectation or other methods

Q: What does it mean for a markov decision process to be fully observed?  
Q: 


Q: What does it mean to average Sample Returns 
Q: In Suton-Barto's book they mention that "in some applications it is often easier to simulate episodes than it

Q: What are the downsides to boot-strapping?

Q: What are sample models in MC?
A(Incomplete): Sample "methods" are methods that estimate value functions by way of collection samples of rewards/returns. Instead of estimating values via expectation or other methods

Q: What insight does weighted-importance sampling provide?  
Q: What does it mean for the behavior policy $b$ to cover the target policy $\pi$?  
