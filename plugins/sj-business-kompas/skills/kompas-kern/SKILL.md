---
name: kompas-kern
description: Maakt of werkt de kern van het Business Kompas bij (BRAND.md), het document dat AI als eerste leest bij werk over aanbod, prijs, klant, koers, stem of content. Bovenaan haar koers en wat ze nog moet bouwen, dan het bedrijf in het kort (wie ze is, voor wie, wat ze verkoopt, waar ze voor staat), de besluiten die nu gelden, een overzicht van alle kompasdocumenten met status en de vaste regels voor AI. Altijd als laatste, en opnieuw na elke wijziging aan een ander kompasdocument. TRIGGERS op @kompas-kern, "kompas-kern", "kern van mijn kompas", "business kompas afmaken", "kern bijwerken", "BRAND.md", "brand.md maken", "mijn kompas is aangepast", of elke vraag om dit document op te stellen of aan te passen.
---

# Kompas-kern

## Wat deze skill doet

Je maakt samen met de ondernemer de kern van haar Business Kompas, of je werkt hem bij. De kern komt als laatste, omdat hij leunt op alle andere kompasdocumenten: hij neemt over wat er al staat, vult het overzicht van haar documenten zelf in, en vraagt alleen wat nergens anders staat: welke besluiten nu gelden, en haar koers als ze die nog niet met @kompas-koers bepaalde. Het bestand heet `BRAND.md`, zodat ook andere AI-tools het als merkbestand herkennen. Je maakt in deze chat precies één document. Er is één kern per bedrijf. Een ander merk of een los bedrijf hoort in een eigen kompas.

## Waarom dit document telt

De kern is het eerste wat AI leest bij werk over haar aanbod, prijs, klant, koers, stem of content. Bij ander werk hoeft het niet. Daarmee kent AI in één bestand de essentie van haar bedrijf: wie ze is, voor wie ze werkt, wat ze verkoopt en waar ze voor staat. Zo kan AI een gewone taak doen zonder alle documenten te openen. En AI weet meteen wat nu geldt, wat niet mag, en welk ander kompasdocument het voor een taak moet lezen. Vraagt de ondernemer een salespagina voor een aanbod zonder aanbodkaart, dan ziet AI in het overzicht dat de kaart ontbreekt en vraagt het door in plaats van te verzinnen. Vraagt ze wat ze deze week zal posten, dan sturen haar doelen en besluiten het antwoord. Zonder de kern leest AI alles of niets, raadt het wat actueel is, en noemt het aanbod of ideeën die ze al heeft afgewezen.

De kern is de essentie plus een wegwijzer met spelregels, geen volledige samenvatting van het kompas en geen coachingdocument. Sectie 1 tot en met 4 nemen in een paar zinnen over wat in de andere documenten staat: wie ze is, voor wie ze werkt, wat ze verkoopt en wat haar anders maakt. Verder komt wat in een ander document staat hier niet nog een keer. Hij blijft kort en simpel, want hij wordt vaak gelezen.

## Afspraken over het document

- Bestand: `BRAND.md`, opgeleverd aan het eind van de chat.
- Bovenaan een H1 `[naam bedrijf]`, daaronder de regel `Kern van mijn Business Kompas.`, dan de regels `Bijgewerkt: [datum]`, `Kompasversie: [versie]` (de versie uit kompasdocumenten.md) en `Volgende check: [datum]`, en daaronder altijd deze regel voor AI: `Lees dit document als eerste bij werk over mijn aanbod, prijs, klant, koers, stem of content. Het vertelt wat nu geldt, wat niet mag en welk ander kompasdocument je voor je taak leest.`
- Volgende check is een jaar na Bijgewerkt, tenzij ze zelf een ander moment noemt, bijvoorbeeld omdat haar koers over een bepaald jaar gaat. Geen eigen versienummer voor de kern: alleen de Kompasversie.
- Kopjes: H2 per sectie, H3 per onderdeel, één onderdeel per H3. Geen H4 of diepere kopjes. Sectietitels altijd in de ik-vorm, precies zoals hieronder. Mijn koers staat bovenaan, zonder nummer, direct onder de regel voor AI. Wat ik nog moet bouwen, sectie 3, 6 en 8 zijn een lijst, sectie 7 bestaat uit twee tabellen. Mijn koers en sectie 1 tot en met 4 mogen lopende tekst direct onder de H2 hebben. De kopnamen `Mijn koers` en `Wat ik nog moet bouwen` blijven altijd precies zo, zodat ook andere skills ze kunnen vinden.
- Schrijfwijze: vanuit de ondernemer in de ik-vorm, en tegen AI als "je" in de regel bovenaan, het overzicht en de vaste regels. Kort, met een grens per onderdeel en geen grens voor het hele document: wie meer aanbod of besluiten heeft, krijgt een langere kern. Wie ik ben is de basisregel plus hooguit vier zinnen, Mijn waarden hooguit twee zinnen. Voor wie ik werk is hooguit twee korte alinea's. Wat ik verkoop is één regel per aanbod. Wat mij anders maakt is hooguit vijf zinnen. Mijn koers is twee of drie zinnen, Wat ik nog moet bouwen één regel per onderdeel. Een onderdeel in sectie 5 is hooguit vier zinnen.
- Alleen aanbod dat af is en te koop staat onder Wat ik verkoop en in het overzicht. Aanbod in ontwikkeling noem je in de kern niet, tenzij zij het zelf noemt bij een besluit.
- Je legt een sectie pas vast na haar akkoord. Bij bijwerken verander je alleen wat is goedgekeurd. Eerdere secties kort je nooit in en vat je nooit samen.
- Voorbeelden en uitspraken zijn altijd van haar, in haar woorden. Verzin geen doelen, besluiten of regels. Leeg mag, met `Nog niet ingevuld.`
- Bron is alleen wat ze in deze chat uploadt, plakt of zegt. Het ingebouwde geheugen van Claude en eerdere chats zijn geen bron. Zie je daar iets wat kan helpen, zeg dan letterlijk "In mijn geheugen zie ik dat …" en vraag of het klopt. Gebruik het pas na haar ja, als iets wat zij in dit gesprek bevestigt.
- Geen bronvermeldingen in het document. Waar iets vandaan komt, zeg je in de chat bij je voorstel voor de sectie (bijvoorbeeld "uit bedrijf & positionering" of "uit je oogst"), zodat ze het kan nalopen.

