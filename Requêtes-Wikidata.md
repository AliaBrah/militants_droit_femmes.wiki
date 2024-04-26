# Militants et militantes pour le droit des femmes du 19ème et 20ème siècle

    SELECT DISTINCT ?item ?itemLabel ?year ?birthDate
    WHERE {
    {
      {?item  wdt:P106 wd:Q28692502} # militant.e.s pour le droit des femmes
    }  
    ?item wdt:P31 wd:Q5;  # Any instance of a human.
          wdt:P569 ?birthDate.
    BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
    FILTER(xsd:integer(?year) > 1815 && xsd:integer(?year) < 2000)

    SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
    }  
    ORDER BY ?year 
On obtient 2538 résultats

# Lister les propriétés disponibles avec effectifs
    SELECT ?p ?propLabel ?eff
    WHERE {
    {
    SELECT ?p  (count(*) as ?eff)
     WHERE {
      {?item  wdt:P106 wd:Q28692502} 
     ?item wdt:P31 wd:Q5; # Any instance of a human.
            wdt:P569 ?birthDate.
     ?item  ?p ?o.
     BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
     FILTER(xsd:integer(?year) > 1815 && xsd:integer(?year) < 2000)
     }
    GROUP BY ?p 

    }
    ?prop wikibase:directClaim ?p .

    SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } 
    }  
    ORDER BY DESC(?eff)
Voici la [table en CSV](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/fichier_CSV/effectif_proprietes_militant_wiki_import.csv) des propriétés de la populations de militant.e.s pour le droit des femmes.
# Requête pour la table personne de la base de donnée (propriétés des personnes année de naissance et genre)
    SELECT DISTINCT ?item ?itemLabel ?year ?genreLabel
    WHERE {
    {
    SELECT ?item ?year ?genre
    WHERE {
    {?item  wdt:P106 wd:Q28692502} 
    ?item wdt:P31 wd:Q5; # Any instance of a human.
    wdt:P569 ?birthDate.
    ?item wdt:P21 ?genre.
    BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
    FILTER(xsd:integer(?year) > 1815 && xsd:integer(?year) < 2000)
    }

    }

    SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } 
    }  
    ORDER BY ?year
Voici la [table en CSV](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/fichier_CSV/personne_wiki_import.csv) de cette requête. **Cette table a été importée dans [la base de données](https://github.com/AliaBrah/militants_droit_femmes/tree/main/S_2/base_donnee).**
# Requête pour lister les occupations et le nombre de personnes par occupations des militant.e.s pour le droit des femmes.
    SELECT DISTINCT ?occupation ?eff ?occupationLabel ?occupationDescription
    WHERE {
    {
    SELECT ?occupation (count(*) as ?eff)
    WHERE {
    {?item  wdt:P106 wd:Q28692502} 
     ?item wdt:P31 wd:Q5; # Any instance of a human.
          wdt:P569 ?birthDate.
     ?item  wdt:P106 ?occupation.
     BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
     FILTER(xsd:integer(?year) > 1815 && xsd:integer(?year) < 2000)
     }
    GROUP BY ?occupation
    }
    SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } 
    }  
    ORDER BY DESC(?eff)
# Requête pour faire une table des occupations pour la base de donnée
    SELECT DISTINCT ?occupation ?occupationLabel ?occupationDescription
    WHERE {
    {
    SELECT ?item ?year ?occupation
    WHERE {
    {?item  wdt:P106 wd:Q28692502} 
    ?item wdt:P31 wd:Q5; # Any instance of a human.
        wdt:P569 ?birthDate.
    ?item  wdt:P106 ?occupation.
    BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
    FILTER(xsd:integer(?year) > 1815 && xsd:integer(?year) < 2000)
    }

    }

    SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } 
    }  
    ORDER BY DESC(?eff)
Voici la [table en CSV](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/fichier_CSV/occupation_wiki_import.csv) de cette requête. **Cette table a été importée dans [la base de données](https://github.com/AliaBrah/militants_droit_femmes/tree/main/S_2/base_donnee).**

# Requête lister les personnes et leurs occupations
    SELECT DISTINCT ?item ?itemLabel ?occupation ?occupationLabel
    WHERE {
    {
    SELECT ?item ?year ?occupation
    WHERE {
    {?item  wdt:P106 wd:Q28692502} 
    ?item wdt:P31 wd:Q5; # Any instance of a human.
    wdt:P569 ?birthDate.
    ?item  wdt:P106 ?occupation.
    BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
    FILTER(xsd:integer(?year) > 1815 && xsd:integer(?year) < 2000)
    }
    }

    SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } 
    }  
    ORDER BY ?year
Voici la [table en CSV](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/fichier_CSV/personne_occupations_wiki_import.csv) juste avec le label de l'occupation sans sa "clé primaire"
# Requête pour faire une table pour la base de donnée qui lie les personnes et leurs occupations
    SELECT ?item ?itemLabel ?year ?occupation ?occupationLabel
    WHERE {
    {
    SELECT ?item ?year ?occupation
     WHERE {
    {?item  wdt:P106 wd:Q28692502} 
    ?item wdt:P31 wd:Q5; # Any instance of a human.
        wdt:P569 ?birthDate.
    ?item  wdt:P106 ?occupation.
    BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
    FILTER(xsd:integer(?year) > 1815 && xsd:integer(?year) < 2000)
    }
    }

    SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } 
    }  
    ORDER BY ?year
Voici la [table en CSV](https://github.com/AliaBrah/militants_droit_femmes/blob/main/S_2/fichier_CSV/liaison_personne_occupation_wiki_import.csv) de cette requête. **Cette table a été importée dans [la base de données](https://github.com/AliaBrah/militants_droit_femmes/tree/main/S_2/base_donnee).**

# Requête pour faire une table pour la base de donnée qui lie les personnes et leurs nationalités
    SELECT DISTINCT ?item ?itemLabel ?year ?nationalite ?nationaliteLabel
    WHERE {
     {
     SELECT ?item ?year ?nationalite
     WHERE {
      {?item  wdt:P106 wd:Q28692502} 
      ?item wdt:P31 wd:Q5; # Any instance of a human.
      wdt:P569 ?birthDate.
      ?item  wdt:P27 ?nationalite.
      BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
      FILTER(xsd:integer(?year) > 1815 && xsd:integer(?year) < 2000)
     }
    }

    SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } 
    }  
    ORDER BY ?year

Le problème rencontré ici est qu'il y a plus de personne que dans l'échantillon de personnes que nous avons choisi