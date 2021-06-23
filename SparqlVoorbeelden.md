
Deze voorbeelden werken in AllegroGraph


Foto's genomen binnen 20 km van Emmen:

```sparql
PREFIX p: <https://noordergraf.rug.nl/pred/>
PREFIX t: <https://noordergraf.rug.nl/type/>
PREFIX nd: <http://franz.com/ns/allegrograph/5.0/geo/nd#>  
PREFIX : <http://franz.com/ns/keyword#>

select ?item ?site {
  ?p a t:photo.n.01 .
  ?p nd:inCircle (p:nd
                  :lat 52.7811 :lon 6.8994
                  :units :km :radius 20   ) .
  ?item p:image ?p .
  OPTIONAL { ?item p:site [ p:sitename ?site ] } .
}
```
