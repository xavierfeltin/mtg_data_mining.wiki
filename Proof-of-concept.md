# Proof of concept (POC)
This POC aims to demonstrate the interest of this research around Latent Semantic Analysis and Collaborative Filtering applied to the card game Magic the Gathering.

## Structure of the application
The application is divided into parts the index page and the recommendation page.

### Welcome page (index)
 The welcome page which indexes all the cards available. The user has the possibility to filter by color (black, blue, ...) and type (creature, enchantment, ...). The application offers the possibility to search by card name or a part of the name (ex: "nalaar" to find the cards "Pia Nalaar", "Pia and Kiran Nalaar" and "Chandra Nalaar"). 
![Index page](https://github.com/xavierfeltin/mtg_data_mining/blob/master/resources/wiki/web_visu_index_page.png)

### Recommendation page
The recommendation page containing the recommendations for a card selected from the welcome page (or on the recommendation page). This page displays two kind of recommendations:
  - By text by analysing the content of the cards through the Latent Semantic Analysis approach
  - By item selected in the decks obtained through the Collaborative Filtering approach (and completed with the LSA approach)

The text recommendations are computed from all the cards available in the test set (around 5500 cards).
![Text recommendations](https://github.com/xavierfeltin/mtg_data_mining/blob/master/resources/wiki/web_visu_index_text_recommendation_page.png)

The item recommendations are computed by mode (commander, legacy, ...) and by color of decks since the choices and the strategies made by the players differs greatly depending of these two factors.
![Item recommendations](https://github.com/xavierfeltin/mtg_data_mining/blob/master/resources/wiki/web_visu_index_item_recommendation_page.png)

## Data
### Which data?
The data used to compute the recommendations are coming from:
  - MTGJson ([link](https://mtgjson.com/)): Json containing the description and the different data (mana cost, multiverseid, ...) about all the cards in Magic.
  - MTGDeck ([link](https://mtgdecks.net/)): in partnership with the webmaster sharing for this project 5000 dekcs of each mode (commander, legacy, standard, pauper and vintage).

The cards images used in the web interface are coming from "gatherer.wizards.com". After asking Wizards and reading the fan-content policy, it seems ok to use them in this context (free, non-commercial, fan-content, ...) ([link](http://company.wizards.com/fancontentpolicy)).

### Decks repartitions
The decks are divided as follow:

| Colors  | Commander | Legacy | Pauper | Standard | Vintage |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Black | 117 | Content Cell  | Content Cell  | 99 | Content Cell  |
| Blue | 494 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Green | 407 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Red | 269 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| White | 47 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| No Color | **1** | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Blue | 22 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Green | 103 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Red | 17 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black White | 53 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Blue Green | **7** | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Blue Red | 104 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Blue White | 145 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Green Red | 13 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Green White | 49 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Red White | 23 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Blue Green | 301 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Blue Red | 338 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Blue White | 16 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Green Red | 82 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Green White | 58 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Red White | 340 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Blue Green Red | 168 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Blue Green White | 37 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Blue Red White | 147 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Green Red White | 53  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Blue Green Red | 66 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Blue Green White | 202 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Green Red White | 129 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Blue Green Red white | 57 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Blue Green Red White | 31 | Content Cell  | Content Cell  | Content Cell  | Content Cell  |