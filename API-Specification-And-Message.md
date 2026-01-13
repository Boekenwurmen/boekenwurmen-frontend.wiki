# API Specificatie en Message

## Over/Wat is?
Deze REST api zal data leveren van opgeslagen boeken voor de boekenwurmen frontend ook kan hiermee een gebruiker aangemaakt of ingelogd worden en gebruikersinformatie opgehaald of aangepast worden. Deze API kan hoort alleen gebruikt te worden door het Boekenwurmen ontwikkelteam voor de communicatie tussen de frontend en backend systemen.

### Versiegeschiedenis
#### Sprint 1
De API ondersteunde alleen het ophalen van boeken, ook kon er geen metadata opgehaald worden.

#### Sprint 2
De API ondersteund zowel het ophalen als boeken als het aanmaken, en inloggen van gebruikers en het ophalen en aanpassen van gebruikersgegevens.

#### Sprint 3 (huidig)
De API ondersteund nu, naast de in voorgaande sprints genoemde functionaliteit, ook de mogelijkheid om voortgang, savepoints, woordenboek en vertalingen op te vragen of te beheren en de mogelijkheid om als administrator in te loggen waarna je boeken en gebruikers kan beheren.

## Resources
### Ondersteunde Functionaliteit
Ondersteunde use cases bevatten: lezen van boeken, aanmaken van gebruikers, inloggen, en beheren van gebruikersgegevens.

### Resources
- **Books**: Boeken waarvan elk boek metadata en bladzijden heeft en elke bladzijde tekst en opties.
- **Clients**: Gebruikersaccounts met authenticatie en profielgegevens.
- **Progress** en **Savepoints**: Voortgang binnen een verhaal kan opgeslagen en opgevraagd worden.
- **Dictionary**: Mogelijkheid om een definitie op te vragen van een lijst woorden die in verhalen voor kunnen komen.
- **Translation**: Toegang tot vertalingen van een lijst woorden die op de site voor komen in talen als Nederlands, Engels en Duits.
- **Admin**: Adminaccounts met authenticatie en profielgegevens.

### Limieten
Geen rate limiting. Geen authenticatie vereist voor boek-routes, wel voor het ophalen of bewerken van gebruikersinformatie.

## Hoe kan je het bereiken?
Dit kan bereikt worden door een get request te sturen naar een uri zoals hieronder weergegeven. Er is in voor de meeste routes geen authenticatie nodig om ze te benaderen, uitzonderingen zijn alle routes met `/clients` en `/admin` hoe deze authenticatie verloopt wordt uitgelegd in sectie "authenticatie en authorisatie".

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
#### Gebruikersaccount aanmaken
Stuur een postaanvraag naar `/clients` met een request body als onderstaand met een unieke username als "name" en een wachtwoord langer dan tien tekens als "code". Je kan geen adminaccount aanmaken, er bestaat al minimaal een admin account wiens inloggegevens gedeeld worden met administrators.

##### Voorbeeld request body (x-www-form-urlencoded) om een gebruikersaccount aan te maken.
| Key | Value |
|---|---|
| name | me |
| code | 1234567890 |

#### Inloggen
Stuur een post aanvraag naar `/clients/login` of `/admin/login` om als gebruiker of administrator in te loggen met je gebruikersnaam of -e-mail en wachtwoord in de data body zoals onderstaand.

##### Voorbeeld request body (x-www-form-urlencoded) om als gebruiker in te loggen.
| Key | Value |
|---|---|
| name | me |
| code | 1234567890 |

##### Voorbeeld request body (x-www-form-urlencoded) om als een admin in te loggen.
| Key | Value |
|---|---|
| email | admin@boekenwurmen.nl |
| password | 123456 |

## Voorbeeld messages en error handling
### Successvolle requests
#### GET `/`
 - status: 200
```json
{
    "meta": {
        "count": 3,
        "title": "root index",
        "url": "/"
    },
    "data": [
        "/clients",
        "/books",
        "/dictionary"
    ]
}
```
#### GET `/books`
 - status: 200
```json
{
    "meta": {
        "count": 1,
        "title": "book index",
        "url": "/books/"
    },
    "data": [
        "/1"
    ]
}
```
#### GET `/books/1`
 - status: 200
```json
{
    "meta": {
        "count": 30,
        "title": "page index",
        "url": "/books/1/"
    },
    "data": [
        "/0",
        "/1",
        "/2",
        "/3",
        "/4",
        "/5",
        "/6",
        "/7",
        "/8",
        "/9",
        "/10",
        "/11",
        "/12",
        "/13",
        "/14",
        "/15",
        "/16",
        "/17",
        "/18",
        "/19",
        "/20",
        "/21",
        "/22",
        "/23",
        "/24",
        "/25",
        "/26",
        "/27",
        "/28",
        "/29"
    ]
}
```
#### GET `/books/1/0`
 - status: 200
```json
{
    "meta": {
        "count": 1,
        "title": "story",
        "url": "/books/1/0/"
    },
    "data": {
        "books": "Je ontwaakt in een lichtflits: je bent terug in de middeleeuwen. Je timer op je pols toont dat je nog één uur hebt voor je automatisch terugteleporteert naar het heden. Je missie: een middeleeuws document ophalen dat je toekomst kan redden."
    }
}
```
#### GET `/books/0/0/options`
 - status: 200
```json
{
    "meta": {
        "count": 1,
        "title": "choices",
        "url": "/books/1/0/options"
    },
    "data": {
        "books": [
            {
                "toPage": 1,
                "type": "page",
                "name": "Oriënteer je in het dorp"
            },
            {
                "toPage": 2,
                "type": "page",
                "name": "Zoek direct het kasteel op"
            }
        ]
    }
}
```
#### GET `http://localhost:3012/dictionary`
 - status: 200
```json
{
  "meta": {
    "count": 28,
    "title": "word list",
    "url": "/dictionary"
  },
  "data": [
    "hatch",
    "desert",
    "makeshift",
    "bandage",
    "librarian",
    "scramble",
    "codeword",
    "nickname",
    "register",
    "throat",
    "katapulteerd",
    "teleporteert",
    "timer",
    "pols",
    "perkament",
    "archief",
    "archivaris",
    "stropers",
    "taverne",
    "zegel",
    "teleportatie",
    "climax",
    "protagonist",
    "antagonist",
    "epiloog",
    "metafoor",
    "symboliek",
    "anachronisme"
  ]
}
```
#### GET `http://localhost:3012/dictionary/hatch`
 - status: 200
```json
{
    "meta": {
        "count": 1,
        "title": "definition",
        "url": "/dictionary/hatch"
    },
    "data": {
        "wordType": "znw.",
        "translation": "luik",
        "definition": "Een klein deurtje in de vloer of muur waardoor je naar een andere ruimte kunt komen.",
        "example": "Hij legde zijn oor tegen het luik en hoorde stromend water."
    }
}
```
#### POST `http://localhost:3012/clients/`
##### request body (x-www-form-urlencoded)
| Key | Value |
|---|---|
| name | me |
| code | 1234567890 |
##### response
- status: 201
### Error handling
#### GET `http://localhost:3012/dictionary/theepot`
- status: 404
```json
{
    "meta": {
        "count": 1,
        "title": "Could not get the definition you requested",
        "url": "/dictionary/theepot"
    },
    "data": {
        "message": "Word not found"
    }
}
```
#### GET `http://localhost:3012/theepot`
- status: 404
#### POST `http://localhost:3012/clients/`
##### request body (x-www-form-urlencoded)
| Key | Value |
|---|---|
| name | meme |
| code | 1234 |
##### response
- status: 400
