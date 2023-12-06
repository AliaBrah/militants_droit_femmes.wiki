### Donne moi tous les triplets où cet URI est le sujet
select ?p ?o
where {
<http://dbpedia.org/resource/List_of_women's_rights_activists> ?p ?o
}


### donne moi les propriétés lié à cette liste
select ?p (count(*) AS ?effectif)
where {
<http://dbpedia.org/resource/List_of_women's_rights_activists> ?p ?o
}
GROUP BY ?p
ORDER BY DESC (?effectif)

### trouver les propriétés
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
SELECT ?p1 (COUNT(*) as ?eff)
WHERE { 
    {
          {<http://dbpedia.org/resource/List_of_women's_rights_activists> ?p ?o1.}
      UNION
          {dbr:List_of_feminists ?p ?o1.}
      UNION
          {?o1 ?p dbr:feminist.}
    }
?o1 a dbo:Person;
dbp:birthDate | dbo:birthDate ?birthDate;
    ?p1 ?o2.
BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
  }
GROUP BY ?p1
ORDER BY DESC(?eff)

### nombre de la population
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT (COUNT(*) as ?effectif)
WHERE {
  SELECT DISTINCT ?o1 ?birthDate ?birthYear
  WHERE { 
    {
         {<http://dbpedia.org/resource/List_of_women's_rights_activists> ?p ?o1.}
      UNION
          {dbr:List_of_feminists ?p ?o1.}
      UNION
          {?o1 ?p dbr:feminist.}

    }
    ?o1 a dbo:Person;
      dbp:birthDate | dbo:birthDate ?birthDate.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
          }
  }
résultat 713
### liste avec les noms
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
  SELECT DISTINCT ?o1 ?birthDate ?birthYear
  WHERE { 
    {
         {<http://dbpedia.org/resource/List_of_women's_rights_activists> ?p ?o1.}
      UNION
          {dbr:List_of_feminists ?p ?o1.}
      UNION
          {?o1 ?p dbr:feminist.}

    }
    ?o1 a dbo:Person;
      dbp:birthDate | dbo:birthDate ?birthDate.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
          }
ORDER BY ?birthYear

### liste avec les occupations des personnes qui militent pour le droit des femmes.
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT (?o1 AS ?subject_uri) (dbp:occupation as ?property_uri) (STR(?target) AS ?text_value) ('20221211_2' as ?import_metadata)(COUNT(*) AS ?effectif) 
WHERE {
SELECT DISTINCT ?o1 ?target (str(?label) as ?name)
  WHERE { 
    {
         {<http://dbpedia.org/resource/List_of_women's_rights_activists> ?p ?o1.}
      UNION
          {dbr:List_of_feminists ?p ?o1.}
      UNION
          {?o1 ?p dbr:feminist.}

    }
  ?o1 a dbo:Person;
      dbp:birthDate | dbo:birthDate ?birthDate;
      dbp:nationality | dbo:nationality ?nationality;
      dbp:occupation | dbo:occupation ?target.
  ?target rdfs:label ?label.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
          }
ORDER BY ?birthYear
}

### liste personne leur discipline étudiée.
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT (?o1 AS ?subject_uri) (dbp:field as ?property_uri) (?target AS ?object_uri) (?name as ?label) ('20221213_1' as ?import_metadata)
(COUNT(*) AS ?effectif)  
WHERE {
SELECT DISTINCT ?o1 ?target (str(?label) as ?name)
  WHERE { 
    {
         {<http://dbpedia.org/resource/List_of_women's_rights_activists> ?p ?o1.}
      UNION
          {dbr:List_of_feminists ?p ?o1.}
      UNION
          {?o1 ?p dbr:feminist.}

    }
  ?o1 a dbo:Person;
      dbp:birthDate | dbo:birthDate ?birthDate;
      dbp:field | dbp:fields | dbo:academicDiscipline ?target.
  ?target rdfs:label ?label.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
          }
ORDER BY ?birthYear
}

### propriété de l'université 
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT (?o1 AS ?subject_uri) (dbp:field as ?property_uri) (?target AS ?object_uri) (?name as ?label) ('20221213_1' as ?import_metadata)
(COUNT(*) AS ?effectif)  
WHERE {
SELECT DISTINCT ?o1 ?target (str(?label) as ?name)
  WHERE { 
    {
         {<http://dbpedia.org/resource/List_of_women's_rights_activists> ?p ?o1.}
      UNION
          {dbr:List_of_feminists ?p ?o1.}
      UNION
          {?o1 ?p dbr:feminist.}

    }
  ?o1 a dbo:Person;
      dbp:birthDate | dbo:birthDate ?birthDate;
      dbp:field | dbp:fields | dbo:academicDiscipline ?target.
  ?target rdfs:label ?label.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
          }
ORDER BY ?birthYear
}


