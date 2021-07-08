
Tekst met een taaltag:

```sparql
SELECT ?a ?b (lang(?c) as ?lang) ?c {
  ?a ?b ?c .
  FILTER ( langMatches(lang(?c), "*") )
}
```

Tel de taaltags:

```sparql
SELECT ?lang (count(?lang) as ?count) {
  SELECT (lang(?c) as ?lang) {
    ?a ?b ?c .
    FILTER ( langMatches(lang(?c), "*") )
  }
}
GROUP BY ?lang
ORDER BY ?lang
```

Query met afstanden zijn  specifiek voor AllegroGraph.

Foto's genomen binnen 10 km van Emmen:

```sparql
PREFIX : <https://noordergraf.rug.nl/pred/>
PREFIX t: <https://noordergraf.rug.nl/type/>
PREFIX nd: <http://franz.com/ns/allegrograph/5.0/geo/nd#>
PREFIX k: <http://franz.com/ns/keyword#>

select ?p {
  ?p a t:photo.n.01 .
  ?p nd:inCircle (:nd
                  k:lat 52.7811 k:lon 6.8994
                  k:units k:km k:radius 10   ) .
}
```

Mensen geboren verder dan 400 km vanaf Emmen:

```sparql
PREFIX : <https://noordergraf.rug.nl/pred/>
PREFIX nd: <http://franz.com/ns/allegrograph/5.0/geo/nd#>
PREFIX k: <http://franz.com/ns/keyword#>

select ?person ?place ?geo {
  ?person :pob ?pob .
  ?pob :place ?place .
  ?pob :geo ?geo .
  FILTER NOT EXISTS {
    ?geo nd:inCircle (:nd
                      k:lat 52.7811 k:lon 6.8994
                      k:units k:km k:radius 400   ) .
  }
}
```

Mensen overleden verder dan 400 km vanaf Emmen:

```sparql
PREFIX : <https://noordergraf.rug.nl/pred/>
PREFIX nd: <http://franz.com/ns/allegrograph/5.0/geo/nd#>
PREFIX k: <http://franz.com/ns/keyword#>

select ?person ?place ?geo {
  ?person :pod ?pob .
  ?pob :place ?place .
  ?pob :geo ?geo .
  FILTER NOT EXISTS {
    ?geo nd:inCircle (:nd
                      k:lat 52.7811 k:lon 6.8994
                      k:units k:km k:radius 400   ) .
  }
}
```
