# API Specification And Message

## About / What is?
Deze api zal data leveren van opgeslagen gebruikers en boeken

## Resources
Ondersteunde use cases bevatten: lezen van boeken, account aanmaken, account bekijken

## How can it be accessed?
this can be accessed through a uri

## Example Messages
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