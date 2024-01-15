Cette page a pour but d'utiliser et d'ordonner les données que l'on a exporté depuis DBPedia grâce aux [requêtes SPARQL](https://github.com/AliaBrah/militants_droit_femmes/wiki/Requêtes-SQL). C'est à dire que nous allons organiser grâce à des requêtes SQL notre liste de personnes militant pour le droit des femmes et leur année de naissance, afin de créer un graphique du nombre de personne nées entre 1500 et 2001 par tranche de 50 ans.

# Requête SQL pour déterminer l'année de naissance la plus ancienne et la plus contemporaine de la liste de militant.e.s sur la table "sparql_militante_date" importée depuis DBPedia
    SELECT MIN(birthYear) min_annee, MAX(birthYear) as max_annee  
    FROM sparql_militante_date smd  ;