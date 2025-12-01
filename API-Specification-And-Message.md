# API Specificatie en Message

## Over/ Wat is?
Deze api zal data leveren van opgeslagen gebruikers en boeken voor de boekenwurmen frontend.  

### /books
to return an index of all book ids: {number[]}
### /books/{bookId}
to get an index of all page ids: {number[]}
### /{bookId}/{pageId}
to get the text on that page: {string}
### /books/{bookId}/{pageId}/options
to get an array of objects that each have the properties "toPage" and "name" in other words: {{toPage: number, name: string}[]}

## Resources
Ondersteunde use cases bevatten: lezen van boeken, account aanmaken, account bekijken.

## Hoe kan je het bereiken?
Dit kan bereikt worden door een uri.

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