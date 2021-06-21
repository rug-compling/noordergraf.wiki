## Sites

 * [Noordergraf](https://erfgoedpartners.nl/sites/noordergraf/)
 * [TombReader](https://www.let.rug.nl/bos/tombreader/)
     * [kaart](https://www.google.com/maps/d/u/0/edit?mid=1BVs6nCUi24pEckPhS4sjfykFVUINrtz0&usp=sharing)
 * [AlleGroningers](https://www.allegroningers.nl/)
 * [Groninger gedenkwaardigheden](http://www.redmeralma.nl/gedenkwaardigheden.htm)
 * [Stichting Dodenakkers](https://www.dodenakkers.nl/)
 * [Graftombe.nl](https://www.graftombe.nl/)
 * [Begraafplaatsenonline](https://www.begraafplaatsenonline.nl/)
 * [Online Begraafplaatsen](https://www.online-begraafplaatsen.nl/)
 * [Uitvaart-adresgids](https://www.uitvaart-adresgids.nl/)
 * [Gedenk-cultuur](https://gedenk-cultuur.nl/)
 * [Cuperus gedenken](https://www.cuperusgedenken.nl/)
 * [Rijksmonumenten](https://rijksmonumenten.nl/)

## Data-formaten

 * [Turtle](https://www.w3.org/TR/turtle/)
 * [Penman](https://penman.readthedocs.io/)
 * [semantic web](https://en.wikipedia.org/wiki/Semantic_Web)
     * [OWL 2 Web Ontology Language](https://www.w3.org/TR/owl2-overview/)
     * [Semantic MediaWiki](https://www.semantic-mediawiki.org/wiki/Semantic_MediaWiki)


## Gestandaardiseerde data

 * [schema.org](https://schema.org/)
 * [WordNet](https://wordnet.princeton.edu/)
 * [geonames](http://www.geonames.org/)
 * [openstreetmap](https://www.openstreetmap.org/)
 * [wikidata](https://www.wikidata.org/)
 * [hisco](https://iisg.amsterdam/nl/data/datawebsites/history-of-work)
 * [iconclass](http://www.iconclass.org/)
 * [cidoc-crm](http://www.cidoc-crm.org/)
 * [icd-10](https://www.nictiz.nl/standaarden/icd-10/)

## Databases

 * zoektaal: [SPARQL](https://www.w3.org/TR/sparql11-query/)
     * [AllegroGraph](https://allegrograph.com/)
         * gebruiksvriendelijk
         * free license of 5,000,000 triples; no-expiration
         * [documentatie](https://franz.com/agraph/support/documentation/current/agraph-introduction.html)
     * [Blazegraph](https://blazegraph.com/)
         * geen limiet
         * web-interface minder handig dan van AllegroGraph
     * [GraphDB](https://www.ontotext.com/products/graphdb/)
         * oké?
         * web-interface minder handig dan van AllegroGraph
     * [NitroBase](https://nitrosbase.com/)
         * ??
     * [Oracle Database](https://www.oracle.com/database/technologies/)
         * installatie mislukt
     * [Redland RDF Libraries](https://librdf.org/)
         * om zelf applicaties mee te maken
         * zit in Debian
         * met kleinde demo-app, `rdfproc`, zie beneden
     * [Virtuoso](http://vos.openlinksw.com/owiki/wiki/VOS)
         * zeer geavanceerd
         * zit in Debian (niet de nieuwste)
         * zeer moeilijk in gebruik
         * slechte documentatie
         
### rdfproc

Gebruik, voorbeeld:

```
rdfproc database parse vb.ttl turtle
ls -l database*
```

```
rdfproc database query sparql - '
  PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
  PREFIX : <https://noordergraf.rug.nl/pred/>
  PREFIX t: <https://noordergraf.rug.nl/type/>
  SELECT ?nam ?gen ?dob ?bname ?dod ?dname {
    ?a rdf:type t:person.n.01 .
    ?a :nam ?nam .
    OPTIONAL { ?a rdf:type ?gen FILTER ( ?gen != t:person.n.01 ) }
    OPTIONAL { ?a :dob ?dob }
    OPTIONAL { ?a :dod ?dod }
    OPTIONAL { ?a :pob ?pob . ?pob :placename ?bname }
    OPTIONAL { ?a :pod ?pod . ?pod :placename ?dname }
  }
  ORDER BY ?nam
'
```