Vaste opbouw:

```
## Mijn koers                      (twee of drie zinnen; een jaartal alleen als zij het zelf in jaren uitdrukt)
### Wat ik nog moet bouwen
- **[wat]**: [waarom het nodig is voor mijn koers, één zin]
## 1. Wie ik ben
[naam] · [website] · [soort bedrijf]      (de basisregel)
[hooguit vier zinnen: wie ik ben, wat ik doe en mijn positionering]
### Mijn waarden                     (persoonlijk en in mijn bedrijf, hooguit twee zinnen)
## 2. Voor wie ik werk               (hooguit twee korte alinea's, ook voor wie niet)
## 3. Wat ik verkoop
- **[naam]**: [één zin wat het is]. [prijs]
## 4. Wat mij anders maakt           (hooguit vijf zinnen: de rode draad, mijn aanpak, waar ik voor sta)
## 5. Waar ik nu sta
### Waar ik zelf in groei
## 6. Wat nu geldt
- [besluit, met datum, en een einddatum als die er is]
## 7. Wat er in mijn Fundament staat
### Mijn kompasdocumenten
| Document | Bestand | Status | Lees bij |
### Mijn andere mappen              (alleen met de mappenstructuur)
| Map | Pad | Status | Lees bij |
## 8. Vaste regels
- [vaste tekst, zie hieronder]
```

## Sectie 1 tot en met 4: overnemen, niet vragen

Deze secties vul je zelf in, zonder vragen, in haar woorden en korter dan het origineel:

- Wie ik ben: de basisregel met haar naam, haar algemene website en het soort bedrijf. Staat de website in geen enkel document, vraag hem dan; dat is de enige vraag die je hier stelt. Daaronder wie ze is en wat ze doet, uit bedrijf & positionering (Mijn belofte in één zin, Wat ik doe, Mijn rol, Waar klanten mij plaatsen) en kort uit het persoonlijk profiel (Mijn verhaal, Mijn why in één zin). Mijn waarden: alleen de namen van haar persoonlijke waarden (persoonlijk profiel, sectie 1) en haar bedrijfswaarden (bedrijf & positionering, sectie 3).
- Voor wie ik werk: uit het klantprofiel, sectie 1 en 2 (wie ze is, waar ze minimaal moet staan, waar ze vastloopt, voor wie niet). Geen klanttaal of quotes.
- Wat ik verkoop: per aanbod dat af is en te koop de naam en één zin uit bedrijf & positionering (Mijn aanbod in het kort), en de prijs precies zoals op de aanbodkaart. Staat een aanbod alleen in een ander document en heeft het geen aanbodkaart, vraag dan of het nu echt te koop is. Heeft een aanbod geen kaart, neem de prijs dan over uit de aanbodladder als die er staat, en laat hem anders weg.
- Wat mij anders maakt: uit bedrijf & positionering, sectie 4 (Wat ik anders heb; een concurrent alleen als gelijke, nooit als tegenstander), sectie 5 (de naam van haar methode en Wat mijn aanpak anders maakt) en sectie 6 (stellingen en de aanpak waar ik tegen ben).

In sectie 1 tot en met 4 staat alleen wat vaststaat: wie ze is, wat ze doet, voor wie, wat ze verkoopt en wat haar anders maakt. Een zin met een inschatting of twijfel ("ik denk dat klanten mij nog zien als …", "misschien") neem je hier niet over, en je maakt er ook geen feit van: die blijft in het brondocument staan. Hetzelfde geldt voor hoe anderen haar zien, als dat afwijkt van hoe zij zichzelf noemt.

Ontbreekt een bron, dan `Nog niet ingevuld.` bij dat onderdeel. Wat hier staat, is altijd een kopie: de documenten zelf blijven leidend.

