# Item-k-nearest-neighbors
ItemKNN directly takes advantage of the work already done on the [collaborative filtering](https://github.com/xavierfeltin/mtg_data_mining/wiki/Collaborative-Filtering) approaches in the first part of this project.

## Approach
First, [ItemKNN](https://github.com/xavierfeltin/mtg_data_mining/blob/master/bibliography/collaborative_filtering/2004_Item_Based_Top_N_Recommendation_Algorithm.pdf) builds a matrix with the rating of the users on the different items of the catalog.

|  | ItemA  | ItemB | ItemC |
| ------------- | ------------- | ------------- |------------- |
| User1  | 0  | 4 | 3 |
| User2 | 1  | 5  | 3 |
| User3 | 2  | 4 | 4 |

From there, it deduces a similarity matrix. It is the same matrix described in the [collaborative filtering](https://github.com/xavierfeltin/mtg_data_mining/wiki/Collaborative-Filtering) page. For each pair of items bought together a similarity score is computed. 

The publication presents different models with variations to compute the similarity between two items (only the cosine distance was used in the first part of this project)

### [Cosine distance](https://en.wikipedia.org/wiki/Cosine_similarity)
This model is based on the direction of the vectors representing the two cards (i and j). The vectors contain 0 if the item has not been rated by an user or the rating score given by the user to this item.

### Conditional Probability-Based Similarity
This model is based on the support of two individual cards (i and j) and the support of the two cards together (ij).
The support of the second card as a coefficient between 0 and 1 to parameter the model. In the publication, this coefficient is set to 0.5.

![Conditional Probability](https://github.com/xavierfeltin/mtg_data_mining/blob/master/resources/wiki/itemknn_equation_conditional_probability.png)

With these two models, two normalization of the data are presented:


## Application to Magic the Gathering

## Models comparison

## Results

## Webography
[Mukund Deshpande and George Karypis. 2004. Item-based top-N recommendation algorithms. ACM Trans. Inf. Syst. 22, 1 (January 2004), 143-177](https://github.com/xavierfeltin/mtg_data_mining/blob/master/bibliography/collaborative_filtering/2004_Item_Based_Top_N_Recommendation_Algorithm.pdf)

[Paired t-tests](www.statstutor.ac.uk/resources/uploaded/paired-t-test.pdf)

[Python for data analysis](http://hamelg.blogspot.com/2015/11/python-for-data-analysis-part-24.html)