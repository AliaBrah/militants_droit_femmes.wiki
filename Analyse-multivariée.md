Cette page a pour but de démontrer les profil types des militant.es, cela grâce à l'analyse multivariée. Le carnet python de cette analyse se trouve [ici](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/occupation_analyse_multivariee.ipynb).

## Choix méthodologiques et des données
![effectif par génération](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/effectif_25.jpg)
Afin de garder une cohérence et en vue des effectifs restreints pour le XIXe siècle, nous allons appliquer l'analyse multivariée sur la population qui a vécu lors du XXe siècle, c'est-à-dire les personnes nées entre 1891 et 1999.
De plus, nous avons exclu certaines modalités qui sont les moins fréquentes. Celles-ci sont les suivantes:
* Pour le métier principal _d2_, nous avons mis de côté les modalités "féministe" et "religieuse_ses".
* Pour l'occupation secondaire _d3_, nous avons mis de côté les profil où il n'y a pas d'occupation et la modalité "santé".
## Résultats

per_25     origine_geo  o1               o2               o3             
1966-1990  Asie         d1_acti_humains  d2_ecrivain_ne   d3_ecrivain_ne     81
1941-1965  Europe       d1_acti_humains  d2_ecrivain_ne   d3_ecrivain_ne     80
                        d1_acti_LGBT     d2_ecrivain_ne   d3_ecrivain_ne     76
1966-1990  Europe       d1_acti_humains  d2_ecrivain_ne   d3_ecrivain_ne     63
1916-1940  Europe       d1_acti_humains  d2_ecrivain_ne   d3_ecrivain_ne     62
1941-1965  Europe       d1_acti_femmes   d2_ecrivain_ne   d3_ecrivain_ne     57
           Asie         d1_acti_humains  d2_ecrivain_ne   d3_ecrivain_ne     52
1966-1990  Europe       d1_acti_LGBT     d2_ecrivain_ne   d3_ecrivain_ne     48
                        d1_acti_femmes   d2_ecrivain_ne   d3_ecrivain_ne     48
1941-1965  Europe       d1_acti_femmes   d2_enseignement  d3_enseignement    45
dtype: int64
* **Profils les plus fréquents**: une personne originaire d'Asie, née entre 1966 et 1990 qui milite pour plus de droits humains et qui a comme activité d'être écrivain.ne.
* **Profils les plus fréquents**: une personne originaire d'Europe, née entre 1941 et 1965 qui milite pour plus de droits humains et qui a comme activité d'être écrivain.ne.

En général nous pouvons dire que le militantisme pour la cause des droits humains, des femmes et des LGBTQIA+ et lié avec une activité d'écriture et ou d'enseignement au niveau scolaire ou universitaire.

* **Profils éloignés de la moyenne**: une personne originaire d'Afrique, née entre 1991 et 2015 qui milite pour le climat et qui a comme activité d'être un scientifique spécialiste en sciences expérimtentale.

Nous pouvons souligner que ce profil est éloigné car il y a beaucoup moins de militants pour le climat, de personnes originaire d'Afrique, ayant une formation universitaire dans les sciences expérimentales et nées après 1991. Il est donc normal que les profils qui combinent toutes ces modalités ressortent comme étant très éloignées de la moyenne.
Cependant ce qui peut-être intéressant c'est que nous pouvons faire une hypothèse quant au profil type de la personne qui milite pour le climat. Elle serait plutôt jeune c'est-à-dire née après 1980, venant du Sud global, notamment de l'Amérique du Sud ou de l'Afrique et ayant eu une formation universitaire formant à un savoir très précis sur le fonctionnement climatique.