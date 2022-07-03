## Gruff

Gruff is alleen beschikbaar als je bent [ingelogd](https://noordergraf.rug.nl:10036/), want je kunt het gebruiken om data aan te passen. In ons geval is dat laatste zinloos, want de databron is de verzameling Turtle-bestanden. Zodra de database wordt bijgewerkt vanuit die Turtle-bestanden gaan de veranderingen die je in de database had aangebracht weer verloren.

Met Gruff kun je de data op meerdere manieren visualiseren, onder andere met diverse soorten tabellen.

Onderstaande afbeelding laat **een deel van** de graaf voor [T00031](https://noordergraf.rug.nl/item/T00031) zien, met en paar links naar spul daarbuiten.

![gruff](https://user-images.githubusercontent.com/829557/176479228-a308557d-ca52-49d3-a288-b108fd15e05e.png)

## Dot

[Hier](https://noordergraf.rug.nl/tmp/dot/) staan wat voorbeelden gemaakt met `dot`, de complete graaf voor  [T00031](https://noordergraf.rug.nl/item/T00031).

Dit kan ook met uitvoer als svg, in een html-pagina ingevoegd. Dan is interactie ook mogelijk.
Maar de afbeelding wordt gemaakt op de server. Interactie zou betekenen bij elke aanpassing nieuwe afbeelding laten maken door server. Dat kan, maar ik weet niet of dat te traag is.

## [D3](https://d3js.org/)

[Hier](https://noordergraf.rug.nl/tmp/d3/) met wat andere data. Reageert op muisklik, en die zou je kunnen gebruiken voor toevoegen of verwijderen van nodes. Label bij node als mouse-over. Nog niet ontdekt of er labels bij de links kunnen.

## Zie ook

 * [Cytoscape.js](https://js.cytoscape.org/)
 * [Sigma.js](https://www.sigmajs.org/)