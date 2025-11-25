<img width="707" height="434" alt="image" src="https://github.com/user-attachments/assets/64a19355-d07c-423b-9286-4e4d63204c5d" />

## Feature Ontwikkelingscyclus (Gitflow)
Alle nieuwe features (de blauwe cirkels in het diagram) wordt ontwikkeld in een Feature branch, gemaakt vanuit develop op deze manier: 


De volgende stappen beschrijven de standaard workflow voor het ontwikkelen en integreren van een nieuwe feature. Features worden altijd gecreëerd vanuit de `develop`-branch en terug gemerged in `develop`.

| Actie | Commando | Toelichting |
| :--- | :--- | :--- |
| **Start Feature** | `git checkout -b feature/nieuwe-functionaliteit develop` | Maak een nieuwe branch. Gebruik een korte, duidelijke naam (`feature/naam`). |
| **Ontwikkelen & Committen** | *Code wijzigen, committen.* | Werk aan de feature. Commit regelmatig en beschrijvend. |
| **Terug Mergen (Lokaal)** | `git checkout develop` <br> `git merge --no-ff feature/nieuwe-functionaliteit` | Wissel terug naar `develop` en merge de feature. De `--no-ff` optie is essentieel voor Gitflow om een duidelijke merge-commit te forceren. |
| **Feature Afsluiten** | `git branch -d feature/nieuwe-functionaliteit` | Verwijder de lokale feature branch nadat deze succesvol gemerged is. |
| **Pushen** | `git push origin develop` | Deel de geïntegreerde code met het team op de remote server. |
