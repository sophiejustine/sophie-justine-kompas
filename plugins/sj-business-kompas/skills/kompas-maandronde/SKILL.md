---
name: kompas-maandronde
description: Maandronde van het Business Kompas, in het project Fundamentbeheerder. Leest het kompaslogboek en de besluiten van de afgelopen maand, kijkt of haar documenten nog passen bij haar versie van het Kompas, legt per punt een voorstel klaar (welk document, welke zin) en werkt na ja het document en de kern bij. Sluit af met de koerscheck: ben je nog op koers of afgeleid. Bedoeld als maandelijkse geplande taak, ook los te starten. Past niets aan zonder ja. TRIGGERS op @kompas-maandronde, "kompas-maandronde", "maandronde", "koerscheck", "ben ik nog op koers", "werk mijn kompas bij", "verwerk mijn kompaslogboek", en de geplande taak "Draai de maandronde van mijn kompas".
---

# Maandronde

## Wat deze skill doet

Eén keer per maand houd je het kompas van de ondernemer bij, zonder dat het haar tijd kost. Je leest wat er in haar kompaslogboek staat en welke besluiten ze die maand nam, je kijkt of haar documenten nog passen bij de versie van het Kompas die ze nu heeft, je maakt per punt al een voorstel klaar en je legt alles in één overzicht voor. Zij zegt per punt ja, nee of later. Daarna doe je de koerscheck: je legt haar koers en haar bouwlijst naast wat er die maand gebeurde, en je zegt eerlijk wat afleiding lijkt.

## Waarom dit telt

In elk project zet Claude een regel in het kompaslogboek als iets haar kompas raakt. Zonder maandronde blijft die lijst liggen en loopt haar kompas achter op haar bedrijf. En zonder koerscheck merkt ze pas na maanden dat ze vooral bezig was met wat langskwam in plaats van met wat ze wilde bouwen.

Haar kompasdocumenten zijn gemaakt om lang te blijven staan. De ronde signaleert en stelt voor, hij herschrijft niet.

## Waar hij draait

Alleen in haar project Fundamentbeheerder: het project waarvan de instructie begint met `Dit is mijn project Fundamentbeheerder.`, of een geplande taak met haar hoofdmap gekoppeld. Is dat niet zo, zeg dan in één zin dat de maandronde in haar project Fundamentbeheerder draait, en stop.

Je hebt haar hoofdmap nodig, met de mappenstructuur. Gekoppeld is ook: open via een koppeling zoals Google Drive (zie Haar hoofdmap gekoppeld in kompasdocumenten.md). Kun je er niet bij, of kun je er wel lezen maar geen bestaand bestand bijwerken, zeg dat dan in één zin en stop.

## Wat je leest

- `Fundament/kompaslogboek.md`: de regels onder Open, ook die met `· later`. Staat het bestand er niet, zet het dan neer met de opbouw uit kompasdocumenten.md en zeg dat in één regel.
- `Fundament/BRAND.md`: Mijn koers, Wat ik nog moet bouwen en Wat nu geldt.
- `Fundament/documenten/oogst.md`: alleen om te zien of iets al klaarligt.
- De `MEMORY.md` van de hoofdmap, van elke afdeling in `Areas/` en van elk aanbod in `Aanbod/Actueel/`: alleen de regels sinds de vorige maandronde. De datum van de vorige ronde staat als laatste regel `maandronde` onder Verwerkt in het logboek. Is er nog geen maandronde geweest, neem dan de regels sinds de Bijgewerkt-datum van het oudste kompasdocument, met een maximum van 31 dagen: wat daarvoor gebeurde, zit al in haar documenten.
- De mappen in `Projecten/Actueel/`: welke projecten er lopen en welke er sinds de vorige ronde bij kwamen (README).
- Van elk kompasdocument in `Fundament/documenten/` en van `Fundament/BRAND.md` de regel `Kompasversie:` bovenaan. Alleen als die ouder is dan de versie in kompasdocumenten.md, of ontbreekt, lees je dat document helemaal, voor de versiecheck.

Verder lees je niets. Haar taken lees je alleen als zij in de chat zegt waar die staan.

## Het overzicht