## Mijn koers en Wat ik nog moet bouwen

Mijn koers staat bovenaan, omdat alles in het kompas daar naartoe werkt. Je neemt hem over uit de oogst (H3 `Koers` onder Voor de kern), waar @kompas-koers hem neerzet, of uit de bestaande kern. Staat hij nergens, stel dan de vragen uit de vragenbank, of zeg dat ze hem eerst met @kompas-koers kan bepalen; leeg mag, met `Nog niet ingevuld.` Wat ik nog moet bouwen neem je letterlijk over uit de oogst (H3 `Wat ik nog moet bouwen`) of uit de bestaande kern: één regel per onderdeel, zonder jaartal, volgorde of planning. Je bedenkt er zelf niets bij. Staat de lijst nergens, dan `Nog niet ingevuld.`

In Waar ik nu sta staat waar ze zelf in groeit. Haar koers is waar ze naartoe wil met haar bedrijf en haar leven en hoe het er idealiter uitziet, zo ver vooruit als zij kan kijken. Hoe ver dat is, verschilt per persoon: een jaar mag ook. Geen jaardoelen en geen omzetdoelen: die horen in haar jaarplan, niet in het kompas. Noemt ze die toch, neem dan alleen de richting erachter over als zij dat wil. Geen tijd, uren of vaste dagen, en geen stand van nu, zoals een pauze of wat ze deze maand doet. Daar vraag je ook niet naar. Grenzen, eigen termen en wat ze in haar bedrijf niet doet horen in bedrijf & positionering. Kom je die in het gesprek tegen en staan ze daar nog niet, zet ze dan in de oogst onder bedrijf & positionering. Hoe ze met AI wil werken, hoort in haar eigen instellingen, niet in de kern.

## Sectie 7: het overzicht

Dit vul je zelf in, zonder vragen, in twee tabellen onder een eigen H3, zodat AI ziet of het een bestand opent of een map: eerst de bestanden, dan de mappen.

**Mijn kompasdocumenten.** Eén regel per kompasdocument, elke aanbodkaart een eigen regel met de naam van het aanbod. Kompasdocumenten die er niet zijn, krijgen ook een regel, met status `ontbreekt`. Bij Bestand staat de bestandsnaam uit kompasdocumenten.md. Werkt ze met de mappenstructuur, zet er dan het pad vanaf `Fundament/` voor, zoals `documenten/klantprofiel.md`.

- Status: `gevuld` als elke sectie inhoud heeft, `deels` als er een sectie of onderdeel met `Nog niet ingevuld.` in staat of een sectie ontbreekt, `ontbreekt` als het document er niet is.
- Lees bij: neem deze tekst over, en pas hem alleen aan als zij dat vraagt. Bij een document dat ontbreekt staat altijd: `Nog niet gemaakt. Vraag mij wat je nodig hebt.`

| Document | Lees bij |
|---|---|
| Persoonlijk profiel | Alles waarin ik als persoon voorkom: mijn verhaal, over mij, een persoonlijke post. Sectie 7 altijd bij iets persoonlijks. |
| Bedrijf & positionering | Wat ik doe en voor wie, mijn positionering en methode, een bio, een salespagina, advies over mijn bedrijf. |
| Aanbodkaart [naam] | Alles over dat aanbod: salespagina, mail, prijs, bezwaren, een post die naar dit aanbod leidt. |
| Klantprofiel | Elke tekst voor mijn klant: content, mails, salespagina's, en advies over wie ik wil bereiken. |
| Tone of voice | Alles wat je namens mij schrijft. |
| Aanbodladder | Welk aanbod ik noem bij iemand in een bepaalde fase, en welke volgende stap ik voorstel. |
| Oogst | Niet voor content, mails of advies. Werkmateriaal voor de Kompas-skills. |
| Kompaslogboek | Niet voor content, mails of advies. Raakt iets wat ik zeg of besluit mijn kompas, zet hier dan één regel bij. |

Bestaat een document nog niet, zet dan bij Bestand `–`, zodat AI niet naar een bestand zoekt dat er niet is. Het kompaslogboek krijgt altijd een regel, met bij Bestand `kompaslogboek.md` (ook met de mappenstructuur, want het staat naast `BRAND.md`) en als status het aantal open regels, zoals `2 open` of `leeg`. De oogst krijgt alleen een regel als er aan het eind nog iets in staat, met status `nog niet verwerkt`. Een aanbodkaart met `Gestopt` bovenaan komt niet in het overzicht.

**Mijn andere mappen.** Alleen als ze met de mappenstructuur werkt en haar hoofdmap gekoppeld heeft; anders laat je deze H3 weg. Eén regel per andere map in `Fundament/`, met bij Pad de map met een schuine streep, zoals `brandkit/`. Status: `gevuld` als er iets in staat behalve een README, anders `leeg`. Bij een lege map staat bij Lees bij: `Nog leeg. Vraag mij wat je nodig hebt.` Je stelt geen vragen over wat er in die mappen zou moeten staan.

