Cette page a pour but d'expliquer et d'expliciter les différents objets et leurs relations qui sont représentés dans le [modèle conceptuel](https://github.com/AliaBrah/militants_droit_femmes/blob/main/Essai_modele.drawio). Les objets sont ordonnés selon leur typologie, c'est à dire si ce sont des _persistent item_ ou des _temporal entity_. Ensuite les relations entre les objets sont explicitées.
# **Persistent item**
## Personne
Les individus de l'espèce humaine.
### Propriétés
Les propriétés de cet objet sont les suivantes: nom, prénom, statut matrimonial et le genre.
## Métier
Une profession caractérisée par une spécificité exigeant un apprentissage, de l'expérience.
### Propriétés
Les propriétés de cet objet sont les suivantes: nom, définition.
## Organisation ou association politique
Un groupe existant indépendamment de l'État, organisé pour poursuivre un but ou un intérêt commun de nature politique, auquel la majorité des membres ont adhéré librement.
### Propriétés
Les propriétés de cet objet sont les suivantes: nom, année de création, thème, définition.
## Rôle
La fonction remplie par quelqu'un dans une organisation ou association politique.
### Propriétés
La propriété de cet objet est la suivante: nom.
## Pays
Un territoire d'une nation délimité par des frontières et constituant une entité géographique 
### Propriétés
Les propriétés de cet objet sont les suivantes: nom, continent, zone géographique.
## Militantisme
Agir, combattre pour ou contre quelqu'un, quelque chose.
### Propriétés
La propriété de cet objet est la suivante: thème.
## Type de militantisme
Désigne le médium utilisé pour militer, exemple: journal, livre,...
### Propriétés
La propriété de cet objet est la suivante: nom.
## Discipline
Branche de la connaissance pouvant donner matière à un enseignement.
### Propriétés
La propriété de cet objet est la suivante: nom.
## Établissement scolaire ou académique
Branche de la connaissance pouvant donner matière à un enseignement.
### Propriétés
La propriété de cet objet est la suivante: nom.
## Degré d'études
Grade, conféré par un diplôme national de l'enseignement.
### Propriétés
La propriété de cet objet est la suivante: nom.

Activité militante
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

Formation professionnelle
Le processus par lequel, on apprend les connaissances nécessaires à l'exercice d'une activité (_persistent item_).
## Propriétés
les propriétés de cet objet sont les suivantes: type (_religieuse_,_universitaire_,...), nom de l'établissement (_où s'est déroulé la formation_), discipline, degré (_degré jusqu'auquel la formation a été effectuée_).
## Relations
* Une formation professionnelle est localisée dans un seul **Pays**.

## Relations
* Une organisation ou association politique peut être localisée dans un ou plusieurs **Pays**.