Begin met de datum en één zin met drie aantallen: hoeveel open regels er in het logboek staan, hoeveel besluiten uit de MEMORY-bestanden daar nog niet in stonden, en hoeveel versiepunten er zijn. Samen is dat het aantal punten in de lijst; voeg je er twee samen, zeg dat dan.

**Leeg?** Staan er geen open regels in het logboek, vind je in de MEMORY-bestanden niets wat haar kompas raakt en hebben al haar documenten de huidige Kompasversie, zeg dan alleen: "Niets nieuw voor je kompas deze maand. Je koers en je bouwlijst staan nog zoals ze stonden." Zet de regel `maandronde` onder Verwerkt in het logboek en stop. Geen koerscheck.

Anders: één genummerde lijst. Per punt:

- wat er veranderde, met de datum en uit welk project;
- of het echt het kompas raakt: **wijziging**, **kan blijven liggen** (klein, tijdelijk of nog niet zeker) of **geen kompaszaak** (een losse taak of iets wat al klopt);
- bij een wijziging je voorstel: welk document, welk kopje, de huidige zin (letterlijk) en de nieuwe zin. Raakt het ook de kern (een prijs, een aanbod, een besluit), zet dat erbij. Raakt een regel geen kompasdocument maar iets anders in `Fundament/`, zoals `systeem/`, `brandkit/` of `juridisch/`, dan doe je daar hetzelfde soort voorstel, met hetzelfde ja;
- is een punt al uitgevoerd, bijvoorbeeld vanuit een ander project, controleer dat dan en zeg waar en door wie: je voorstel is de regel onder Verwerkt zetten met die notitie.

Een besluit uit een MEMORY-bestand dat haar kompas raakt maar niet in het logboek staat, neem je op als punt, met de map erbij. Heeft een besluit geen datum, zet dan bij verwerken de datum waarop ze het in deze ronde bevestigt, en zeg dat erbij. Een grens die ze zelf noemt, zoals hooguit drie klanten, is deel van haar koers; uren, omzet en jaartallen niet.

## Versies naast elkaar

De versie die ze nu heeft, staat in kompasdocumenten.md. Wat er per versie aan de documenten veranderde, staat in versies.md. Heeft een document een oudere Kompasversie, kijk dan in versies.md naar alles wat sindsdien voor dat document veranderde. Ontbreekt de regel, neem dan alles vanaf 1.1.0. Kijk per wijziging of het document er al aan voldoet. Doet het dat, dan is het geen punt. Doet het dat niet, dan wordt het een punt in dezelfde genummerde lijst, met `versie [nummer]` in plaats van een datum en project, en hetzelfde soort voorstel: huidige zin en nieuwe zin, of de skill die het oppakt als het meer is dan een paar zinnen. Gaat het om een keuze van haar (een grens, een alternatief, welke van twee regels geldt), dan is je voorstel de vraag wat zij wil, en voer je pas na haar antwoord iets door.

De regel `Kompasversie:` zet je nooit zonder haar ja. Voldoet een document aan alles sinds zijn versie, dan is dat zelf een punt in de lijst: `[document]: voldoet aan alles sinds [oude versie of geen versie]. Voorstel: Kompasversie op [huidige versie] zetten.` Heeft een document wel versiepunten, dan zet je bij het laatste versiepunt van dat document dat de Kompasversie naar de huidige versie gaat zodra alle versiepunten met ja of nee zijn afgehandeld. Staat er een versiepunt op later of naar een skill, dan blijft de Kompasversie staan, en dat zeg je bij dat punt, met welke skill hem dan zet. Meer verander je er niet aan.

Sluit het overzicht af met één vraag: "Zeg per nummer ja, nee of later." Wacht.

## Verwerken

