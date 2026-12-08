---
layout: page
title: MIT Probability Systems
permalink: /notes/reinforcement-learning/probability/mit-probability-systems/
math: true
---

# Overview 

- These notes cover the content in MIT 6.041 Probabilistic Systems and Analysis 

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

## Lecture 2 Conditioning and Bayes' rule 

- Conditional probabilities can be used to perform inference 

- Given two disjoint sets/events: $P(A \Union B)$ = P(A) + P(B)$ 

- We develop a probability model based off of our belief, we then receive new information, and need to update that belief

    - This is the main idea behind conditional probabilities 

- The outcome of conditional probabilities can sometimes be non-intuitive 

- We can find the probability of a composite (two events happening) event by multiplying probabilities and conditional probabilities  

- The whole idea behind bayes theorem is that we are trying to compute the probability of some event that is hard to measure, given that we observed some event taking place 

# Lecture 3 Independence 

- Events are independent if the occurance of the 1st event does not influence the 2nd event 

    - $P(B | A) = P(B)$ the two events are independent 

- If two events are independent, $P(A \cap B) = P(A) \cdot P(B | A) = P(A) \cdot P(B)$

 - Independence requires that calculating probabilities of any intersection of events can be found by multiplying the individual event probabilities 

 - pair-wise independence is different from general independence across multiple events 

# Lecture 4 Counting 


- n choose k asks how many different ways can I select $k$ things from a group of $n$ things, when order does not matter 


## Lecture 5 Discrete Random Variables 

- Random variables are ways to assign numerical results to the outcomes of an experiment 

- A random variable is some mapping from the outcome of an experiment to its associated value 

- A single probabalistic experiment can have multiple random variables  

- Functions of random variables are also random variables 

    - A random variable can assume various values, the outcome of this is called $x$ instead of $X$ 

- Bar graphs describe the probability that the random variable took on that specific probability 

    - These bar graphs can be produced using a pmf 

#### Probability mass functions

- We can use the values of PMFs to create bar graphs 

#### Expected Values 

- We can interpret the exepectation as the average value you would get from a random variable as you run the experiment a large number of times

- A pmf that is symmetric has a expected value at its mid point 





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

