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

### donne moi tous les objets dont parle la liste
select ?o
where {
<http://dbpedia.org/resource/List_of_women's_rights_activists> <http://dbpedia.org/ontology/wikiPageWikiLink> ?o
}