---
layout: page
title: Value-Function Approximation
permalink: /notes/reinforcement-learning/sutton-barto/value-function-approximation/
math: true
---

# Overview 

At some point tabular methods break down when the state space is large 
    
They fundamentally do not scale. Very large state spaces cannot be stored in memory. In the event that a reasonably large state space can  be stored in memory, sweeping over the memory becomes impractical

The previous implementations of Q-learning fell under the tabular methods. We can think of $Q(s,a)$ as being one large 2D matrix that quantifies the value of taking an action give some state $S$.

(Revise): The action-value function $Q(s,a)$ is used because we can use this to select our actions 

Fundamentally the value function maps the set of states to some real value decribing the value of being in that state $V(S): S \rightarrow \mathbb{R}$  

There are a variety of function approximators. Some of which include:

1) Linear combinations of features 

2) NNs 

3) Decision Trees 

4) Nearest Neighbours 

5) Fourier/ wavelet bases 

The dimensionality of the weight vector $\mathbf{w} \in \mathbb{R}^{d}$ is typically much smaller than the number of states $(d << S)$  

## 9.2 The Predicition Objective $\bar{VE}$

The state distribution $\mu(s) \ge 0$ quantifies how much we care about the error in each state $S$  

We can use the squared error to quantify the difference between the target and the prediction:

$$
\text{error} = [V_{\pi}(s) - \hat{V}(s, \mathbf{w})]^2
$$

The mean squared **value error** is denoted as: 

$$
\bar{VE}(\mathbf{w}) =  \sum_{s \in S} \mu{(s)}  [V_{\pi}(s) - \hat{V}(s, \mathbf{w})]^2
$$

Multiplying by $\mu(s)$ weighs how much we care about the squared error for that state


## 9.3 Stochastic-gradient and Semi-Gradient methods 

- Semi-gradient methods can enable learning to be continual and online without waiting for the end of an episode




## Keywords 

**Wavelet bases**:      
**Parameteric Function Approximators**:  Generally a Parametric function is a function that is defined by constant values that affect the output behavior. These constant values are called parameters.    
**On-Policy Distribution**:     
Biased Estimate:     
True Gradient Methods:    
Semi-gradient Methods:     
State aggregation:     
Coarse Code Visualization:     




## Questions/Comments 

C: In RL we are interested in differentiable function approximators 

Q: How is a NN considered a function approximator? 
Q: How is state broken down into features? 
