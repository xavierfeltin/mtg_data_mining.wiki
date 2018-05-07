# [Recommendation system](https://github.com/xavierfeltin/mtg_data_mining/wiki/Recommendation-system) and [Magic the gathering](https://github.com/xavierfeltin/mtg_data_mining/wiki/Magic-the-gathering)
## Why this project ?
I am learning [data mining](https://en.wikipedia.org/wiki/Data_mining) approaches. To practice and to have some fun, I decided to apply them to the card based game Magic the gathering. The objective is to realize a recommendation engine for helping users to build their card decks.

## How recommendations can be of use in Magic environment
Since 1993, this game has published around 19 000 cards across different editions. This game is played by thousands of players and a lot of tournaments are occuring on a regularly basis.

A deck is built based on the different characteristics of the cards available to the player. A player is looking for selecting 60 cards that have synergies between them in order to build interesting combinations during games.

The process of building a deck asks from the player to know the game mechanics and a lot of cards. Recommendation systems may have a role to play in this context. One idea is to build an engine to suggest cards to the player based on cards usually played with the cards that he has selected.

## Which recommendations are we talking about ?
Recommendations can come from different approaches. Recommendations can be based on different information (previous visits, item ratings, ...) and can be processed by different algorithms. All approaches and data may be not meaningful for a particular context.

In this project, the recommendations are based mainly on two information: 
  - The content of the card
  - If a card appears in a deck

The following algorithms were implemented to try getting interesting card recommendations:
  - [Language Semantic Analysis](https://github.com/xavierfeltin/mtg_data_mining/wiki/Language-Semantic-Analysis) approach using the card's content
  - [Association Rules](https://github.com/xavierfeltin/mtg_data_mining/wiki/Association-Rules) and [Collaborative Filtering](https://github.com/xavierfeltin/mtg_data_mining/wiki/Collaborative-Filtering) using the frequency of apparition of a card with other cards