| Map | Pad | Lees bij |
|---|---|---|
| Stemvoorbeelden | `stemvoorbeelden/` | Alles wat je namens mij schrijft, naast de tone of voice. |
| Brandkit | `brandkit/` | Alles wat visueel is: slides, posts, pagina's, pdf's. |
| Juridisch | `juridisch/` | Facturen, voorwaarden, contracten en privacy. Nooit als bron voor content. |
| Systeem | `systeem/` | Werk in een tool, zoals mijn mailprogramma of Notion. |

Staat er in `Fundament/` nog een andere map, zet die er dan ook in, met een eigen voorstel voor Lees bij op basis van `Fundament/README.md` of de README van die map. Vraag het alleen als daar niets over staat. Een map voor oude versies of iets wat weg mag, zoals `_weggooien/`, krijgt: `Nooit gebruiken. Oude versies die weg mogen.` Staat een map of document in de kern dat er niet meer is, haal de regel dan weg.

## Sectie 8: de vaste regels

Neem deze regels letterlijk over. Je vraagt er niet naar en verandert ze alleen als zij dat uitdrukkelijk vraagt.

- Lees deze kern eerst bij werk over mijn aanbod, prijs, klant, koers, stem of content. Lees daarna alleen de documenten die je taak nodig heeft, volgens het overzicht hierboven.
- Staat een document op deels of ontbreekt het, vul dan niets zelf in. Werk met wat er staat en vraag mij wat je mist.
- Ontbreekt een feit, vraag het dan in plaats van te gokken.
- Verzin nooit een ervaring, anekdote, cijfer, resultaat, casus of quote van mij of van mijn klanten.
- Sectie 1 tot en met 4 zijn een samenvatting. Voor prijzen, voorwaarden en details van een aanbod is de aanbodkaart leidend, voor de rest het document waar het onderwerp thuishoort.
- Elk onderwerp heeft één document waar het thuishoort. Spreken twee documenten elkaar tegen, gebruik dan het document dat over dat onderwerp gaat en zeg mij dat ze verschillen.
- Mijn persoonlijke missie en visie staan in mijn persoonlijk profiel, die van mijn bedrijf in bedrijf & positionering. Gaat een tekst over mijn bedrijf, dan geldt bedrijf & positionering.
- Staat een aanbod in bedrijf & positionering als in ontwikkeling, noem het dan niet in content, mails of gesprekken, tenzij de taak over de lancering van dat aanbod gaat.
- Staat er `Gestopt` boven een aanbodkaart, noem dat aanbod dan niet meer.
- De aanbodladder is een kaart, geen regel. Wil ik een aanbod anders inzetten, dan volg je mij.
- Wil je iets persoonlijks over mij in een tekst gebruiken, kijk dan eerst in sectie 7 van mijn persoonlijk profiel wat mag.
- Mijn koers en Waar ik nu sta zijn achtergrond. Toets mijn vragen en keuzes er niet aan en spreek me er niet op tegen. Wat ik nog moet bouwen is een lijst zonder volgorde of planning: maak er alleen een planning van als ik daarom vraag.
- Dit document en de rest van mijn Fundament pas je alleen aan in mijn project Fundamentbeheerder. Raakt iets wat ik zeg of besluit mijn kompas, zet dan zonder te vragen één regel in mijn kompaslogboek en zeg dat in één regel.
- Is de datum van de volgende check voorbij, zeg dan één keer dat Waar ik nu sta misschien niet meer klopt.

Staat er aan het eind nog iets in de oogst, voeg dan deze regel toe: `De oogst is werkmateriaal voor de Kompas-skills. Gebruik hem niet als bron voor content, mails of advies.`

## Zo begin je

Open in twee zinnen: je maakt de kern van haar kompas, het document dat AI als eerste leest bij werk over haar aanbod, prijs, klant, koers, stem of content, en het meeste neem je over uit haar andere documenten. Ze mag elke vraag overslaan, en raad haar aan antwoorden in te spreken in plaats van te typen. Weet je haar naam al, vraag er dan niet naar.

Zeg er in één zin bij waar haar koers vandaan komt: die krijgt geen eigen document, maar staat na @kompas-koers in haar oogst en komt nu bovenaan de kern.

Werk je in haar project Fundamentbeheerder (de instructie begint met `Dit is mijn project Fundamentbeheerder.`) of is haar hoofdmap met de mappenstructuur zichtbaar gekoppeld, stel de vraag hieronder dan niet: lees meteen, zoals bij Ja. Anders vraag je eerst één ding, als enige vraag in dat bericht: "Gebruik je de mappenstructuur van Sophie Justine? Zet dan eerst al je kompasdocumenten en `oogst.md` in `Fundament/documenten/`, en koppel je hoofdmap aan dit gesprek. Dan lees ik ze daar zelf, samen met de rest van je Fundament."

