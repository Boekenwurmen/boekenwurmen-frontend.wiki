# ESLint Configuratie – Teamstandaarden

Ons `.eslintrc.cjs` bestand is aangepast om te voldoen aan de specifieke codeerstandaarden van het Boekenwurmen-team. Belangrijke aanpassingen zijn:  

- **TypeScript Support:**  
  We gebruiken de TypeScript parser en de `@typescript-eslint` plugin voor betere type-checking en linting van TypeScript code.

- **Eigen Stijlregels:**  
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