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
@prefix :       <https://noordergraf.rug.nl/pred/> .
@prefix t:      <https://noordergraf.rug.nl/type/> .
@prefix place:  <https://noordergraf.rug.nl/place/> .
@prefix site:   <https://noordergraf.rug.nl/site/> .
@prefix tomb:   <https://noordergraf.rug.nl/tomb/> .

@prefix cc:     <https://creativecommons.org/ns#> .
@prefix geo:    <http://www.w3.org/2003/01/geo/wgs84_pos#> .
@prefix gn:     <http://www.geonames.org/ontology#> .
@prefix schema: <https://schema.org/> .
@prefix xsd:    <http://www.w3.org/2001/XMLSchema#> .
```

## Graven

TODO: Complete lijst van gebruikte predicaten

Voorbeeld:

```turtle
tomb:t00013 a t:tombstone.n.01 ;
  :image tomb:t00013.im1 ;
  :site site:gr9722SNgroningen ;
  :text "rustplaats / van / anje smit / geb. 14 dec. 1895 / te garnwerd / overl. 10 juni. 1931 / te groningen / en / helena reitsema / geb. 19 maart 1864 / te garnwerd / overl. 11 mei 1936 / te groningen / echtg. van / baltus smit / geb. 11 nov. 1862 / te sint annen / overl. 9 febr. 1948 / te groningen" ;
  :ent tomb:t00013.p1 ,
       tomb:t00013.p2 ,
       tomb:t00013.p3 ;
  :sym tomb:t00013.s1 .

tomb:t00013.c1 a t:village.n.02 ;
  :geo place:Garnwerd2755726 ;
  :place "GARNWERD" .

tomb:t00013.c2 a t:city.n.01 ;
  :geo place:Groningen2755251 ;
  :place "GRONINGEN" .

tomb:t00013.c3 a t:village.n.02 ;
  :geo place:SintAnnen2747294 ;
  :place "SINT-ANNEN" .

tomb:t00013.p1 a t:person.n.01 ;
  :gender t:female.n.02 ;
  :dob "1895-12-14" ;
  :dod "1931-06-10" ;
  :nam "ANJE SMIT" ;
  :pob tomb:t00013.c1 ;
  :pod tomb:t00013.c2 .

tomb:t00013.p2 a t:person.n.01 ;
  :gender t:female.n.02 ;
  :dob "1864-03-19" ;
  :dod "1936-05-11" ;
  :nam "HELENA REITSMA" ;
  :pob tomb:t00013.c1 ;
  :pod tomb:t00013.c2 ;
  :rol tomb:t00013.r1 .

tomb:t00013.p3 a t:person.n.01 ;
  :gender t:male.n.02 ;
  :dob "1862-11-11" ;
  :dod "1948-02-09" ;
  :nam "BALTUS SMIT" ;
  :pob tomb:t00013.c3 ;
  :pod tomb:t00013.c2 .

tomb:t00013.r1 a t:wife.n.01 ;
  :tgt tomb:t00013.p3 .

tomb:t00013.s1 a t:frond.n.01 .

tomb:t00013.im1 a t:photo.n.01 ;
  # cc:attributionName "J. Doe" ;
  cc:license <https://creativecommons.org/publicdomain/zero/1.0/> ;
  # cc:license <https://creativecommons.org/licenses/by/4.0/> ;
  # cc:license <https://creativecommons.org/licenses/by-nc/4.0/> ;
  # cc:license <https://creativecommons.org/licenses/by-nc-nd/4.0/> ;
  # cc:license <https://creativecommons.org/licenses/by-nc-sa/4.0/> ;
  # cc:license <https://creativecommons.org/licenses/by-sa/4.0/> ;
  :file "t00013.jpg" ;
  :date "2019-09-25T16:48:54"^^xsd:dateTime ;
  geo:lat 53.1901 ;
  geo:long 6.5927 ;
  :nd "+53.1901+006.5927"^^<http://franz.com/ns/allegrograph/5.0/geo/nd#_lat_la_-9.+1_+9.+1_+1.-4_+1.-3_lon_lo_-1.8+2_+1.8+2_+1.-4> .
```

## Plaatsen

TODO: Complete lijst van gebruikte predicaten

Voorbeeld:

```turtle
place:Garnwerd2755726 a t:place.n.01 ;
  :placename "Garnwerd" ;
  gn:Feature <https://sws.geonames.org/2755726/> ;
  gn:featureCode <https://www.geonames.org/ontology#P.PPL> ;
  gn:locationMap <https://www.geonames.org/2755726/garnwerd.html> ;
  geo:lat 53.3042 ;
  geo:long 6.4931 ;
  :nd "+53.3042+006.4931"^^<http://franz.com/ns/allegrograph/5.0/geo/nd#_lat_la_-9.+1_+9.+1_+1.-4_+1.-3_lon_lo_-1.8+2_+1.8+2_+1.-4> .
```

## Begraafplaatsen

TODO: Complete lijst van gebruikte predicaten

Voorbeeld:

```turtle
site:gr9722SNgroningen a t:burial_site.n.01 ;
  :sitename "Esserveld, Groningen" ;
  :osm <https://www.openstreetmap.org/way/94706315> ;
  :wikidata <https://www.wikidata.org/entity/Q2334369> ;
  gn:Feature <https://sws.geonames.org/6951304/> ;
  gn:locationMap <https://www.geonames.org/6951304/esserveld.html> ;
  gn:featureCode <https://www.geonames.org/ontology#S.CMTY> ;
  schema:address [
    a schema:PostalAddress ;
    schema:streetAddress "Esserweg 22" ;
    schema:addressLocality "Groningen" ;
    schema:addressRegion "Groningen" ;
    schema:addressCountry "NL" ;
    schema:postalCode "9722 SN"
  ] ;
  geo:lat 53.1906 ;
  geo:long 6.5938 ;
  :nd "+53.1906+006.5938"^^<http://franz.com/ns/allegrograph/5.0/geo/nd#_lat_la_-9.+1_+9.+1_+1.-4_+1.-3_lon_lo_-1.8+2_+1.8+2_+1.-4> .
```
