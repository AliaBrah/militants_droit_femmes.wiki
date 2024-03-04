# Code qui affiche le nombre de l'effectif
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
     UNION 
     {?o1 ?p dbr:Feminism.}
     }
    ?o1 a dbo:Person;
    dbp:birthDate | dbo:birthDate ?birthDate.
    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
    FILTER( ?birthYear > 1815)
     }
    }