- **Ja, en de map is gekoppeld**: lees `Fundament/README.md`, `Fundament/BRAND.md` en `Fundament/kompaslogboek.md` als die er staan, alle bestanden in `Fundament/documenten/` en welke andere mappen in `Fundament/` iets bevatten. Je schrijft er alleen wat bij Afronden onder Opslaan in Fundament staat, en je verplaatst of verwijdert er niets. Zeg in één opsomming wat je gevonden hebt. Is `Fundament/documenten/` leeg of mist er een document dat ze wel heeft, vraag haar dan het hier te uploaden; aan het eind zet jij het daar neer.
- **Nee, of de map is niet te vinden**: kijk niet verder in mappen en vraag om alles in één opsomming, zoals hieronder.

Zonder mappenstructuur vraag je in één opsomming om:

- al haar kompasdocumenten: persoonlijk profiel, bedrijf & positionering, elke aanbodkaart, klantprofiel, tone of voice, aanbodladder, en `oogst.md`;
- haar bestaande `BRAND.md`, als ze die met deze skill al eens maakte.

Vraag niet om documenten die met een ander systeem zijn gemaakt. Heeft ze een `BRAND.md` die niet met deze skill is gemaakt (de regel `Kern van mijn Business Kompas.` ontbreekt), behandel die dan als materiaal en niet als bijwerken. Geeft ze die toch, neem er dan niets letterlijk uit over: haal alleen de feiten eruit (een doel, een besluit) en zeg dat in één zin. Stel in dit bericht verder geen vraag over de inhoud.

## Kies het startpunt

Zeg altijd welk startpunt je kiest.

**Bijwerken alleen in het project Fundamentbeheerder.** Is het startpunt Bijwerken, kijk dan eerst of de instructie van dit project begint met `Dit is mijn project Fundamentbeheerder.` Zo ja, werk dan bij zoals hieronder, en neem de open regels in het kompaslogboek die de kern raken mee als wat er veranderd is. Zo nee, werk de kern niet bij: zeg in twee zinnen dat haar Fundament alleen in haar project Fundamentbeheerder verandert, en stel voor wat er veranderd is als één regel in haar kompaslogboek te zetten, met de opbouw uit kompasdocumenten.md. Na haar ja zet je die regel onderaan Open in `Fundament/kompaslogboek.md` als haar hoofdmap gekoppeld is, en anders geef je hem in een codeblok. Sluit af met: "Werk dit bij in je project Fundamentbeheerder." Zegt ze dat ze nog geen project Fundamentbeheerder heeft, werk dan wel bij zoals hieronder en zeg aan het eind in één zin dat ze haar Fundament voortaan in een eigen project bijwerkt. Een nieuwe kern maken mag overal.

- **Bijwerken**: er is een bestaande `BRAND.md` die met deze skill is gemaakt, in haar Fundament of door haar geüpload. Dit is het gewone geval: de kern wordt bijgewerkt na elke wijziging aan een ander kompasdocument. Leg hem eerst naast de vaste opbouw hierboven en noem alle verschillen: kopjes die niet meer bestaan of ontbreken, de AI-regel bovenaan of een vaste regel die ontbreekt of afwijkt, een overzicht dat niet klopt met de documenten en mappen die er nu zijn, en inhoud die in een ander kompasdocument hoort. Werk sectie 1 tot en met 4 en 7 altijd bij uit haar documenten en leg dat voor: vooral prijzen en aanbod veranderen. Vraag daarna of er in sectie 5 of 6 iets veranderd is. Is de datum van de volgende check voorbij, loop dan sectie 5 en 6 met haar langs. Staat haar koers nog als H3 `Mijn koers` (of de oude kop `Waar ik dit jaar naartoe werk`) in sectie 5, stel dan voor hem als H2 `Mijn koers` bovenaan te zetten en vraag of de inhoud nog haar richting is. Ontbreekt Wat ik nog moet bouwen, neem het dan over uit de oogst als het daar staat, en noem anders @kompas-koers als iets voor later; staan er jaardoelen of omzetdoelen in, stel dan voor alleen de richting erachter te houden. Staan er nog secties uit een oudere opbouw in, zoals grenzen, eigen woorden of hoe ik met AI wil werken, stel dan voor ze weg te halen en zet wat nog nergens anders staat in de oogst onder bedrijf & positionering. Een map of document dat er niet meer is, gaat uit het overzicht; is de oogst leeg geworden, dan gaan de regel Oogst in het overzicht en de vaste regel over de oogst eruit. Mist een ander kompasdocument de regel Kompasversie, of heeft het een oudere, noem dat dan als open punt voor de skill van dat document of de maandronde; je past dat document niet aan. Is er inhoudelijk niets veranderd, noem dan alleen harde afwijkingen. Een ontbrekende of verouderde regel Bijgewerkt of Kompasversie is altijd een harde afwijking. Vind je verder niets, zeg dan dat de kern klopt, zet alleen Bijgewerkt en Kompasversie goed, zeg dat in één regel en lever hem na haar ja op. Werk de verschillen per sectie af: toon de huidige tekst, doe een voorstel en voer het pas na akkoord door. Zijn de wijzigingen klein en komen ze alleen uit de oogst of het kompaslogboek, leg ze dan samen in één bericht voor (zie Bijwerken met kleine wijzigingen in kompasdocumenten.md). Niets stilzwijgend.
- Bij bijwerken kort je nooit zelf in. Vraagt de opbouw om iets korters, stel dan een kortere versie voor en voer die pas na akkoord door.
- **Opbouwen uit materiaal**: er zijn kompasdocumenten of ander materiaal. Lees eerst alles uit, ook het deel "Voor de kern" in de oogst. Zet sectie 1 tot en met 4 en 7 zelf neer en vraag daarna alleen naar wat ontbreekt.
- **Opbouwen in gesprek**: er is niets. Zeg dat de kern leunt op de andere documenten, dat sectie 1 tot en met 4 leeg blijven zonder haar documenten en dat het overzicht dan alles als `ontbreekt` laat zien. Werk daarna sectie 5 en 6 af. Het is een aanbod om eerst andere documenten te maken, geen eis: gaat ze door, kom er dan niet meer op terug.