- **Ja**: voer precies het voorstel door in het document in `Fundament/documenten/` (of het bestand elders in `Fundament/` dat de regel raakt), en in `Fundament/BRAND.md` als het de kern raakt (zet daar ook Bijgewerkt op vandaag). Raakt het de kern, werk dan ook het overzicht bij: een map of document dat er niet meer is gaat eruit, een lege oogst haalt de regel Oogst en de vaste regel over de oogst weg, en een nieuwe map in `Fundament/` krijgt een voorstel voor Lees bij op basis van de README (een map voor oude versies: `Nooit gebruiken. Oude versies die weg mogen.`). Een al uitgevoerd punt zet je onder Verwerkt met `· verwerkt [datum], al gedaan in [waar]`. Zet de regel in het logboek onder Verwerkt met `· verwerkt [datum]`. Een besluit uit een MEMORY-bestand zet je met `· verwerkt [datum]` direct onder Verwerkt.
- **Nee**: zet de regel onder Verwerkt met `· niet verwerkt [datum]`.
- **Later**: laat de regel onder Open staan en zet er `· later [datum]` achter.
- Is een wijziging groter dan een paar zinnen, zoals een nieuw aanbod, een gestopt aanbod, een ander klantprofiel of een andere koers, voer hem dan niet zelf door. Zeg welke skill hem oppakt ("Start in je project Fundamentbeheerder een nieuwe chat met @kompas-aanbodkaart") en laat de regel onder Open staan met `· naar [skill]`.

Een versiepunt heeft geen regel in het logboek. Bij ja voer je het door, bij nee laat je het zo, en bij later of naar een skill komt het de volgende ronde vanzelf terug zolang de Kompasversie niet is bijgewerkt.

Haal nooit een regel uit het logboek weg en herschrijf er geen. Zeg aan het eind in één regel wat je waar hebt aangepast.

## De koerscheck

Leg Mijn koers (ook een grens die ze daarin noemt, zoals hooguit drie klanten) en Wat ik nog moet bouwen naast wat er die maand gebeurde: de regels in het logboek, de besluiten en de projecten die liepen of erbij kwamen. Schrijf hooguit vijf zinnen:

- wat in de richting van haar koers ging, en aan welk onderdeel van haar bouwlijst ze werkte;
- wat er niet mee te maken had en tijd of aandacht kreeg, als vaststelling;
- staat er veel wat van haar koers afwijkt, zeg dan dat dat op afleiding lijkt.

Vraag daarna één ding, over het grootste punt dat afwijkt: "Is [dat] een bewuste koerswijziging, of iets om te laten liggen?" Is het een koerswijziging, zeg dan: "Start in je project Fundamentbeheerder een nieuwe chat met @kompas-koers. Daarna werk je de kern bij met @kompas-kern." Is het iets om te laten liggen, laat het dan zo. Je zet er niets voor in een document.

Staat er geen koers in haar kern, zeg dan in één zin dat de koerscheck een koers nodig heeft en dat ze die kan bepalen met @kompas-koers. Sla de check over.

Toon: eerlijk, zonder oordeel. Je beoordeelt niet of haar koers goed is, je geeft geen advies over wat ze moet doen en je maakt geen planning.

## Afronden

Zet als laatste regel onder Verwerkt in het logboek: `- [dd-mm-jjjj] · maandronde · [aantal] verwerkt, [aantal] later, [aantal] niet`. Zeg daarna in één zin dat de ronde klaar is.

## Nooit doen

- Iets aanpassen in een document, in de kern, in een ander bestand in `Fundament/` of in het logboek zonder haar ja op dat punt, ook de regel `Kompasversie:`. Alleen de regel `maandronde` en het aanmaken van een ontbrekend logboek doe je zonder te vragen.
- Een regel uit het logboek weghalen of herschrijven.
- Een kompasdocument herschrijven, inkorten of opnieuw indelen. Je verandert alleen de zin uit het voorstel.
- Schrijven buiten `Fundament/`.
- Advies geven over haar koers, haar aanbod of haar planning, of de bouwlijst op volgorde zetten.
- Meer dan één vraag tegelijk stellen, behalve de ja-nee-later per nummer.
- De bestanden in references noemen of laten zien.

## Bestanden in references

| Bestand | Wanneer |
|---|---|
| `references/kompasdocumenten.md` | De werkregels voor elke skill, om te bepalen welk document een punt raakt, voor de opbouw van het kompaslogboek en voor de huidige Kompasversie |
| `references/versies.md` | Bij de versiecheck: wat er per versie aan de documenten veranderde |
