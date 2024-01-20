# Catalogue des informations
Ce catalogue contient une liste des classes d'objets, ainsi que leurs propriétés et leurs relations. Cette partie a comme but d'expliquer la manière dont nous avons décomposé les informations sur les militant.e.s, afin de pouvoir par la suite construire un Modèle conceptuel (MDC).

Pour avoir un premier échantillons des individus ou instances, il faut se référer aux exemples que contient [ce fichier](https://github.com/AliaBrah/militants_droit_femmes/blob/main/militants_droit_femmes.xlsx). Ce dernier n'est pas exhaustif et il ne représente que le début de nos réflexions. Pour accéder au projet fini, il faut se référer à la page des [commentaires sur le MDC](https://github.com/AliaBrah/militants_droit_femmes/wiki/Commentaires-du-Modèle-conceptuel-(MCD)).

Dans ce fichier:
* Chaque table correspond à une classe (Personne, Formation, Organisation politique,...)
* Les lignes des tables correspondent aux individus
* Les colonnes des tables correspondent aux propriétés des classes
## Objets
Dans le but de déterminer si un type de formation est corrélé avec le militantisme féministe, les objets ci-dessous et leurs propriétés ont été déterminés, afin de les mettre par la suite en relation. Cette partie a pour but de faire une esquisse des classes d'objets qui peuvent être considérées comme immuables dans le temps pour notre analyse.
### Personne
Par "Personne", on entend: les individus de l'espèce humaine.
* Nom
* Prénom
* Date de naissance
* Statut matrimonial
* Genre
### Formation professionnelle
Par "Formation Professionnelle", on entend: le processus par lequel, on apprend les connaissances nécessaires à l'exercice d'une activité.
* Type
* Nom de l'établissement
* Discipline
* Degré

Cet objet n'est pas un objet immuable. En effet, suite à l'évolution de notre conceptualisation des informations, la formation professionnelle est en fait une relation temporelle. C'est-à-dire qu'elle se passe à un moment précis dans le temps.
### Organisation ou association politique
Par "Organisation ou association politique", on entend: un groupe existant indépendamment de l'État, organisé pour poursuivre un but ou un intérêt commun de nature politique, auquel la majorité des membres ont adhéré librement.
* Nom
* Année de création
* Définition
### Pays
Par "Pays", on entend: un territoire d'une nation délimité par des frontières et constituant une entité géographique.
* Nom
* Continent
* Zone géographique
### Métier
Par "Métier", on entend: une profession caractérisée par une spécificité exigeant un apprentissage, de l'expérience.
* Nom
* Définition
### Activité militante
Par "Activité militante", on entend: la participation d'une manière active à une lutte pour une cause.
* Thème
* Manière dont l'activité militante est exprimée

L'activité militante a été difficile à conceptualiser. C'est-à-dire que nous avons dû la décomposer en plusieurs objet pour pouvoir la rendre explicite dans le MDC et la base de données.
# Relations entre objets
## Relations qui se déroulent dans le temps
* Personne fait cette Formation: _Nawal El Saadawi fait une formation en médecine_
* Personne exerce ce Métier: _Simone de Beauvoir exerce le métier d'enseignante_
* Personne fait partie de cette Organisation ou association politique: _Jacqueline Berenstein-Wavre fait partie du Parti socialiste_
* Personne fait cette Formation dans ce Pays: _Nawal El Saadawi fait une formation en médecine en Égypte_
* Personne exerce ce Métier dans ce Pays: _Simone de Beauvoir exerce le métier d'enseignante en France_
* Personne qui a fait cette Formation fait partie de cette Organisation ou association politique: _Nawal El Saadawi a fait une formation en médecine et fait partie de l'Association de la solidarité des femmes arabes_
* Personne a fait cette Formation et exerce ce Métier participe à cette Activité militante: _Idola Saint-Jean a comme degré de formation l'école normale et exerce le métier d'enseignante et milite pour le suffrage féminin_
* Personne a fait cette Formation et exerce ce Métier participe à cette Activité militante via cette Organisation ou association politique: _Jacqueline Berenstein-Wavre a une formation universitaire en sciences sociales et exerce le métier d'enseignante et milite pour le suffrage féminin via le Parti socialiste suisse_

## Relations durables
* Personne est née dans ce Pays: _Idola Saint-Jean est née au Canada_
* Personne est née à cette Date: _Simone de Beauvoir est née le 9 janvier 1908_