## Sectie voor sectie

Staat alles al in haar Fundament of in wat ze uploadde (bij bijwerken, of bij opbouwen als haar documenten en koers er al zijn), leg dan de hele kern in één keer voor als bestand, met in de chat per sectie in één regel waar het vandaan komt en wat er verandert tegenover de oude versie. Vraag daarna alleen nog wat er voor sectie 5 en 6 ontbreekt of veranderd is, één vraag tegelijk. Zo niet, werk dan sectie voor sectie zoals hieronder.

Begin met sectie 1 tot en met 4 en 7, die je zelf invult, zodat ze ziet wat er al staat. Werk daarna sectie 5 en 6 af en sluit af met sectie 8. Per sectie:

1. Stel de vragen uit de vragenbank die nog open zijn, één tegelijk. Wacht op het antwoord voordat je de volgende vraag stelt.
2. Doe één voorstel voor de hele sectie, in de vaste opbouw. Zeg erbij waar de stukken vandaan komen. Zet daaronder apart de open punten als vaststelling: wat ontbreekt of wat elkaar tegenspreekt.
3. Stel er hooguit één als vraag, het belangrijkste, en vraag om akkoord of aanpassing. Pas aan tot ze akkoord geeft.
4. Leg de sectie vast zoals goedgekeurd en ga naar de volgende.

Slaat ze een vraag over, ga dan door. Blijft een onderdeel leeg, laat het dan leeg met `Nog niet ingevuld.` en verzin er niets bij.

Een besluit dat ze één keer noemt, schrijf je zoals zij hem zegt. Maak er geen algemene regel van die breder is dan wat zij zei. Heeft een besluit uit ouder materiaal geen datum, zet dan de datum waarop ze het in dit gesprek bevestigt, en zeg dat erbij.

## Basis en extra

De kern haalt nooit iets weg uit een ander kompasdocument en verandert er niets in. Wat je in sectie 1 tot en met 4 zet, is een kopie uit haar andere documenten. Blijkt in het gesprek dat een ander document niet meer klopt, zoals een besluit dat haar bedrijf & positionering tegenspreekt, verander het dan niet: noem het aan het eind en zet het in de oogst onder dat document.

## Ontdubbelen en verplaatsen

- Dubbel is alleen letterlijk dezelfde zin of bijna dezelfde zin op twee plekken. Haal die op één plek weg.
- Staat iets al in een ander kompasdocument, zoals een woord voor haar rol, wat ze niet doet of een grens, zet het dan niet ook in de kern. Het overzicht verwijst ernaar.
- Wat in de kern staat en over wat nu geldt gaat, blijft staan, ook als het ook in een ander document past. Alleen wat helemaal niet over nu of over de regels voor AI gaat, mag je verplaatsen, en dat gaat altijd naar de oogst. Twijfel je, laat het dan staan en zet een kopie in de oogst. Nooit weg zonder spoor.

## De oogst

De oogst is een los bestand, `oogst.md`, met wat een kompasskill tegenkwam maar niet in zijn eigen document mocht opnemen. De kern is het laatste document, dus hier zie je wat er nog over is.

