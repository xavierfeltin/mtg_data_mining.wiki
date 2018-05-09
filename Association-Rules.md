# [Association rules](https://en.wikipedia.org/wiki/Association_rule_learning)
Association rules are a field of study on their own. A lot of research are done on this field (still now).

This family of algorithms determines relations between set of items depending of their frequencies in the transactions of the database. It is a statistic approach.
Example: A + B ---> C, if the user has choosen A and B, he will probably choose C as well.

# In Magic ?
In a Magic context, a deck will be assimilated to a transaction and a card to an item. The objective is to find rules to help to choose the new card depending of the ones already selected.

# Approaches
The different approaches are working with frequent items. Frequent items are simply items (or set of items) appearing often enough to be considered to determine new rules. This frequency thresold is determined by developers. A smaller frequency will induce more rules since the algorithm will consider more frequent items.

The main differences between approaches are concerning usually:
  - The memory required
  - The processing time
  - The unicity of each rule
  - A rule format (small left hand side, big left hand side, ...)

The following approaches have been implemented to find frequent items:
  - [A Priori](https://en.wikipedia.org/wiki/Apriori_algorithm) (very common approach, very straightforward)
  - [FPGrowth](https://fr.slideshare.net/dustushishu/data-mining-fp-growth)(very common approach, using a tree with common nodes to reduce memory usage to find frequent items)
  - [GenClose](https://github.com/xavierfeltin/mtg_data_mining/blob/master/bibliography/association_rules/GENCLOSE_2013_AnApproachForMiningConcurClosedSetGenerator.pdf) (based on generators to generate frequent items. The use of generators reduce the memory usage and they are useful to generate association rules in a second step)