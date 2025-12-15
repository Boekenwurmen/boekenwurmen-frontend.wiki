# API Specificatie en Message

## Over/Wat is?
Deze REST api zal data leveren van opgeslagen boeken voor de boekenwurmen frontend ook kan hiermee een gebruiker aangemaakt of ingelogd worden en gebruikersinformatie opgehaald of aangepast worden. Deze API kan hoort alleen gebruikt te worden door het Boekenwurmen ontwikkelteam voor de communicatie tussen de frontend en backend systemen. 

### Versiegeschiedenis
#### Sprint 1
De API ondersteunde alleen het ophalen van boeken, ook kon er geen metadata opgehaald worden.

#### Sprint 2 (huidig)
De API ondersteund zowel het ophalen als boeken als het aanmaken, en inloggen van gebruikers en het ophalen en aanpassen van gebruikersgegevens.

### /books
to return an index of all book ids: `{number[]}`
### /books/{bookId}
to get an index of all page ids: `{number[]}`
### /books/{bookId}/{pageId}
to get the text on that page: `{string}`
### /books/{bookId}/{pageId}/options
to get an array of objects that each have the properties "toPage" and "name" in other words: `{{toPage: number, name: string}[]}`

## Resources
### Ondersteunde Functionaliteit
Ondersteunde use cases bevatten: lezen van boeken, aanmaken van gebruikers, inloggen, en beheren van gebruikersgegevens.

### Resources
- **Books**: Narratieve content georganiseerd per boek en pagina
- **Clients**: Gebruikersaccounts met authenticatie en profielgegevens
- **Metadata**: Boekinformatie en paginatypen

### Logical Data Object Tree
```
API
├── /books
│   ├── {bookId}
│   │   ├── metadata
│   │   └── {pageId}
│   │       ├── story
│   │       ├── type
│   │       └── options
│   └── introduction
└── /clients
  ├── {id}
  ├── login
  ├── logout
  └── refresh
```

### Limieten
Geen rate limiting in Sprint 2. Geen authenticatie vereist voor boek-routes.

## Hoe kan je het bereiken?
Dit kan bereikt worden door een get request te sturen naar een uri zoals hieronder weergegeven. Er is in deze versie geen authenticatie nodig om dit te kunnen zien.

### URIs
De uri's beginnen op het webaddres van de backend server, momenteel is dit vaak lokaal op `http://localhost:3012`.

#### Gebruikers
| Type | Route | Wat |
| --- | --- | --- |
| get | `/clients` | get clients |
| post | `/clients` | create client |
| post | `/clients/login` | login client |
| post | `/clients/logout` | logout client |
| post | `/clients/refresh` | refresh token |
| get | `/clients/{id}` | get client |
| patch | `/clients/{id}` | update client |

#### Boeken
| Type | Route | Wat |
| --- | --- | --- |
| get | `/books/` | om te zien welke boeken routes er zijn |
| get | `/books/introduction` | om de route van het introductieboek te verkrijgen |
| get | `/books/{bookId}` | om te zien welke pagina routes er zijn binnen dit boek |
| get | `/books/{bookId}/metadata` | om de metadata van dit boek te verkrijgen |
| get | `/books/{bookId}/{pageId}` | om het verhaal van deze bladzijde te krijgen |
| get | `/books/{bookId}/{pageId}/type` | om het pagina type te verkrijgen, dit verteld frontend hoe er met deze pagina om moet worden gegaan |
| get | `/books/{bookId}/{pageId}/options` | om alle verhaalkeuzes te krijgen op deze bladzijde |

### Authenticatie en Authorisatieproces
Stuur een post request naar `/clients/login`.

## Voorbeeld Messages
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