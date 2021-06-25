
Tekst met een taaltag:

```sparql
PREFIX p: <https://noordergraf.rug.nl/pred/>
PREFIX t: <https://noordergraf.rug.nl/type/>
SELECT ?a ?b (lang(?c) as ?lang) ?c {
  ?a ?b ?c .
  FILTER ( langMatches(lang(?c), "*") )
}
```

Tel de taaltags:

```spaqrl
PREFIX p: <https://noordergraf.rug.nl/pred/>
PREFIX t: <https://noordergraf.rug.nl/type/>
SELECT ?lang (count(?lang) as ?count) {
  SELECT (lang(?c) as ?lang) {
    ?a ?b ?c .
    FILTER ( langMatches(lang(?c), "*") )
  }
}
GROUP BY ?lang
ORDER BY ?lang
```

Foto's genomen binnen 10 km van Emmen. Dit voorbeeld is specifiek voor AllegroGraph:

```sparql
PREFIX p: <https://noordergraf.rug.nl/pred/>
PREFIX t: <https://noordergraf.rug.nl/type/>
PREFIX nd: <http://franz.com/ns/allegrograph/5.0/geo/nd#>  
PREFIX : <http://franz.com/ns/keyword#>

select ?p {
  ?p a t:photo.n.01 .
  ?p nd:inCircle (p:nd
                  :lat 52.7811 :lon 6.8994
                  :units :km :radius 10   ) .
}
```
