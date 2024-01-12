Cette page a pour but d'expliquer et d'expliciter les différents objets et leurs relations qui sont représentés dans le [modèle conceptuel (MDC)](https://github.com/AliaBrah/militants_droit_femmes/commit/47bdc78ea2736b66cffc131b2fd73b49b0da2687). Les objets sont ordonnés selon leur typologie, c'est à dire si ce sont des _persistent item_ ou des _temporal entity_ (cette différence est exprimée par les couleurs utilisées sur le fichier du MCD: les _persistent item_ en vert et les  _temporal entity_ en rose). Ensuite, les relations entre les objets sont explicitées.
# **Persistent item**
## Personne
Les individus de l'espèce humaine.
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, prénom, statut matrimonial et le genre_.
## Métier
Une profession caractérisée par une spécificité exigeant un apprentissage, de l'expérience.
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, définition_.
## Organisation ou association politique
Un groupe existant indépendamment de l'État, organisé pour poursuivre un but ou un intérêt commun de nature politique, auquel la majorité des membres ont adhéré librement.
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, année de création, thème, définition_.
## Rôle
La fonction remplie par quelqu'un dans une organisation ou association politique.
### Propriétés
La propriété de cet objet est la suivante: _nom_.
## Pays
Un territoire d'une nation délimité par des frontières et constituant une entité géographique 
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, continent, zone géographique_.
## Militantisme
Agir, combattre pour ou contre quelqu'un, quelque chose. Dans le cas de cette recherche pour la cause féministe.
### Propriétés
La propriété de cet objet est la suivante: _thème_.
## Type de militantisme
Désigne le médium utilisé pour militer, exemple: journal, livre,...
### Propriétés
La propriété de cet objet est la suivante: _nom_.
## Discipline
Branche de la connaissance pouvant donner matière à un enseignement.
### Propriétés
La propriété de cet objet est la suivante: _nom_.
## Établissement scolaire ou académique
Institution où l'on peut suivre des formations et des enseignements.
### Propriétés
La propriété de cet objet est la suivante: _nom_.
## Degré d'études
Grade, conféré par un diplôme national de l'enseignement.
### Propriétés
La propriété de cet objet est la suivante: _nom_.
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
Cette relation est composée de quatre cardinalités qui partent toutes de l'objet _Naissance_:
* Une _Naissance_ est localisée dans un et un seul _Pays_.
* Une _Naissance_ concerne un ou plusieurs enfants qui est exprimé par l'objet _Personne_.
* Une _Naissance_ concerne un et un seul père qui est exprimé par l'objet _Personne_.
* Une _Naissance_ concerne une et une seule mère qui est exprimé par l'objet _Personne_.
## Poursuite d'un métier par une personne:
Cette relation est composée de deux cardinalités qui partent toutes de l'objet _Pousuite_
* Une _Poursuite_ concerne une et une seule _Personne_.
* Une _Poursuite_ concerne un et un seul _Métier_. Cela signifie que si une personne possède plusieurs métiers, il y aura dans la base de donnée deux lignes.
## Formation professionnelle suivie par une personne:
Cette relation est composée de cinq cardinalités qui partent toutes de l'objet _Formation professionnelle_
* Une _Formation professionnelle_ est poursuivie par une et une seule _Personne_.
* Une _Formation professionnelle_ est poursuivie dans un et un seul _Établissement_.
* Une _Formation professionnelle_ concerne une et une seule _Discipline_.
* Une _Formation professionnelle_ est localisée dans un et un seul _Pays_.
* Une _Formation professionnelle_ est poursuivie jusqu'à un et un seul _Degré_.
## Être membre d'une organisation ou association politique:
Cette relation est composée de trois cardinalités qui partent toutes de l'objet _Membre_
* Être _Membre_ d'une organisation ou association politique concerne une et une seule _Personne_.
* Être _Membre_ d'une organisation ou association politique concerne une et une seule _Organisation ou association politique_.
* Être _Membre_ d'une organisation ou association politique place la personne à un et un seul _Rôle_.
## Prendre part à une activité militante:
Cette relation est composée de trois cardinalités qui partent toutes de l'objet _Activité_
* Une _Activité_ militante est effectuée par une et une seule _Personne_.
* Une _Activité_ militante peut être effectuée via une _Organisation ou association politique_. Cette relation n'est pas nécessaire.
* Une _Activité_ militante est effectuée pour un et un seul _Militantisme_. L'objet _Militantisme_ est en relation avec le _Type de militantisme_, afin d'exprimer le médium par lequel est exprimé le militantisme. Cette relation n'est pas nécessaire.