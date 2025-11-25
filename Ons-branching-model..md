# Branching model voor dit project:
<img width="707" height="434" alt="image" src="https://github.com/user-attachments/assets/64a19355-d07c-423b-9286-4e4d63204c5d" />

## Het creëren van een feature branch:

### De volgende stappen beschrijven de standaard workflow voor het ontwikkelen en integreren van een nieuwe feature. Features worden altijd gecreëerd vanuit de `develop`-branch en terug gemerged in `develop`.

| Actie | Commando | Toelichting |
| :--- | :--- | :--- |
| **Start Feature** | `git checkout -b feature/nieuwe-functionaliteit develop` | Maak een nieuwe branch. Gebruik een korte, duidelijke naam (`feature/naam`). |
| **Ontwikkelen & Committen** | *Code wijzigen, committen.* | Werk aan de feature. Commit regelmatig en beschrijvend. |
| **Terug Mergen (Lokaal)** | `git checkout develop` <br> `git merge --no-ff feature/nieuwe-functionaliteit` | Wissel terug naar `develop` en merge de feature. De `--no-ff` optie is essentieel voor Gitflow om een duidelijke merge-commit te forceren. |
| **Feature Afsluiten** | `git branch -d feature/nieuwe-functionaliteit` | Verwijder de lokale feature branch nadat deze succesvol gemerged is. |
| **Pushen** | `git push origin develop` | Deel de geïntegreerde code met het team op de remote server. |

## Het creëren en mergen naar de release branch:

De Release-branch wordt aangemaakt wanneer de `develop`-branch de verwachte features voor de nieuwe versie bevat. In deze tak worden alleen nog kritieke bugs gefixt. Na afronding wordt deze gemerged naar **beide** hoofdbranches (`master` en `develop`).

| Actie | Commando | Toelichting |
| :--- | :--- | :--- |
| **Start Release** | `git checkout -b release/1.0 develop` | Maak de Release branch vanuit de `develop`-branch. Geef de branch een duidelijke versienaam. |
| **Fixen & Testen** | *Fix bugs en update documentatie.* | Alleen bugfixes of metadata-updates mogen hier plaatsvinden; geen nieuwe features. |
| **Afronden (Master Merge)** | `git checkout master` <br> `git merge --no-ff release/1.0` | Merge de stabiele Release naar `master` (de productiecode). Gebruik `--no-ff`. |
| **Taggen** | `git tag -a v1.0 -m "Release Candidate 1.0 is live"` | Geef `master` een officiële, permanente versie-tag (zoals v1.0). |
| **Afronden (Develop Merge)** | `git checkout develop` <br> `git merge --no-ff release/1.0` | Merge de Release **terug** naar `develop`. Dit zorgt ervoor dat alle bugfixes ook in de volgende ontwikkelcyclus zitten. |
| **Release Afsluiten** | `git branch -d release/1.0` | Verwijder de lokale Release branch nadat deze is gemerged. |
| **Pushen** | `git push origin master --tags` <br> `git push origin develop` | Push de bijgewerkte hoofdbranches en de nieuwe tags naar de remote. |
