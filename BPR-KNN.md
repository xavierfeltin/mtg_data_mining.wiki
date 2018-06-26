# Bayezian Personalized Ranking (BPR)
BPR is a generic optimization criterion for personalized ranking. 

It is generic since it is not dependent to a particular model, such as k-nearest neighbors for example. It provides a criterion for ranking to associate to a model.

The criterion is derived from a Bayesian analysis of the personalized ranking problem.

## Approach
### A bit about [Bayesian statistics](https://www.analyticsvidhya.com/blog/2016/06/bayesian-statistics-beginners-simple-english/)
Bayesian statistics is a tool to update the belief upon a new evidence. 

Let's consider a coin tossed several times and we count the number of heads and tails.

Frequentist probabilities are usually answering this kind of questions: 
"What is the probability of 4 heads out of 9 tosses(D) given the fairness of coin (θ)?"

Bayesian statistics will prefer to answer to this kind of questions:
Given an outcome what is the probability of coin being fair (θ=0.5) ?

To answer this question, the Bayesian are using the following information:
  - The prior (actual belief): how much do we consider the coin being fair depending of what I already know about this coin ?
  - The new evidence: the probability of the data weighted by how strongly we believe in them (for example we get the serie of 4 heads out of 9 tosses)

They obtain from these information:
  - The posterior (belief): how much we consider the coin being faire after seeing the new evidence taking into account our previous belief about the coin ?

This can be sum up with the following formula (Bayes theorem):
P(θ|D)=(P(D|θ) X P(θ))/P(D), with
  - θ the supposed degree of fairness of the coin (parameter)
  - D the number of heads obtained (outcome)
  - p(θ): the prior
  - p(D): the probability to obtain D (evidence)
  - p(D|θ): how likely is seeing D taking into account our actual belief of θ (likelyhood function)
  - p(θ|D): our new belief about the fairness of the coin (the posterior)

### BPR approach
Personalized ranking tries to rank for a user the items that will be the most interesting for him. This criterion is agnostif of the model used to compute the preference between two items.

The BPR approach tries to solve this problem with Bayesian statistics:
P(θ|D)=(P(D|θ) X P(θ))/P(D), with:
  - θ: model parameter
  - D: the user preference between item i and j
  - p(θ): current belief (prior)
  - p(D): probability to have event D
  - p(D|θ): the likelyhood function of i preferred over j function of our current belief of θ
  - p(θ|D): the new belief (posterior)

The approach searches to maximise the posterior p(θ|D), that is to say to maximize the belief of item i to be preferred over item j (ranking). To do so, the approach searches to optimize the parameter θ.

For this, the implicit feedbacks of a user are used (for example his purchase history or navigation history). An item i is said to be preferred over an item j, if the user has already consulted i but not j.

There is no particular preferences between two items already seen, or between two items not seen by the user.

From this, the approach uses a triplet (user,item_i,item_j) (with item_i preferred to item_j) to update the belief of our ranking operation. 

For each triplet from the user's implicit feedbacks ( D ), the training algorithm will determine:
  - The probability to see the item_i preferered over the item_j ( p(D) )
  - The likely probability of the item_i preferered over the item_j taking into account the current belief on the ranking function ( p(D|θ) )
  - The new belief on the ranking function ( p(θ|D) )

## Application to Magic the Gathering

## Comparison of models

## Conclusion

## Webography
### Publication
  - [Steffen Rendle, Christoph Freudenthaler, Zeno Gantner, and Lars Schmidt-Thieme. 2009. BPR: Bayesian personalized ranking from implicit feedback. In Proceedings of the Twenty-Fifth Conference on Uncertainty in Artificial Intelligence (UAI '09). AUAI Press, Arlington, Virginia, United States, 452-461. ](https://arxiv.org/ftp/arxiv/papers/1205/1205.2618.pdf)

### Bayesian statistics
  - [Bayesian statistics for beginners](https://www.analyticsvidhya.com/blog/2016/06/bayesian-statistics-beginners-simple-english/)
  - [Intuition behind Beta distribution](https://stats.stackexchange.com/questions/47771/what-is-the-intuition-behind-beta-distribution)
  - [Video on BPR](https://www.coursera.org/lecture/matrix-factorization/personalized-ranking-with-daniel-kluver-s3XJo)

### Optimization
  - [Video on learning recommenders](https://www.coursera.org/lecture/matrix-factorization/learning-recommenders-O9SuN)
  - [Difference between Gradient and Stochastic Gradient](https://www.quora.com/Whats-the-difference-between-gradient-descent-and-stochastic-gradient-descent)
  - [Stochastic Gradient with momentum](https://towardsdatascience.com/stochastic-gradient-descent-with-momentum-a84097641a5d)

### Implementation
  - [Example of implementation of BPR-KNN (in Python)](https://github.com/JingzheSun/Recommender_System_Adaptive_KNN)