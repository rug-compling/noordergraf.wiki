## Sets van data, met bijbehorende IRI

IRI = [Internationalized resource identifier](https://nl.wikipedia.org/wiki/Internationalized_resource_identifier)

Prefixen:

 * `<https://noordergraf.rug.nl/place/>` voor plaatsen (dorpen, steden, provincies...), bijvoorbeeld `Garnwerd2755726`
 * `<https://noordergraf.rug.nl/site/>` voor begraafplaatsen, bijvoorbeeld `gr9722SNgroningen`
 * `<https://noordergraf.rug.nl/tomb/>` voor graven, bijvoorbeeld `t00013`

Daarbij worden de volgende predicaten en types gebruikt:

 * `<https://noordergraf.rug.nl/pred/>` voor predicaten, bijvoorbeeld `dob`
 * `<https://noordergraf.rug.nl/type/>` voor types, bijvoorbeeld `burial_site.n.01`

## Lijst van gebruikte prefixen

```turtle
@prefix :        <https://noordergraf.rug.nl/pred/> .
@prefix t:       <https://noordergraf.rug.nl/type/> .
@prefix place:   <https://noordergraf.rug.nl/place/> .
@prefix site:    <https://noordergraf.rug.nl/site/> .
@prefix tomb:    <https://noordergraf.rug.nl/tomb/> .

@prefix ll: <http://franz.com/ns/allegrograph/5.0/geo/nd#_lat_la_-9.+1_+9.+1_+1.-4_+1.-3_lon_lo_-1.8+2_+1.8+2_+1.-4> .

@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix geo:     <http://www.w3.org/2003/01/geo/wgs84_pos#> .
@prefix gn:      <http://www.geonames.org/ontology#> .
@prefix rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs:    <http://www.w3.org/2000/01/rdf-schema#> .
@prefix schema:  <https://schema.org/> .
@prefix xsd:     <http://www.w3.org/2001/XMLSchema#> .
```

## Graven

TODO: Complete lijst van gebruikte predicaten

Voorbeeld:

```turtle
@prefix t00013: <https://noordergraf.rug.nl/tomb/t00013#> .

tomb:t00013 a t:tombstone.n.01 ;
  :image t00013:im1 ;
  :site site:gr9722SNgroningen ;
  :text "rustplaats / van / anje smit / geb. 14 dec. 1895 / te garnwerd / overl. 10 juni. 1931 / te groningen / en / helena reitsema / geb. 19 maart 1864 / te garnwerd / overl. 11 mei 1936 / te groningen / echtg. van / baltus smit / geb. 11 nov. 1862 / te sint annen / overl. 9 febr. 1948 / te groningen" ;
  :ent t00013:p1 ,
       t00013:p2 ,
       t00013:p3 ;
  :sym t00013:s1 .

t00013:c1 a t:village.n.02 ;
  :place place:Garnwerd2755726 ;
  :name "GARNWERD" .

t00013:c2 a t:city.n.01 ;
  :place place:Groningen2755251 ;
  :name "GRONINGEN" .

t00013:c3 a t:village.n.02 ;
  :place place:SintAnnen2747294 ;
  :name "SINT-ANNEN" .

t00013:p1 a t:female.n.02 ;
  :dob "1895-12-14" ;
  :dod "1931-06-10" ;
  :nam "ANJE SMIT" ;
  :pob t00013:c1 ;
  :pod t00013:c2 .

t00013:p2 a t:female.n.02 ;
  :dob "1864-03-19" ;
  :dod "1936-05-11" ;
  :nam "HELENA REITSMA" ;
  :pob t00013:c1 ;
  :pod t00013:c2 ;
  :rol t00013:r1 .

t00013:p3 a t:male.n.02 ;
  :dob "1862-11-11" ;
  :dod "1948-02-09" ;
  :nam "BALTUS SMIT" ;
  :pob t00013:c3 ;
  :pod t00013:c2 .

t00013:r1 a t:wife.n.01 ;
  :tgt t00013:p3 .

t00013:s1 a t:frond.n.01 .

t00013:im1 a t:photo.n.01 ;
  # dcterms:creator "J. Doe" ;
  dcterms:license <https://creativecommons.org/publicdomain/zero/1.0/> ;
  # dcterms:license <https://creativecommons.org/licenses/by/4.0/> ;
  # dcterms:license <https://creativecommons.org/licenses/by-nc/4.0/> ;
  # dcterms:license <https://creativecommons.org/licenses/by-nc-nd/4.0/> ;
  # dcterms:license <https://creativecommons.org/licenses/by-nc-sa/4.0/> ;
  # dcterms:license <https://creativecommons.org/licenses/by-sa/4.0/> ;
  :file "t00013.jpg" ;
  dcterms:date "2019-09-25T16:48:54"^^xsd:dateTime ;
  :geo [
    a geo:Point ;
    geo:lat 53.1901 ;
    geo:long 6.5927
  ] ;
  :nd "+53.1901+006.5927"^^ll: .
```

## Plaatsen

TODO: Complete lijst van gebruikte predicaten

Voorbeeld:

```turtle
place:Garnwerd2755726 a t:place.n.01 ;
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
site:gr9722SNgroningen a t:burial_site.n.01 ;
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
