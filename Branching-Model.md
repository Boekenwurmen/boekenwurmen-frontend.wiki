# Ons Branching model voor dit project:

<img width="707" height="434" alt="image" src="https://github.com/user-attachments/assets/64a19355-d07c-423b-9286-4e4d63204c5d" />

Deze repository maakt gebruik van het Gitflow branching model, een gestructureerde aanpak voor projecten die regelmatig releases oplevert. Het doel van dit model is om de development te scheiden van de stabiele releases.

## Waarom dit branching model is gekozen

We hebben gekozen voor het Gitflow branching model omdat dit model duidelijke structuur en overzicht biedt binnen een teamproject. Door development, releases en hotfixes strikt te scheiden, blijft de `main`-branch altijd stabiel en productie-klaar, terwijl er in `develop` veilig aan nieuwe functionaliteiten gewerkt kan worden. Dit verkleint de kans op fouten in productie, maakt samenwerken overzichtelijker en zorgt ervoor dat releases en bugfixes gecontroleerd en voorspelbaar verlopen.

# Het model werkt met twee permanente branches:
  
### **Main**:  
De main bevat de productie-ready code. Hier worden alleen de releases en de hotfixes naar gemerged. Er word **NIET** direct gewerkt in de main!

### **Develop**:  
Deze branche bevat de meest recente code die vanuit de features komen. Dit is ook de branch waar de features uit starten en in gemerged worden, daarnaast is het ook de branch voor de volgende release.

## Het creëren van een feature branch:

De volgende stappen beschrijven de standaard workflow voor het ontwikkelen en integreren van een nieuwe feature. Features worden altijd gecreëerd vanuit de `develop`-branch en terug gemerged in `develop`.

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

## Het creëren van een hotfix:

Een Hotfix-branch wordt direct vanuit de master-branch aangemaakt om een bug te fixen die in de productie staat. De fix moet na afronding gemerged worden in de master **en** develop branch.

| Actie | Commando | Toelichting |
| :--- | :--- | :--- |
| **Start Hotfix** | `git checkout -b hotfix/kritieke-bug master` | Maak de Hotfix branch vanuit de **`master`**-branch. |
| **Fixen & Committen** | *Fix de bug en commit.* | |
| **Afronden (Master Merge)** | `git checkout master` <br> `git merge --no-ff hotfix/kritieke-bug` | Merge de fix naar `master` (productie). **--no-ff** is cruciaal voor Gitflow. |
| **Taggen** | `git tag -a v1.0.1 -m "Hotfix for kritieke bug"` | Geef `master` een nieuwe, hogere patch-versie. |
| **Afronden (Develop Merge)** | `git checkout develop` <br> `git merge --no-ff hotfix/kritieke-bug` | Merge de fix **terug** naar `develop`. Dit voorkomt dat de bug in de volgende release terugkomt. |
| **Hotfix Afsluiten** | `git branch -d hotfix/kritieke-bug` | Verwijder de lokale Hotfix branch nadat deze is gemerged. |
| **Pushen** | `git push origin master --tags` <br> `git push origin develop` | Push de opgeloste code en de nieuwe tags naar de remote servers. |
