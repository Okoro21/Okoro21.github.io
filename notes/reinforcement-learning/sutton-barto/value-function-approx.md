---
layout: page
title: Value-Function Approximation
permalink: /notes/reinforcement-learning/sutton-barto/value-function-approximation/
---

# Overview 

- At some point tabular methods break down when the state space is large 

- We can think of $Q(s,a) as being one large 2D table that quantifies the value of taking an action give some state S.

    - We use $Q(s,a)$ because we can use this to select our actions 

- There are a variety of function approximators. Some of which include 

1) Linear combinations of features 

2) NNs 

3) Decision Trees 

4) Nearest Neighbours 

5) Fourier/ wavelet bases 


- Typically the number of weights is much less than the number of states $(d << S)$  

## 9.3 Stochastic-gradient and Semi-Gradient methods 

- Semi-gradient methods can enable learning to be continual and online without waiting for the end of an episode




## Keywords 

Wavelet bases: 




## Questions/Comments 

C: In RL we are interested in differentiable function approximators 

Q: How is a NN considered a function approximator? 
Q: How is state broken down into features? 
