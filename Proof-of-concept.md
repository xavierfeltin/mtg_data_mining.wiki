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
| Black | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Blue | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Green | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Red | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| White | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| No Color | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Blue | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Green | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Red | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black White | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Blue Green | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Blue Red | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Blue White | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Green Red | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Green White | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Red White | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Blue Green | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Blue Red | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Blue White | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Green Red | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Green White | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Red White | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Blue Green Red | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Blue Green White | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Blue Red White | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Green Red White | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Blue Green Red | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Blue Green White | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Green Red White | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Blue Green Red white | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Black Blue Green Red White | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |