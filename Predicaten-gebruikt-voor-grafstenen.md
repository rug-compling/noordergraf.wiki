Dit is de lijst van predicaten die in de penman-notatie werden gebruikt. Dit moet herzien worden voor gebruik in turtle-notatie.

| afk | nieuwe naam | van | naar |gebruik |
|----|----|----|----|----|
| aft | after | :Role | :Role | volgend op een andere tijdelijkheid  |
| age | age | :Person | :Measure | leeftijd bij overlijden |
| <s>agt</s> | <s>agent</s>  | | | (komt alleen voor op `t00498`) -> vervalt |
| apx | approximately | | | problematisch, zie https://github.com/rug-compling/noordergraf/issues/17 |
| <s>att</s> | <s>attribute</s> | | | bijvoeglijk naamwoord (vervalt voorlopig) |
| bef | before | :Role | :Role | voorafgaand aan een andere tijdelijkheid |
| beg | begin | :Role | :Date | heeft eigenschap sinds datum |
| <s>dat</s> | <s>date</s> | |  | datum (komt maar 1 keer voor? t00713) |
| dob | dateOfBirth | :Person | :Date | geboortedatum |
| dod | dateOfDeath | :Person | :Date | datum van overlijden |
| dur | duration | :Role | :Measure | tijdsduur |
| end | end | :Rol | :Date | heeft eigenschap tot datum |
| ent | entity | :Tomb | :Person | entiteit op een grafsteen <br> 1. iemand die hier begraven is <br> 2. iemand gerelateerd aan degene die hier begraven is |
| hco | hisco | :Occupation | `hisco:`... | bijv:  [hisco:04217](https://historyofwork.iisg.nl/list_micro.php?keywords_qt=lstrict&keywords=04217) |
| img | picture | | | een afbeelding (foto, tekening, reliëf) op de grafsteen |
| <s>lan</s> | <s>language</s> | | | vervalt |
| lit | ? | | xsd:string | tekst, letterlijke omschrijving van een relatie, "ONZEN GELIEFDEN HERDER EN LERAAR" |
| loc | location | | | plaats, anders dan `pob` en `pod` |
| mem | member | | | 1. deel, lid <br> 2. (tijd)eenheid (bij een leeftijd) |
|     | partOf | :Location | :Location | |
| nam | proper name | :Entity | xsd:string | naam van een persoon, plaats, organisatie<br> 1. naam van een persoon <br> 2. familienaam <br> 3. naam van bedrijf, instelling, overigen |
| num | number | | xsd:integer | aantal, bij symbolen |
| occ | occupation | :Person | :Occupation | beroep, functie, positie |
| op1 | operant 1 (?) | | | gebruikt bij `age` en `dur` als modifier, problematisch, vergelijk `apx` |
| op2 | operant 2 (?) | | | gebruikt bij `age` en `dur` als modifier, problematisch, vergelijk `apx` |
| ord | ordinal (?) | | xsd:integer | gebruikt voor nummer van bijbelvers of bijbelhoofdstuk, zie https://github.com/rug-compling/noordergraf/issues/14 |
| org | organisation | :Occupation | :Organisation | organisatie, bedrijf, school, instelling |
| pfx | prefix | :Person | xsd:string | voorvoegsel, voorafgaand aan een naam |
| pob | placeOfBirth | :Person | :Location | geboorteplaats |
| pod | placeOfDeath | :Person | :Location | plaats van overlijden |
| prt | part | | | 1. deel van samengesteld symbool <br> 2. deel van bijbeltekst |
| qua | quantity | :Measure | xsd:decimal | hoeveelheid |
| quo | quote | | xsd:string | grafschrift |
| ref | reference | :Tomb | | verwijzing naar bijbeltekst |
| rol | role | :Person | :Role | een familierelatie, van subject naar type relatie |
| sfx | suffix | :Person | xsd:string | toevoeging achter de naam |
| sub | sub (?) | | | 1. onderdeel van samengestelde waarde (bij `age`) <br> 2. i.p.v. `mem` bij groep als een aantal wordt genoemd |
| <s>sup</s> | <s>supports</s> | | | eenmalig gebruik bij symbool, `pigeon.n.01 sup branch.n.02`, voor duif met tak in de snavel (vervalt voorlopig) |
| sym | symbol | :Tomb | Getty Vocabulary |  |
| tgt | target | :Role | :Person | een familierelatie, van type relatie naar object |
| thm | theme (?) | | | 1. nadere specificatie bij beroepsaanduiding <br> 2. verwijzing naar persoon op afbeelding |
| ttl | title | :Person | xsd:string | 1. titel van een persoon <br> 2. titel van een functie |
| txt | text | | xsd:string | 1. grafschrift (gelijk aan `quo`) <br> 2. citaat uit de bijbel <br> 3. genest in een `quo` |
| uom | unit of measurement | :Measure | :Unit

Nieuwe predicaten gebruikt met turtle

| naam | van | naar |gebruik |
|----|----|----|----|
| text | :Tomb | xsd:string | complete, letterlijke tekst van de grafsteen |
| site | :Tomb | :Site | de begraafplaats |
| image | :Tomb | :Photo | foto van de grafsteen |
