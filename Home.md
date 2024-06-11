# Le champ des militant.e.s pour le droit des femmes
## But du projet
Ce projet a pour but d'analyser le profil des personnes militant pour le droit des femmes. C'est-à-dire que cette recherche à comme objectif de questionner l'existence d'une potentielle corrélation entre le niveau de formation et l'engagement des militant.e.s. Pour ce faire, un système d'informations est mis en place afin d'expliciter au mieux le processus de la recherche.

## Système d'information
### Phase exploratoire
* [Problématique de la recherche](https://github.com/AliaBrah/militants_droit_femmes/wiki/Problématique-de-la-recherche)
* [Listes des militant.e.s pour le droit des femmes](https://github.com/AliaBrah/militants_droit_femmes/wiki/Listes-des-militant.e.s-pour-le-droit-des-femmes)
* [Catalogue des informations](https://github.com/AliaBrah/militants_droit_femmes/wiki/Catalogue-des-informations)

### Création de la base de données
* [Commentaires du Modèle conceptuel (MDC)](https://github.com/AliaBrah/militants_droit_femmes/wiki/Commentaires-du-Modèle-conceptuel-(MCD))
* [Modèle logique ou relationnel](https://github.com/AliaBrah/militants_droit_femmes/wiki/Modèle-logique-ou-relationnel)

### Récupération de données et analyse de la base de données
* [Requêtes SQL](https://github.com/AliaBrah/militants_droit_femmes/wiki/Requêtes-SQL)
* [Requêtes SPARQL](https://github.com/AliaBrah/militants_droit_femmes/wiki/Requêtes-SPARQL)
* [Créer un graphique](https://github.com/AliaBrah/militants_droit_femmes/wiki/Créer-un-graphique-qui-représente-par-tranche-de-50-ans-les-personnes-militant.e.s-entre-1500-et-2001)

# Les militant.es pour les droits de l'homme, des femmes, des LGBTQIA+ et pour le climat
## But du projet
Ce projet est une extension du projet ci-dessus. Nous avions commencé par une analyse très restreinte des personnes militant pour le droit des femmes. Cette population, pour des besoins méthodologiques a été élargie à différents types de militantisme. Cela dans le but d'y appliquer une analyse de statistiques descriptives afin de pouvoir rendre visibles à un niveau mondial le profil (métier, origines, réseaux,...) des militant.es.

## Questions de la recherche
Cette recherche a pour but de répondre aux questions suivantes: 
* Existe-t-il un profil type de militant.es ?
* Existe-t-il une disparité entre les genres dans les profils des militant.es et si oui comment celle-ci évolue-t-elle ?
* Existe-t-il des profils différents par rapport à la cause pour laquelle l'on milite ?
* Existe-t-il des réseaux de militant.es et peut-on faire ressortir certaines personnes qui font le lien entre les différents réseaux ?

## Récupération de données et nettoyage des données
Notre analyse porte sur une population d'environ 6000 personnes, qui sont nées entre 1816 et 1999 et venant du monde entier. Les données ont été extraites de Wikidata grâce à des requêtes SPARQL et elles ont été nettoyées grâce à des requêtes SQL sur une base de données:

* [Requêtes SPARQL sur Wikidata pour la population des militant.es](https://github.com/AliaBrah/militants_droit_femmes/wiki/Requêtes-Wikidata-semestre-2)
* [Base de données](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/base_donnee/S_2_militant.db)

## Analyses
Pour répondre aux différentes questions, nous nous appuyons sur différentes méthodes d'analyse de données: statistiques descriptives, analyse spatiale et analyse de réseaux:
* [Analyse de la distribution temporelle et géographique du genre](https://github.com/AliaBrah/militants_droit_femmes/wiki/Analyse-sur-la-distribution-temporelle-et-géographique-du-genre)
* [Analyse multivariée](https://github.com/AliaBrah/militants_droit_femmes/wiki/Analyse-multivariée)
* [Analyse de réseaux](https://github.com/AliaBrah/militants_droit_femmes/wiki/Analyse-de-réseaux)
* [Analyse de distribution spatiale](https://github.com/AliaBrah/militants_droit_femmes/wiki/Analyse-de-distribution-spatiale)