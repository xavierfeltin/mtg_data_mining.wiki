# Bayezian Personalized Ranking (BPR)
BPR is a generic optimization criterion for personalized ranking. 

It is generic since it is not dependent to a particular model, such as k-nearest neighbors for example. It provides a criterion for ranking to associate to a model.

The criterion is derived from a Bayesian analysis of the personalized ranking problem.

## Approach
### A bit about [Bayesian statistics](https://www.analyticsvidhya.com/blog/2016/06/bayesian-statistics-beginners-simple-english/)
Bayesian statistics is a tool to update their beliefs upon new evidence. 

A common example to illustrate: two teams A and B are facing each other in a match. A won already 4 times over B. B won only one time. If you bet on a team, you will probably bet on A. Now, the only time B won, it was raining. Moreover, the weathercaster said tomorrow for the new match between A and B, it will rain. Maybe now, you are no so confident about your bet on A. Your intuition said now that the chance for B to win have significantly increased.

Calculating a probablity A based on knowing a fact B is close to conditional probabilities:

p(B|A) = p(A∩B) / p(A) or the other way around p(A|B) = p(B|A) x p(A) /p(B)

Bayesian statistics is based on conditional probabilities.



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