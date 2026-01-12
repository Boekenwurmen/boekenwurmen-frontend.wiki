# API Specificatie en Message

## Over/Wat is?
Deze REST api zal data leveren van opgeslagen boeken voor de boekenwurmen frontend ook kan hiermee een gebruiker aangemaakt of ingelogd worden en gebruikersinformatie opgehaald of aangepast worden. Deze API kan hoort alleen gebruikt te worden door het Boekenwurmen ontwikkelteam voor de communicatie tussen de frontend en backend systemen. 

### Versiegeschiedenis
#### Sprint 1
De API ondersteunde alleen het ophalen van boeken, ook kon er geen metadata opgehaald worden.

#### Sprint 2
De API ondersteund zowel het ophalen als boeken als het aanmaken, en inloggen van gebruikers en het ophalen en aanpassen van gebruikersgegevens.

#### Sprint 3 (huidig)
De API ondersteund nu, naast de in voorgaande sprints genoemde functionaliteit, ook de mogelijkheid om voortgang, savepoints, woordenboek en vertalingen op te vragen of te beheren en de mogelijkheid om als admin in te loggen waarna je inhoud kan wijzigen.

## Resources
### Ondersteunde Functionaliteit
Ondersteunde use cases bevatten: lezen van boeken, aanmaken van gebruikers, inloggen, en beheren van gebruikersgegevens.

### Resources
- **Books**: Boeken waarvan elk boek metadata en bladzijden heeft en elke bladzijde tekst en opties.
- **Clients**: Gebruikersaccounts met authenticatie en profielgegevens.
- **Progress** en **Savepoints**: Voortgang binnen een verhaal kan opgevraagd worden.
- **Dictionary**: Mogelijkheid om een definitie op te vragen van een lijst woorden die in verhalen voor kunnen komen.
- **Translation**: Toegang tot vertalingen van een lijst woorden die op de site voor komen in talen als Nederlands, Engels en Duits.
- **Admin**: Adminaccounts met authenticatie en profielgegevens.

### Limieten
Geen rate limiting in Sprint 2. Geen authenticatie vereist voor boek-routes, wel voor het ophalen of bewerken van gebruikersinformatie.

## Hoe kan je het bereiken?
Dit kan bereikt worden door een get request te sturen naar een uri zoals hieronder weergegeven. Er is in deze versie geen authenticatie nodig om dit te kunnen zien.

### URIs
De uri's beginnen op het webaddres van de backend server, momenteel is dit voor ontwikkelaars op `http://localhost:3012` of intern op `http://backend:3012`.

## API Routes Overzicht

#### Root
| Type | Route | Wat |
| --- | --- | --- |
| GET | `/` | Haal overzicht van beschikbare routes op |

---

#### Gebruikers (Clients)
| Type | Route | Wat |
| --- | --- | --- |
| POST | `/clients` | Registreer een nieuwe client |
| POST | `/clients/login` | Login als client |
| POST | `/clients/refresh` | Vernieuw access token |
| POST | `/clients/logout` | Logout client |
| POST | `/clients/reset-request` | Start wachtwoord reset |
| POST | `/clients/reset` | Reset wachtwoord met code |
| POST | `/clients/reset-direct` | Directe wachtwoord reset |
| GET | `/clients` | Haal alle clients op |
| GET | `/clients/:id` | Haal publiek clientprofiel op |
| PATCH | `/clients/:id` | Update clientgegevens |

---

#### Boeken
| Type | Route | Wat |
| --- | --- | --- |
| GET | `/books` | Haal alle boeken op |
| GET | `/books/introduction` | Haal introductieboek op |
| GET | `/books/:bookId` | Haal alle pagina’s van een boek op |
| GET | `/books/:bookId/metadata` | Haal boek metadata (vertaald) op |
| GET | `/books/:bookId/:pageId` | Haal verhaalpagina op |
| GET | `/books/:bookId/:pageId/type` | Haal paginatype op |
| GET | `/books/:bookId/:pageId/options` | Haal keuzes van pagina op |

---

