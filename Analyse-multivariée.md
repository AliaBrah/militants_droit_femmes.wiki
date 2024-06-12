Cette page a pour but de démontrer les profils types des militant.es, cela grâce à l'analyse multivariée. Le carnet python de cette analyse se trouve [ici](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/occupation_analyse_multivariee.ipynb).

# Choix méthodologiques et des données
![effectif par génération](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/effectif_25.jpg)
Afin de garder une cohérence et en vue des effectifs restreints pour le XIXe siècle, nous allons appliquer l'analyse multivariée sur la population qui a vécu lors du XXe siècle, c'est-à-dire les personnes nées entre 1891 et 1999.
De plus, nous avons exclu certaines modalités qui sont les moins fréquentes. Celles-ci sont les suivantes:
* Pour le métier principal _d2_, nous avons mis de côté les modalités "féministe" et "religieuse_ses".
* Pour l'occupation secondaire _d3_, nous avons mis de côté les profil où il n'y a pas d'occupation et la modalité "santé".
# Résultats
## Individus proche du profil moyen
![profil_moy](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/profil_moyen.png)
### Combinaisons les plus fréquentes
![combi_freq](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/combinaison_freq.png)

* **Profils les plus fréquents**: une personne originaire d'Asie, née entre 1966 et 1990 qui milite pour plus de droits humains et qui a comme activité d'être écrivain.ne.
* **Profils les plus fréquents**: une personne originaire d'Europe, née entre 1941 et 1965 qui milite pour plus de droits humains et qui a comme activité d'être écrivain.ne.
### Individus moyennement distants du profil moyen
![profil_moy_dist](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/profil_moyen_dist.png)
### Individus très distants du profil moyen
![profil_dist](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/profil_distant.png)

* **Profils éloignés de la moyenne**: une personne originaire d'Afrique, née entre 1991 et 2015 qui milite pour le climat et qui a comme activité d'être un.e scientifique spécialiste en sciences expérimentales.

### Conclusion intermédiaire
En général nous pouvons dire que le militantisme pour la cause des droits humains, des femmes et des LGBTQIA+ est lié avec une activité d'écriture et ou d'enseignement au niveau scolaire ou universitaire.

Les profils éloignés quant à eux combinent toutes les modalités qui sont peut représentées. En effet, il n'y a pas beaucoup de militants pour le climat, de personnes originaires d'Afrique, ayant une formation universitaire dans les sciences expérimentales et nées après 1991. Cela nous pouvons le voir sur l'image suivante:
![modalités_rare](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/modalite_rare.jpg)
 
Il est donc normal que les profils qui combinent toutes ces modalités ressortent comme étant très éloignées de la moyenne.
Cependant ce qui peut être intéressant, c'est que nous pouvons faire une hypothèse quant au profil type de la personne qui milite pour le climat. Elle serait plutôt jeune c'est-à-dire née après 1980, venant du Sud global, notamment de l'Amérique du Sud ou de l'Afrique et ayant eu une formation universitaire formant à un savoir très précis sur le fonctionnement climatique.

### Analyse factorielle
Comme nous pouvons le souligner grâce aux fréquences de chaque axe, nous avons besoin au minimum de quatre plans factorielle pour pouvoir exprimer les variances qui existent dans cette analyse multivariée.
![fréquence cumulée](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/freq_multi.png)
#### Premier plan factoriel: axe 1 et 2
![axe 1 et 2](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/ta_1.png)
![map factorielle](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/map_facto_multi1.png)
![tableau correspondance ](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/tab_1_multi.png)

Ici, nous voyons que le militantisme pour les droits LGBTQIA+ est corrélé avec des origines occidentales. Nous voyons aussi une prépondérance des personnes exerçant le droit. Cela est sûrement dû à un biais dans le code python, car seulement un peu plus de 300 personnes exercent un métier lié au droit.

#### Deuxième plan factoriel: axe 3 et 4
![tab2](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/ta_2.png)
![map facto 2](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/map_facto_multi2.png)
![tableau ](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/tab_2_multi.png)


# Conclusion
L'analyse multivariée a réussi à nous donner une esquisse du profil moyen des militant.es pour les droits humains et droits des femmes, c'est-à-dire le groupe de militant le plus grand. En effet, nous pouvons dire que l'écriture est une des caractéristiques des personnes qui militent pour ces deux causes.
Cependant, à cause d'un problème de nettoyage des données et des difficultés de codage, nous pouvons dire que ce qui est présenté ici à ses limites. Ces dernières sont exprimées par les doublons entre le métier et l'occupation secondaire. 


