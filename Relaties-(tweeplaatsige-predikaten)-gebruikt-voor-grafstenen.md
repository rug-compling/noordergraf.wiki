Dit is de lijst van predicaten die in de penman-notatie werden gebruikt. Dit moet herzien worden voor gebruik in turtle-notatie.

| afk | nieuwe naam | van | naar |gebruik |
|----|----|----|----|----|
| aft | ✔ after | :Role | :Role | volgend op een andere tijdelijkheid (n:n) |
| age | ✔ age | :Person | :Age | leeftijd bij overlijden (n:1) |
| <s>agt</s> | ✔ <s>agent</s>  | | | (komt alleen voor op `t00498`) -> vervalt <br> zie: https://github.com/rug-compling/noordergraf/issues/34 |
| <s>apx</s> | ✔ <s>approximately</s> | | | problematisch, zie https://github.com/rug-compling/noordergraf/issues/17 -> vervalt |
| <s>att</s> | ✔ <s>attribute</s> | | | bijvoeglijk naamwoord (vervalt voorlopig) |
| bef | ✔ before | :Role | :Role | voorafgaand aan een andere tijdelijkheid (n:n) |
| beg | ✔ begin | :Role | :Date | heeft eigenschap sinds datum (1:1) |
|     | ✔ creator | :Tomb | :Creator | zie https://github.com/rug-compling/noordergraf/issues/39 |
| <s>dat</s> | ✔ <s>date</s> | |  | datum (komt maar 1 keer voor? t00713) <br> zie: https://github.com/rug-compling/noordergraf/issues/34 |
| dob | ✔ dateOfBirth | :Person | :Date | geboortedatum (1:1) |
| dod | ✔ dateOfDeath | :Person | :Date | datum van overlijden (1:1) |
| dur | ✔ period | :Role | :Period | tijdsduur (1:1) |
| end | ✔ end | :Role | :Date | heeft eigenschap tot datum (1:1) |
| ent | entity | :Tomb | :Person | entiteit op een grafsteen <br> 1. iemand die hier begraven is <br> 2. iemand gerelateerd aan degene die hier begraven is (1:n) |
| hco | hisco | :Occupation | `hisco:`... | bijv:  [hisco:04217](https://historyofwork.iisg.nl/list_micro.php?keywords_qt=lstrict&keywords=04217) (1:n) |
| img | ✔ picture |:Tomb | Getty Vobabularies | een afbeelding (foto, tekening, reliëf) op de grafsteen (1:n) |
| <s>lan</s> | ✔ <s>language</s> | | | vervalt |
| <s>lit</s> | ✔ <s>literal text</s> | | | tekst (vervalt) |
| loc | location | :Occupation | :Location | plaats waar een beroep is uitgeoefend, an  (anders dan `pob` en `pod`) |
| mem | member | :Group | :Person | 1. lid van een groep <br> <s>2. (tijd)eenheid (bij een leeftijd)</s> |
| mem-of    | ✔ partOf | :Location | :Location | |
| nam | proper name | :Class | xsd:string | naam van een persoon, plaats, organisatie<br> 1. naam van een persoon <br> 2. familienaam <br> 3. naam van bedrijf, instelling, overigen (1:n) |
| <s>num</s> | ✔ <s>number</s> | | xsd:integer | aantal, bij symbolen (vervalt voorlopig) |
| occ | ✔ occupation | :Person | :Occupation | beroep, functie, positie (1:n) |
| <s>op1</s> | <s>operant 1 (?)</s> | | | gebruikt bij `age` en `dur` als modifier, problematisch, vergelijk `apx` |
| <s>op2</s> | <s>operant 2 (?)</s> | | | gebruikt bij `age` en `dur` als modifier, problematisch, vergelijk `apx` |
|     | operator | :Measure | :Operator | |
| <s>ord</s> | <s>ordinal</s> | | xsd:integer | gebruikt voor nummer van bijbelvers of bijbelhoofdstuk, zie https://github.com/rug-compling/noordergraf/issues/14 |
| org | ✔ organisation | :Occupation | :Organisation | organisatie, bedrijf, school, instelling (1:n) |
| pfx | ✔ prefix | :Person | xsd:string | voorvoegsel, voorafgaand aan een naam (1:n)|
| pob | ✔ placeOfBirth | :Person | :Location | geboorteplaats (1:1) |
| pod | ✔ placeOfDeath | :Person | :Location | plaats van overlijden (1:1) |
| <s>prt</s> | <s>part</s> | | | 1. deel van samengesteld symbool <br> 2. deel van bijbeltekst  --> vervalt |
| qua | quantity | :Measure | xsd:decimal | hoeveelheid |
| quo | quote | :Quote | xsd:string | grafschrift |
|    ref     | quotation | :Tomb | :Quote |  verwijzing naar bijbeltekst or literatuur/muziek |
| rol | role | :Person | :Role | een familierelatie, van subject naar type relatie |
| sfx | ✔ suffix | :Person | xsd:string | toevoeging achter de naam (1:n) |
| **sub** | sub (?) | | | <s>1. onderdeel van samengestelde waarde (bij `age`),</s> zie issue #31 <br> 2. i.p.v. `mem` bij groep als een aantal wordt genoemd |
| <s>sup</s> | <s>supports</s> | | | eenmalig gebruik bij symbool, `pigeon.n.01 sup branch.n.02`, voor duif met tak in de snavel (vervalt voorlopig) |
| sym | symbol | :Tomb | Getty Vocabulary | symbol that appears on a tombstone 1:n |
| tgt | target | :Role | :Person | een familierelatie, van type relatie naar object |
| thm | theme | :Image | :Class | 1. nadere specificatie bij beroepsaanduiding <br> 2. verwijzing naar persoon op afbeelding |
| ttl | title | :Person | xsd:string | 1. titel van een persoon <br> 2. titel van een functie |
| txt | text | :Tomb | xsd:string | 1. grafschrift (gelijk aan `quo`) <br> <s>2. citaat uit de bijbel</s> <br> <s>3. genest in een `quo`</s> |
| uom | unit <s>of measurement</s> | :Measure | :Unit

Nieuwe predicaten gebruikt met turtle

| naam | van | naar |gebruik |
|----|----|----|----|
| text | :Tomb | xsd:string | getranscribeerde tekst op de grafsteen (1:n) |
| site | :Tomb | :Site | de begraafplaats (meta-data) (n:1) |
| image | :Tomb | :Photo | foto van de grafsteen (meta-data) (1:n) |

## Opmerkingen

### ent

Voorstel:

 * `person` wanneer het gaat om iemand die bij naam genoemd wordt op de grafsteen
 * `people` wanneer het gaat om een groep die niet weggelaten kan worden, en de leden van de groep worden niet apart genoemd, zoals op [t00021](https://noordergraf.rug.nl/tomb/t00021) (personeel bij de NS)
 * `family`, als `people` voor mensen die tot dezelfde familie behoren
 * `creator`, zie https://github.com/rug-compling/noordergraf/issues/39
 * overige gevallen anders noemen of weglaten, zie https://github.com/rug-compling/noordergraf/issues/33

Gedaan: bij `Person`, `Male`, `Female`: `ent` → `person`

Blijft over: `Child.n.02` (2), `Family.n.04` (21), `Group.n.01` (139), `Neikommeling.n.01` (1), `People.n.01` (1), `Personnel.n.01` (1)

Zie [hier](https://noordergraf.rug.nl:10036/#/repositories/noordergraf/query/d/SELECT%20?g%20?b%20%7B%0A%20%20GRAPH%20?g%20%7B%0A%20%20%20%20?a%20:ent%20/%20a%20?b%20.%0A%20%20%7D%0A%7D%20ORDER%20BY%20?g)

Update: `person` → `subject`

TODO: als het niet om iemand gaat die in het graf begraven ligt, of waaraan de steen herinnert, dan `subject` weghalen.

Er is nogal wat variatie tussen hoe entities worden geannoteerd. Kan dat beter? Zie: [Genealogische relaties](https://github.com/rug-compling/noordergraf/issues/45).

### hco

`hisco` staat op de verkeerde plaats. Bij `occupation` geef je een beroep dat op een andere plaats nog gedefinieerd moet worden. Daar bij die definitie zou `hisco` moeten worden toegevoegd. Net zoals we aparte vocabulaires (met een eigen prefix) hebben voor begraafplaatsen, plaatsen en symbolen, hebben we ook een apart vocabulaire nodig voor beroepen.

Zie https://github.com/rug-compling/noordergraf/issues/27

### img

Hernoemd naar `picture`, maar hoe ziet de definitie van zo'n picture er uit?

### loc

Er zijn nog wat aparte gevallen van `loc` over die ik niet hernoemd heb naar `location` omdat ze geen relatie van Occupation naar Location zijn. Zie https://noordergraf.rug.nl:10036/#/repositories/noordergraf/query/d/SELECT%20?g%20?a%20?b%20%7B%0A%20%20GRAPH%20?g%20%7B%0A%20%20%20%20?a%20%5Ea%20/%20:loc%20/%20a%20?b%20.%0A%20%20%7D%0A%7D%20ORDER%20BY%20?g

### mem

Nog niet naar gekeken.

Soms is `:mem` van Tomb naar Tomb, zoals [hier](https://noordergraf.rug.nl:10036/#/repositories/noordergraf/query/d/SELECT%20?a%20%7B%0A%20%20?a%20a%20:Tomb%20.%0A%20%20?a%20:mem%20/%20a%20:Tomb%20.%0A%7D%20ORDER%20BY%20?a).

### nam

Nog niet naar gekeken. Heeft verschillende betekenissen.

### operator

Van Measure naar Operator, maar gebruiken we dit nog ergens?

### ord, prt

Zie https://github.com/rug-compling/noordergraf/wiki/:Tomb-%E2%86%92-:Quote

### qua

Nog niet naar gekeken. Vervalt?

### quo, ref

Zie https://github.com/rug-compling/noordergraf/wiki/:Tomb-%E2%86%92-:Quote

En elke quote die niet direct onder Tomb valt zou verplaatst moeten worden, toch? 
Zoals [deze](https://noordergraf.rug.nl:10036/#/repositories/noordergraf/query/d/SELECT%20?g%20?a%20?b%20%7B%0A%20%20GRAPH%20?g%20%7B%0A%20%20%20%20?a%20a%20?type%20.%0A%20%20%20%20?a%20:quo%20?b%20.%0A%20%20%20%20FILTER%20(%20?type%20!=%20:Tomb%20)%0A%20%20%7D%0A%7D%20ORDER%20BY%20?g).

### rol

Nog niet naar gekeken. Hier was toch iets speciaals mee?

### sub

Weg? Zie ook https://github.com/rug-compling/noordergraf/issues/33

### sup

Nog niet naar gekeken. Je kunt samengestelde symbolen ook als eenheid opnemen, zoals passer en winkelhaak.

### sym

Zie https://github.com/rug-compling/noordergraf/issues/29

### tgt

Nog niet gedaan. Mogelijke probleemgevallen:

 * https://noordergraf.rug.nl/tomb/t00021
 * https://noordergraf.rug.nl/tomb/t00431
 * https://noordergraf.rug.nl/tomb/t00704
 * https://noordergraf.rug.nl/tomb/t00720
 * https://noordergraf.rug.nl:10036/#/repositories/noordergraf/query/d/SELECT%20?g%20?a%20%7B%0A%20%20GRAPH%20?g%20%7B%0A%20%20%20%20?a%20%5Ea%20/%20:tgt%20/%20a%20:People.n.01%20.%0A%20%20%7D%0A%7D%20ORDER%20BY%20?g
 * https://noordergraf.rug.nl:10036/#/repositories/noordergraf/query/d/SELECT%20?g%20?a%20%7B%0A%20%20GRAPH%20?g%20%7B%0A%20%20%20%20?a%20%5Ea%20/%20:tgt%20/%20a%20:Tomb%20.%0A%20%20%7D%0A%7D%20ORDER%20BY%20?g

### thm

Nog niet naar gekeken, maar het zijn niet alleen verwijzingen naar persoon op afbeelding. Zie https://noordergraf.rug.nl:10036/#/repositories/noordergraf/query/d/SELECT%20?g%20?a%20?b%20%7B%0A%20%20GRAPH%20?g%20%7B%0A%20%20%20%20?a%20%5Ea%20/%20:thm%20/%20a%20?b%20.%0A%20%20%7D%0A%7D%20ORDER%20BY%20?g

### ttl

Verschillende toepassingen. Zie [lijst](https://noordergraf.rug.nl:10036/#/repositories/noordergraf/query/d/SELECT%20?g%20?a%20?b%20%7B%0A%20%20GRAPH%20?g%20%7B%0A%20%20%20%20?a%20%5Ea%20/%20:ttl%20?b%20.%0A%20%20%7D%0A%7D%20ORDER%20BY%20?g)

 * [t00000](https://noordergraf.rug.nl/tomb/t00000)
 * [t00430](https://noordergraf.rug.nl/tomb/t00430) (aangepast)
 * [t00891](https://noordergraf.rug.nl/tomb/t00891) (aangepast)
 * [t00896](https://noordergraf.rug.nl/tomb/t00896)
 * [t00936](https://noordergraf.rug.nl/tomb/t00936)

### txt

Alles omzetten in quote? Zie https://noordergraf.rug.nl:10036/#/repositories/noordergraf/query/d/SELECT%20?g%20?a%20?b%20%7B%0A%20%20GRAPH%20?g%20%7B%0A%20%20%20%20?a%20%5Ea%20/%20:txt%20?b%20.%0A%20%20%7D%0A%7D%20ORDER%20BY%20?g

### uom

Komt niet voor.