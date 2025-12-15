# API Specificatie en Message

## Over/ Wat is?
Deze REST api zal data leveren van opgeslagen boeken voor de boekenwurmen frontend ook kan hiermee een gebruiker aangemaakt of ingelogd worden en gebruikersinformatie opgehaald of aangepast worden. Deze API kan hoort alleen gebruikt te worden door het Boekenwurmen ontwikkelteam voor de communicatie tussen de frontend en backend systemen. 

### Versiegeschiedenis
#### Sprint 1
De API ondersteunde alleen het ophalen van boeken, ook kon er geen metadata opgehaald worden.

#### Sprint 2 (huidig)
De API ondersteund zowel het ophalen als boeken als het aanmaken, en inloggen van gebruikers en het ophalen en aanpassen van gebruikersgegevens.

### /books
to return an index of all book ids: {number[]}
### /books/{bookId}
to get an index of all page ids: {number[]}
### /books/{bookId}/{pageId}
to get the text on that page: {string}
### /books/{bookId}/{pageId}/options
to get an array of objects that each have the properties "toPage" and "name" in other words: {{toPage: number, name: string}[]}

## Resources
Ondersteunde use cases bevatten: lezen van boeken.

## Hoe kan je het bereiken?
Dit kan bereikt worden door een get request te sturen naar een uri zoals hieronder weergegeven. Er is in deze versie geen authenticatie nodig om dit te kunnen zien.
1. ga naar `/books` om te zien welke boeken routes er zijn
2. ga naar `/books/{bookId}` om te zien welke pagina routes er zijn binnen dit boek
3. ga naar `/books/{bookId}/{pageId}` om het verhaal van deze bladzijde te krijgen
4. ga naar `/books/{bookId}/{pageId}/options` om alle verhaalkeuzes te krijgen op deze bladzijde

### URIs
#### Boeken
| Type | Route | What |
| --- | --- | --- |
| get | `/clients` | get clients |
| post | `/clients` | create client |
| post | `/clients/login` | login client |
| post | `/clients/logout` | logout client |
| post | `/clients/refresh` | refresh token |
| get | `/clients/{id}` | get client |
| patch | `/clients/{id}` | update client |

#### Gebruikers
| Type | Route | What |
| --- | --- | --- |
| get | `/books/` | get books |
| get | `/books/introduction` | get introduction book |
| get | `/books/{bookId}` | get pages |
| get | `/books/{bookId}/metadata` | get book metadata |
| get | `/books/{bookId}/{pageId}` | get story |
| get | `/books/{bookId}/{pageId}/type` | get page type |
| get | `/books/{bookId}/{pageId}/options` | get choices |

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
  data: "You walk through a sandy, windy desert. The wind blows sand in your eyes and you fall to the ground."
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