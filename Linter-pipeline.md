## 2.2 Linter toegevoegd en aangepast aan teamstandaard

Er is een linter toegevoegd aan de pipeline en aangepast zodat deze aansluit bij de coding standards van het team. De configuratie is bijgewerkt met specifieke afspraken over de opmaak en kwaliteit van de code:

- **Opmaakregels aangepast:** bijvoorbeeld spaties in arrays, maximaal aantal karakters per regel, geen onnodige lege regels, altijd enkele quotes en verplichte indentering van 2 spaties.
- **Naamgevingsconventies vastgelegd:** variabelen in camelCase of UPPER_CASE, typenamen in PascalCase, en toegestane leading underscores voor private properties/parameters.
- **TypeScript-specifieke regels toegevoegd:** gebruik van expliciete types, expliciete toegankelijkheid van leden, geen `any` types, en typedef verplicht voor variabelen en parameters.
- **Documentatie en import:** jsdoc-documentatie niet verplicht voor constructors en methoden, plugin voor imports toegevoegd, bestandsnamen plugin toegevoegd.
- **Uitzonderingen en ignores ingesteld:** node_modules, build, dist, en type declaration files worden uitgesloten van linting.

Deze instellingen zorgen ervoor dat de codebase consistent blijft, en dat de lint-controle zowel lokaal als in de CI wordt uitgevoerd volgens de teamafspraken.
  Regels voor bijvoorbeeld spaties, quotes, en maximale regellengte zijn afgestemd op onze voorkeuren (zoals 2 spaties voor indentatie en maximaal 100 tekens per regel).

- **Strikte Typing:**  
  Expliciete types zijn verplicht voor functies, parameters en variabelen om typefouten te voorkomen.

- **Naming Conventions:**  
  Namen van variabelen, klassen en parameters moeten voldoen aan camelCase, PascalCase of UPPER_CASE, afhankelijk van het type.

- **Documentatie:**  
  Met de JSDoc plugin wordt gecontroleerd op aanwezigheid van documentatie bij publieke methodes.

- **Plugins:**  
  Extra plugins zoals `jsdoc` en `filenames` zijn toegevoegd voor documentatie en bestandsnaamconventies.

- **Waarschuwingen en Fouten:**  
  Veel regels geven een waarschuwing in plaats van een fout, zodat je tijdens het ontwikkelen feedback krijgt zonder dat de build direct faalt.

Deze configuratie zorgt ervoor dat onze codebase consistent, goed gedocumenteerd en van hoge kwaliteit blijft, volgens de afspraken binnen ons team.