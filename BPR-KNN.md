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
For a recommendation model, the BPR criterion search to maximize the belief of this model ranking two items i and j taking into account a succession of new evidences. 

BPR criterion is agnostic of the model used to determine the preference between two items.

The BPR approach tries to solve this problem with Bayesian statistics:
P(θ|D)=(P(D|θ) X P(θ))/P(D), with:
  - θ: model parameter
  - D: a new evidence about the user's item preferences
  - p(θ): current belief on the ranking capabilities of the model (prior)
  - p(D): probability to meet the new evidence ( D )
  - p(D|θ): the likelyhood function of i being preferred over j depending of our current belief of the recommendation model
  - p(θ|D): the new belief on the model (posterior)

As said before, the BPR-criterion searches to maximise the belief on the ranking possibility of the recommendation model, that is to say the posterior p(θ|D). To do so, the BPR approach tries to optimize the model's parameter θ.

For this, the implicit feedbacks of a user are used (for example his purchase history or navigation history) as new evidences. 

An item i is said to be preferred over an item j, if the user has already consulted i but not j. There is no particular preferences between two items already seen, or between two items not seen by the user.

To maximize the criterion, the publication suggests to use [Stochastic Gradient Descent (SGD)](https://www.quora.com/Whats-the-difference-between-gradient-descent-and-stochastic-gradient-descent).

### BPR used for k-nearest-neighbors (KNN)
As said earlier, BPR critierion is model agnostic. In this study, we use the KNN model with BPR.

KNN is [based on a squared matrix](https://github.com/xavierfeltin/mtg_data_mining/wiki/ItemKNN) C which the size is the number of items in the catalog. The matrix values are usually computed with cosine similarities between two items.

In BPR, this matrix C is the parameter θ described earlier. During the training process to maximize the BPR posterior, the matrix C learns at each iteration for N random navigation sessions, the preference between:
  - A particular (randomly selected) item i already seen by the user 
  - A particular (randomly selected) item j not seen by the user
  - With all the items seen during this navigation session

At the end of the training process, the matrix C will contain the coefficients that will be used to make the top N recommendations.

The coefficients instead of being computed with cosine similarities, they are learned through training when optimizing the BPR posterior.

### Learning improvments
To improve the convergence's speed and the quality of the results, two improvements for the stochastic gradient descent are implemented:
  - **Decay of the learning parameters**: it reduces the gradient's step when the results tend to stabilize to avoid missing the optima. The approach implemented multiply the learning rate by a decay factor when the results are stabilizing after a period of N epochs.
  - **Momentum**: it helps the gradient's vector to move in the correct direction helping to converge faster. The gradient remembers its previous step. When it reaches a local minima or a plateau (gradient of 0) and it does not the correct direction anymore, this previous step will help the gradient to move forward.

## Application to Magic the Gathering
In the context of this project, for a mode and a color there is a list of existing decks. These decks match the implicit feedbacks of a user described in the publication.

Thus, during the training process to maximize the BPR posterior, the matrix C learns at each iteration for N random decks, the preference between:
  - A particular (randomly selected) card i selected in the deck 
  - A particular (randomly selected) card j not selcted in the deck
  - With all the cards in the considered deck

The BPR criterion will be maximised with the decks of a particular mode and color. A card of each deck has been removed to form the testing set. The remaining cards of the decks are composing the training set.

To be consistent with the KNN model, the indicators used to measure the performance of this BPR-KNN model are the [Hit Rate (HR) and the Average Reciprocal Hit Rank (ARHR)](https://github.com/xavierfeltin/mtg_data_mining/wiki/ItemKNN#validation-and-indicators).

The training is stopped when these two indicators had converged or if the maximum of iterations has been reached.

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