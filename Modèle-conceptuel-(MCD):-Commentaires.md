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
Institution où l'on peut suivre des formations et des enseignements.
### Propriétés
La propriété de cet objet est la suivante: nom.
## Degré d'études
Grade, conféré par un diplôme national de l'enseignement.
### Propriétés
La propriété de cet objet est la suivante: nom.
# **Temporal entity**
Ces objets ont comme propriétés de marquer une relation dans le temps. Ils ont donc tous comme propriétés: année de début et/ou année de fin.
## Naissance
Commencement de la vie indépendante pour un être vivant, au sortir de l'organisme maternel.
## Poursuite
C'est le fait d'avoir exercé tel ou tel métier.
## Formation professionnelle
Le processus par lequel, on apprend les connaissances nécessaires à l'exercice d'une activité.
## Membre
C'est le fait d'être membre de telle organisation ou association politique lors d'une durée déterminée.
## Activité
La participation d'une manière active à une lutte pour une cause.
# Relations entre les objets
Cette partie a pour but d'expliciter les relations entre les différents objets.
## Naissance d'une personne:
Cette relation est composée de quatre cardinalités qui partent toutes de l'objet "Naissance":
* 
