# Ontwerp en positionering — Epic green cards

Dit bestand legt het ontwerp vast. De casusinhoud staat in `casus-uwi.md` en de technische stand in `CLAUDE.md`. Dit bestand gaat over waarom het spel zo werkt en wat er na de UWI-casus komt.

## Doel en positionering
- **Doel:** studenten farmacie en geneeskunde die nog niet voorschrijven leren redeneren over medicatiebewaking in de eerste lijn en op de polikliniek: prioriteren, context wegen, veilig voorschrijven en bijsturen. Het spel moet helpen tegen alert-fatigue.
- **Kader:** het spel is een bijdrage aan de WIG "verantwoord leren met AI" (UKO, Radboudumc).
- **Referentie:** GeriatriX (Radboudumc, RCT 2014). Spelers voelden zich daarna bekwamer, maar hun kennis nam objectief niet toe. Epic green cards claimt **objectief leerrendement** op bewaking, interacties en bijsturen. Waar het kan, gebruiken we bestaande toetsinstrumenten opnieuw.
- **Fase 1** (dit prototype): gescripte Socratische feedback, opgebouwd als een eindige beslisboom.
- **Fase 2:** AI-Socratische feedback. Dat is de kern van de WIG: zonder deze laag telt het spel niet als WIG-bijdrage.

## Vaste ontwerpprincipes
Deze principes worden niet heropend zonder nieuwe reden.
- Het spel toetst redeneren, niet of de speler middelen herkent.
- Het spel begint na de diagnose; die staat op de patiëntkaart.
- Kern-loop: patiëntkaart lezen → handelen met kaarten → de downside laat zich zien → Socratische feedback → herkansing.
- Een quiz is niet het spel. De mechaniek is handelen met kaarten in een zelfgekozen volgorde, niet een antwoord aanklikken.
- De card physics respecteren PK/PD en interacties. Elke kaart heeft een verplicht downside-veld.
- Het spel dwingt alleen echte klinische invarianten af. Meerdere geldige volgordes zijn toegestaan.
- Kaartlabels zijn neutraal en verraden geen timing of oplossing.
- Feedback is scherp-Socratisch en zegt niet voor.
- Veiligheid is een poort, geen score-as. Score-assen zijn bijvoorbeeld duurzaamheid en doelmatigheid. Meerdere goede antwoorden leveren verschillende voorschrijfprofielen op.
- Alleen de eerste poging op een episode telt als meting.

## Opbouw van een casus
- **Toestandsgraaf per patiënt:** tussen episodes verandert de context, binnen een episode de ernst. Klinische regels hangen aan de toestand, niet aan de route. Collega's leveren casussen aan in dit format (`tools/casusbouwer.html`).
- **Moeilijkheid via knoppen:** zichtbaar repertoire, acties per dag, gebeurtenissen, patiëntmodifiers en feedback. Een level is een benoemde combinatie van knopstanden. Een casus kan later alleen vanaf een bepaald level beschikbaar zijn.
- **Patiëntvarianten** (man, morbide obees, kwetsbaar, zwanger) vormen een derde laag die de inhoud van de kaarten verandert. Die laag komt na de tutorial.
- Een dalende nierfunctie is een gebeurtenistype dat in meerdere casussen terugkomt.

## Spelplan na UWI
- **Tutorial:** drie eerstelijnscasussen, elk met één signatuurvaardigheid:
  - **UWI:** veranderende context (gebouwd).
  - **Pijn:** interacties (NSAID + ASA, triple whammy, naproxen: CV- tegenover GI-risico).
  - **Diabetes:** middelkeuze per patiënt, met minstens twee patiëntprofielen die tot een andere keuze leiden.
- **Werkwijze:** één casus tegelijk, en eerst playtesten voordat er een casus bij komt. Een casus begint als specificatie. Vóór het bouwen liggen vast: de signatuurvaardigheid, het scoorbare spelersgedrag en de klinische invarianten met bron.
- **Uitbouw na de tutorial:**
  - triage: harde stop tegenover tempo
  - context-modifier via de patiëntkaart
  - voorschrijfcascade als brug naar deprescribing

## Geparkeerd
- Dosis door de speler aanpasbaar maken, eventueel met voorschrijven en dosis aanpassen als twee aparte kaarten.
- Meer uitleg en flavor per kaart in Hearthstone-stijl (de huidige vormgeving volgt de stijlgids Vonk & Vloeistof).
- Een afgeslankt repertoire in episode 1, dus minder keuzes in de tutorial.
- Mistral aanroepen vanuit Claude Code, met een overzicht van tests en uitkomsten.
- Tijd en tempo als score-as.
- EurOP2E: alleen later relevant, als externe referentie.

## Taakverdeling en bronnen
- **Klinische bronnen:** NHG-standaarden, het Farmacotherapeutisch Kompas, SIDRIK en de beslisregels van de KNMP. Per casus wordt eerst de bron benoemd; daarna worden de kaarten gevuld.
- **Validatie:** Bart Pouls valideert het voorschrijven en wat daarna komt. Diagnostiek en klinische context worden getoetst door een huisarts.
- **AI-inhoud:** klinische inhoud die door een AI-assistent is opgesteld, blijft concept met bronmarkering totdat die gevalideerd is.
