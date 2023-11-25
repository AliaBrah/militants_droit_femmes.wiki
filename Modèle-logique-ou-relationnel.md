# Conceptualisation des relations selon le modèle conceptuel
Cette page a pour but de conceptualiser la [base de données](https://github.com/AliaBrah/militants_droit_femmes/blob/main/militant.db) 
* personne(_pk_personne_, nom, prenom, statut_matrimonial, genre, **fk_naissance**)
* metier(_pk_metier_, nom, definition)
* pays(_pk_pays_, nom, continent, zone geographique)
* organisation et association politique(_pk_organisation_, nom, année_de_creation, thème, définition, **fk_pays**)
* naissance(_pk_naissance_, date, **fk_pays**)
* formation professionnelle(_pk_formation_, type, nom_de_l'etablissement, discipline, degré, **fk_pays**)
* activite_militante(_pk_activite_, theme, canal_d'expression, **fk_organisation**)
* poursuite(_fk_poursuite_, **fk_personne**, **fk_formation**, **fk_organisation**, annee_de_debut, annee_de_fin)
* relation_metier_personne(_pk_relation_mp_,**fk_personne**, **fk_metier**)
* relation_activite_militante_organisation(_pk_relation_ao_,**fk_personne**,**fk_activite**,**fk_poursuite**)# 