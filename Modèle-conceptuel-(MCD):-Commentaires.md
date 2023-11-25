Cette page a pour but d'expliquer et d'expliciter les différents objets et leur relations qui sont représentés dans le [modèle conceptuel](https://github.com/AliaBrah/militants_droit_femmes/blob/main/Essai_modele.drawio).
# Personne
Les individus de l'espèce humaine (_persistent item_).
## Propriétés
les propriétés de cet objet sont les suivantes: nom, prénom, statut matrimonial.
## Relations
* Une personne est en relation avec un ou plusieurs **Métier**.
* Une personne est en relation avec un ou plusieurs **Activité militante**.
# Métier
Une profession caractérisée par une spécificité exigeant un apprentissage, de l'expérience (_persistent item_).
## Propriétés
les propriétés de cet objet sont les suivantes: nom, définition.
# Formation professionnelle
Le processus par lequel, on apprend les connaissances nécessaires à l'exercice d'une activité (_persistent item_).
## Propriétés
les propriétés de cet objet sont les suivantes: type (_religieuse_,_universitaire_,...), nom de l'établissement (_où s'est déroulé la formation_), discipline, degré (_degré jusqu'auquel la formation a été effectuée_).
## Relations
* Une formation professionnelle est localisée dans un seul **Pays**.
# Organisation ou association politique
Un groupe existant indépendamment de l'État, organisé pour poursuivre un but ou un intérêt commun de nature politique, auquel la majorité des membres ont adhéré librement (_persistent item_).
## Propriétés
les propriétés de cet objet sont les suivantes: nom, année de création, thème, définition.
## Relations
* Une organisation ou association politique peut être localisée dans un ou plusieurs **Pays**.
# Activité militante
La participation d'une manière active à une lutte pour une cause (_persistent item_).
## Propriétés
les propriétés de cet objet sont les suivantes: canal d'expression.
## Relations
* Une activité militante peut être exercée via une seule **Organisation ou association politique**.
# Pays
Un territoire d'une nation délimité par des frontières et constituant une entité géographique (_persistent item_).
# Parent
Les deux personnes qui ont engendré ou adopté un ou plusieurs enfants (_persistent item_).
## Propriétés
les propriétés de cet objet sont les suivantes: nom de la mère, nom du père.
## Relations
* Les parents peuvent avoir aucun ou un seul **Métier**.
# Naissance
Commencement de la vie indépendante pour un être vivant, au sortir de l'organisme maternel (_temporal entity_).
## Propriétés
les propriétés de cet objet sont les suivantes: date.
## Relations
* La Naissance découle d'un seul **Parent**.
* La Naissance est en relation avec plusieurs **Personne**.
* La Naissance est localisée dans un seul **Pays**.
# Poursuite
C'est le fait d'avoir fait telle formation professionnelle ou avoir fait partie de telle organisation ou association politique lors d'une durée déterminée (_temporal entity_).
## Propriétés
les propriétés de cet objet sont les suivantes: année de début, année de fin.
## Relations
* Une **Poursuite** est effectuée par une seule **Personne**, cela soit en lien avec une seule **Formation professionnelle** ou avec une seule ou plusieurs **Organisation ou association politique**.