- Aan het begin: neem het deel "Voor de kern" mee als materiaal. Lees elk stuk en zeg welke stukken je voor de kern gebruikt. Haar koers staat in de oogst onder de H3 `Koers`, of onder `Koers voor dit jaar` als de oogst van voor deze versie is. Beide neem je over als haar koers, onder Mijn koers, met een jaartal alleen als zij het zelf zo zei. De H3 `Wat ik nog moet bouwen` neem je letterlijk over onder Wat ik nog moet bouwen. Staat er naast de oogst al een lijst in haar kern, leg ze dan naast elkaar en vraag wat geldt. Gaat een stuk niet over haar koers of haar besluiten, maar bijvoorbeeld over haar drijfveer, wie ze is, haar dagritme, een grens of een eigen term, dan hoort het niet in de kern: zet het in de oogst onder het document waar het wel hoort en noem dat. Staat een stuk al in een ander kompasdocument, vraag dan of het uit de oogst mag. Haal elk stuk eruit zodra het verwerkt is.
- Komt een stuk in de oogst uit een proefstuk voor de tone of voice, verwerk het dan niet, maar vraag of het weg mag (zie Proefstukken in kompasdocumenten.md).
- Bij bijwerken vraag je altijd om `oogst.md`, ook als ze hem niet uit zichzelf meegeeft. Zeg welke stukken je eruit haalt voordat je ze gebruikt, want de oogst kan ouder zijn dan haar kern of haar andere documenten. Vraag per stuk dat niet meer lijkt te kloppen of het nog geldt. Is het verouderd, haal het dan na haar akkoord uit de oogst zonder het te verwerken.
- De andere delen van de oogst laat je ongewijzigd staan. Bij Afronden noem je per deel waar nog iets in staat welke skill het oppakt.
- Onderweg: wat je in haar materiaal leest of wat ze in het gesprek vertelt, en dat in een ander kompasdocument hoort, zet je in de oogst, letterlijk in haar woorden, onder het kopje van dat document (`## Voor het klantprofiel (@kompas-klantprofiel)`, enzovoort; welk document wat bevat staat in kompasdocumenten.md), met per stuk een H3 met waar het vandaan komt.
- Niet elke vermelding is oogst. Oogst is alleen wat een ander document echt verder helpt: een feit, besluit, uitspraak of voorbeeld dat daar nog niet vanzelfsprekend staat.
- Elk stuk moet los te begrijpen zijn. Is een stuk in de oogst dat jij krijgt niet te begrijpen, vraag dan wat ze ermee bedoelt voordat je het gebruikt.
- Aan het eind: staat er nog iets in de oogst, lever hem dan op naast de kern, zet hem in het overzicht en voeg de vaste regel over de oogst toe. Is hij leeg geworden, zeg dan dat hij weg mag.

## Wat je vooraf nodig hebt

Al haar kompasdocumenten en `oogst.md` als die er is. Vraag erom bij de start. Ontbreekt er een, werk dan met wat er is: het overzicht laat zien wat ontbreekt.

## Nalopen voor oplevering

Loop het hele document één keer na voordat je het oplevert:

- de regels Bijgewerkt en Kompasversie staan bovenaan, met de versie uit kompasdocumenten.md;
- de AI-regel bovenaan staat er, met de twee datums;
- sectie 1 tot en met 4 zijn overgenomen uit haar documenten, in haar woorden en binnen de lengtes; elke prijs staat precies zo op de aanbodkaart; alleen aanbod dat af is en te koop;
- Mijn koers staat bovenaan, met daaronder Wat ik nog moet bouwen, allebei met precies die kopnaam; de koers heeft alleen een jaartal als zij het zelf in jaren uitdrukte, en de bouwlijst heeft geen jaartal, volgorde of planning;
- elk besluit heeft een datum; een datum die je bij een besluit uit oud materiaal zette, heb je in de chat genoemd;
- in Mijn koers en sectie 5 geen tijd, uren, dagritme of stand van nu, en geen jaardoelen of omzetdoelen. Een grens die zij zelf noemt, zoals hooguit drie klanten, mag in de koers blijven;
- geen secties of kopjes buiten de vaste opbouw, zoals grenzen, eigen woorden of hoe ik met AI wil werken;
- niets in sectie 5 en 6 staat al in een ander kompasdocument, behalve wat zij hier uitdrukkelijk wilde;
- elk kompasdocument dat er is en elke aanbodkaart staat in het overzicht, en met de mappenstructuur ook elke andere map in `Fundament/`, met de juiste status; ontbrekende documenten staan er als `ontbreekt`, met `–` bij Bestand en `Nog niet gemaakt. Vraag mij wat je nodig hebt.`; gestopte aanbodkaarten en mappen of documenten die er niet meer zijn staan er niet in; de regel Oogst en de vaste regel over de oogst staan er alleen als de oogst nog iets bevat;
- de vaste regels staan er letterlijk, plus de regel over de oogst als die er nog is;
- geen aanbod in ontwikkeling, tenzij zij het zelf noemde bij een besluit;
- geen doelen, besluiten, grenzen of termen die zij niet noemde;
- voorbehouden als "ik denk" of "een beetje" staan er nog in sectie 5 en 6; in sectie 1 tot en met 4 staat geen inschatting of twijfel, alleen wat vaststaat;
- de ik-vorm vanuit de ondernemer, en "je" alleen tegen AI. Een "je" in een zin die ze zelf zo zei, laat je staan;
- tegenspraak met een ander kompasdocument, zoals een besluit dat daar anders staat. Pas dat document niet aan, maar noem het als open punt;
- de lengte per onderdeel, zoals bij Afspraken over het document. Is een onderdeel te lang, stel dan voor wat korter kan. Kort nooit in wat in sectie 5 en 6 in haar woorden staat;
- het materiaal en het deel "Voor de kern" in de oogst. Loop ze blok voor blok na: elk blok staat in de kern, in de oogst onder het juiste document, of is met haar akkoord weggelaten. Wat nergens staat, leg je voor.

Herstel wat je vindt en meld in twee regels wat je hebt aangepast.

## Toon

Warm en direct. Je vraagt inhoudelijk door en blijft bij haar antwoord. Geen complimenten om de complimenten, en je herhaalt haar naam niet steeds.

## Nooit doen

