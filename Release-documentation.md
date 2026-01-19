# Boekenwurmen Backend – Onboarding Gids (v1.0)

_Laatst bijgewerkt: 2026-01-12_

Deze gids helpt nieuwe ontwikkelaars en testers snel te starten met het Boekenwurmen backend project zoals opgeleverd in Release v1.0. Hier vind je instructies voor installatie, configuratie, functies en belangrijke wijzigingen in deze versie.

---

## 1. Projectoverzicht

Boekenwurmen is een backend-service voor het beheren van (interactieve) boekverhalen, gebruikersvoortgang en gebruikersaccounts. Het stelt een REST API beschikbaar voor frontend-integratie en ondersteunt meerdere kernfunctionaliteiten voor story-based applicaties.

---

## 2. Installatie-instructies

### 2.1 Benodigdheden

- **Node.js** (zie `package.json` voor de vereiste versie)
- **npm**
- **Docker** (optioneel, voor containerisatie)
- **PostgreSQL** (voorkeur voor database)

### 2.2 Repository Klonen & Installeren

```bash
git clone https://github.com/Boekenwurmen/boekenwurmen-backend.git
cd boekenwurmen-backend
npm install
```

### 2.3 Omgevingsvariabelen instellen

- Maak een kopie van het voorbeeldbestand voor omgevingsvariabelen:
  ```bash
  cp .env.example .env
  ```
- Pas `.env` aan met je eigen instellingen (database URL, secrets, etc.).

### 2.4 Database opzetten

- **Migreren:**  
  ```bash
  npx prisma migrate dev
  ```
- **Seed (optioneel):**  
  ```bash
  npm run seed
  ```

---

## 3. Applicatie uitvoeren

- **Development server:**  
  ```bash
  npm run dev
  ```
- **Productie:**  
  ```bash
  npm run build
  npm start
  ```
- **Met Docker:**  
  ```bash
  docker-compose up --build
  ```

---

## 4. Belangrijkste Features & v1.0 Updates

### Belangrijkste toevoegingen en verbeteringen:
- Docker-ondersteuning en configuratiebestanden voor deployment.
- Voorbeeld `.env` bestand voor snelle installatie.
- Database-commando’s en onboarding toegevoegd aan de README.
- Backend functionaliteit voor beheerder (admin).
- Verhalen worden nu uit de database geladen.
- Ondersteuning voor meerdere talen (language switch).
- Verbeterd notificatiesysteem (o.a. Discord).
- Verbeterde CI/CD (develop branch inbegrepen).
- Diverse bugfixes voor login/auth en data die niet in versiebeheer hoort.

> Zie [Release v1.0](https://github.com/Boekenwurmen/boekenwurmen-backend/releases/tag/v1.0) en de gekoppelde pull requests voor details.

---

## 5. Bijdragen & Testen

- Lees eventuele bijdrage-richtlijnen voorafgaand aan een pull request.
- Werk dit onboarding-bestand bij wanneer relevante features veranderen.
- **Testen draait u zo:**  
  ```bash
  npm test
  ```

---

## 6. Meer informatie

- [Releases & Changelog](https://github.com/Boekenwurmen/boekenwurmen-backend/releases)
- Zie de hoofd-README.md in de repository

---

## 7. Support

Vraag hulp aan beheerders of open een GitHub Discussion indien je ergens niet uitkomt tijdens de onboarding.

---