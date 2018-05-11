# [Association rules](https://en.wikipedia.org/wiki/Association_rule_learning)
Association rules are a field of study on their own. A lot of research are done on this field (still now).

This family of algorithms determines relations between set of items depending of their frequencies in the transactions of the database. It is a statistic approach.
Example: A + B ---> C, if the user has choosen A and B, he will probably choose C as well.

# Approach
## Step 1: find frequent items
The different approaches are working with frequent items. Frequent items are simply items (or set of items) appearing often enough to be considered to determine new rules. This frequency thresold is determined by developers. A smaller frequency will induce more rules since the algorithm will consider more frequent items.

The main differences between approaches are concerning usually:
  - The memory required
  - The processing time

The following approaches have been implemented to find frequent items:
  - [A Priori](https://en.wikipedia.org/wiki/Apriori_algorithm) (very common approach, very straightforward)
  - [FPGrowth](https://fr.slideshare.net/dustushishu/data-mining-fp-growth)(very common approach, using a tree with common nodes to reduce memory usage to find frequent items)
  - [GenClose](https://github.com/xavierfeltin/mtg_data_mining/blob/master/bibliography/association_rules/GENCLOSE_2013_AnApproachForMiningConcurClosedSetGenerator.pdf) (based on generators to generate frequent items. The use of generators reduce the memory usage and they are useful to generate association rules in a second step)

## Step 2: discover and generate association rules
Once the frequent items are found (or their generators), it is possible to build association rules.
All the association rules are not interesting. Statistic [indicators](https://en.wikipedia.org/wiki/Association_rule_learning#Useful_Concepts) can be processed to determine if we can have enough condifence into a rule to use it.

The main differences between approaches are concerning usually:
  - The memory required
  - The processing time
  - The unicity of each rule
  - A rule format (small left hand side, big left hand side, ...)

The following approaches have been implemented to generate association rules:
  - [A Priori](https://en.wikipedia.org/wiki/Apriori_algorithm)
  - Algorithms based on generators from the work of [Ahn Tran](https://www.researchgate.net/profile/Anh_Tran12) and [Tin Truong](https://www.researchgate.net/profile/Tin_Truong) from the university of Dalat:
    - [MinMax](https://www.researchgate.net/publication/238720788_Structure_of_Set_of_Association_Rules_Based_on_Concept_Lattice) (generate rules with a minimum left side and a maximum right side)
    - [MinMin](https://www.researchgate.net/publication/261319771) (generate rules with a minimum left side and a minimum right side)
    - [Minimals](https://www.researchgate.net/publication/274565606_Structures_of_frequent_itemsets_and_classifying_structures_of_association_rule_set_by_order_relations) (generate basic rules and deduced all the rules from them)
    - [With constraint on items]( https://link.springer.com/article/10.1007/s40595-017-0096-2) (generate rules within a set of predetermined items)

The algorithms based on generators are more complex to understand but they limit redundancy between the rules. They are faster than A Priori.

# In Magic ?
In a Magic context, a deck will be assimilated to a transaction and a card to an item. The objective is to find rules to help to choose the new card depending of the ones already selected.

# Results
These methods generates rules based on the association of cards in the database's decks.

For example, this is a rule with:
  - A support of 0.05 (the right hand side of the rule appears in 5% of the decks)
  - A confidence of 0.78 (when the right hand side cards appears, 78% of time they are combined with the left hand side) :
![Example 1](https://github.com/xavierfeltin/mtg_data_mining/blob/master/resources/wiki/magic_card_association_rule_example_1.png)

Another example, the generated rule contains more cards on the left and on the right side. The rule has a supportof 0.06 and a confidence of 0.98:
![Example 2](https://github.com/xavierfeltin/mtg_data_mining/blob/master/resources/wiki/magic_card_association_rule_example_2.png)

# Limitations and complexity
## Card repartition among several decks
## Computing time
## Quantity and quality of association rules

# Conclusion
