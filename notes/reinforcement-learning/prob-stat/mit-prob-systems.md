---
layout: page
title: MIT Probability Systems
permalink: /notes/reinforcement-learning/probability/mit-probability-systems/
math: true
---

# Overview 

- These notes cover the content in MIT 6.041 Probabilistic Systems and Analysis

## Lectures

- [Lecture 1: Models and Axioms]({{ '/notes/reinforcement-learning/probability/mit-probability-systems/lecture-1-models-and-axioms/' | relative_url }})
- [Lecture 2: Conditioning and Bayes' rule]({{ '/notes/reinforcement-learning/probability/mit-probability-systems/lecture-2-conditioning-and-bayes-rule/' | relative_url }})
- [Lecture 3: Independence]({{ '/notes/reinforcement-learning/probability/mit-probability-systems/lecture-3-independence/' | relative_url }})
- [Lecture 4: Counting]({{ '/notes/reinforcement-learning/probability/mit-probability-systems/lecture-4-counting/' | relative_url }})
- [Lecture 5: Discrete Random Variables]({{ '/notes/reinforcement-learning/probability/mit-probability-systems/lecture-5-discrete-random-variables/' | relative_url }})

# Book 

## Chapter 1 Sample Space and Probability 

- The main objective of the book is to develop the art of describing uncertainty using probabilistic models, as well as the skill of probabilistic reasoning 

- Proabablistic models assign probabilities to sets of possible outcomes 

#### 1.1 Sets 

- If a set $S$ contains infinitely many elements $x_1, x_2, ..., x_n$ which can be enumerated in a list, we write 

$$ 
S = \{x_1, x_2, ...\},
$$
and we say that $S$ is countable infinite 

- We can also create a set of all $x$ that have a certain property $P$ and denote it by,

$$
\{x | x \text{x satisfies P}\}
$$


- We can have uncountable sets that take on an   

## 1.2 Probabalistic Models 

- Every probabalistic model involves an underlying process called an experiment 

- An experiment will produce one out of several possible outcomes 

#### Sequential Models

- Experiments that are sequential in nature can be described using a tree-based diagram 




## Keywords 

Geometric Probability Mass Function: Axioms

Axioms: Are the ground rules that any probabilistic model should obey.

Probability Distribution: A rule of function that assigns probabilities to each outcome on the sample space 

Permutation: An arrangement of items where order matters 

Sequential Event: An event that is made up of a series of steps. i.e. a number of sequential coin flips 

Probability Mass function: A function that assigns probabilities to the outcomes of a random variable 


Cardinality of a Set: The number of elements within the set 

Probability Model: A mathematical description of a random process that specifies 1) What outcomes are possible 2) How likely each outcome is

Random Variables: A function that maps from the sample space to the real numbers 

Universal Set $\Omega$: Which contains all objects that can conceivably exists within a given context 

Inference: The process of using observations to learn about the unknown aspects of a probability model 

Prior Probabilities: Initial beliefs about the likelyhood of each scenario 

Event: A subset of the sample space 

Probabilistic Models:

Experiment: Something that we are interested in tracking i.e. dealing with cards, dice rolls, coin flips.

    - The set that describes all possible events that can happen in an experiment is called the sample space.

Collectively Exhaustive: All possible outcomes are defined. If I conduct an experiment, one event within the sample space must occur.

Mutually Exclusive: If one event happens within the sample space, no other event should occur 

Sample Space: A description of all the possible things that may happen when conducting an experiment 

Sequential Description of Probabilistic Event: 

Relative Likely hoods: 

Combinatorics: The study of counting, arranging, and selecting objects.

Posterior (Inference): 

Prior (Inference): 

Law of Total Probability: 

Probability Mass Functions

n choose K: How many ways can I choose k elements from n items 

Joint PMF: 

Discrete Uniform Law: Let all outcomes be equally likely then: $P(A) = \frac{number of elements of A}{Total number of sample points}$

## Questions/Comments 

C: Probability allows you to deal with uncertainty. Many processes/models that we are interested in within engineering contain some level of uncertainty  
C: Independence and disjointness are two completely different properties. Two sets that are disjoint are dependent. 

C: When computing weighted averages, the event that has the highest proportion, should influence the computation the most. Vs in traditional averages, each value has the same value 

C: Probability laws have to abide by the axioms of probability 
C: At times, assigning probabilities to each individual outcome is not useful. So we attempt to determine the probability of a subset of events
C: In the context of probability $A \and B$ is interpreted as if event A occurred and event B occurred at the same time 

C: Union can be interpretted as event A occurred or event B occurred 
C: Some simple probability problems turn into simple counting problems 

Q: What is a probability law 
A: A probability law is a complete description of how a random process produces outcomes.

Q: How are priors developed in probability? 
Q: Plotting probability mass functions? 
Q: Can probability mass functions be function of more than one random variable?  

