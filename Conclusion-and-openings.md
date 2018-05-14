# Conclusion
Thanks to the complexity and deepness of the game, the regular new extensions and the huge community, Magic the gathering is a big playground. Deck building and recommendation systems are only a few ways to exploit all the data available on Magic (card content, existing decks, match results, ...).

## Association Rules versus Item-To-Item (Collaborative Filtering)
These two approaches try to dig information from the cards selection inside a decks database.

Here is a summary of my return of experience with them:

Association rules are interesting by their approach but they are difficult to master and to integrate into an engine.

Even if the item-to-item approach considers only pairs of items, items usually played together will have a good chance to be recommended together. Moreover, similarity scores are easily integrated into a recommendation engine.

  - Strong points

| Association Rules | Item-To-Item |
|------------- | ------------- |
| The concept of rule is easy to understand  | Return one score per pair of items |
| Take into account several cards  | Scalable when data is growing  |
| A lot of research is done on the field  |  |

  - Weak points

| Association Rules | Item-To-Item |
|------------- | ------------- |
| Need to find frequent items beforehand | Consider only pairs of items |
| Hard to predict how many rules will be generated | Require processing time |
| Long rules are difficult to interpret for users | |
| Exploitation of rules in a recommendation system is difficult |  |
| Require processing time and memory usage |  |

## Latent Semantic Algorithm
LSA is interesting to provide alternative cards to a particular card. However, it does not bother itself with mode and mana color. It needs external filters (user interface) to suggest cards meaningful to the player.

## Global results
The results obtained from a sample of around 500 decks for each mode are encouraging:
  - LSA suggestions are consistent. Probably more tuning on the descriptors generation could bring a better quality on the results.
  - Even if this sample is a bit light when it is split between colors, the Item-To-Item suggestions are promising and consistent with some Association rules results.

# Openings
  - Latent Semantic Analysis: this project only scratched the Latent Semantic Analysis field. Bag of Words was chosen for its simplicity to comprehend. Others models exist and may give better results.
  - Association rules: this area is huge and the present results are not really satisfying. (master the number and length of rules, exploit the rules in an recommendaiton system)
  - Collaborative filtering: there is still need to perform some tests on a bigger decks database to criticize the suggestions performed by this approach.
  - Magic websites: integrate these approaches into an actual Magic decks's building website
  - ...