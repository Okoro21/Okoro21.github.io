---
layout: page
title: "MIT Probability Systems — Lecture 1: Models and Axioms"
permalink: /notes/reinforcement-learning/probability/mit-probability-systems/lecture-1-models-and-axioms/
math: true
---

[All MIT probability systems notes]({{ '/notes/reinforcement-learning/probability/mit-probability-systems/' | relative_url }})

# Lecture 1 Models and Axioms

- Probability is a framework for dealing with uncertainty 
    
    - There are situations that have inherent randomness 

## Sample Space 

- The sample space should be collectively exhaustive and mutually exclusive 


- Whenever you are dealing with a model, there are millions of details. 

    - You need to include the factors that are relevant to the model. And exclude the factors that are insignificant/irrelevant to the model 


- Tree's are one representation to model sequential events in probability

- We are interested in looking at the possible outcomes and making statements about their relative likely hoods.

## Probability Axioms 

- The probability score associated with an event should be between 0 and 1 

- The probability axioms are the following: 

    1) **Non-negativity**: $P(A) \ge 0$ (All probability scores must be positive)

    2) **Normalization**: $P(\Omega) = 1$ (The probability of the entire sample space must be equal to 1

        - This builds of the notion of mutually exclusive and conditionally exhaustive sets 

    3) **Additivity**: If $A \And B = \empty set$ Then  

        - The countable aditivity axiom: If we have a sequence of sets that are disjoint, then we can add their individual probabilities 


The sample space $\Omega = A \union A'$ So the $P(\Omega) = P(A \Union A')$

    - The set A and its complement are disjoint. They do not share any elements 

- If A_1, ..., A_n are disjoint, then the probability of $P(A_1 \union ... A_n) = P_1(A_1) + ... P_n(A_n)$

- A finite set can be written as a union of single element sets
