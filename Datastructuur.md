## Sets van data, met bijbehorende IRI

IRI = [Internationalized resource identifier](https://nl.wikipedia.org/wiki/Internationalized_resource_identifier)

Prefixen:

 * `<https://noordergraf.rug.nl/place/>` voor plaatsen (dorpen, steden, provincies...), bijvoorbeeld `Garnwerd2755726`
 * `<https://noordergraf.rug.nl/site/>` voor begraafplaatsen, bijvoorbeeld `gr9722SNgroningen`
 * `<https://noordergraf.rug.nl/symbol/>` voor grafsymbolen, bijvoorbeeld `Freemason`
 * `<https://noordergraf.rug.nl/tomb/>` voor graven, bijvoorbeeld `t00013`

Daarbij worden de volgende predicaten en types gebruikt:

 * `<https://noordergraf.rug.nl/ns#>`

## Lijst van gebruikte prefixen

zie: https://github.com/rug-compling/noordergraf/blob/master/data/prefix.ttl

## Graven

TODO: Complete lijst van gebruikte predicaten

Voorbeeld:

```turtle
@prefix t00013: <https://noordergraf.rug.nl/tomb/t00013#> .                                                                                      
                                                                                                                                                 
tomb:t00013                                                                                                                                      
  a :Tomb ;                                                                                                                                      
  :ent t00013:p1, t00013:p2, t00013:p3 ;                                                                                                         
  :image [                                                                                                                                       
    dc:date "2019-09-25T16:48:54"^^xsd:dateTime ;                                                                                                
    dc:license <https://creativecommons.org/publicdomain/zero/1.0/> ;                                                                            
    a :Photo ;
    :file "t00013.jpg" ;
    :geo [
      a geo:Point ;
      geo:lat 53.1901 ;
      geo:long 6.5927
    ] ;
    :nd "+53.1901+006.5927"^^ll:
  ] ;
  :site site:gr9722SNgroningen ;
  :sym [
    a :Frond.n.01
  ] .

t00013:p1
  a :Female ;
  :dob "1895-12-14"^^xsd:date ;
  :dod "1931-06-10"^^xsd:date ;
  :nam "ANJE SMIT" ;
  :pob t00013:c1 ;
  :pod t00013:c2 .

t00013:p2
  a :Female ;
  :dob "1864-03-19"^^xsd:date ;
  :dod "1936-05-11"^^xsd:date ;
  :nam "HELENA REITSMA" ;
  :pob t00013:c1 ;
  :pod t00013:c2 ;
  :rol [
    a :Wife.n.01 ;
    :tgt t00013:p3
  ] .

t00013:p3
  a :Male ;
  :dob "1862-11-11"^^xsd:date ;
  :dod "1948-02-09"^^xsd:date ;
  :nam "BALTUS SMIT" ;
  :pob [
    a :Village.n.02 ;
    :name "SINT-ANNEN" ;
    :place place:SintAnnen2747294
  ] ;
  :pod t00013:c2 .

t00013:c1
  a :Village.n.02 ;
  :name "GARNWERD" ;
  :place place:Garnwerd2755726 .

t00013:c2
  a :City.n.01 ;
  :name "GRONINGEN" ;
  :place place:Groningen2755251 .
```

## Plaatsen

TODO: Complete lijst van gebruikte predicaten

Voorbeeld:

```turtle
place:Garnwerd2755726 a :Place ;
  :placename "Garnwerd" ;
  :geoFeature <https://sws.geonames.org/2755726/> ;
  :geoCode <https://www.geonames.org/ontology#P.PPL> ;
  :geoMap <https://www.geonames.org/2755726/garnwerd.html> ;
  :geo [
    a geo:Point ;
    geo:lat 53.3042 ;
    geo:long 6.4931
  ] ;
  :nd "+53.3042+006.4931"^^ll: .
```

## Begraafplaatsen

TODO: Complete lijst van gebruikte predicaten

Voorbeeld:

```turtle
site:gr9722SNgroningen a :Site ;
  :sitename "Esserveld, Groningen" ;
  :osm <https://www.openstreetmap.org/way/94706315> ;
  :wikidata <https://www.wikidata.org/entity/Q2334369> ;
  :geoFeature <https://sws.geonames.org/6951304/> ;
  :geoMap <https://www.geonames.org/6951304/esserveld.html> ;
  :geoCode <https://www.geonames.org/ontology#S.CMTY> ;
  :address [
    a schema:PostalAddress ;
    schema:streetAddress "Esserweg 22" ;
    schema:addressLocality "Groningen" ;
    schema:addressRegion "Groningen" ;
    schema:addressCountry "NL" ;
    schema:postalCode "9722 SN"
  ] ;
  :geo [
    a geo:Point ;
    geo:lat 53.1906 ;
    geo:long 6.5938
  ] ;
  :nd "+53.1906+006.5938"^^ll: .
```

## Grafsymbolen

TODO

Voorbeeld:

```turtle
symbol:Freemason a rdfs:Class ;
  rdfs:subClassOf :Symbol ;
  rdfs:comment "symbol of the Freemasons"@eng;
  rdfs:comment "symbool van de vrijmetselarij"@nld ;
  :image [
    a :Photo ;
    :file sym:Freemason.png ;
    dc:creator "Olena Panasovska, UA" ,
               <https://thenounproject.com/zzyzz/> ;
    dc:license <https://creativecommons.org/licenses/by/4.0/>
  ] ;
  :part [
    a rdfs:Class ;
    rdfs:subClassOf :SymbolPart ;
    rdfs:comment "drafting instrument used for drawing circles"@eng ;
    rdfs:comment "passer"@nld ;
    :wordnet pwnid:03084637-n
  ] , [
    a rdfs:Class ;
    rdfs:subClassOf :SymbolPart ;
    rdfs:comment "a hand tool consisting of two straight arms at right angles; used to construct or test right angles"@eng ;
    rdfs:comment "winkelhaak"@nld ;
    :wordnet pwnid:04298380-n
  ] .
```