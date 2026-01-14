# GitHub Flow
GitHub Flow is een zeer eenvoudig model waarbij gewerkt wordt met een main branch en korte-termijn feature branches. Elke merge naar main wordt direct beschouwd als een release naar productie.

**Waarom dit niet paste:** Dit model gaat uit van Continuous Deployment. Voor ons project was er behoefte aan een duidelijkere scheiding tussen "develop" en een "stabiele release". Omdat we werkten met specifieke deadlines en oplevermomenten (milestones), bood GitHub Flow te weinig structuur om een versie uitgebreid te testen voordat deze officieel als voltooid werd gemarkeerd.

<img width="1400" height="788" alt="image" src="https://github.com/user-attachments/assets/76c87f56-859f-4a99-87b7-fc85e4af4569" />

# OneFlow
OneFlow lijkt op GitHub Flow, maar voegt een extra stap toe voor het uitbrengen van software (de "release"). Je hebt nog steeds maar één mainbranch, maar je kunt zijbranches aanmaken om de laatste foutjes uit een versie te halen voordat je deze definitief afmaakt.

**Waarom dit niet paste:** Hoewel OneFlow handiger is voor het maken van versies dan GitHub Flow, misten we nog steeds een "oefenplek". In OneFlow komt alles wat klaar is direct op de belangrijkste branch terecht. Wij wilden juist een extra tussenstap (de develop branch van Gitflow). Zo konden we verschillende onderdelen van het project eerst veilig samenvoegen en testen, zonder dat de allerbelangrijkste branch (de main) gevaar liep.    

<img width="1100" height="555" alt="image" src="https://github.com/user-attachments/assets/ed00a792-82c7-4c92-99e1-140f00e1cf42" />