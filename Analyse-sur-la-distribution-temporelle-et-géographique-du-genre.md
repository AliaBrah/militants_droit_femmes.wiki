Cette page a pour but de démontrer la distribution dans le temps des effectifs de militant.es pour le droit des femmes, les droits humains, LGBTQIA+ et le climat. Le but est de mettre en évidence la proportion de militant.es par générations, par genres et par continents.

# Résultats
## Distribution dans le temps
Les résultats sont issus de [ce carnet python](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/distribution%20_naissance_temps.ipynb).
![graphique de distribution dans le temps](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/naissances_distribution_10ans_genre.jpg)

Nous pouvons souligner grâce à ce diagramme en barre qu'il y a une prépondérance des femmes dans la population de militant.es lors du XIXe siècle. Cela évolue lors du XXe siècle, avec une proportion de femmes et d'hommes presque équivalente.  

## Analyse bivariée de la proportion de femmes et d'hommes dans le temps et par continent lors du XXe siècle
Les résultats sont issus de [ce carnet python](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/analyse_genre.ipynb).
### Tableau de contingence de la population totale
![tableau de contingence 19_20](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/tableau_19_20.png)
Ce tableau de contingence permet de démontrer qu'il serait plus intéressant d'effectuer une analyse du XXe siècle, car le XIXe représente peu de personnes et beaucoup de femmes. Il n'y a d'ailleurs aucune personne LGBTQIA+. Nous allons donc utiliser les données à partir de la génération de 1891 en ne prenant pas en compte les personnes LGBTQIA+ comme leur nombre n'est pas suffisant et cela risquerait de biaiser l'analyse.

### Tableau de contingence: Continent, genre et génération XXe siècle
![tableau contingence 3](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/tableau_20.png)
Comme nous pouvons le souligner, nous avons préféré ne pas mettre l'Océanie dans ce tableau de contingence qui sert à générer le diagramme de résidus pondérés qui suit. La raison est la même que pour la population de personnes LGBTQIA+.

#### Calcule du Chi2 et de l'indépendance
Ces calculs ont pour but d'évaluer s'il existe une relations entre les variables ou si celles-ci sont indépendantes.
![Chi2](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/Chi2_variance.png)
* p-value: La valeur de la p-value est en dessous du seuil de 5%, ce qui nous permet de rejeter l'hypothèse nulle, c'est à dire de rejeter l'indépendance entre les variables.
* phi-2: La valeur du phi-2 n'est pas très élevée ce qui exprime, certes un le lien entre les variables, mais sans une grande variance. 
* coefficient de Cramer: La valeur du coefficient de Cramer est plutôt faible, ce qui signifie que la force de relation entre les variables l'est aussi.

#### Diagramme de résidus pondérés: Continent, genre et génération XXe siècle
![diagramme de résidus pondérés](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/genre_periode20_aire_resid_ponderes.jpg)
* Afrique: Nous pouvons observer une évolution des militant.es en Afrique et cela spécialement chez les femmes qui sont peu représentées dans la génération du début du XXe siècle et augmente significativement tout le long de cette période.
* Amérique du Nord: A contrario l’Amérique du nord possède une grande proportion de militant.es au début du siècle et cela se réduit pour les deux genres.
* Amérique du Sud: Pour ce continent, nous pouvons souligner que les militant.es sont majoritairement des femmes. Il faudrait regarder plus précisément si ce sont des militantes féministes. Ce qui correspondrait à une forte mobilisation pour la cause et surtout contre les féminicides.
* Asie : pour l’Asie (qui regroupe tous les pays du Moyen-Orient à l’Asie de l’Est), nous pouvons souligner une augmentation de militant.es depuis la deuxième moitié du XXe siècle et particulièrement chez les hommes.
* Europe: L’Europe quant à elle a apparement un nombre constant de militant.es comme nous voyons que les valeur sont toutes proches de zéro.

### Analyse factorielle
l'Analyse factorielle a pour but d'exprimer ce que nous pouvons voir sur le diagramme de résidus pondérés.
#### Premier plan factoriel
![plan facto 1](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/premier_plan_factoriel1.jpg)
![map1](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/factor_map1.png)
* Analyse dimension 1 (Axe x): Ce qui structure cet axe, qui représente 80 % de la variance est la génération du début du siècle et celle de la fin du siècle. De plus l’Asie et l’Amérique du Nord s’opposent aussi sur cet axe. Cela exprime bien ce que le diagramme de résidus pondérés démontre. C’est à dire une profil de militant du début du siècle qui vient plutôt de l’Occident.
* Analyse dimension 2 (Axe y): Ici nous pouvons voir émerger une différence genrée par rapport aux continents. C’est-à-dire qu’il existe une prépondérance de femmes militantes en Amérique du Sud et en Afrique qui sont plutôt jeunes. Ce qui s’oppose sur cet axe aux hommes originaires d’Europe, les baby boomer et d’Asie nés entre 1966 et 1990.

#### Deuxième plan factoriel
![factoriel2](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/deuxieme_plan_factoriel.png)
![map2](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/carnets/images/factor_map2.png)

* Analyse dimension 2 (Axe x): Ce deuxième plan factoriel confirme ce que nous avons constaté pour le premier. C'est-à-dire que le profil des militant.es en Amérique du Sud et en Afrique est plutôt féminin, comme il est opposé sur l'axe aux hommes. De plus, nous pouvons souligner que l'Occident se trouve au centre et donc nous pouvons dire qu'il existe sûrement une variété de profil occidental et une constance dans le nombre de militant.es.

