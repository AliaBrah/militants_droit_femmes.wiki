# Catalogue des informations
Ce catalogue contient une liste de classes d'objets, ainsi que leurs propriétés et leurs relations.

Pour les individus ou instances voir les exemples que contient [ce fichier](https://github.com/AliaBrah/militants_droit_femmes/blob/main/militants_droit_femmes.xlsx)

Dans ce fichier:
* Chaque table correspond à une classe (Personne, Formation, Organisation politique, Voie d'expression)
* Les lignes des quatre tables correspondent aux individus
* Les colonnes des trois tables correspondent aux propriétés des classes listées ci-dessous
## Objets

Dans le but de déterminer si un type de formation est corrélé avec le militantisme féministe, les objets ci-dessous et leurs propriétés ont été déterminé, afin de les mettre par la suite en relation. De plus, la voie d'expression des personnes et leur activité au sein d'une organisation politique est mise en relation avec la formation et l'engagement féministe. Cela, dans le but de déterminer si les voies d'expression et l'engagement dans des organisations sont les mêmes ou non par rapport à la formation suivie par les militants.
### Personne
* Nom
* Prénom
* Date de naissance
* Statut matrimonial
* Genre
* Cause
### Formation
* Type de formation
* Nom de l'établissement
* Discipline(s)
* Degré
### Organisation ou association politique
* Nom de l'association
* Année de création
* Thème
### Pays
* Nom
* Continent
* Zone géographique
### Métier
* Nom
* Définition
### Métier exercé par le père (je pense que je peux représenter cette relation sans en faire un objet mais dans la modélisation du diagramme de classe)
* Nom
* Définition
### Métier exercé par la mère (je pense que je peux représenter cette relation sans en faire un objet mais dans la modélisation du diagramme de classe)
* Nom
* Définition
## Relations entre objets
* Personne fait cette formation
* Personne fait partie de cette organisation
* Personne utilise cette voie d'expression
* Personne qui utilise cette voie d'expression a fait cette formation
* Personne qui a fait cette formation fait partie de cette organisation