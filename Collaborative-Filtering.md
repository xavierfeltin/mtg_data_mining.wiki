# [Collaborative filtering](https://en.wikipedia.org/wiki/Collaborative_filtering)
Many platforms (e-commerce, video on demands, ...) ask their users to rate their last purchase, the last film they saw ... These ratings are used after to search new items with similar ratings to suggest them to the customer.  

To do these recommendations, collaborative filtering algorithms are used. 

For an user, the algorithm aggregates all the movies that the user has seen. Movies have a positive or negative score depending of the recommendation left in the past by the user.

Then the algorithm search other users sharing similar recommendation score for movies in common. Based on this similarity, the algorithm will sugget the movies that the other users liked as well.

# Approach
The selected approach is the [Item to Item](https://en.wikipedia.org/wiki/Item-item_collaborative_filtering) collaborative filtering published by [Amazon](https://www.cs.umd.edu/~samir/498/Amazon-Recommendations.pdf).

The idea is to process similarity score only between items having common customers. It avoids a lot of unecessary processing since many items do not share common buyers.

The similarity score is based on the list of buyers for each item. A buyer can be rated positively or negatively based on his recommendation.
 
For example:
Let us consdider a drill and a drill's battery on a e-commerce website.
Here the following purchased information on these two products:
  - Customer A bought the drill and the drill's battery. He is satisfied of these two items.
  - Customer B bought only the drill and he is satisfied.
  - Customer C bought the two products. He is only satisfied of the drill.
  - Customer D only bought the battery. He is satisfied of his purchased.

A customer E is consulting the drill on the e-commerce website. The recommendation algorithm will consider to compare the drill with the drill's battery since other customers have bought them together. 

The algorithm builds the list of buyers for these two item (1: customer happy, -1: customer unhappy, 0: customer did not buy the product)
  - Drill: [1,1,1,0]
  - Battery: [1,0,-1,1]

With these two lists, the algorithm processes the similarity score (cosine angle, ...). It obtains 0.8/1.0. Since the score is higher than other items in the catalog, the drill's battery appears in the recommendation list of customer E.  

# In Magic ?
A lot of platforms let players recommend Magic cards usually with a score from 1 to 5 stars. With this, it is possible to recommend cards the same way as Amazon recommends products. 

However, this will not suggest cards that are played together in a deck. Indeed recommendation here are not linked to the notion of cards deck. It is the information that a card is present or not in a deck that is more adapted.

From this, the algorithm from Amazon is adapted as following:
```
for each card1 in catalog
  for each deck containing card1
    for each card2 in deck
      register card2 is played with card1
  
  for each card2
    Compute similarity between card1 and card2
```

The similarity is based on the list of decks in which the card is used. Two cards have a high similarity score if they are used in almost the same decks (a score of 1 means the two cards are used exactly in the same decks).

# Results

# Limitations and complexity

# Conclusion
