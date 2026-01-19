# Releaseoverzicht — Boekenwurmen Frontend

Dit document bevat een samenvatting van alle releases in het project, met als doel nieuwe ontwikkelaars en testers snel op weg te helpen. In elke release vind je een beschrijving van de belangrijkste functionaliteiten, verbeteringen en veranderingen. Voor uitgebreide implementatiedetails kun je naar de gekoppelde pull requests en changelogs kijken.

---

## v1.0 — 2026-01-12
[Bekijk release v1.0 op GitHub](https://github.com/Boekenwurmen/boekenwurmen-frontend/releases/tag/v1.0)

![Release v1.0 screenshot](https://github.com/user-attachments/assets/4c188ce3-2c31-45dc-a28f-293e5a9c8f95)

### Belangrijkste wijzigingen
- Introductie van deployment-configuratiebestanden voor een soepelere uitrol in verschillende omgevingen.
- Diverse bugfixes en optimalisaties voor stabieler gebruik.
- Verbeterde vormgeving van de bibliotheekpagina, inclusief meer en fraaiere boekomslagen.
- Nieuwe uitlegfunctie voor moeilijke woorden, beschikbaar op desktop én mobiel zodat uitleg duidelijk zichtbaar is voor kinderen.
- Verbeteringen aan de TypeWriter-ervaring: leestekens zoals komma’s, punten, vraagtekens en uitroeptekens zorgen nu voor een natuurlijke ‘pauze’ bij het uittypen van tekst.
- De mogelijkheid om verhalen opnieuw te laten uittypen als je op dezelfde knop op de verhaalpagina blijft.
- Het wachtwoordveld toont nu tijdelijk je ingetikte wachtwoord als je op het oogje klikt.
- Nieuwe “wachtwoord vergeten” functionaliteit.
- Notificaties via Discord voor belangrijke gebeurtenissen (‘cin/discord’).
- De applicatie is verder geoptimaliseerd voor mobiel gebruik, met een dynamischer ontwerp en aanpassingen zodat de bibliotheek en andere pagina’s goed werken op kleinere schermen.
- De voortgang van de gebruiker binnen een verhaal wordt nu netjes opgeslagen.
- Aanpassingen op de adminpagina, waaronder een visueel verbeterd oogje voor wachtwoord tonen.
- Nieuwe mogelijkheid om van taal te wisselen in de applicatie.
- Toegevoegd: knop om de introductie over te slaan, registreren vanuit het introverhaal en kleine aanpassingen aan de gebruikersinterface.
- Diverse vertalingen en kleinere bugfixes.
- Nieuw eindscherm voor wanneer een verhaal is uitgespeeld.
- Extra testgevallen toegevoegd voor betere dekking.

Zie de [volledige changelog](https://github.com/Boekenwurmen/boekenwurmen-frontend/compare/v0.2...v0.3) voor iedere wijziging.

---

## v0.2 — 2025-12-15 ("Sprint 2")
[Bekijk release v0.2 op GitHub](https://github.com/Boekenwurmen/boekenwurmen-frontend/releases/tag/v0.2)

![Release v0.2 screenshot](https://github.com/user-attachments/assets/cabec89d-60c5-40b5-909b-84f79fd63c45)

### Belangrijkste wijzigingen
- Eerste versie van de Continuous Integration (CI) pipeline waardoor automatisch testen mogelijk is bij wijzigingen.
- Verbeterde linting en strengere code-regels om de kwaliteit te waarborgen.
- Introductie van een duidelijke startknop en welkom-tutorial mét typanimatie en demo-verhaal, inclusief unittests.
- Dockerbestanden toegevoegd voor eenvoudig deployen.
- De frontend is aangepast zodat deze klaar is om daadwerkelijk boeken en keuzes van de backend te ontvangen.
- Loading berichten verbeteren de gebruikservaring wanneer het laden langer duurt.
- Instelbare typesnelheid bij tekstuitvoer - toegankelijkheid verbeterd.
- Nieuwe leaderboard- en designaanpassingen, zodat voortgang inzichtelijk wordt.
- Custom 404-foutpagina.
- Mogelijkheid tot aanmaken van accounts geïntroduceerd.
- De bibliotheekpagina toegevoegd: hier kunnen gebruikers eenvoudig boeken selecteren.
- Inlogfunctie geïntroduceerd en geoptimaliseerd, inclusief unittests en visueel ontwerp.
- De verhaalpagina’s starten nu altijd op de juiste index.
- Functie toegevoegd waarmee spelers na het afronden van een verhaal direct terug kunnen naar het hoofdstukkenoverzicht.
- Registeren en inloggen worden nu correct verwerkt volgens backend-logica.
- Nieuwe verhalen toegevoegd aan de boekenkast (“de race tegen de tijd”).
- Oplossing voor diverse merge-bugs en foutmeldingen bij accountfuncties.

Zie de [volledige changelog](https://github.com/Boekenwurmen/boekenwurmen-frontend/compare/v0.1...v0.2) voor details.

---

## v0.1 — 2025-11-30 ("Sprint 1")
[Bekijk release v0.1 op GitHub](https://github.com/Boekenwurmen/boekenwurmen-frontend/releases/tag/v0.1)

![Release v0.1 screenshot](https://github.com/user-attachments/assets/fc49c91c-e26b-46b6-aa41-96931fc1f39f)

### Belangrijkste wijzigingen
- Eerste basisopzet en ontwerp van de frontend afgerond.
- Navigatiestructuur en de fundamentele componenten voor gebruikersinteractie zijn opgebouwd.
- Project is voorbereid zodat verdere functionaliteiten eenvoudig kunnen worden toegevoegd.
---

**Aan de slag en onboarding**
- Raadpleeg voor het opzetten van de omgeving de README.md in de repository.
- Zie de hierboven genoemde “Belangrijkste wijzigingen” per release voor een snelle indruk van wat er telkens toegevoegd of gewijzigd werd.
- Meer informatie over specifieke implementaties vind je bij de betreffende pull requests en changelogs.
