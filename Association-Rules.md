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

# Limitations and complexity
Despite being attractive, approaches based on association rules have many pitfalls. Below some of them met during this particular project. 

## Card repartition among several decks
The repartition of cards in Magic the Gathering does not synergize really well with Association Rules. Association Rules are based on frequent items. To be frequent an item (or a set of items) need to be present a certain number of times across the records of the database (its support). 

In the Magic world, most of the cards are seldom present across several deck. Here a graph of cards repartition across the deck database (around 2 500 decks matching 2 400 cards given by [MTGDecks](https://mtgdecks.net/)).
![Card repartition](https://github.com/xavierfeltin/mtg_data_mining/blob/master/resources/wiki/card_repartition_in_decks.png)

In this database, 1400 cards are present only in 10% of the available decks. Only a few cards (around 30, maybe less) are present in more than 30% of the decks. This particularity is due to the depth of Magic with more than 19 000 published cards.

A few cards are often selected for a particular decks colors. They are like the frame of a house. But the remaining cards, the interesting ones, can be very different from a deck to another depending of extensions used, current meta-game, player preference, cards available, ...

This particularity requires to set a very low support (between 0.01 and 0.05) in order to extract rules linked to these cards of interest. A low support implies a lot of processing for first finding the frequent itemsets then second generating the rules. In a production environment, this is troublesome. A webmaster may want to get external ressources (like [AWS](https://en.wikipedia.org/wiki/Amazon_Web_Services), ...)

## Quantity and quality of association rules
Association rules approaches tend to generate a lot of rules (more than hundred of thousands). 

It is particular true in a Magic's decks building context. Indeed, a deck can be considered to have a numerous items (40-100 cards by deck) and the support of most of cards is very low (less than 10%).  

These two specifities implies: 
  - The presence of many frequent itemsets with a big number of items (all low frequent items are grouped around the same support)
  - Rules with a lot of items present on the left and/or the right side

Algorithms generating rules (espcially the ones from Dalat university) generates unique basic rules with a set of items deduced from the frequent itemsets (more exactly their generators) found in the database. From these basic rules, all consequent rules are deduced by swapping side the different items and by making sure there are no duplicates. With rules containing sometimes 20 to 40 items, the number of permutations for each rule can be important.

## Turnarounds
### Limit the number of frequent itemsets
One way to limit the number of frequent itemsets is to define a range on support instead of only a minimum value. This will avoid including high frequency items.

High frequency items are the backbone of your deck but it is the low frequency items that are really containing the player experience.  

Sadly, there may be interactions between high frequency and low frequency items. To do so, will cause to lose these interections when generating the association rules.

However, this turnaround is delicate to configure due to the data that are really concentrate around a small range of support values.

### Limit the number and length of rules
To limit the number of rules, as for the frequent itemsets, there is the possibility to set a range for support and a range for the confidence. On Magic, players are looking for interactions between cards with a low support but with a high confidence (if a card is present it is often played with another card). A range of support between like [0.01, 0.05] and a confidence of [0.8, 0.9] can be a beginning.

Length of rules is harder to implement. Some algorithms from Dalat university like minMax, minMin, maxMin generates rules considering the minimum or the maximum itemsets on the left or on the right side. These algorithms depending of the frequent itemsets may still generate long rules.

Another solution is to force a maximum length on association rules (should be done with A Priori algorithm easier to adapt). For example, no more than three items on the left and no more than two on the right side. It is necessary to be careful to avoid losing or duplicating rules when splitting them into smaller rules.

How to parameter the number of items on each side of a rule can be troublesome as well. Do I need rules under the format:
  - 1 card ---> 1 card
  - 1 card ---> several cards
  - several cards --> 1 card
  - several cards --> several cards

# Results
These methods generates rules based on the association of cards in the database's decks.

For example, this is a rule with:
  - A support of 0.05 (the right hand side of the rule appears in 5% of the decks)
  - A confidence of 0.78 (when the right hand side cards appears, 78% of time they are combined with the left hand side) :
![Example 1](https://github.com/xavierfeltin/mtg_data_mining/blob/master/resources/wiki/magic_card_association_rule_example_1.png)

Another example, the generated rule contains more cards on the left and on the right side. The rule has a supportof 0.06 and a confidence of 0.98:
![Example 2](https://github.com/xavierfeltin/mtg_data_mining/blob/master/resources/wiki/magic_card_association_rule_example_2.png)

# Conclusion
Association rules method looks like a promising approach. APriori and FPGrowth are well documented algorithms so it is not difficult to start generating rules on a small database. When the database is growing, the processing time and the number of rules tend to explode.
 
Moreover, how to exploit rules in a recommendation system for helping to build Magic decks is less obvious. The length of rules and their numbers are making this approach difficult to exploit. At the moment, it still remains to find the answer to these problems.

# Webography
Data-Mining:
  - Machine Learning In Action, Peter Harrington, Manning, 2012
  - http://www.borgelt.net

Association rules:
  - https://en.wikipedia.org/wiki/Lift_(data_mining)

Apriori:
  - http://aimotion.blogspot.fr/2013/01/machine-learning-and-data-mining.html
  - https://www.kdnuggets.com/2016/04/association-rules-apriori-algorithm-tutorial.html
  - http://data-mining.philippe-fournier-viger.com/how-to-auto-adjust-the-minimum-support-threshold-according-to-the-data-size/

FPGrowth:
    - http://blog.khaledtannir.net/2012/07/lalgorithme-fp-growth-les-bases-13/
    - https://www.singularities.com/blog/2015/08/apriori-vs-fpgrowth-for-frequent-item-set-mining
    - http://www.borgelt.net/doc/fpgrowth/fpgrowth.html

Publications:
  - [Pasquier, Nicolas & Bastide, Yves & Taouil, Rafik & Lakhal, Lotfi. (2001). Efficient Mining of Association Rules Using Closed Itemset Lattices. Information Systems. 24. 25-46. 10.1016/S0306-4379(99)00003-4. ](https://www.researchgate.net/publication/223625262_Efficient_Mining_of_Association_Rules_Using_Closed_Itemset_Lattices)
  - [ Nicolas Pasquier, Rafik Taouil, Yves Bastide, Gerd Stumme, Lotfi Lakhal. Generating a condensed representation for association rules. Journal of Intelligent Information Systems, Springer Verlag, 2005, 24 (1), pp.29-60. 〈10.1007/s10844-005-0266-z〉. 〈hal-00363015〉](https://hal.archives-ouvertes.fr/hal-00363015)
  - [Truong, Tin & Tran, Anh & Tran, Thong. (2010). Structure of Association Rule Set Based on Min-Min Basic Rules. 1-6. 10.1109/RIVF.2010.5633246. ](https://www.researchgate.net/publication/261319771_Structure_of_Association_Rule_Set_Based_on_Min-Min_Basic_Rules)
  - [Tran, Anh & Duong, Hai & Truong, Tin & Le, Bac. (2011). Efficient Algorithms for Mining Frequent Itemsets with Constraint. Proceedings - 2011 3rd International Conference on Knowledge and Systems Engineering, KSE 2011. 19-25. 10.1109/KSE.2011.12. ](https://www.researchgate.net/publication/221460590_Efficient_Algorithms_for_Mining_Frequent_Itemsets_with_Constraint)
  - [Tran, Anh & Truong, Tin & Le, Bac & Duong, Hai. (2012). Mining Association Rules Restricted on Constraint. 1-6. 10.1109/rivf.2012.6169825. ](https://www.researchgate.net/publication/261480001_Mining_Association_Rules_Restricted_on_Constraint)
  - [Tran, Anh & Duong, Hai & Truong, Tin & Le, Bac. (2012). Mining Frequent Itemsets with Dualistic Constraints. 10.1007/978-3-642-32695-0_77. ](https://www.researchgate.net/publication/263772656_Mining_Frequent_Itemsets_with_Dualistic_Constraints)
  - [Tran, Anh & Truong, Tin & Le, Bac. (2012). Structures of Association Rule Set. 361-370. 10.1007/978-3-642-28490-8_38. ](https://www.researchgate.net/publication/262347231_Structures_of_Association_Rule_Set)
  - [Tran, Anh & Truong, Tin & Le, Bac. (2013). An Approach for Mining Concurrently Closed Itemsets and Generators. Studies in Computational Intelligence. 479. 355-366. 10.1007/978-3-319-00293-4_27.](https://www.researchgate.net/profile/Tin_Truong/publication/263772980_An_Approach_for_Mining_Concurrently_Closed_Itemsets_and_Generators/links/0f31753be196614319000000/An-Approach-for-Mining-Concurrently-Closed-Itemsets-and-Generators.pdf)
  - [Tran, Anh & Truong, Tin & Le, Bac. (2013). An Approach for Mining Concurrently Closed Itemsets and Generators. Studies in Computational Intelligence. 479. 355-366. 10.1007/978-3-319-00293-4_27.](https://www.researchgate.net/publication/263772980_An_Approach_for_Mining_Concurrently_Closed_Itemsets_and_Generators)
  - [Tran, Anh & Truong, Tin & Le, Bac. (2013). An Approach for Mining Association Rules Intersected with Constraint Itemsets. Advances in Intelligent Systems and Computing. 245. 351-363. 10.1007/978-3-319-02821-7_31. ](https://www.researchgate.net/publication/263773115_An_Approach_for_Mining_Association_Rules_Intersected_with_Constraint_Itemsets)
  - [Tran, Anh & Truong, Tin & Le, Bac. (2014). Structures of frequent itemsets and classifying structures of association rule set by order relations. International Journal of Intelligent Information and Database Systems. 8. 295-323. 10.1504/IJIIDS.2014.068339.](https://www.researchgate.net/publication/274565606_Structures_of_frequent_itemsets_and_classifying_structures_of_association_rule_set_by_order_relations) 
  - [Chandanan, A.K. & Shukla, Dr. Manoj. (2015). Removal of Duplicate Rules for Association Rule Mining from Multilevel Dataset. Procedia Computer Science. 45. 10.1016/j.procs.2015.03.106.](https://www.researchgate.net/publication/274096294_Removal_of_Duplicate_Rules_for_Association_Rule_Mining_from_Multilevel_Dataset)
  - [Tran, Anh & Truong, Tin & Le, Bac. (2017). Efficiently mining association rules based on maximum single constraints. Vietnam Journal of Computer Science. 4. 1-17. 10.1007/s40595-017-0096-2. ](https://www.researchgate.net/publication/317378892_Efficiently_mining_association_rules_based_on_maximum_single_constraints)
  - [Bastide, Yves & Pasquier, Nicolas & Taouil, Rafik & Stumme, Gerd & Lakhal, Lotfi. (2000). Mining Minimal Non-redundant Association Rules Using Frequent Closed Itemsets. Lecture Notes in Computer Science. 10.1007/3-540-44957-4_65. ](https://www.researchgate.net/publication/36410611)
  - [Tran, Anh & Truong, Tin & Le, Bac. (2014). Simultaneous mining of frequent closed itemsets and their generators: Foundation and algorithm. Engineering Applications of Artificial Intelligence. 36C. 64-80. 10.1016/j.engappai.2014.07.004. ](https://www.researchgate.net/publication/264561134_Simultaneous_mining_of_frequent_closed_itemsets_and_their_generators_Foundation_and_algorithm?ev=publicSearchHeader&_sg=qSNhhkr1co_Kssm8QNsY4XVnSWHsUQsNCZ5SeTXmveWOb53n6BaJKdbIT4lKCSjsALYGSD7Pqa1mLTI)
  - [Tran, Anh & Truong, Tin & Le, Bac. (2014). Structures of frequent itemsets and classifying structures of association rule set by order relations. International Journal of Intelligent Information and Database Systems. 8. 295-323. 10.1504/IJIIDS.2014.068339. ](https://www.researchgate.net/publication/274565606_Structures_of_frequent_itemsets_and_classifying_structures_of_association_rule_set_by_order_relations)