---
layout: page
title: Monte Carlo
permalink: /notes/reinforcement-learning/monte-carlo/
math: true
---
Monte Carlo Methods are a set of techniques that enables an agent to learn from interacting with its environment. Monte carlo methods are characterized as model free methods, since they enable an agent to learn without having full knowledge of the transitions and reward distributions. 

## Monte Carlo Prediction 

Monte Carlo prediction estimates the value function $V_{\pi}(s) \space \text{for all} \space s \in S$ by computing the average return from that state across episodes 

$$
V_{\pi}(S) = \frac{1}{N(S)} \Sigma_{i = 0}^{N} G_i

\space \\ \space \\  

N(S): \text{Is a counter that keeps track of the number of times state s has been visited} 
$$

In interacting with the agent's environment, the agent updates it value function estimates after completing an episode.

The back-up diagram for MC can be represented with:

![Monte Carlo backup diagram from a single episode](../../assets/img/monte-carlo/mc-back-diagram.png)


One of the primary goals of MC methods are to determine $q_\*$ Using MC methods we cannot determine a policy by only using value estimates.   

## First Visit MC Policy Eval 

We only consider the return $G_t$ from the first visit to that state in the episode 

**Algorithm: First Visit MC Policy Evaluation $V \approx v_{pi}$**

$$
\begin{aligned}
&\text{Input: A policy } \pi \text{ to be evaluated} \\
&\quad \text{Initialize:} \\
&\quad \quad V(s) \in \mathbb{R} \text{, arbitrarily, for all} \space s \in S \\
&\quad \quad \text{Return(s)} \leftarrow \text{An empty list, for all} \space s \in S \\
&\quad \text{Loop forever (for each episode)} \\
&\quad \quad \text{Generate an episode following} \space \pi \text{:} \\
&\quad \quad \quad S_0, A_0, S_1, R_1, A_1, R_2, ..., S_{T-1}, A_{T-1}, R_T \\
&\quad \quad G_T \leftarrow 0 \\
&\quad \quad \text{Loop for each episode, t=T-1, T-2, ..., 0 }\\
&\quad \quad \quad G \leftarrow \gamma G + R_{t+1}\\
&\quad \quad \quad \text{Unless} \space S_t \space \text{appears in} \space S_0, S_1, ..., S_{t-1} \\
&\quad \quad \quad \quad  \text{Append} \space G \space \text{to Return} (S_t) \\
&\quad \quad \quad \quad  V(S_t) \leftarrow \text{Average(Return} (S_t)) \\

\end{aligned}
$$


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
