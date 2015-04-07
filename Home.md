# Features
* Matériel
* Gestion des menus alimentaire
* Covoiturage
* Autour de mon camp
  * Cartographie
  * OpenData
* Création de cartes topographiques
* Outil de question réponse (http://www.quora.com/What-are-some-open-source-question-answer-applications-like-Quora) https://en.wikipedia.org/wiki/List_of_question-and-answer_websites  https://en.wikipedia.org/wiki/Knowledge_base
* Outil de covoiturage

# User stories

## Matériel

* Liste du matériel dans le local
* État des tentes, du matériel de campisme et de cuisine
## Gestion des menus
* Ajouter une recette que l'on peut partager ou non
* Enregistrer une recette sur un seul repas dans un menu de camp
* Enregistrer une recette sur plusieurs repas dans un menu de camp
* Visualiser une liste de recette
* Renseigner ses informations d'unité
* Imprimer une liste de course
* Fixer les jours de course et donner une liste de course avant le départ en camp

## Covoiturage

## Autour de mon camp

## Création de cartes topographiques

# Solutions techniques envisagées
* CouchDB et base de données NoSQL
* ElasticSearch, Kibana + http://www.quora.com/Is-Elasticsearch-more-performant-over-a-SQL-Server-DB-or-a-NoSql-Db
* dump des base de données d'OpenFoodFacts
* dump des wikibooks
  * http://www.quora.com/Does-Wikipedia-allow-web-scraping-of-its-contents-by-bots
  * http://www.quora.com/How-do-I-extract-data-from-tables-on-Wikipedia
  * http://blog.ouseful.info/2008/10/14/data-scraping-wikipedia-with-google-spreadsheets/
  * http://www.quora.com/What-is-the-difference-between-crawling-parsing-and-scraping
  * http://www.quora.com/How-can-one-web-scrape-a-list-of-Wikipedia-articles-for-further-processing-preferably-with-metadata-if-possible
  * http://www.quora.com/Web-Scraping/How-can-I-pull-information-from-Wikipedia-on-a-regularly-updated-basis-to-use-on-my-website
* Récupération de data OpenData
* Python django (lqdn et regards citoyens)
* http://fr.wikipedia.org/wiki/Zope & http://www.zope.org/
* http://fr.wikipedia.org/wiki/Plone & http://en.wikipedia.org/wiki/Plone_%28software%29
* http://en.wikipedia.org/wiki/Django-cms
* http://en.wikipedia.org/wiki/MoinMoin
* http://en.wikipedia.org/wiki/Odoo
# Ressources utiles

## data.gouv.fr
* Coordonnées des médecins
* Coordonnées DDJS
* Coordonnées secours
* Autorisation de faire du feu
* Evacuation des Déchets
* Eau

## OpenFoodFacts
* Liste exhaustive d'ingrédients
* Allergie alimentaire

## Contacts

### Autorités
* DDJS d’accueil
* Gendarmerie
* Mairie
* Territoire d’accueil
* DDJS d’origine
* Territoire d’origine
* Consulat
* Commissaire international du pays
* Partenaire local

### Secours
* Pompiers
* SAMU
* Médecin 1
* Médecin 2
* Hôpital
* Centre antipoison
* Pharmacie
* Dentiste

### Commerces
* Supermarché 1
* Supermarché 2
* Boulangerie
* Epicerie
* Boucherie

### Contacts utiles
* Paroisse
* Scierie
* Syndicat d’initiatives
* ONF
* Presse locale
* Service Météo
* Taxi
* Ambulance