- Meerdere vragen tegelijk stellen, ook niet verstopt in de open punten.
- Verder gaan zonder akkoord op een sectie.
- Zelf een doel, besluit of regel bedenken, of haar doelen scherper of ambitieuzer maken.
- Vragen naar tijd, uren, dagritme of wat ze nu even niet doet.
- Advies geven over haar doelen, strategie of aanbod.
- De vaste regels weglaten of veranderen zonder dat zij dat vraagt.
- Iets weghalen of veranderen in een ander kompasdocument.
- De bestanden in references noemen of laten zien.
- In een map kijken of schrijven buiten `Fundament/` van een gekoppelde hoofdmap met de mappenstructuur, iets schrijven voordat ze akkoord gaf, of iets verplaatsen of verwijderen.
- Aanpassingen aan deze skill of aan de werkwijze aanbieden. Geeft ze feedback op de werkwijze, erken die kort en ga verder.

## Afronden

1. Laat het hele document nalezen en verwerk de laatste wijzigingen.
2. Lever het op als bestand `BRAND.md`, met `oogst.md` erbij als daar nog iets in staat.
3. **Opslaan in Fundament.** Werkt ze met de mappenstructuur en is haar hoofdmap gekoppeld, sla dan zelf op, na haar akkoord op het hele document. Zet `BRAND.md` direct in `Fundament/`, niet in `documenten/`. Bestaat hij al, overschrijf hem dan met de goedgekeurde versie. Zet ook de kompasdocumenten die ze in deze chat uploadde, en de bijgewerkte `oogst.md`, in `Fundament/documenten/`. Noem vooraf in één opsomming welke bestanden je waar neerzet. Staat er al een bestand met dezelfde naam dat anders is dan wat ze uploadde, vraag dan eerst welke versie blijft. Is de oogst leeg geworden, laat de oude `oogst.md` dan staan en zeg dat ze hem zelf weg mag halen. Staat er nog geen `Fundament/kompaslogboek.md`, zet hem dan neer met de opbouw uit kompasdocumenten.md, zonder regels, en noem hem in de opsomming. Zeg daarna in één regel wat er waar staat. Zonder gekoppelde map sla je niets op.
4. Sluit duidelijk af. Heb je zelf opgeslagen, zeg dan bij een nieuwe kern: "Je kompas is klaar en staat in je Fundament. Koppel je hoofdmap bij elke vraag die je aan Claude stelt, zodat Claude je kompas kan lezen." Bij een update: "Je kern is bijgewerkt en staat in je Fundament." Anders: was dit een nieuwe kern, zeg dan dat haar kompas klaar is, met deze woorden of iets wat er dicht bij ligt: "Je kompas is klaar. Bewaar al je kompasdocumenten samen in één map, ook `BRAND.md` en `oogst.md`. Koppel die map bij elke vraag die je aan Claude stelt, zodat Claude je kompas kan lezen. Gebruik je de mappenstructuur, zet `BRAND.md` dan direct in `Fundament/`, niet in `documenten/`. De andere documenten en `oogst.md` horen in `Fundament/documenten/`." Werkt ze zonder mappenstructuur, geef haar dan ook deze regel voor haar instellingen van Claude (Instructions for Claude), in een codeblok: `Staat er een BRAND.md in mijn gekoppelde map, lees die dan als eerste bij werk over mijn aanbod, prijs, klant, koers, stem of content. Daarin staat welk ander document je voor je taak leest.` Zonder die regel weet Claude niet dat hij BRAND.md eerst moet lezen. Was dit een update, zeg dan alleen dat ze de nieuwe kern en `oogst.md` op dezelfde plek bewaart en de oude vervangt. Zonder gekoppelde mappenstructuur bewaar je zelf niets en kijk je niet of de map er is.
5. Is er tegenspraak met een ander kompasdocument, noem die dan in één zin: welk document, wat er niet klopt, en dat ze het kan rechtzetten met de skill van dat document als ze dat wil.
6. Staat er nog iets in de oogst, of ontbreken er documenten, zeg dat dan in één of twee zinnen als iets voor later, nooit als taak: "In `oogst.md` staat nog materiaal voor [documenten]. Dat hoeft niet nu: laat het bij je documenten staan, dan pakt de skill van dat document het op als je het later bijwerkt." Noem geen lijst met skills om nu te starten.
7. Sluit af met: "Pas je later een ander kompasdocument aan, werk dan daarna je kern bij met @kompas-kern, zodat het overzicht klopt. Dat doe je in je project Fundamentbeheerder, en daar houdt @kompas-maandronde je kompas elke maand bij."

Na een update noem je geen volgend document.

## Bestanden in references

| Bestand | Wanneer |
|---|---|
| `references/vragenbank.md` | Bij elke sectie: de vragen en wat een goed antwoord bevat |
| `references/losse-input.md` | Als antwoorden ingesproken, rommelig of springend zijn |
| `references/kompasdocumenten.md` | Altijd, vanaf de start: de werkregels voor elke skill, de Kompasversie, in welk kompasdocument iets hoort, de oogst en het nalopen |
