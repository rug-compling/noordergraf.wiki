Dit is de lijst van predicaten die in de penman-notatie werden gebruikt. Dit moet herzien worden voor gebruik in turtle-notatie.

| afk | voluit | gebruik |
|----|----|----|
| aft | after | volgend op een andere tijdelijkheid  |
| age | age | leeftijd bij overlijden |
| agt | ?  | ? (komt alleen voor op `t00498`) |
| apx | approximately | problematisch, zie https://github.com/rug-compling/noordergraf/issues/17 |
| att | ? | bijvoeglijk naamwoord |
| bef | before | voorafgaand aan een andere tijdelijkheid |
| beg | begin | sinds startdatum |
| dat | date | datum |
| dob | date of birth | geboortedatum |
| dod | date of death | datum van overlijden |
| dur | duration | duur |
| end | end | tot, einddatum |
| ent | entry | een begravene |
| hco | hisco | bijv:  https://historyofwork.iisg.nl/list_micro.php?keywords_qt=lstrict&keywords=04217 |
| img | image | een afbeelding (foto, tekening, reliëf) op de grafsteen |
| lan | language | moet weg |
| lit | ? | tekst, letterlijke omschrijving van een relatie, "ONZEN GELIEFDEN HERDER EN LERAAR" |
| loc | location | plaats, anders dan `pob` en `pod` |
| mem | member | 1. deel, lid <br> 2. (tijd)eenheid (bij een leeftijd) |
| nam | name | 1. naam van een persoon <br> 2. familienaam <br> 3. naam van bedrijf, instelling, overigen |
| num | number | aantal, bij symbolen |
| occ | occupation | beroep, functie, positie |
| op1 | operant 1 (?) | gebruikt bij `age` en `dur` als modifier, problematisch, vergelijk `apx` |
| op2 | operant 2 (?) | gebruikt bij `age` en `dur` als modifier, problematisch, vergelijk `apx` |
| ord | ordinal (?) | gebruikt voor nummer van bijbelvers of bijbelhoofdstuk, zie https://github.com/rug-compling/noordergraf/issues/14 |
| org | organisation | organisatie, bedrijf, school, instelling |
| pfx | prefix | voorvoegsel, voorafgaand aan een naam |
| pob | place of birth | geboorteplaats |
| pod | place of death | plaats van overlijden |
| prt | part | 1. deel van samengesteld symbool <br> 2. deel van bijbeltekst |
| qua | quantity | hoeveelheid |
| quo | quote | grafschrift |
| ref | reference | verwijzing naar bijbeltekst |
| rol | role | een familierelatie, van subject naar type relatie |
| sfx | suffix | toevoeging achter de naam |
| sub | sub (?) | 1. onderdeel van samengestelde waarde (bij `age`) <br> 2. i.p.v. `mem` bij groep als een aantal wordt genoemd |
| sup | ? | eenmalig gebruik bij symbool, `pigeon.n.01 sup branch.n.02`, voor duif met tak in de snavel |
| sym | symbol | een grafsymbool |
| tgt | target | een familierelatie, van type relatie naar object |
| thm | theme (?) | 1. nadere specificatie bij beroepsaanduiding <br> 2. verwijzing naar persoon op afbeelding |
| ttl | title | titel van een persoon |
| txt | text | 1. grafschrift (gelijk aan `quo`) <br> 2. citaat uit de bijbel <br> 3. genest in een `quo` |

Nieuwe predicaten gebruikt met turtle

| naam | gebruik |
|----|----|
| text | complete, letterlijke tekst van de grafsteen |
| site | de begraafplaats |
| image | foto van de grafsteen |
