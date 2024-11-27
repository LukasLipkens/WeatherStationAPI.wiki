## Algemeen
Wanneer je deze API aanroept, ontvang je een lijst van alle stations, inclusief hun ID, naam, breedtegraad (latitude), lengtegraad (longitude) en beschrijving. Er hoeven geen parameters te worden meegegeven bij het verzoek.

## API call
.../api/v1/Station/getList

## Resultaat
<pre>
[
  {
    "id": "station_142b2f9336d0",
    "onlineStatus": "Online",
    "latitude": 50.928815967438155,
    "longitude": 5.395283301180942,
    "name": "ikwilfietsen",
    "description": null
  },
  {
    "id": "station_4c7525b1e63c",
    "onlineStatus": "Online",
    "latitude": 50.928815967438155,
    "longitude": 5.395283301180942,
    "name": null,
    "description": null
  },
  {
    "id": "station_d4d4da9d6754",
    "onlineStatus": "Online",
    "latitude": 50.928815967438155,
    "longitude": 5.395283301180942,
    "name": null,
    "description": null
  }
]
</pre>

