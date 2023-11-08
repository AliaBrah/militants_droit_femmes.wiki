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
Par "Personne", on entend: les individus de l'espèce humaine.
* Nom
* Prénom
* Date de naissance
* Statut matrimonial
* Genre
* Cause
### Formation Professionnelle
Par "Formation Professionnelle", on entend: le processus par lequel, on apprend les connaissances nécessaires à l'exercice d'une activité.
Cet objet regroupe 
* Type
* Nom de l'établissement
* Discipline(s)
* Degré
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
* Canal d'expression
### Métier exercé par le père (je pense que je peux représenter cette relation sans en faire un objet mais dans la modélisation du diagramme de classe)
* Nom
* Définition
### Métier exercé par la mère (je pense que je peux représenter cette relation sans en faire un objet mais dans la modélisation du diagramme de classe)
* Nom
* Définition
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
* Personne est née dans Pays: _Idola Saint-Jean est née au Canada_
* Personne est née à Date: _Simone de Beauvoir est née le 9 janvier 1908_
* Personne a un père qui a exercé ce Métier: _Idola Saint-Jean a un père qui a exercé le métier d'avocat_
* Personne a une mère qui a exercé ce Métier: _Jacqueline Berenstein-Wavre a une mère qui a exercé le métier d'infirmière_

# Conceptualisation des relations selon le modèle conceptuel
* personne(_pk_personne_, nom, prenom, statut_matrimonial, genre, **fk_naissance**)
* metier(_pk_metier_, nom, definition)
* pays(_pk_pays_, nom, continent, zone geographique)
* organisation et association politique(_pk_organisation_, nom, année_de_creation, thème, définition, **fk_pays**)
* naissance(_pk_naissance_, date, **fk_pays**)
* formation professionnelle(_pk_formation_, type, nom_de_l'etablissement, discipline, degré, **fk_pays**)
* activite_militante(_pk_activite_, theme, canal_d'expression, **fk_organisation**)
* poursuite(_fk_poursuite_, **fk_personne**, **fk_formation**, **fk_organisation**, annee_de_debut, annee_de_fin)
* relation_metier_personne(_pk_relation_mp_,**fk_personne**, **fk_metier**)
* relation_activite_militante_organisation(_pk_relation_ao_,**fk_personne**,**fk_activite**,**fk_organisation**)