#### Progressie
| Type | Route | Wat |
| --- | --- | --- |
| GET | `/progress/:clientId` | Haal alle voortgang van client op |
| GET | `/progress/:clientId/:bookId` | Haal voortgang van boek op |
| PATCH | `/progress/:clientId/:bookId` | Update voortgang van boek |

---

#### Savepoints
| Type | Route | Wat |
| --- | --- | --- |
| GET | `/savepoints/:clientId/:bookId` | Haal savepoints van boek op |
| POST | `/savepoints/:clientId/:bookId` | Maak een savepoint |
| DELETE | `/savepoints/:savepointId` | Verwijder savepoint |

---

#### Woordenboek
| Type | Route | Wat |
| --- | --- | --- |
| GET | `/dictionary` | Haal woordenlijst op |
| GET | `/dictionary/:word` | Haal woorddefinitie op |

---

#### Vertalingen
| Type | Route | Wat |
| --- | --- | --- |
| GET | `/translation/languages` | Haal beschikbare talen op |
| GET | `/translation/cache/stats` | Haal vertaalcache statistieken op |
| POST | `/translation/cache/clear` | Wis vertaalcache |
| GET | `/translation/ui/:lang` | Haal UI-vertalingen op |

---

#### Admin – Authenticatie
| Type | Route | Wat |
| --- | --- | --- |
| POST | `/admin/login` | Admin login |
| POST | `/admin/logout` | Admin logout |
| POST | `/admin/refresh` | Vernieuw admin token |
| GET | `/admin/me` | Haal huidige admin op |

---

#### Admin – Clients
| Type | Route | Wat |
| --- | --- | --- |
| GET | `/admin/clients` | Haal alle clients op |
| PUT | `/admin/clients/:id` | Update client |
| DELETE | `/admin/clients/:id` | Verwijder client |

---

#### Admin – Boeken
| Type | Route | Wat |
| --- | --- | --- |
| GET | `/admin/books` | Haal alle boeken op |
| GET | `/admin/books/:bookId` | Haal boek op |
| POST | `/admin/books` | Maak nieuw boek |
| PUT | `/admin/books/:bookId` | Update boek |
| DELETE | `/admin/books/:bookId` | Verwijder boek |
| PUT | `/admin/books/introduction` | Stel introductieboek in |

---

#### Admin – Pagina’s
| Type | Route | Wat |
| --- | --- | --- |
| POST | `/admin/books/:bookId/pages` | Voeg pagina toe aan boek |
| PUT | `/admin/books/:bookId/pages/:pageId` | Update pagina |
| DELETE | `/admin/books/:bookId/pages/:pageId` | Verwijder pagina |

### Authenticatie en Authorisatieproces
#### Inloggen
Stuur een post aanvraag naar `/clients/login` of `/admin/login` om als gebruiker of administrator in te loggen.
#### Ingelogd blijven
| POST | `/clients/refresh` | Vernieuw access token |
| POST | `/admin/refresh` | Vernieuw admin token |
#### Uitloggen
| POST | `/clients/logout` | Logout client |
| POST | `/admin/logout` | Admin logout |

## Error Handling

## Voorbeeld Messages
### `/`
### `/books`
```json
{
  meta:{
    count:9,
    title:'book ids',
    url:'example.com'
  },
  data: [1, 2, 3, 4, 5, 6, 7, 8, 9]
}
```
### `/books/0`
```json
{
  meta:{
    count:9,
    title:'book page ids',
    url:'example.com'
  },
  data: [1, 2, 3, 4, 5, 6, 7, 8, 9]
}
```
### `/books/0/0`
```json
{
  meta:{
    count:1,
    title:'page story',
    url:'example.com'
  },
  data: {
    story: "You walk through a sandy, windy desert. The wind blows sand in your eyes and you fall to the ground."
  }
}
```
### `/books/0/0/options`
```json
{
  meta:{
    count:2,
    title:'page options',
    url:'example.com'
  },
  data: [
    {
      toPage:3, 
      name:"You hit the ground out of frustation"
    },
    {
      toPage:2, 
      name:"You scream in pain from the sand in your eyes"
    }
  ]
}
```