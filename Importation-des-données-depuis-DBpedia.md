Avec la requête SPARQL suivante, j'obtiens une liste de 236 philosophes politiques, né.e.s après 1801 :

    PREFIX dbr: <http://dbpedia.org/resource/>
    PREFIX dbp: <http://dbpedia.org/property/>
    PREFIX dbo: <http://dbpedia.org/ontology/>
    PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>

    SELECT DISTINCT ?person ?birthYear  (str(?label) as ?name)
    WHERE { ?person dbo:wikiPageWikiLink dbc:Political_philosophers
    {
       
    ?person  dbp:birthDate | dbo:birthDate ?birthDate.

    ?person rdfs:label ?label.
    }

    BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)

    FILTER ( (?birthYear >= 1800   )  && LANG(?label) = 'en') 
        }
    ORDER BY ?person

Voici la liste ainsi obtenue au [format CSV](https://github.com/guidepury/political_philosophers/blob/main/liste_dbpedia_political_philosophers.csv).
